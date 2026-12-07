# Shadowrocket 模块

自用的 Shadowrocket 模块合集，模块文件可直接导入。

| 模块 | 文件 | 功能 |
| --- | --- | --- |
| 哔哩哔哩 | `bilibili-noad.sgmodule` | 去开屏、游戏中心、推荐流直播/推广卡片等广告；底部导航栏不动 |
| Spotify | `spotify-unlock.sgmodule` | 去播放广告、恢复歌手/专辑列表、去随机播放 |
| YouTube | `youtube-adblock.sgmodule` | 去首页瀑布流、播放页、搜索中的广告与 Shorts 广告 |
| 有道翻译官 | `youdao-translator-adblock.sgmodule` | 去开屏广告、横幅推广与首页推荐 |

## 导入方式

Shadowrocket → 配置 → 模块 → 右上角 `➕` → 粘贴对应 raw 链接：

```
https://raw.githubusercontent.com/natholdallas/shadowrocket-modules/main/bilibili-noad.sgmodule
https://raw.githubusercontent.com/natholdallas/shadowrocket-modules/main/spotify-unlock.sgmodule
https://raw.githubusercontent.com/natholdallas/shadowrocket-modules/main/youtube-adblock.sgmodule
https://raw.githubusercontent.com/natholdallas/shadowrocket-modules/main/youdao-translator-adblock.sgmodule
```

## 使用前提

- 开启 HTTPS 解密，并安装、信任 Shadowrocket 的 CA 证书（设置 → 证书 → 生成并安装；iOS 还需在「通用 → 关于本机 → 证书信任设置」中信任）。
- 若模块含 `AND,((...),(PROTOCOL,UDP)),REJECT` 规则（YouTube 模块），需在「配置」的路由模式下生效；全局代理直连时该规则不生效。

## 各模块说明

- **哔哩哔哩**：仅去游戏中心与推荐流广告，底部导航栏保持原样。若某个版本开屏广告仍在，可在「设置 → 日志」中确认请求是否走代理。
- **Spotify**：先登录 Spotify，再启用模块，完全退出并重启 App 后生效。音质无法设为「超高」（服务端限制）。
- **YouTube**：与其它 YouTube 去广告模块冲突，只保留一个。偶现漏广告属正常（脚本靠特征匹配）。若底部「上传」「选段」按钮异常，说明参数未生效，详见下方排查。
- **有道翻译官**：去开屏、横幅与首页推荐。若开屏广告仍在，按 Shadowrocket 日志中的实际请求 URL 自行补一条 `[Map Local]` 规则。

## 排查

- **规则不生效**：确认模块已启用、HTTPS 解密已开、目标 App 流量确实走代理。
- **Spotify 仍出现广告**：某些版本会返回 304 缓存响应，可将模块中 `[Header Rewrite]` 的 `header-del if-none-match` 换成对应脚本条目。
- **YouTube 按钮消失**：参数未被传入，改用首部 `#!arguments=` 方案传入 `blockUpload=false, blockImmersive=false, blockShorts=false`。
- **有道开屏仍在**：抓取该次开屏请求 URL，按同样格式追加 `[Map Local]` 行。

## 致谢 / 来源

- [app2smile/rules](https://github.com/app2smile/rules)（MIT）
- [Maasea/sgmodule](https://github.com/Maasea/sgmodule)（Apache-2.0）
- [deezertidal/shadowrocket-rules](https://github.com/deezertidal/shadowrocket-rules)
- [luestr/LoonKissSurge](https://github.com/luestr/LoonKissSurge)
- [xuandrew/Quantumult-X](https://github.com/xuandrew/Quantumult-X)
- [garywah/Shadowrocket](https://github.com/garywah/Shadowrocket)

脚本均为远程引用，不随本仓库分发。

## 免责声明

仅供个人学习使用。
