# 元枢工作台更新包（macOS）

本仓库只用于存放「元枢 · AI 智慧领域大脑」macOS 桌面端的在线更新安装包。安装包通过 GitHub Releases 发布，不要提交到 Git 分支。

## 发布新版本

1. 在桌面端仓库根目录构建 macOS 更新包：
   - Apple 芯片（arm64）：`pnpm run package:desktop:mac:arm64`
   - Intel 芯片（x64）：`pnpm run package:desktop:mac:x64`
   - 未签名测试构建可在命令末尾加 `:unsigned`
2. 在本仓库的 Releases 页面新建发布，Tag 使用 SemVer，例如 `v0.3.0`，并填写版本说明（会作为客户端更新说明展示）。
3. 将构建产物 `deepseek-harness-<version>-mac-arm64.zip`、`deepseek-harness-<version>-mac-x64.zip` 上传到该 Release 的 Assets。自动更新使用的是 `.zip` 包，不是 `.dmg`。
4. 发布 Release（不要保持草稿）。客户端会自动读取本仓库的公开发行版，选择版本号最高且包含匹配架构 `.zip` 的版本进行在线更新。

## 注意

- 更新包文件名必须包含 `mac` 与架构标识 `arm64` 或 `x64`，并以 `.zip` 结尾。
- 自动更新只选择 `.zip` 更新包，`.dmg` 与 `.blockmap` 可作为额外分发文件上传但不会被选为安装包；如单个更新包超过 GitHub 2GB 限制，可按有序分卷 `.001`、`.002`…… 或 `.part1`、`.part2`…… 上传，客户端会按顺序下载并拼接。
- 发布前请先用测试设备验证安装与更新流程。
