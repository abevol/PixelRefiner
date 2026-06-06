# Preserve Output Aspect Ratio Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use `superpowers:subagent-driven-development` (recommended) or `superpowers:executing-plans` to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 修复自动像素化输出改变原图宽高比的问题，并确保 `trimToContent=false` 时不会表现为裁掉透明边角。

**Architecture:** 修复只落在 `src/core/processor.ts` 的处理器数据流中：自动网格估算仍可用内容 BBox 寻找像素尺寸，但最终 downsample grid 和后处理结果必须保持原图比例。`src/browser/*` 继续按处理器返回的 `RawImage.width/height` 渲染和下载，不加 UI 层补丁。

**Tech Stack:** TypeScript, Vitest, Vite, `pngjs` 测试 fixture 工具。

---

## 文件结构

- 修改：`src/core/processor.ts`
  - 新增比例计算 helper。
  - 在 `autoGridFromTrimmed` 路径用等尺寸 cell 生成整图 grid，避免内容 BBox 的非等比例 cell 套回整图。
  - 在 trim/outline 后、`makeSquare` 前补透明 padding，让最终结果保持原图比例；`makeSquare=true` 继续作为显式用户覆盖行为。
- 修改：`src/core/processor.test.ts`
  - 新增构造透明边角图的测试 helper。
  - 新增 `trimToContent=false` 和 `trimToContent=true` 的比例保持测试。
- 参考：`docs/superpowers/specs/2026-06-06-preserve-output-aspect-design.md`
  - 不修改，作为实现依据。

---

### Task 1: 写失败测试

**Files:**
- Modify: `src/core/processor.test.ts`
- Test: `src/core/processor.test.ts`

- [ ] **Step 1: 在 `describe("processImage", () => {` 内新增比例保持测试组**

把下面代码插入到 `src/core/processor.test.ts` 的 `describe("processImage", () => {` 内，建议放在现有 `describe("enableGridDetection", () => {` 之前。

```typescript
	describe("preserve source aspect ratio", () => {
		const mkTransparentCanvasWithRect = (
			width: number,
			height: number,
			rect: { x: number; y: number; w: number; h: number },
		): RawImage => {
			const data = new Uint8ClampedArray(width * height * 4);
			for (let y = rect.y; y < rect.y + rect.h; y += 1) {
				for (let x = rect.x; x < rect.x + rect.w; x += 1) {
					const idx = (y * width + x) * 4;
					data[idx] = 32;
					data[idx + 1] = 32;
					data[idx + 2] = 32;
					data[idx + 3] = 255;
				}
			}
			return { width, height, data };
		};

		const alphaAt = (img: RawImage, x: number, y: number): number =>
			img.data[(y * img.width + x) * 4 + 3];

		it("should keep square source aspect when autoGridFromTrimmed is enabled and trimToContent=false", () => {
			const img = mkTransparentCanvasWithRect(64, 64, {
				x: 8,
				y: 20,
				w: 48,
				h: 24,
			});

			const { result, grid } = processImage(img, {
				preRemoveBackground: false,
				postRemoveBackground: false,
				bgRemovalScope: "off",
				autoGridFromTrimmed: true,
				fastAutoGridFromTrimmed: true,
				trimToContent: false,
				sampleWindow: 1,
			});

			expect(result.width).toBe(result.height);
			expect(grid.outW).toBe(result.width);
			expect(grid.outH).toBe(result.height);
			expect(result.width).toBeGreaterThan(1);
			expect(alphaAt(result, 0, 0)).toBe(0);
		});

		it("should keep non-square source aspect when autoGridFromTrimmed is enabled and trimToContent=false", () => {
			const img = mkTransparentCanvasWithRect(80, 40, {
				x: 16,
				y: 10,
				w: 48,
				h: 20,
			});

			const { result, grid } = processImage(img, {
				preRemoveBackground: false,
				postRemoveBackground: false,
				bgRemovalScope: "off",
				autoGridFromTrimmed: true,
				fastAutoGridFromTrimmed: true,
				trimToContent: false,
				sampleWindow: 1,
			});

			expect(result.width / result.height).toBeCloseTo(2, 1);
			expect(grid.outW).toBe(result.width);
			expect(grid.outH).toBe(result.height);
			expect(result.width).toBeGreaterThan(result.height);
		});

		it("should pad trimmed output back to source aspect when trimToContent=true", () => {
			const img = mkTransparentCanvasWithRect(64, 64, {
				x: 8,
				y: 20,
				w: 48,
				h: 24,
			});

			const { result, grid } = processImage(img, {
				preRemoveBackground: false,
				postRemoveBackground: true,
				bgRemovalScope: "outer",
				backgroundTolerance: 0,
				autoGridFromTrimmed: true,
				fastAutoGridFromTrimmed: true,
				trimToContent: true,
				sampleWindow: 1,
			});

			expect(result.width).toBe(result.height);
			expect(grid.outW).toBe(result.width);
			expect(grid.outH).toBe(result.height);
			expect(alphaAt(result, 0, 0)).toBe(0);
			expect(alphaAt(result, Math.floor(result.width / 2), Math.floor(result.height / 2))).toBe(255);
		});
	});
```

