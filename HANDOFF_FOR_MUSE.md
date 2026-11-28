# 交接给 Muse：周承诺矩阵（WeekGrid）后续部署与云同步开发

## 1. 当前已完成内容
* `index.html`：单文件、零构建依赖的 iOS PWA 网页应用（HTML + Tailwind CDN + 原生 JS），已包含：
  * 纸质手账风二维周承诺矩阵（左侧固定承诺泳道、粉红今日竖条高亮、`NOTICEABLE EVENTS` 行、`TODAY / WEEK / DAY` 切换、周锁定 `🔒`）
  * 5 种子弹笔记任务状态（待办 / `◐` 进行中 / `✓` 完成 / `→` 顺延 / `×` 取消删除线）、斜体微复盘备注、拖拽/一键顺延
  * 完整 5 Tab 闭环（`MY WEEK` / `CALENDAR` / `COMMITMENTS` / `REVIEW` 一键跨周结转 / `ME`）
  * `localStorage` 本地持久化、JSON 一键导入导出备份
  * iOS 主屏幕全屏 `apple-mobile-web-app-capable` 元标签与内联图标
  * `ME` 页面已预留 Google Drive 同步配置 UI（`driveConfig`：Client ID、文件夹名、文件名、自动同步开关）
* `PRD.md`：完整产品需求说明书、TypeScript 数据模型及分阶段扩展规划。

## 2. 需要 Muse 继续处理的任务
1. **推送到 GitHub 并开启 GitHub Pages（零成本上线）**
   * 创建或使用公开仓库（建议命名为 `weekgrid`），将 `index.html` 提交到仓库根目录（`main` 分支）。
   * 开启 GitHub Pages（Source 选择 `main` 分支根目录），拿到最终 HTTPS 访问地址（`https://<username>.github.io/weekgrid/`），方便用户在 iPhone Safari 上「分享 → 添加到主屏幕」全屏使用。
2. **补全真实的 Google Drive（5 TB 云盘）自动同步代码**
   * 目前 `index.html` 中 `btnTriggerDriveSync` 仅为占位提示。请接入 Google Identity Services (`https://accounts.google.com/gsi/client`) 与 Google Drive REST API v3（scope 仅申请 `https://www.googleapis.com/auth/drive.file`）。
   * 实现：授权登录 → 在用户 Drive 中查找/创建 `driveConfig.folderName` 文件夹 → 按 `driveConfig.fileName` 自动上传/拉取 `appData` JSON（带 `updatedAt` 时间戳防覆盖）。
   * 协助用户将最终的 GitHub Pages 域名添加到 Google Cloud OAuth Client ID 的 Authorized JavaScript origins。
3. **（可选）后续优化**
   * 如有需要，可补充标准 `manifest.json` 与 Service Worker 离线缓存，或按 `PRD.md` 第五节接入外部 Agent 自动回填。
