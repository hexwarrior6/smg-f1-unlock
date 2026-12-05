# 收看五星体育 / SMG 电视频道

解除 [看看新闻 / 看东方](https://live.kankanews.com/huikan?id=10) 网页端的观看限制：**直播直连、往期节目回看、自动续期、403 自愈**。

脚本不依赖站点打包模块号，也不依赖 `window.JSEncrypt`；地址来自官方 API，签名与解密都在脚本内独立实现。站点前端改版后通常无需改脚本，只有服务端轮换签名密钥或加密公钥时才需要更新常量。

> 当前版本 `v1.0.1-smg.1`（基于 [jolin1314joker/SMG_TV](https://github.com/jolin1314joker/SMG_TV) `v1.0.1` 同步并加入排期扫描修复与 API 节流风控加固）。

---

## 安装

### ① Tampermonkey（推荐）

1. 安装 [Tampermonkey](https://www.tampermonkey.net/)（Chrome / Edge / Firefox / Safari 均可）。
2. 点击 → [安装脚本](https://github.com/hexwarrior6/smg-f1-unlock/raw/refs/heads/main/smg_fivestar.user.js)（或打开 Tampermonkey 面板 → **添加新脚本**，粘贴 [`smg_fivestar.user.js`](./smg_fivestar.user.js) 全文保存）。
3. 打开 <https://live.kankanews.com/huikan?id=10>，页面会自动生效。

更新时**用新内容整体覆盖旧脚本**，不要同时启用两份同名脚本。

### ② 控制台粘贴（临时使用）

打开频道页，等页面加载完，`F12` → Console → 粘贴 [`smg_fivestar.user.js`](./smg_fivestar.user.js) 全文 → 回车。仅当前标签页有效，刷新即失效。（旧版 v0.19 控制台脚本留档见 [`CONSOLE.md`](./CONSOLE.md)。）

---

## 功能

| 能力 | 说明 |
| --- | --- |
| 直播解锁 | 8 个频道直播直连播放，不再卡在 loading 或 403 |
| 往期回看 | 点节目单里的历史节目即可回看，支持进度条拖动寻道 |
| 自动续期 | Token 到期前 2 分钟自动换新地址，长时间挂机不断流 |
| 故障自愈 | 播放报错 / 卡死自动换源，指数退避重试，最长间隔 2 分钟 |
| 解除页面限制 | 去掉试看倒计时、版权遮罩、切后台自动暂停 |
| 换台跟随 | 页面内切频道后重新接管播放器，不串台、不漏旧监听 |
| 风控加固 | API 串行节流队列（≥700ms 间隔、60s 预算 10 次）与设备 ID 10 分钟轮换冷却 |

支持的频道：东方卫视、新闻综合、魔都眼、第一财经、新纪实、五星体育、都市频道、哈哈炫动。

> 魔都眼、新纪实没有排期数据，只有直播；其余 6 个频道可以回看，回看窗口约 **6 天**。

---

## 工作原理

### 1. 地址从哪来

站点自己播放回放时读的是 `programDetail.channel_info.shift_address`，而公开的 `pc` 接口对受限频道**不再下发地址**。脚本改走另外两条通道：

| 用途 | 接口 | 取什么 |
| --- | --- | --- |
| 节目单 | `/content/pc/tv/programs` | `result.programs` / `result.list[].programs` |
| 直播地址 | `/content/app/tv/channel/detail` | `live_address`（app 前缀，8 个频道都有） |
| 回看地址 | `/content/app/tv/program/detail` | `channel_info.shift_address` |

地址是 RSA 密文，脚本用内置公钥分块解密（按密钥自动推导块长，PKCS#1 v1.5），得到真正的 m3u8 地址。

### 2. 三种 CDN，一套模型

解密后的地址有三种形态，脚本统一解析成 `{url, family, token, stream, origin, exp, version}`：

- **火山云** `volc-stream.kksmg.com/live/<stream>/index.m3u8?token=…&volcSecret=…&volcTime=…`
- **腾讯云** `tencent-stream.kksmg.com/live/<stream>.m3u8?token=…&txSecret=…&txTime=<hex>`
- **自建** `ws-channels.kksmg.com/…`（都市频道，返回带 `wsSession` 的二级清单）

回看地址则可能是 `…/timeshift.m3u8?starttime=…&endtime=…`（腾讯）或 `?wsStart=…&wsEnd=…`（自建）。`smgRetimeUrl()` 会按地址形态改写对应的时间参数（时间戳是 **上海本地时间** 格式 `YYYYMMDDHHMMSS`），火山云地址则改写 `start` / `end` 秒级时间窗。

### 3. 服务的三个硬约束

- **UA 绑定**：JWT 里有 `ua_hash`，取地址时的 UA 必须与播放时一致，否则 403。脚本用同一个 `fetch` 上下文取地址并播放，不做任何 UA 伪装。
- **版本门槛**：token 的 `version` 声明必须 ≥ `2.45.0`。脚本从 `window.__NUXT__` / `runtime.vX.Y.Z.js` 读出当前站点版本，探测不到时退回下限；版本号也可以手动覆盖：`localStorage.smg_version = '2.45.2'`。
- **设备 ID 会毒化 token**：接口按 `M-Uuid` 缓存首次下发的版本。若某个 UUID 曾用旧版本取过地址，之后即使声明新版本也会拿回旧 token 并 403。脚本在收到低于下限的 token 时**轮换 UUID 并重取**（带 10 分钟持久化冷却，最多 3 次），同时清空缓存。

### 4. 回看进度条、续期与自愈

- **虚拟时间轴**：通过 `player.offsetCurrentTime`、`video.duration` 与重写 `player.seek(t)`，拖动进度条时按绝对时间重开时间窗拉流（`switchURL` 串行化 + 150 ms 防抖）。
- **续期与自愈**：看门狗每 15 秒检查一次，取 JWT `exp` 与 CDN 签名时间较早者提前 2 分钟换新；60 秒无进度或 `video.error` 触发换源并按 15s → 30s → 60s → 120s 指数退避。
- **解除页面限制**：直接放开 `programObj.is_shield`、`is_review` 与 `handleProgramList` 入参，清理试看 `liveTimer`、`copyright_image` 与切页暂停，并辅以 CSS 隐藏遮罩。

---

## 排查

控制台执行：

```js
SMGTV.status()
// { version, apiVersion, uuid, channel, liveToken, replaySources, patched }
```

- `apiVersion` 低于站点当前版本 → 执行 `localStorage.smg_version = '2.45.2'` 后刷新。
- 想看详细日志 → 用 `?smg_debug=1` 打开页面，或 `localStorage.smg_debug = '1'`。
- 画面黑屏 / 不刷新 → 先 `SMGTV.refresh()`；仍异常则刷新整页。
- 一直 403 → 多半是 UUID 被毒化，执行 `localStorage.removeItem('uuid')` 后刷新。

| 现象 | 原因 |
| --- | --- |
| 播放器一直转圈，`index.m3u8` 全 403 | token 版本低于 `2.45.0`，或 UUID 被旧版本毒化 |
| 能出画面但进度不动 | 火山云地址用了 `startTime=` 旧参数，而非 `start` / `end` |
| 回看进度条只有很短一段 | 虚拟时间轴未接管（`video.duration` 被站点重写），执行 `SMGTV.refresh()` |
| 换台后没声音 / 不播放 | 旧看门狗未清理，`SMGTV.refresh()` 或刷新页面 |

---

## 兼容性

| 平台 | 直播 | 回看 | 说明 |
| --- | --- | --- | --- |
| Windows Edge / Chrome | ✅ | ✅ | 主要验证环境 |
| macOS Safari（Stay / Userscripts） | ✅ | ✅ | 需开启"请求桌面网站" |
| iOS Safari（Stay / Userscripts） | ✅ | ✅ | 需开启"请求桌面网站" |
| Android Kiwi + Tampermonkey | ✅ | ✅ | 同为 Chromium 内核 |
| `m.kankanews.com`（移动版页面） | — | — | 脚本不注入：移动端组件结构不同且本身不限制观看 |

脚本 `@run-at document-start`，不需要 `@grant`，不发任何第三方请求，只访问 `kapi.kankanews.com` 与站点自身的 CDN 域名。

---

## 目录与测试

```
smg-f1-unlock/
├─ smg_fivestar.user.js     # 用户脚本（单文件，无依赖）
├─ tests/renewal.test.cjs   # Node 测试：续期 / 重试 / 并发 / 时间窗 / 节流
├─ CONSOLE.md               # 旧版 v0.19 控制台代码留档
├─ README.md
└─ LICENSE                  # MIT
```

需要 Node.js 20+，无需安装依赖：

```sh
node --check smg_fivestar.user.js
node --test tests/renewal.test.cjs
```

---

## 说明与致谢

- 本脚本仅用于前端技术研究与个人观看便利，视频内容版权归上海广播电视台（SMG）及看看新闻所有。
- 脚本不破解 DRM，不绕过登录与付费，只调整网页端自行下发的播放参数。
- v1.0.1 重构主体同步自 [jolin1314joker/SMG_TV](https://github.com/jolin1314joker/SMG_TV)（MIT © 2026 roies），在此基础上合入本地风控与排期扫描加固补丁（`v1.0.1-smg.1`）。

## License

[MIT](./LICENSE)
