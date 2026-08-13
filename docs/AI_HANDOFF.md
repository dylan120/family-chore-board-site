# AI 交接记录

## 2026-08-13：Family Pro 改为月度订阅

- 官网已随 App 商业模式从一次性买断调整为自动续期月度订阅：主页说明订阅定位但不硬编码 storefront 价格，隐私页说明 StoreKit 到期/撤销校验与旧 lifetime 兼容，支持页补充恢复、管理和取消路径。
- 页面继续复用既有三页静态结构、CSS token 和 GitHub Pages 子路径，没有新增样式 token、脚本、Cookie、分析或远程服务。PR #3 已合并，merge SHA 为 `692cc7f2b57952c821ea0e01b6e0b2df28f1ef23`，Pages run `31696914344` 成功；三条正式 URL 均匿名 HTTP 200 且已核对新订阅内容。

## 2026-08-11：App Store 支持官网初建

- 目标：创建 Family Chore Board 独立官网，为 App Store Connect 提供公开产品、隐私和支持 URL。
- 正式项目：`/Users/weijianliu/project/iosapp/sites/family-chore-board-site`；独立 Git 仓库；任务分支 `feature/bootstrap-site`。
- 关键决策：公开邮箱为 `dylan120liu@gmail.com`，版权为 `© 2026 Dylan Liu`；不宣传完成凭证照片、多家长协作、扩展模板、历史摘要或高级规则。
- 页面基线：使用 Event Voice Booth Site 的三页静态信息架构；视觉从 Family Chore Board 的暖色、圆角和高可读性方向独立实现，不复制产品文案、品牌或整页构图。
- 复用组件：纯 HTML 语义结构与站内统一 CSS；未引入框架、第三方脚本、Cookie、分析 SDK 或远程字体。
- 新增样式 token：仅站内 CSS 变量 `--ink`、`--muted`、`--paper`、`--surface`、`--accent`、`--accent-strong`、`--line`，不影响 App 设计系统。
- 隐私边界：当前页面按 CloudKit、StoreKit、通知、Keychain、UserDefaults 和系统照片选择器事实说明；完成凭证照片不作为当前可用功能描述。
- 发布结果：Public 远端为 `https://github.com/dylan120/family-chore-board-site`；PR #1 已合并，合并提交为 `f49048fc496ba09f1bb2ac58d4d787f55bc725ce`；GitHub Pages 从 `main` 仓库根目录发布并强制 HTTPS。
- 公开 URL：`https://dylan120.github.io/family-chore-board-site/`、`https://dylan120.github.io/family-chore-board-site/privacy/`、`https://dylan120.github.io/family-chore-board-site/support/`。
- 验证：三条公开 URL 匿名请求均返回 HTTP 200 与 `text/html; charset=utf-8`；本地三条路由同样返回 200；HTML 标题/H1、联系人、版权、相对链接、占位符、敏感信息与 `git diff --check` 均已核验。
- 未覆盖风险：视觉仍需在更多真实移动端和桌面端浏览器人工复核；GitHub Pages 可用性依赖 GitHub 托管服务。
