# Chinese Translation Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add Simplified Chinese (`zh-CN`) support across Pixel Refiner's browser UI, single-page language metadata, and README documentation.

**Architecture:** Extend the existing single-file i18n resource table in `src/browser/i18n.ts` without adding dependencies or locale routing. Keep the app's single canonical URL, add `zh-CN` language metadata, and document Chinese support with a new README file.

**Tech Stack:** TypeScript, Vite, Vitest, plain HTML, Python verification scripts, pnpm.

---

## File Structure

- Modify `src/browser/i18n.test.ts`: add failing tests for Chinese translation, interpolation, default browser-language detection, localStorage persistence, and invalid saved language fallback.
- Modify `src/browser/i18n.ts`: export `Language`, add `zh-CN` resources, validate saved languages, and detect browser languages starting with `zh`.
- Modify `src/browser/app.ts`: update language button click handling to use the exported `Language` type.
- Modify `index.html`: add the `ZH` selector button and single-page Chinese language metadata.
- Create `README.zh-CN.md`: add Simplified Chinese project documentation.
- Modify `README.md` and `README.ja.md`: add links to the Chinese README.
- Modify `scripts/check_non_ascii.py`: allow the intentional Simplified Chinese README while keeping the general ASCII guard.

## Task 1: Add Failing i18n Tests

**Files:**
- Modify: `src/browser/i18n.test.ts`
- Test: `src/browser/i18n.test.ts`

- [ ] **Step 1: Replace `src/browser/i18n.test.ts` with tests that describe `zh-CN` behavior**

```typescript
import { beforeEach, describe, expect, it } from "vitest";
import { I18nManager } from "./i18n";

// Mock localStorage
const localStorageMock = (() => {
	let store: Record<string, string> = {};
	return {
		getItem: (key: string) => store[key] || null,
		setItem: (key: string, value: string) => {
			store[key] = value.toString();
		},
		clear: () => {
			store = {};
		},
	};
})();

if (typeof global !== "undefined") {
	Object.defineProperty(global, "localStorage", {
		value: localStorageMock,
		configurable: true,
	});

	// Mock navigator
	Object.defineProperty(global, "navigator", {
		value: {
			language: "en-US",
		},
		writable: true,
		configurable: true,
	});
}

describe("I18nManager", () => {
	beforeEach(() => {
		localStorageMock.clear();
		// Reset navigator language
		Object.defineProperty(navigator, "language", {
			value: "en-US",
			writable: true,
		});
	});

	it("should translate simple keys", () => {
		const i18n = new I18nManager();
		i18n.setLanguage("en");
		expect(i18n.t("error.process_failed")).toBe("Processing failed");

		i18n.setLanguage("ja");
		expect(i18n.t("error.process_failed")).toBe("処理失敗");

		i18n.setLanguage("zh-CN");
		expect(i18n.t("error.process_failed")).toBe("处理失败");
	});

	it("should interpolate parameters", () => {
		const i18n = new I18nManager();
		i18n.setLanguage("en");

		const msgEn = i18n.t("error.palette_limit", { count: 512 });
		expect(msgEn).toBe(
			"Warning: The image contains 512 colors. Palette will be limited to 256 colors.",
		);

		i18n.setLanguage("ja");
		const msgJa = i18n.t("error.palette_limit", { count: 1234 });
		expect(msgJa).toBe(
			"警告: 画像には1234色が含まれています。パレットは256色に制限されます。",
		);

		i18n.setLanguage("zh-CN");
		const msgZh = i18n.t("error.palette_limit", { count: 256 });
		expect(msgZh).toBe("警告：图片包含256种颜色。调色板将限制为256色。");
	});

	it("should select zh-CN for Chinese browser language", () => {
		Object.defineProperty(navigator, "language", {
			value: "zh-CN",
			writable: true,
		});

		const i18n = new I18nManager();
		expect(i18n.currentLang).toBe("zh-CN");
	});

	it("should select zh-CN for Chinese browser language variants", () => {
		Object.defineProperty(navigator, "language", {
			value: "zh-Hans-CN",
			writable: true,
		});

		const i18n = new I18nManager();
		expect(i18n.currentLang).toBe("zh-CN");
	});

	it("should store zh-CN in localStorage", () => {
		const i18n = new I18nManager();
		i18n.setLanguage("zh-CN");

		expect(localStorageMock.getItem("pixel-refiner-lang")).toBe("zh-CN");
	});

	it("should ignore invalid saved language and fall back to browser language", () => {
		localStorageMock.setItem("pixel-refiner-lang", "fr");
		Object.defineProperty(navigator, "language", {
			value: "ja-JP",
			writable: true,
		});

		const i18n = new I18nManager();
		expect(i18n.currentLang).toBe("ja");
	});

	it("should return key if translation is missing", () => {
		const i18n = new I18nManager();
		// @ts-expect-error
		expect(i18n.t("non.existent.key")).toBe("non.existent.key");
	});
});
```

