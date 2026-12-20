<p align="center">
  <a href="https://chenqsq.github.io/silent-night/"><img src="images/silent-night.jpg" width="100%" alt="星月平安夜 · 轻点封面，去月光下的圣诞树旁看雪"></a>
</p>

<p align="center">
  <strong><a href="https://chenqsq.github.io/silent-night/">打开明信片</a></strong>
  &nbsp; · &nbsp; <a href="https://chenqsq-silent-night.pages.dev/">备用站</a>
  &nbsp; · &nbsp; <a href="https://chenqsq.github.io/silent-night/download.html">下载离线版</a>
  &nbsp; · &nbsp; <a href="images/postcard.jpg">分享二维码海报</a>
</p>
<p align="center">
  <a href="https://github.com/chenqsq/silent-night/commit/745d697bebf55f7777eddebb8ec304907558666c"><img src="images/version.svg" alt="网页版本 745d697"></a>
  <img src="images/canvas.svg" alt="Canvas 与 Web Audio">
  <img src="images/wall.svg" alt="Cloudflare D1">
</p>

# 星月平安夜 · Silent Night

一张会下雪、会唱歌的圣诞明信片。点一下左上角的月亮，等三位小伙伴一起抬头。你可以把愿望悄悄留在自己这里，也可以把它放进朋友能看见的星空。

## 和树下的朋友打个招呼

<p align="center"><img src="images/friends.gif" width="640" alt="点击后的动画。咪老板伸爪，小雪人抱出礼物，朵朵送出粉色爱心"></p>

| 树下的位置 | 怎么认出来 | 点一下会发生什么 |
| --- | --- | --- |
| 左边的咪老板 | 金色眼睛、狸花纹，围巾下挂着一枚小铃铛 | 抬起前爪去够金色的星光 |
| 中间的小雪人 | 圣诞帽和米色针织围巾 | 笑眯眯地捧出圣诞礼物 |
| 右边的朵朵 | 蓝眼睛、八字脸，大尾巴卷到身旁 | 眯起眼睛，身旁升起粉色爱心 |

## 今晚想看哪一种夜色？

用底栏的月牙在三种夜色间切换。手机竖屏下，星河月夜、极光冰境和暮雪绯梦各有自己的月光与雪色。

![三种夜色的手机竖屏画面](images/themes.jpg)

| 想做的事 | 操作 |
| --- | --- |
| 听一曲八音盒 | 进入夜景默认开启（若浏览器拦截自动播放，轻点任意处即响起）；点底栏音乐键可暂停背景音乐，互动音效始终保持开启，点右上角曲名换歌 |
| 转一转树上的灯 | 在圣诞树上左右拖动，松手后看灯串慢慢旋转 |
| 等一场流星雨 | 点月亮或底栏流星。也可以在夜空中划出一颗流星 |
| 许愿或重读 | 点底栏星星，写下愿望，选一种星光颜色。放飞后点夜空中的星星重读 |
| 安静看雪 | 用底栏最右边的按钮收起界面。小伙伴依旧会回应你，点眼睛图标恢复界面 |

## 把星愿留给谁

打开星愿簿，默认选中**仅自己**。只有主动切换到**公开星空**并点击**公开放飞**，这次写下的内容才会发到公开墙上。公开前请检查有没有姓名、电话等隐私。

| | 仅自己 | 公开星空 |
| --- | --- | --- |
| 谁能看 | 当前浏览器里使用同一网址的人 | 所有打开任一在线站点的访客 |
| 保存位置 | 本机浏览器 | 两站共享的 Cloudflare D1 数据库 |
| 换设备后 | 不会自动同步 | 可以重读，移除仍需原浏览器和原网址 |
| 离线时 | 可继续使用 | 需要联网 |

**给朋友留一颗星星。** 写下最多 28 个字，公开放飞，再把[明信片](https://chenqsq.github.io/silent-night/)发给朋友。你们无需同时在线。朋友打开公开星愿墙后，通常每 8 秒更新一次，也能手动刷新。点「更早的星愿」可逐页回看。

**收回一颗公开星愿。** 在发布时使用的浏览器、个人资料和网址中点「移除」并确认。更换站点、清除网站数据或结束无痕浏览可能丢失移除凭证。公开星愿长期保存，移除或隐藏后从公开列表消失，数据库保留原文和状态供站主管理。站主只能恢复自己隐藏的内容，作者移除的记录不可恢复。

## 把平安夜带走

打开[下载页](https://chenqsq.github.io/silent-night/download.html)，选择「下载离线网页」，用浏览器打开保存的 `星月平安夜.html`。雪景、角色、音乐都装在同一个文件里。离线文件的私人星愿也依赖浏览器存储，换文件位置、清理数据或限制本地存储都可能影响重读。

如果聊天软件只能预览文件，发[二维码海报](images/postcard.jpg)给朋友，扫码就能进入在线夜景。

## 这张明信片如何运行

```mermaid
flowchart LR
  G[GitHub Pages] --> W[公开星愿墙]
  P[Cloudflare Pages] --> W
  W --> S[Cloudflare Worker] --> D[(D1)]
  G --> L[各自的浏览器存储]
  P --> L
  F[离线 HTML] --> L
```

公开仓库包含单文件前端、下载页、预览素材和文档。星愿服务、登录配置和管理数据独立维护。克隆后可以直接体验夜景和本机星愿簿。

- [系统架构与隐私边界](docs/architecture.md)介绍前端、双站同步、星愿状态和身份验证。
- [本地运行与部署](docs/deployment.md)列出预览、发布、检查、更新和回退步骤。

## 更新记录

| 版本 | 内容 |
| --- | --- |
| 本次文档更新 | 加入角色动画、双站架构和部署指南，说明站主隐藏与作者移除的区别 |
| [745d697](https://github.com/chenqsq/silent-night/commit/745d697bebf55f7777eddebb8ec304907558666c) | 两个在线入口接入同一面星愿墙 |
| [16d3dec](https://github.com/chenqsq/silent-night/commit/16d3dec8568a6868cb0facfb336fa5db7f09c66b) | 公开星愿支持跨设备重读和作者移除，旧星愿仍保留在本机 |
| [865889a](https://github.com/chenqsq/silent-night/commit/865889aa716be27ec63d945a272af43bde79170f) | 提亮月色和雪地，让树灯照到三位小伙伴的脚边 |
| [v1.0-original](https://github.com/chenqsq/silent-night/tree/v1.0-original) | 最初的圣诞夜景存档 |

<p align="center"><em>愿你今晚好梦，醒来有雪。</em></p>
