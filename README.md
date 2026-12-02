# 永久公网部署（两文件）

本目录只有两个文件，所有网页、好友指挥台和房间逻辑都内嵌在 `server.js` 里。

## Render 免费部署

1. 在 GitHub 新建一个仓库，上传本目录的 `server.js`、`package.json` 和 `render.yaml`
2. 打开 https://render.com ，用 GitHub 登录
3. 选择 New → Blueprint（或 Web Service），连接刚才的仓库
4. 如果手动填：Runtime 选 Node，Build Command 留空，Start Command 填 `node server.js`，Plan 选 Free，Health Check Path 填 `/api/health`
5. 部署完成后会得到 `https://你的服务名.onrender.com`

这个网址是永久固定地址。免费实例长时间没人访问会休眠，第一次打开可能需要等 30–60 秒，之后正常。

## 使用

- 房主和好友都打开这个固定网址
- 房主创建房间，把数字房间号发给好友
- 好友在大厅输入房间号加入

不需要公网隧道，不需要同一 Wi-Fi。