- [ ] **Step 2: Run the targeted test and verify it fails for missing `zh-CN` support**

Run:

```bash
pnpm exec vitest run src/browser/i18n.test.ts
```

Expected: FAIL with TypeScript or test failures showing that `"zh-CN"` is not assignable to the current `Language` type, or that Chinese translations/default detection are missing.

- [ ] **Step 3: Commit the failing tests**

```bash
git add src/browser/i18n.test.ts
git commit -m "test: cover Chinese language support"
```

## Task 2: Implement `zh-CN` i18n Support

**Files:**
- Modify: `src/browser/i18n.ts`
- Test: `src/browser/i18n.test.ts`

- [ ] **Step 1: Export the expanded `Language` type and add browser-language helpers**

Replace the first line of `src/browser/i18n.ts`:

```typescript
type Language = "ja" | "en";
```

with:

```typescript
export type Language = "ja" | "en" | "zh-CN";

const isLanguage = (value: string | null): value is Language =>
	value === "ja" || value === "en" || value === "zh-CN";

const detectBrowserLanguage = (): Language => {
	const lang = typeof navigator !== "undefined" ? navigator.language : "";
	if (lang.startsWith("zh")) {
		return "zh-CN";
	}
	if (lang.startsWith("ja")) {
		return "ja";
	}
	return "en";
};
```

- [ ] **Step 2: Insert the complete `zh-CN` resource entry before the existing `en` entry**

In `src/browser/i18n.ts`, insert this object entry after the closing brace of `ja` and before `en`:

