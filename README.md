# QQ 私聊转发与 B 站分享卡片（bilibili-share-card）

修复"转发 B 站视频 → AI 收到 [收到 B 站分享卡片，但未找到可识别的视频链接。]"：
B 站卡片 JSON 解析健壮化 + 新短链域名（见根目录 `qq-main.js` 的分享卡段）+ surf 短链解析互认。

> 上游与依赖 ｜ 上游 WhaleLife 主库：https://github.com/iinukami/whalelife ；QQ 插件：https://github.com/iinukami/whalelife-plugin-qq ；B 站插件（surf/bilibili）：https://github.com/iinukami/whalelife-plugin-bilibili
## 根因

B 站分享卡的 `qqdocurl` 从 `b23.tv` 换成 `bili2233.cn`，QQ 插件（urlTarget）和 surf
（notificationLocation / video()）的白名单里都没有 → 识别不出视频链接，卡片变"空包裹"。

## 文件

| 文件 | 装到 | 作用 |
|---|---|---|
| `qq-main.js` | `plugins\qq\main.js` | 卡片解析：`data.data` 支持对象、`json/ark/share` 三类型、深度≤6 最多 200 字符串深扫捞链接、structmsg 必须含 B 站字样才当 B 站卡（QQ 音乐等仍走原文案）、解析失败写 `plugins\qq\data\qq-cards.log`（200KB→保留最近 100KB 按行截断）+ `shortLinkHosts` |
| `surf-bilibili-client.ts` | `plugins\surf\sub\bilibili\src\client.ts` | 短链解析：L106 通知链接白名单、`video()` 短链分支走固定 transport 跟随 302，收口不变——必须落到 `www.bilibili.com/video/(BV…|av\d+)/`，否则 `invalid_input` |
| `surf-bilibili-diagnostics.ts` | `plugins\surf\sub\bilibili\src\diagnostics.ts` | `SHORT_LINK_HOSTS = ['b23.tv','bili2233.cn','bili2zz3.cn','bili22.cn']` + `isShortLinkHost()`，client.ts 复用 |

## 实测

- 真实卡片（`[QQ小程序]被谷歌翻译20次的《赤壁赋》…`）→ 解析出 `视频链接：https://bili2233.cn/htsoEae`、标题取自 detail_1.desc
- `https://bili2233.cn/htsoEae` 跟随 302 → `https://www.bilibili.com/video/BV1GbCJzTELj/` accepted
- `example.com` / `notbili2233.cn` / `bili2233.cn.evil.com` 全部拒绝
- QQ 音乐 structmsg → 仍走原文案（"暂不支持的消息类型"），不误报

## 怎么装

覆盖三个文件后：控制台重载 `qq` 和 `surf/bilibili`（`POST /api/plugin {"id":"qq","action":"reload"}` 同理）。

## 注意

- `qq-main.js` 是最新完整文件，也包含聊天文字打磨（去 Markdown 等）——见 [qq-chat-polish] 模块；
  若只要分享卡修复，从本文件挑 `sharedVideoText` / `urlTarget` / `shortLinkHosts` 段移植即可。
- B 站短链域名还会轮换：以后再换新域名，改这两处（QQ `shortLinkHosts`、surf `SHORT_LINK_HOSTS`）。

## License

MIT
