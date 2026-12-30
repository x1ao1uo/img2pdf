# Rust Project

<!-- rust-quality-gate-policy:v3 -->
## Rust 质量门禁

本目录中的代码、依赖、配置或构建脚本发生任何变更后，提交或交付前必须运行并通过：

```bash
./quality-gate.sh
```

需要把所有直接依赖、固定版本依赖和传递依赖升级到 Cargo 当前可解析的最新版时，运行：

```bash
ENABLE_UPGRADE=1 ./quality-gate.sh
```


任何检查失败都必须修复；不得跳过、忽略失败，或在质量门禁未通过时声称任务完成。

## Android Debug / 测试版发布政策（2026-12-30 起）

自 2026-12-30 起，不再发布 Android Debug / 测试 APK，也不再通过 OTA 通道发布或分发 Debug / 测试版，只发布正式版。内部验证仅在本地或独立 Android 模拟器完成。历史归档只保留作历史记录，不再作为发布或灾备通道；保留历史产物，不删除。