```typescript
	"zh-CN": {
		// UI Headings & Labels
		"app.title": "Pixel Refiner | AI 像素画优化与背景透明工具",
		"app.description":
			'将 AI 生成的像素画优化为可直接用于<span class="text-highlight">素材</span>和<span class="text-highlight">图标</span>的品质。<br />' +
			'数秒内完成<span class="text-highlight">抗锯齿清理</span>和<span class="text-highlight">背景透明化</span>。',
		"section.input": "输入图片",
		"section.result": "处理结果",
		"section.palette": "调色板",
		"ui.process_btn": "开始处理",
		"ui.images": "图片列表",
		"ui.auto_process": "自动",
		"ui.download_btn": "下载",
		"ui.export_gpl": "导出 .GPL",
		"ui.export_png": "导出 .PNG",
		"ui.import_palette": "导入调色板",
		"ui.show_palette": "显示调色板",
		"ui.clear_all": "全部清除",
		"ui.download_all": "全部下载",
		"ui.download_all_zip": "全部下载 (ZIP)",
		"ui.pixel_size": "像素尺寸",
		"ui.select_size_title": "选择要切换的尺寸",
		"ui.select_size_note":
			"*以下为估算值。选择后会根据该尺寸重新判定最佳网格。",
		"ui.change_to_this_size": "切换到此尺寸",
		"ui.remove_image": "移除图片",
		"ui.confirm_clear_all": "确定要清除所有图片吗？",
		"ui.size": "尺寸",
		"ui.view_single": "单图",
		"ui.view_compare": "对比",
		"ui.compare_before_original": "原图",
		"ui.compare_before_sanitized": "预处理",
		"ui.placeholder.input":
			'将图片拖放到这里<br /><span class="drop-subtext">或点击选择<br />(支持多张)</span>',
		"ui.placeholder.result": "处理结果会显示在这里",
		"ui.close": "关闭",
		"ui.download_options": "选择下载类型",

		// Settings
		"setting.color_reduction": "减色",
		"setting.color_mode": "减色模式",
		"setting.color_count": "颜色数量",
		"setting.dither_mode": "抖动",
		"setting.dither_strength": "抖动强度 (%)",
		"setting.advanced": "高级设置",
		"setting.grid_detection": "网格检测",
		"setting.grid_mode": "网格检测模式",
		"setting.quant_step": "量化步长",
		"setting.sample_window": "采样范围",
		"setting.force_width": "强制宽度 (px)",
		"setting.force_height": "强制高度 (px)",
		"setting.fast_mode": "快速模式",
		"setting.make_square": "转为正方形",
		"setting.bg_removal": "背景透明化",
		"setting.bg_method": "背景提取方式",
		"setting.bg_rgb": "背景色 (RGB)",
		"setting.bg_tolerance": "背景色容差",
		"setting.pre_remove": "处理前透明化",
		"setting.post_remove": "处理后透明化",
		"setting.bg_removal_scope": "背景透明化范围",
		"setting.bg_connectivity": "连通判定",

		"setting.floating_max": "漂浮噪点上限 (%)",
		"setting.trimming": "裁剪",
		"setting.auto_trim": "自动裁剪",
		"setting.outline": "描边",
		"setting.outline_style": "样式",
		"setting.outline_color": "颜色",
		"setting.processing": "处理",
		"setting.auto_process": "自动转换",
		"section.presets": "预设",
		"ui.preset_name": "预设名称",
		"ui.save_preset": "保存",
		"ui.load_preset": "加载",
		"ui.delete_preset": "删除",
		"ui.confirm_delete_preset": "确定要删除此预设吗？",
		"ui.confirm_overwrite_preset":
			"已存在同名预设。要覆盖它吗？",
		"ui.preset_loaded": "已加载预设“{name}”",
		"ui.preset_saved": "已保存预设“{name}”",
		"tooltip.help.auto_process":
			"设置变化时自动运行转换处理。\n\n如果想手动点击处理按钮，请关闭此选项。",

		// Tooltips
		"tooltip.help.color_mode":
			"限制输出结果的颜色数量。\n\n适合将画面整理成更接近经典像素画的色彩风格。\n无：不进行减色。\nGame Boy / PICO-8 / NES：使用对应主机的调色板。\n自定义数量：自动减色到指定颜色数量。",
		"tooltip.help.color_count":
			"指定输出的最大颜色数量。\n\n范围：{min} 到 {max} (默认：{default})",
		"tooltip.help.dither_strength":
			"减色时应用抖动（误差扩散）。\n\n100%：完整误差扩散。\n0%：不使用抖动，直接取最接近的颜色。\n\n可以用较少颜色表现更平滑的渐变，但会产生像素画常见的颗粒感。\n\n范围：{min} 到 {max} (默认：{default})",
		"tooltip.help.grid_mode":
			"切换网格检测的工作方式。\n\n自动检测：自动检测网格（默认）。\n像素指定 + 自动检测：把指定像素尺寸作为提示，并在附近进行精细搜索。\n完全像素指定：强制转换为指定尺寸（不自动检测）。\n关闭：跳过网格检测和缩小（适合 1:1 像素画）。",
		"tooltip.help.quant_step":
			"设置网格检测使用的减色级别。\n\n高：颜色会被归并，更抗噪，但细微色差可能丢失。\n低：能捕捉更细的颜色边界，但更容易误判噪点。\n\n范围：{min} 到 {max} (默认：{default})",
		"tooltip.help.sample_window":
			"决定每个像素块颜色时参考的范围（像素数）。\n\n高：噪点更容易被去除，颜色更稳定，但细节更容易丢失。\n低：更忠实于原图，但更容易受错位和噪点影响。\n\n范围：{min} 到 {max} (默认：{default})",
		"tooltip.help.force_width":
			"指定像素宽度。\n\n像素指定 + 自动检测：用该值作为提示并在附近精细搜索。\n完全像素指定：强制转换为该宽度。\n\n范围：1 到 1024 (默认：自动)",
		"tooltip.help.force_height":
			"指定像素高度。\n\n像素指定 + 自动检测：用该值作为提示并在附近精细搜索。\n完全像素指定：强制转换为该高度。\n\n范围：1 到 1024 (默认：自动)",
		"tooltip.help.fast_mode":
			"开启后使用更高效的算法加快搜索。\n关闭后会进行更大范围、更精细的搜索。\n\n如果自动检测结果错位，或图片包含大量噪点和细碎纹理，关闭后可能提高准确度。",
		"tooltip.help.bg_method":
			"选择从哪里提取背景色。\n\n无：不移除背景。\n四角：使用指定角落的像素作为背景色。\nRGB：使用指定颜色作为背景色。",
		"tooltip.help.bg_rgb":
			"用十六进制格式指定要视为背景的颜色（例如 #ffffff）。\n选择四角时会自动填入颜色。也可以用吸管按钮从图片中取色。",
		"tooltip.help.bg_tolerance":
			"判断背景色相似度的误差范围。\n\n高：即使背景因压缩噪点产生轻微偏差也能移除，但可能误删需要保留的颜色。\n低：只移除更接近精确背景色的颜色，但可能残留噪点。\n\n范围：{min} 到 {max} (默认：{default})",
		"tooltip.help.pre_remove":
			"在网格检测前忽略背景色。\n\n优点：图片留白较大时，更容易正确检测主体网格。\n注意：如果角色内部也有背景同色区域，检测准确度可能下降。",
		"tooltip.help.post_remove":
			"处理完成后将背景色替换为透明。\n\n优点：可以保存为透明背景 PNG。\n注意：不会影响网格检测过程本身。",
		"tooltip.help.bg_removal_scope":
			"决定背景透明化的范围。\n\n仅选中部分：只透明化从所选角落连通的背景。\n外侧全部：透明化所有与图片边缘连通的背景。\n全区域：外侧背景加上内部孔洞也一起透明化。",
		"tooltip.help.bg_connectivity":
			"决定相邻区域是否算作连通。\n\n4 方向：更严格，不包含斜向。\n8 方向：包含斜向相邻。",
		"tooltip.help.floating_max":
			"被视为漂浮噪点并移除的最大面积，占原图总像素数的百分比。\n设为 0% 时不移除漂浮噪点。\n示例：1% -> (宽度 x 高度 x 0.01) px\n\n范围：{min} 到 {max} (默认：{default})",
		"tooltip.help.auto_trim":
			"处理后自动裁剪到包含内容的范围。\n\n对于留白（背景）较大的图片，开启后更容易检测到正确的横纵格数。",
		"tooltip.help.make_square":
			"用透明像素填充不足的边，使整张图片变为正方形。\n\n原内容会居中放置。",

		// Select Options
		"option.none": "无",
		"option.mono": "黑白",
		"option.gb_legacy": "Game Boy (初代)",
		"option.gb_pocket": "Game Boy (Pocket)",
		"option.gb_light": "Game Boy (Light)",
		"option.pico8": "PICO-8",
		"option.nes": "NES",
		"option.pc98": "PC-9801",
		"option.msx": "MSX1",
		"option.c64": "Commodore 64",
		"option.arne16": "Arne 16",
		"option.sfc_sprite": "SFC 风格 (16 色/精灵)",
		"option.sfc_bg": "SFC 风格 (256 色/背景)",
		"option.auto": "自定义数量",
		"option.fixed": "固定/自定义调色板",
		"option.dither_none": "无",
		"option.dither_floyd": "Floyd-Steinberg",
		"option.dither_bayer2": "Bayer 2x2",
		"option.dither_bayer4": "Bayer 4x4",
		"option.dither_bayer8": "Bayer 8x8",
		"option.dither_ordered": "Ordered",
		"option.outline_none": "无",
		"option.outline_rounded": "圆润 (8 方向)",
		"option.outline_sharp": "锐利 (4 方向)",
		"option.grid_mode_auto": "自动检测（默认）",
		"option.grid_mode_hint": "像素指定 + 自动检测",
		"option.grid_mode_force": "完全像素指定",
		"option.grid_mode_off": "关闭",
		"option.bg_none": "不透明化",
		"option.bg_scope_selected": "仅从所选角落连通的部分",
		"option.bg_scope_outer": "所有与外边缘连通的部分",
		"option.bg_scope_all": "外侧 + 内部孔洞",
		"option.bg_connectivity_4": "4 方向（不含斜向）",
		"option.bg_connectivity_8": "8 方向（含斜向）",
		"option.bg_top_left": "左上（默认）",
		"option.bg_bottom_left": "左下",
		"option.bg_top_right": "右上",
		"option.bg_bottom_right": "右下",
		"option.bg_rgb": "RGB 指定",

		// JS Messages
		"error.no_image": "请先选择图片。",
		"error.process_failed": "处理失败",
		"error.load_failed": "加载失败",
		"info.grid_updated": "网格尺寸已更新为 {w}x{h}",

		"error.palette_limit":
			"警告：图片包含{count}种颜色。调色板将限制为256色。",
		"error.no_processed_images": "没有可下载的已处理图片。",
		"error.download_failed": "下载失败",
		"status.processing": "处理中...",
		"status.processing_batch": "正在批量处理... ({current}/{total})",

		// Attributes & Titles
		"attr.title.bg_checkered": "背景：棋盘格",
		"attr.title.bg_white": "背景：白色",
		"attr.title.bg_black": "背景：黑色",
		"attr.title.bg_green": "背景：绿色",
		"attr.title.grid_toggle": "显示网格（仅缩放时有效）",
		"attr.title.zoom_toggle": "放大显示",
		"attr.title.eyedropper": "用吸管从图片中选择颜色",
		"attr.placeholder.auto": "自动",

		// Modal
		"modal.eyedropper.title": "选择背景色",
		"modal.eyedropper.instruction": "点击图片中要作为背景的颜色",

		// Footer
		"footer.privacy": "图片会在浏览器内安全处理",
	},
```

