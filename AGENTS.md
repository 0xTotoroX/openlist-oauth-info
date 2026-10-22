# OpenList OAuth 说明页
纯 HTML + CSS。为个人 Google Drive 客户端提供公开用途与数据处理说明。

## 职责与边界

此目录只发布说明，不运行同步或 OpenList、不接收 Google 回调、不保存账号或凭据。根目录页面仅描述 My VPS 项目内的 OpenList Google Drive 客户端；grokbot-sync/ 单独描述个人 rclone 工作区备份。两个应用分别适用各自说明，不把一个应用的政策用于另一个应用。

## 文件地图

- index.html：应用主页，描述个人云盘连接用途并连接隐私与使用条款。
- privacy.html：隐私说明，覆盖 Drive 权限、服务端令牌、本机缓存、撤销和清理。
- terms.html：个人使用条款，说明使用范围与文件操作。
- styles.css：所有说明页共用的排版；无外部字体或跟踪脚本。
- .nojekyll：让 GitHub Pages 直接发布静态文件。
- README.md：本地预览与拟发布地址；不包含部署凭据。
- grokbot-sync/：Grok Bot Workspace Sync 的独立主页和隐私政策；局部地图见 grokbot-sync/AGENTS.md。

禁止提交网盘账号、令牌、客户端密钥、服务器地址、个人文件名和浏览器授权日志。公开仓库和页面发布需要用户确认；确认前只保留本地文件。

[PROTOCOL]: 变更时更新此头部，然后检查 AGENTS.md
