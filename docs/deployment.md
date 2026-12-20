# 本地运行、部署与维护

[作品首页](../README.md) · [系统架构](architecture.md)

## 本地体验

下载 [index.html](../index.html) 后直接用浏览器打开即可。也可在装有 Git 与 Python 3 的电脑上运行本地预览。

```sh
git clone https://github.com/chenqsq/silent-night.git
cd silent-night
python3 -m http.server 8080 --bind 127.0.0.1
```

访问 [本机预览](http://127.0.0.1:8080/)，结束时在终端按 Ctrl+C。检查音乐时先点播放按钮。浏览器限制存储或使用无痕窗口时，私人星愿可能无法持久保存。

本地文件、localhost 和新域名默认只提供本机星愿簿。公开星空选项此时不可用，夜景、角色和八音盒可独立运行。

## 发布静态版本

1. 把 `index.html`、`download.html`、`images/` 和 `.nojekyll` 放在发布分支的根目录，无需打包。保留图片目录相对位置。
2. 使用 GitHub Pages 时，在仓库的 Pages 设置中选择从分支部署，来源设为 `main` 的根目录。在其他静态平台上，直接发布这份目录。
3. 更换域名或项目名时，检查 HTML 里的分享地址和预览图地址，替换 README 中的网站链接。海报二维码编码了原站地址，需要为新网址重新制作。
4. 使用 HTTPS 打开最终地址。检查子路径下的下载链接和图片，再断网打开保存的 HTML。

## 双站更新

本项目的主站从 GitHub `main` 发布。备用站采用独立发布，主站提交不会替你更新备用站。

- 从同一提交提取两站所需的网页、下载页和展示素材，保留备用站独有的服务绑定、请求路由及登录页背景。
- 只发布审核过的静态文件。私有服务代码、配置、数据库导出、个人星愿和登录凭证不进公开仓库。
- 前端更新后分别访问[主站](https://chenqsq.github.io/silent-night/)和[备用站](https://chenqsq-silent-night.pages.dev/)。在 macOS 上可以比对两个网页与发布文件的 SHA-256 摘要。

```sh
shasum -a 256 index.html
curl -fsSL --compressed https://chenqsq.github.io/silent-night/ | shasum -a 256
curl -fsSL --compressed https://chenqsq-silent-night.pages.dev/ | shasum -a 256
```

当两个站点都已发布同一版本时，三行摘要应相同。如暂时不同，先核对部署状态、发布分支和缓存。

## 自建公开星愿墙

本仓库可以独立部署静态夜景，未包含原站私有服务。如果希望为自己的站点提供公开星愿墙，需要独立的服务、数据库和身份配置。

| 部分 | 需要适配的内容 |
| --- | --- |
| 前端 | 在 `index.html` 中定位 `apiRoot` 和 `onlineSite`，替换成自己的 HTTPS 服务地址和允许的站点来源。保留本机模式 |
| 读取 | `GET /wishes` 返回 `items` 和 `next`。使用 `before` 游标查询更早的公开记录。每项包含编号、请求标识、文字、颜色、归一化坐标和时间 |
| 发布 | `POST /wishes` 接收 `ref`、`text`、`c`、`nx` 和 `ny`。服务端验证请求、限制频率、核对重复发布并记录作者凭证摘要 |
| 作者移除 | `DELETE /wishes?id=…` 校验作者凭证，只允许移除本人仍公开的记录 |
| 身份和权限 | 管理功能使用独立的服务端密码哈希验证与登录失败限流，通过限时安全 Cookie 校验会话，对写入检查同源头和当前状态 |
| 数据保护 | 公共接口只返回可展示字段。不要在前端、提交记录、日志或截图中保存任何密钥和完整凭证 |

## 更新检查与回退

- 在桌面、手机横屏和竖屏检查月亮、树木旋转、三个角色、音乐、主题和壁纸模式。
- 用独立测试环境验证公开、跨设备重读、作者移除、站主隐藏与恢复。确认私密草稿始终留在本机，连接失败时仍能查看私人星愿。
- 给稳定版本留存提交编号。前台异常时用 `git revert` 撤销有问题的提交，再把同一修复版同步到备用站。
- 页面回退不应重置数据库或浏览器存储。涉及服务端的改动要先验证新旧前端兼容性，再独立回退服务。故障期间可以继续使用[离线版](https://chenqsq.github.io/silent-night/download.html)。