- [ ] **Step 3: Add a shared resource-key type after the `resources` object**

Immediately after the closing `};` for `resources`, add:

```typescript
type ResourceKey = keyof (typeof resources)["en"];
```

- [ ] **Step 4: Replace the constructor language selection with validated saved-language handling**

Replace this constructor block:

```typescript
		const browser =
			typeof navigator !== "undefined" && navigator.language?.startsWith("ja")
				? "ja"
				: "en";
		this.currentLang = (saved as Language) || browser;
```

with:

```typescript
		this.currentLang = isLanguage(saved) ? saved : detectBrowserLanguage();
```

- [ ] **Step 5: Update `t()` and DOM casts to use `ResourceKey`**

Replace the `t()` signature:

```typescript
	t(
		key: keyof (typeof resources)["ja"],
		params?: Record<string, string | number>,
	): string {
```

with:

```typescript
	t(key: ResourceKey, params?: Record<string, string | number>): string {
```

Replace both `keyof (typeof resources)["ja"]` casts in `updatePage()` with `ResourceKey`.

- [ ] **Step 6: Run the targeted test and verify it passes**

Run:

```bash
pnpm exec vitest run src/browser/i18n.test.ts
```

Expected: PASS for all tests in `src/browser/i18n.test.ts`.

- [ ] **Step 7: Commit the i18n implementation**

