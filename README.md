# Aqara 智慧助手 · 公开更新通道

本仓库托管 **Aqara 智慧助手（Aqara Smart Assistant）** 的公开版本更新清单与签名 APK 安装包。

- **主项目仓库（产品介绍 / 架构 / 技术路线 / 源码）**：[yangzhanyu1994/aqara-smart-assistant](https://github.com/yangzhanyu1994/aqara-smart-assistant)
- **当前最新正式版**：`v1.1.10`（`versionCode = 23`，2026-12-08）
- **最新 APK 直链（支持覆盖安装，保留凭证与本地 `.gguf` 模型）**：  
  [aqara-smart-assistant-v1.1.10.apk](https://github.com/yangzhanyu1994/aqara-smart-assistant-updates/releases/download/v1.1.10/aqara-smart-assistant-v1.1.10.apk)

## 应用内检查更新

App 内「我的 → 其他设置 → 检查更新」默认读取本仓库 `main` 分支的 `update.json`（raw 地址）：

`https://raw.githubusercontent.com/yangzhanyu1994/aqara-smart-assistant-updates/main/update.json`

每次正式发版后：将签名 APK 与 `.sha256` 上传至同名 Release，并同步更新 `update.json` 中的 `version`、`versionCode`、`apkUrl`、`sha256` 与 `notes` 字段。