- [ ] **Step 2: 运行新增测试，确认失败**

Run:

```bash
pnpm test src/core/processor.test.ts -t "preserve source aspect ratio"
```

Expected: 至少第一个或第三个测试失败，失败原因应显示输出宽高不符合原图比例，或 `grid.outW/outH` 与结果尺寸不一致。

- [ ] **Step 3: 提交失败测试**

Run:

```bash
git add src/core/processor.test.ts
git commit -m "test: cover source aspect preservation"
```

Expected: 创建只包含测试变更的提交。

---

### Task 2: 新增比例 helper

**Files:**
- Modify: `src/core/processor.ts`
- Test: `src/core/processor.test.ts`

- [ ] **Step 1: 在 `padRawImage` 后新增 helper**

在 `src/core/processor.ts` 的 `padRawImage` 函数后、`applyColorReduction` 前插入：

```typescript
type AspectPadding = {
	left: number;
	top: number;
	right: number;
	bottom: number;
	width: number;
	height: number;
};

const getAspectRatio = (img: RawImage): number =>
	img.height > 0 ? img.width / img.height : 1;

const getAspectPadding = (
	width: number,
	height: number,
	targetRatio: number,
): AspectPadding => {
	const safeRatio = targetRatio > 0 && Number.isFinite(targetRatio)
		? targetRatio
		: 1;
	const currentRatio = height > 0 ? width / height : safeRatio;
	if (Math.abs(currentRatio - safeRatio) < 0.0001) {
		return { left: 0, top: 0, right: 0, bottom: 0, width, height };
	}

	const widthForHeight = Math.max(width, Math.ceil(height * safeRatio));
	const heightForWidth = Math.max(height, Math.ceil(width / safeRatio));
	const widthFirstError = Math.abs(widthForHeight / height - safeRatio);
	const heightFirstError = Math.abs(width / heightForWidth - safeRatio);
	const useWidthFirst =
		widthFirstError < heightFirstError ||
		(widthFirstError === heightFirstError &&
			widthForHeight * height <= width * heightForWidth);

	const outW = useWidthFirst ? widthForHeight : width;
	const outH = useWidthFirst ? height : heightForWidth;
	const dw = outW - width;
	const dh = outH - height;
	const left = Math.floor(dw / 2);
	const top = Math.floor(dh / 2);

	return {
		left,
		top,
		right: dw - left,
		bottom: dh - top,
		width: outW,
		height: outH,
	};
};

const padImageToAspectRatio = (
	img: RawImage,
	targetRatio: number,
): { image: RawImage; padding: AspectPadding } => {
	const padding = getAspectPadding(img.width, img.height, targetRatio);
	return {
		image: padRawImage(
			img,
			padding.left,
			padding.top,
			padding.right,
			padding.bottom,
		),
		padding,
	};
};
```

- [ ] **Step 2: 运行新增测试，确认仍失败但 helper 可编译**

Run:

```bash
pnpm test src/core/processor.test.ts -t "preserve source aspect ratio"
```

Expected: 测试仍有失败，但没有 TypeScript 编译错误。

---

### Task 3: 修复 autoGridFromTrimmed 整图 grid 比例

**Files:**
- Modify: `src/core/processor.ts`
- Test: `src/core/processor.test.ts`

- [ ] **Step 1: 替换 `autoGridFromTrimmed` 中从 `est` 生成 `grid` 的代码**

在 `src/core/processor.ts` 中找到 `if (est) {` 内这段逻辑：

```typescript
				const outW = Math.max(1, Math.floor(working.width / est.cellW));
				const outH = Math.max(1, Math.floor(working.height / est.cellH));
```

把 `if (est) { ... grid = { ... } ... }` 内生成 `outW/outH/grid` 的部分替换为：

```typescript
				// Use the trimmed content only to estimate pixel size.
				// The full output grid must keep the source image aspect ratio, so avoid
				// applying different content-derived cellW/cellH values to the whole image.
				const cellSize = Math.max(1, Math.min(est.cellW, est.cellH));
				const outW = Math.max(1, Math.floor(working.width / cellSize));
				const outH = Math.max(1, Math.floor(working.height / cellSize));
				const cellW = working.width / outW;
				const cellH = working.height / outH;
				const includeCandidates = hint === undefined;
				grid = {
					cellW,
					cellH,
					offsetX: 0,
					offsetY: 0,
					outW,
					outH,
					cropX: 0,
					cropY: 0,
					cropW: working.width,
					cropH: working.height,
					score: est.score ?? 0,
					candidates: includeCandidates
						? est.candidates?.map((c) => {
								const candidateCellSize = Math.max(
									1,
									Math.min(c.cellW, c.cellH),
								);
								const candidateOutW = Math.max(
									1,
									Math.floor(working.width / candidateCellSize),
								);
								const candidateOutH = Math.max(
									1,
									Math.floor(working.height / candidateCellSize),
								);
								return {
									cellW: working.width / candidateOutW,
									cellH: working.height / candidateOutH,
									offsetX: 0,
									offsetY: 0,
									outW: candidateOutW,
									outH: candidateOutH,
									cropW: working.width,
									cropH: working.height,
									score: c.score ?? 0,
								};
							})
						: undefined,
				};
```