```bash
git add src/browser/i18n.ts src/browser/i18n.test.ts
git commit -m "feat: add Simplified Chinese translations"
```

## Task 3: Add UI Language Button and Single-Page Metadata

**Files:**
- Modify: `src/browser/app.ts`
- Modify: `index.html`
- Test: `pnpm build`

- [ ] **Step 1: Update the app import to include the `Language` type**

In `src/browser/app.ts`, replace:

```typescript
import { i18n } from "./i18n";
```

with:

```typescript
import { i18n, type Language } from "./i18n";
```

- [ ] **Step 2: Update the language-button click cast**

In `src/browser/app.ts`, replace:

```typescript
				const lang = el.getAttribute("data-lang-btn") as "ja" | "en";
```

with:

```typescript
				const lang = el.getAttribute("data-lang-btn") as Language | null;
```

- [ ] **Step 3: Add Chinese language metadata in `index.html`**

In the Language / Locale section of `index.html`, replace:

```html
    <link rel="alternate" hreflang="ja" href="https://pixel-refiner.app/" />
    <link
      rel="alternate"
      hreflang="x-default"
      href="https://pixel-refiner.app/"
    />
```

with:

```html
    <link rel="alternate" hreflang="en" href="https://pixel-refiner.app/" />
    <link rel="alternate" hreflang="ja" href="https://pixel-refiner.app/" />
    <link
      rel="alternate"
      hreflang="zh-CN"
      href="https://pixel-refiner.app/"
    />
    <link
      rel="alternate"
      hreflang="x-default"
      href="https://pixel-refiner.app/"
    />
```

