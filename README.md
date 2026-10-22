# 个人 OpenList OAuth 说明页

主页、隐私说明与使用条款，用于 Google Drive 专用客户端的 Google Cloud 品牌配置。站点只发布说明，不运行 OpenList，不接收 Google 授权回调。

仓库：`0xTotoroX/openlist-oauth-info`。GitHub Pages 发布 `main` 分支的目录根。

- 主页：<https://0xtotorox.github.io/openlist-oauth-info/>
- 隐私说明：<https://0xtotorox.github.io/openlist-oauth-info/privacy.html>
- 使用条款：<https://0xtotorox.github.io/openlist-oauth-info/terms.html>

本地预览：在此目录运行 `python3 -m http.server 15999 --bind 127.0.0.1`，访问 `http://127.0.0.1:15999/`。

不得加入真实网盘账号、令牌、客户端密钥、服务器地址、私有文件名或日志。修改页面后，检查链接与实际渲染；公开发布前确认用户授权。

根目录公开页只描述 OpenList Google Drive 客户端，不是同一项目其他软件的隐私政策。Google 项目发布状态仍作用于项目内全部 OAuth 客户端。

## Grok Bot 工作区备份说明

独立目录 `grokbot-sync/` 为 Grok Bot Workspace Sync 提供主页和隐私政策，沿用共享样式。应用只请求 `drive.file`，用于个人 rclone 工作区备份；不使用根目录的 OpenList 政策。

- 拟发布主页：<https://0xtotorox.github.io/openlist-oauth-info/grokbot-sync/>
- 拟发布隐私政策：<https://0xtotorox.github.io/openlist-oauth-info/grokbot-sync/privacy.html>

公开发布前须确认用户授权；Google OAuth 凭据和文件内容不进入此仓库。
