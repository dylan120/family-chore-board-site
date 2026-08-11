# Family Chore Board Site

Family Chore Board 的静态公开网站，用于 App Store 产品介绍、隐私政策和用户支持。

公开路径：

- `/`：产品介绍
- `/privacy/`：隐私政策
- `/support/`：支持与购买恢复说明

## 本地验证

```bash
python3 -m http.server 8080
curl -I http://127.0.0.1:8080/
curl -I http://127.0.0.1:8080/privacy/
curl -I http://127.0.0.1:8080/support/
```

正式站点计划通过 GitHub Pages 从 `main` 分支仓库根目录发布。