- [ ] **Step 4: Add Open Graph alternate locales**

Immediately after:

```html
    <meta property="og:locale" content="en_US" />
```

add:

```html
    <meta property="og:locale:alternate" content="ja_JP" />
    <meta property="og:locale:alternate" content="zh_CN" />
```

- [ ] **Step 5: Add the `ZH` language selector button**

In `index.html`, replace:

```html
          <div class="lang-selector">
            <button class="lang-btn" data-lang-btn="en">EN</button>
            <span class="separator">/</span>
            <button class="lang-btn" data-lang-btn="ja">JA</button>
          </div>
```

with:

```html
          <div class="lang-selector">
            <button class="lang-btn" data-lang-btn="en">EN</button>
            <span class="separator">/</span>
            <button class="lang-btn" data-lang-btn="ja">JA</button>
            <span class="separator">/</span>
            <button class="lang-btn" data-lang-btn="zh-CN">ZH</button>
          </div>
```

- [ ] **Step 6: Run build verification for the TypeScript and HTML changes**

Run:

```bash
pnpm build
```

Expected: PASS, Vite emits production assets without TypeScript errors.

- [ ] **Step 7: Commit UI and metadata changes**

```bash
git add src/browser/app.ts index.html
git commit -m "feat: expose Chinese language selection"
```

## Task 4: Add Chinese README and Non-ASCII Checker Exclusion

**Files:**
- Create: `README.zh-CN.md`
- Modify: `README.md`
- Modify: `README.ja.md`
- Modify: `scripts/check_non_ascii.py`
- Test: `make check-non-ascii`

- [ ] **Step 1: Create `README.zh-CN.md`**

Create `README.zh-CN.md` with this content:

