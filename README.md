# Story verified source feed

公开、只读的卷舒（Story）已验证书源池分发产物：

- `verified-latest.json`：`verified-pointer-v1` 版本指针（只更新此文件）
- `verified-<日期>-<摘要>.json`：不可变完整快照，文件名即版本号，发布后不覆盖

设备端先请求指针，版本未变则结束；版本变化时按指针中的 `sha256` / `size` / `sourceCount` 下载并校验快照。

发布与校验流程见主仓库 `docs/SOURCE_FEED_PUBLISHING.md`。
