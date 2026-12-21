# KeyScanDumper

**KeyScanDumper** 是一款浏览器用户脚本（Userscript，支持 Tampermonkey、脚本猫、Violentmonkey 等），面向 **Fanatical**、**Humble Bundle** 与 **DailyIndieGame** 三大游戏慈善包/零售站点，提供一键扫描、批量刮取 Key、按订单汇总复制以及 **Steam 批量激活** 功能。

![KeyScanDumper 介绍图](./assets/intro.png)

---

## 功能特性

* **三站统一控制栏**：
  * **Fanatical**：支持 `/orders` 列表页与订单详情页，本页 / 全部订单扫描，详情页优先页内点击 Reveal 并回读校验，自动跳过优惠券、折扣券、软件与退款项。
  * **DailyIndieGame**：支持 `/account_page*.html` 账户页，本页 / 全部跨页扫描，一键刮取并自动翻页续刮，自动过滤占位文本。
  * **Humble Bundle**：同时兼容新版 Next.js 游戏库（`/home/library`、单个包页与旧 Choice 包页）及旧版 `/home/keys`、`/downloads` 订单页（含 Choice 自动选内容与页内 Key 原位回写）。
* **Humble 全屏游戏库工作台**：
  * **增量索引与按包/平台分组**：首次全量建索引，后续仅查新增，自动复查未刮与缺 Key 页面并展开未检测包；左侧显示包完成度进度条与状态指示点，右侧按 Steam / Epic / GOG / DRM Free 吸顶分组展示。
  * **高效检索与键盘操作**：支持顶部状态胶囊一键筛选（`已刮 / 未刮 / 缺Key`）、`/` 或 `Ctrl/Cmd+K` 聚焦搜索、`↑/↓` 切换包、`Esc` 关闭，以及单条缺 Key 快捷跳转原页。
* **清单与纯文本双视图**：Fanatical、DailyIndieGame 与旧版 Humble 扫描后默认展示按订单分组的结构化清单，支持点击 Key 直接复制与「已复制 ✓」即时反馈，可随时切回纯文本视图或折叠查看操作日志。
* **Steam 批量激活**：支持「本次新刮」与「全部 / 整包」两档范围，二次确认后批量提交激活，自动读取并在失效时自愈刷新 `sessionID`。
* **轻量与隐私安全**：事件驱动挂载（零 500ms 后台轮询），大库滚动启用原生 `content-visibility` 虚拟化与合并落盘；真实 Key 不外传、诊断日志自动脱敏。

### 状态色阶说明

| 视觉色系 | 对应状态 | 说明 |
| :--- | :--- | :--- |
| **翠绿** | `已刮` / `已激活` | 已获取 Key 或 Steam 激活成功 |
| **琥珀黄** | `未刮` / `已过期` | 待刮取条目或需留意状态 |
| **玫红** | `缺Key` / `激活失败` | 站点暂时缺货（支持一键复查）或激活失败 |
| **暗灰蓝** | `DRM Free` / `已兑换` / `优惠券` | 非 Key 或不可领取条目，降噪展示不参与刮取 |

---

## 快速开始

1. 浏览器安装用户脚本管理器（任选其一即可）：
   * **Tampermonkey**：[Chrome](https://chrome.google.com/webstore/detail/dhdgffkkebhmkfjojejmpbldmpobfkfo) / [Edge](https://microsoftedge.microsoft.com/addons/detail/iikmkjmpaadaobahmlepeloendndfphd) / [Firefox](https://addons.mozilla.org/zh-CN/firefox/addon/tampermonkey/)
   * **脚本猫 (ScriptCat)**：[官网安装](https://docs.scriptcat.org/)
2. 安装脚本：
   * [Greasy Fork](https://greasyfork.org/zh-CN/scripts/598688-keyscandumper)
   * [脚本猫 (ScriptCat)](https://scriptcat.org/zh-CN/script-show-page/9744)
   * [GitHub Raw](https://raw.githubusercontent.com/oXnMe/KeyScanDumper/main/KeyScanDumper.user.js)（正式版；如需调试探针版见 [KeyScanDumper.debug.user.js](https://raw.githubusercontent.com/oXnMe/KeyScanDumper/main/KeyScanDumper.debug.user.js)，URL 附带 `?ksdprobe=1` 输出诊断探针）
3. 打开 Fanatical / Humble Bundle / DailyIndieGame 对应订单或游戏库页面即可使用；点击「设置」可按站点开关功能、调整请求间隔或清理缓存（支持 `Ctrl/Cmd+S` 保存、`Esc` 关闭）。

---

## 更多

如有显示异常、站点改版适配或其他 Bug，请提 [Issue](https://github.com/oXnMe/KeyScanDumper/issues)。

许可：[MIT](https://opensource.org/licenses/MIT)