```markdown
# Pixel Refiner

[English version](./README.md) | [日本語版](./README.ja.md)

![Pixel Refiner Demo](.github/assets/demo.png)

### 立即使用：<a href="https://pixel-refiner.app/" target="_blank">pixel-refiner.app</a>

**Pixel Refiner** 是一个基于 Web 的像素画清理工具，特别适合优化 AI 生成的像素画，并将其转换为高质量素材和图标。
它可以移除抗锯齿、自动检测像素网格、让背景透明，并支持多张图片批量处理。所有处理都在浏览器内快速完成。

![License](https://img.shields.io/badge/license-MIT-blue)
![TypeScript](https://img.shields.io/badge/TypeScript-5.0-blue)
![Vite](https://img.shields.io/badge/Vite-5.0-646CFF)

## 功能

AI 生成的像素画经常会出现边缘模糊（抗锯齿痕迹）、网格错位、背景不透明等问题。Pixel Refiner 用于解决这些问题。

- **移除抗锯齿**：把模糊边缘还原为干净、锐利的像素。
- **智能网格检测**：自动检测像素网格尺寸，并重采样到合适的分辨率。
  - **网格候选选择**：显示多个可能的网格尺寸，可手动选择最适合的结果。
  - **灵活模式**：可选择 **Auto**、**Hint (Pixel + Auto)**、**Force (Pixel only)** 或 **Off (1:1)**。
  - **高分辨率支持**：提升大图和复杂像素图案的检测准确度。
  - **快速估算**：针对大图提供更快的预览模式。
- **智能背景移除**：
  - 基于角落颜色自动透明化
  - **吸管工具**：点击图片直接选择背景色
  - 可调容差
  - 内部孔洞填充，例如环形图案内部
  - 孤立噪点清理
- **减色与调色板映射**：
  - **复古主机调色板**：支持 NES、Game Boy、SNES、PC-9801、MSX1、PICO-8 等。
  - **自定义量化**：使用 Oklab 色彩空间和 K-means 聚类进行高质量减色。
  - **抖动**：支持 Floyd-Steinberg、Bayer (2x2, 4x4, 8x8) 和 Ordered 抖动。
- **描边生成**：自动给 sprite 添加描边。
  - **样式**：支持 Rounded (8-way) 或 Sharp (4-way)。
  - **自定义颜色**：可选择任意描边颜色。
- **预设管理**：保存和加载常用处理配置，便于在不同图片间复用。
- **自动裁剪**：移除透明边距并裁剪到内容边界。
- **强制缩放**：按指定像素宽高输出。
- **放大导出**：支持 x2、x4 到 x32 下载，便于在游戏引擎和其他工具中使用。
- **多图片处理**：
  - **批量上传**：一次拖放多张文件。
  - **会话管理**：管理已加载图片、移除不需要的图片或全部清除。
  - **批量下载**：把所有已处理图片打包为一个 ZIP 下载。
  - **批量缩放**：ZIP 导出时对所有图片应用同一个放大倍率。
- **非阻塞处理**：复杂图片处理在 Web Worker 中运行，UI 保持响应。
- **Toast 通知**：保存预设、完成下载等操作会实时反馈。

## 使用方法

1. 打开应用（本地运行或访问部署站点）。
2. 将图片拖放到上传区域，或点击选择文件。支持多张图片。
3. 使用 **Images** 列表在已上传图片之间切换。
4. 点击 **Process**，或启用 **Auto**，生成优化后的像素画 sprite。
5. 根据需要调整设置：
    - **Grid Detection**：模式选择（Auto/Hint/Force/Off）、候选尺寸选择、快速模式开关
    - **Colors & Palette**：调色板选择、颜色数量、抖动
    - **Background**：透明化模式（自动/手动）、容差、清理选项
    - **Outline**：为 sprite 添加描边
6. 使用 **Compare** 视图通过滑块比较原图和处理结果。
7. 满意后点击 **Download** 保存结果，也可以通过下拉按钮选择放大倍率。
8. 多张图片时，使用 **Download All (ZIP)** 一次导出所有已处理 sprite。

## 开发

本项目使用 TypeScript + Vite 构建。

### 前置条件

- Node.js v18+
- npm

### 安装

```bash
git clone https://github.com/HappyOnigiri/PixelRefiner.git
cd PixelRefiner
npm install
```

### 开发服务器

```bash
npm run dev
```

然后在浏览器中打开 `http://localhost:5173`。

