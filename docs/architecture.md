# Architecture

固定 A4 2×2 排版的图片批量转 PDF 工具:把多张图片按 2 行 × 2 列
排版到 A4 页面上,合并输出为单个 PDF。

## Modules

| Path | Role |
|---|---|
| `src/main.rs` | CLI 入口,串起参数解析 → 图片加载 → PDF 生成 |
| `src/images.rs` | 图片加载、解码、统一缩放/裁剪到 A4 1/4 |
| `src/pdf.rs` | PDF 输出(`printpdf` / 类似 crate),负责页面拼接 |

构建产物 (`target/`) 不属于源码结构。