- [ ] **Step 2: 运行比例测试**

Run:

```bash
pnpm test src/core/processor.test.ts -t "preserve source aspect ratio"
```

Expected: `trimToContent=false` 的测试通过；`trimToContent=true` 可能仍失败，因为后段 trim 还没有 padding。

---

### Task 4: trim 后按原图比例补透明 padding

**Files:**
- Modify: `src/core/processor.ts`
- Test: `src/core/processor.test.ts`

- [x] **Step 1: 在非 forced、非 off 的主流程中记录原图比例**

在 `processImage` 中、`const trimToContent = o.trimToContent;` 后加入：

```typescript
	const sourceAspectRatio = getAspectRatio(img);
```

- [x] **Step 2: 在 outline 后、makeSquare 前插入比例 padding**

在 `src/core/processor.ts` 中找到主流程里的：

```typescript
	if (o.makeSquare) {
```

在它前面插入：

```typescript
	if (!o.makeSquare) {
		const { image: paddedResult, padding } = padImageToAspectRatio(
			finalResult,
			sourceAspectRatio,
		);
		if (paddedResult !== finalResult) {
			const padLeftPx = Math.round(padding.left * trimmedGrid.cellW);
			const padTopPx = Math.round(padding.top * trimmedGrid.cellH);
			const padRightPx = Math.round(padding.right * trimmedGrid.cellW);
			const padBottomPx = Math.round(padding.bottom * trimmedGrid.cellH);

			finalResult = paddedResult;
			compareBefore = padRawImage(
				compareBefore,
				padLeftPx,
				padTopPx,
				padRightPx,
				padBottomPx,
			);
			compareBeforeSanitized = padRawImage(
				compareBeforeSanitized,
				padding.left,
				padding.top,
				padding.right,
				padding.bottom,
			);

			const baseCropX = trimmedGrid.cropX ?? trimmedGrid.offsetX;
			const baseCropY = trimmedGrid.cropY ?? trimmedGrid.offsetY;
			trimmedGrid = {
				...trimmedGrid,
				outW: finalResult.width,
				outH: finalResult.height,
				cropX: baseCropX - padLeftPx,
				cropY: baseCropY - padTopPx,
				cropW: finalResult.width * trimmedGrid.cellW,
				cropH: finalResult.height * trimmedGrid.cellH,
			};
		}
	}
```

- [x] **Step 3: 运行比例测试**

Run:

```bash
pnpm test src/core/processor.test.ts -t "preserve source aspect ratio"
```

Expected: 三个新增测试全部通过。

- [x] **Step 4: 提交实现**

Run:

```bash
git add src/core/processor.ts src/core/processor.test.ts docs/superpowers/plans/2026-06-06-preserve-output-aspect.md test/fixtures/*-expect.png
git commit -m "fix: pad trimmed output to source aspect"
```

Expected: 创建包含实现和测试更新的提交。

Result: 更新 `auto_grid_detection`、`inner_background_removal`、`no_trimming`、`high_resolution` 四个受比例保持影响的 expected PNG fixture；未保留无关 fixture 重写。

---

### Task 5: 全量验证与文档确认

**Files:**
- Read: `docs/superpowers/specs/2026-06-06-preserve-output-aspect-design.md`
- Modify only if behavior changed: `docs/superpowers/specs/2026-06-06-preserve-output-aspect-design.md`

- [ ] **Step 1: 运行全量测试**

Run:

```bash
pnpm test
```

Expected: 所有 Vitest 测试通过。

- [ ] **Step 2: 运行生产构建**

Run:

```bash
pnpm build
```

Expected: Vite 构建成功，无 TypeScript 编译错误。

- [ ] **Step 3: 检查规格与实现一致**

Run:

```bash
sed -n '1,220p' docs/superpowers/specs/2026-06-06-preserve-output-aspect-design.md
```

Expected: 文档仍与实现一致：保持原图比例、不固定方形、不在 UI 层修补。

- [ ] **Step 4: 检查工作区**

Run:

```bash
git status --short
```

Expected: 只允许存在 `.codegraph/` 未跟踪目录；如果还有实现相关变更，应提交或说明原因。

---

## 自审

- 规格覆盖：计划覆盖自动像素化保留、原图比例保持、`trimToContent=false` 不裁透明边角、`trimToContent=true` padding、UI 不补丁、`Grid Detection Mode = Off` 不改、`Pixel Only` 不改。
- 占位符扫描：未发现计划禁用的占位表达或未定义函数；新增 helper 的函数名在后续任务中保持一致。
- 类型一致性：所有新增 helper 使用现有 `RawImage` 类型；`PixelGrid` 更新字段使用现有 `outW/outH/cropX/cropY/cropW/cropH`。