### 构建

```bash
npm run build
```

输出文件会生成到 `dist` 目录。

### 测试

运行核心图片处理逻辑的单元测试。

```bash
npm test
```

## 项目结构

- `src/browser/`：浏览器 UI 逻辑和主入口
- `src/core/`：核心图片处理算法，包括网格检测、重采样、透明化等
- `src/shared/`：类型定义和配置常量
- `test/`：测试代码和图片 fixture

## 说明

本工具主要用于自动图片转换和优化。因此，当前不计划实现类似绘图软件的逐像素手动编辑功能。

## 许可证

本项目基于 [MIT License](./LICENSE) 发布。
```

- [ ] **Step 2: Update README language links**

In `README.md`, replace:

```markdown
[Japanese version](./README.ja.md)
```

with:

```markdown
[Japanese version](./README.ja.md) | [Simplified Chinese version](./README.zh-CN.md)
```

In `README.ja.md`, replace:

```markdown
[English version (English)](./README.md)
```

with:

```markdown
[English version](./README.md) | [简体中文版](./README.zh-CN.md)
```

- [ ] **Step 3: Update the non-ASCII checker exclusion**

In `scripts/check_non_ascii.py`, replace the `EXCLUDE_RE` pattern:

```python
EXCLUDE_RE = re.compile(
    r"(?i)\.(png|jpe?g|gif|ico|webp|woff2?|ttf|eot|mp4|webm|zip|exe|dll)$|\.ja\.|i18n\.(ts|test\.ts)|README\.md|\.(cursor|ai)/skills/.*\.md|run-refix\.yml"
)
```

with:

```python
EXCLUDE_RE = re.compile(
    r"(?i)\.(png|jpe?g|gif|ico|webp|woff2?|ttf|eot|mp4|webm|zip|exe|dll)$|\.ja\.|i18n\.(ts|test\.ts)|README(\.zh-CN)?\.md|\.(cursor|ai)/skills/.*\.md|run-refix\.yml"
)
```

- [ ] **Step 4: Run non-ASCII verification**

Run:

```bash
make check-non-ascii
```

Expected: PASS with output ending in `All files passed non-ASCII character check (ASCII + allowed documentation symbols).`

- [ ] **Step 5: Commit README and checker changes**

```bash
git add README.md README.ja.md README.zh-CN.md scripts/check_non_ascii.py
git commit -m "docs: add Simplified Chinese README"
```

## Task 5: Final Verification

**Files:**
- Verify all files changed by Tasks 1-4.

- [ ] **Step 1: Run the focused i18n test**

```bash
pnpm exec vitest run src/browser/i18n.test.ts
```

Expected: PASS for `src/browser/i18n.test.ts`.

- [ ] **Step 2: Run the full test suite**

```bash
pnpm test
```

Expected: PASS for all Vitest suites.

- [ ] **Step 3: Run the production build**

```bash
pnpm build
```

Expected: PASS and Vite emits the production build.

- [ ] **Step 4: Run the project non-ASCII check**

```bash
make check-non-ascii
```

Expected: PASS with the intentional Chinese files excluded by `scripts/check_non_ascii.py`.

- [ ] **Step 5: Inspect the final diff**

```bash
git status --short
git log --oneline -5
```

Expected: working tree only contains expected implementation files if not yet committed; latest commits include:

- `test: cover Chinese language support`
- `feat: add Simplified Chinese translations`
- `feat: expose Chinese language selection`
- `docs: add Simplified Chinese README`

- [ ] **Step 6: Commit any final verification-only adjustments**

If formatting or verification creates a small required adjustment, commit only that adjustment:

```bash
git add <changed-file>
git commit -m "chore: finalize Chinese translation support"
```

Expected: use this commit only when Step 5 shows a real remaining change. If the working tree is clean, skip this step.
