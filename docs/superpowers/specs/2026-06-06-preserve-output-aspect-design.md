# Preserve Output Aspect Ratio Design

## 背景

输入图片可能是高分辨率图，例如 2048x2048 px。Pixel Refiner 默认会通过自动网格检测把图片像素化为较小尺寸，这是正常行为。但当前自动检测路径可能输出 252x124 这类与原图比例不一致的结果，导致图片被拉伸或内容看起来被裁掉。

用户确认的目标是：允许像素化后输出变小，但不能改变原图宽高比。这里的比例来自原图本身，不固定为 1:1。

另一个相关问题是：当 Web UI 的 `Auto Trim` (`trimToContent`) 关闭时，透明边角仍然看起来被裁掉。初步定位是 `autoGridFromTrimmed` 会先用内容 BBox 估算网格，再把非等比例的 `cellW/cellH` 套回整张图，最终改变了输出画布比例。

## 目标

- 自动像素化仍然保留，输出可以低于输入尺寸。
- 最终输出画布的宽高比必须保持原图宽高比。
- `trimToContent=false` 时，不允许内容 BBox 改变最终输出画布比例，也不应表现为裁掉透明边角。
- `trimToContent=true` 时，可以按内容裁剪，但最终画布仍应通过透明 padding 保持原图比例。
- 下载、批量下载、预览和对比视图都使用处理器返回的 `RawImage.width/height`，不在 UI 层单独修补尺寸。

## 非目标

- 不关闭默认自动网格检测。
- 不把所有输出强制改成方形。
- 不改变用户显式选择 `Grid Detection Mode = Off` 时的 1:1 输出语义。
- 不改变用户显式选择 `Pixel Only` 时的强制尺寸语义；用户指定的宽高本身就是明确输出尺寸。

## 设计

在 `src/core/processor.ts` 中把“保持原图比例”作为处理器输出约束，而不是下载或 canvas 层的补救逻辑。

比例基准取输入 `RawImage` 的 `img.width / img.height`。自动网格检测可以继续从内容 BBox 估算合适的像素尺寸和 cell size，但在生成最终 `grid.outW/outH` 或后续 trim 结果时，需要调整输出画布到最接近原图比例的尺寸。

当 `trimToContent=false`：

- 自动网格检测不得使用内容 BBox 结果把最终画布变成内容比例。
- 如果自动估算得到的 `cellW/cellH` 会让整图输出比例漂移，应重新计算 `outW/outH`，使 `outW / outH` 接近原图比例。
- 对 2048x2048 输入，输出可以是 252x252、124x124 或其他自动估算尺寸，但不能是 252x124。
- 对 2048x1024 输入，输出应保持约 2:1，而不是强制方形。

当 `trimToContent=true`：

- 后段 trim 可以裁到内容 BBox。
- 如果裁剪结果比例与原图不同，使用透明 padding 扩展短边，保持原图比例。
- padding 后同步更新 `compareBefore`、`compareBeforeSanitized` 和 `PixelGrid` 的 `outW/outH/cropX/cropY/cropW/cropH`，让预览、对比和网格候选保持一致。

## 组件与数据流

- `imageToRawImage` 继续读取原图真实尺寸，不改。
- `processImage` 负责生成比例正确的 `RawImage`、`PixelGrid` 和 compare images。
- `ResultViewer` 和下载逻辑继续按 `RawImage.width/height` 绘制和导出，不加额外尺寸逻辑。

## 错误处理

比例修正只处理有效正整数尺寸。若输入尺寸异常，沿用现有 clamp 和处理器防护逻辑，不新增 fallback 层。修复应通过明确尺寸计算解决，而不是在 UI 层捕获异常后重试。

## 测试

在 `src/core/processor.test.ts` 增加聚焦测试：

- `trimToContent=false + autoGridFromTrimmed=true`：构造带透明边角和中间内容的非损坏图片，断言输出宽高比保持原图比例。
- 方形输入用例：输出可以降采样，但 `result.width === result.height`。
- 非方形输入用例：输出比例接近原图比例，例如 2:1 输入不应变成 1:1。
- `trimToContent=true`：内容可以裁剪，但最终通过透明 padding 保持原图比例，并断言透明 padding 存在。
- `Grid Detection Mode = Off` 对应 `enableGridDetection=false` 的现有测试继续保持原尺寸输出。

## 验证

实现后运行：

- `pnpm test`
- 视需要运行 `pnpm build`

通过条件是新增测试失败后实现修复，并且全量测试通过。
