# XG · 阅后即焚私密聊天

基于单文件 HTML/JS、Supabase Realtime 与 Web Crypto API 构建的阅后即焚私密聊天室，支持房间口令端到端加密、密钥指纹核对、全员同步焚毁与移动端自适应排版，可直接部署在 GitHub Pages。

<p align="center">
  <img src="assets/logo-badge.png" alt="XG 阅后即焚标志徽章" width="180" />
</p>

- **在线地址**：https://xz522132-netizen.github.io/XG-/
- **仓库地址**：https://github.com/xz522132-netizen/XG-

## 核心特性

- **端到端加密（E2EE）**：使用 `PBKDF2-SHA256`（100,000 次迭代）结合房间号与可选口令在本地派生 `AES-256-GCM` 密钥，每条消息附带随机 12 字节 IV，明文正文与昵称不会上传到 Supabase。
- **密钥指纹核对**：进房后在顶部展示指纹（如 `XXXX-XXXX`），双方核对一致即可确认房间号与口令匹配。
- **实时同步与焚毁**：基于 Supabase Realtime 的 Broadcast 与 Presence 实现在线状态、消息投递、到期自动焚毁、单条「立即焚毁」以及「退出并销毁」。
- **移动端适配**：采用 `100dvh` 视口高度、单行顶部栏、安全区底部留白与紧凑输入栏，减少窄屏遮挡与截断。

## 目录结构

```text
XG-/
├── .github/workflows/   # GitHub Actions / Pages 工作流
├── assets/
│   └── logo-badge.png   # 徽章 Logo 与 Favicon 资源
├── index.html           # 单文件聊天室应用（UI + E2EE + Realtime）
└── README.md
