# AI 交接记录

## 2026-08-11：App Store 支持官网初建

- 目标：创建 Family Chore Board 独立官网，为 App Store Connect 提供公开产品、隐私和支持 URL。
- 正式项目：`/Users/weijianliu/project/iosapp/sites/family-chore-board-site`；独立 Git 仓库；任务分支 `feature/bootstrap-site`。
- 关键决策：公开邮箱为 `dylan120liu@gmail.com`，版权为 `© 2026 Dylan Liu`；不宣传完成凭证照片、多家长协作、扩展模板、历史摘要或高级规则。
- 页面基线：使用 Event Voice Booth Site 的三页静态信息架构；视觉从 Family Chore Board 的暖色、圆角和高可读性方向独立实现，不复制产品文案、品牌或整页构图。
- 复用组件：纯 HTML 语义结构与站内统一 CSS；未引入框架、第三方脚本、Cookie、分析 SDK 或远程字体。
- 新增样式 token：仅站内 CSS 变量 `--ink`、`--muted`、`--paper`、`--surface`、`--accent`、`--accent-strong`、`--line`，不影响 App 设计系统。
- 隐私边界：当前页面按 CloudKit、StoreKit、通知、Keychain、UserDefaults 和系统照片选择器事实说明；完成凭证照片不作为当前可用功能描述。
- 发布计划：远端固定为 `https://github.com/dylan120/family-chore-board-site`，可见性 Public；合并到 `main` 后启用 GitHub Pages，并匿名验证三条 HTTPS URL。
- 未覆盖风险：尚未创建远端、PR、Pages；公开 URL 尚不可用于 App Store Connect。视觉仍需在真实移动端和桌面端浏览器人工复核。

