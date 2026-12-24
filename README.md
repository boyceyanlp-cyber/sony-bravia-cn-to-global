# 国行索尼电视免解锁直刷亚太原厂 Google TV

一次把国行 **Sony BRAVIA XR-85X95EL（VH22 / Android 12）** 无损切换到亚太 **XR-85X95L 原厂 Google TV（6.8249）** 的真实成功记录，附一份可直接交给 AI Agent 执行的完整操作指南。

全程**不拆机、不解锁 Bootloader、不 Root、不修改索尼官方签名**，通过索尼原厂升级服务将官方签名跨区 OTA 写入非活动 A/B 槽。本次从离线验包、触发本地升级到切槽验证，由 **DeepSeek Harness** 驱动的 **DeepSeek-V4.1 Flash** Agent 在本机终端配合 ADB 一次性跑通。

> **实测状态（2026-12-25 已完成真机回读验证）**：成功切至亚太 `BRAVIA_VH22_M_PA / 682491`（活动槽 `_a`），`Bootloader locked`、`verifiedbootstate=green`、`veritymode=enforcing` 保持原厂状态；Google TV 桌面、Play 商店、GMS、Chromecast 投屏、原生 AirPlay 2 / HomeKit 组件全部在机。

---

## 为什么要切换：刷完能带来什么？

国行索尼旗舰机型与海外版采用相同的显示硬件与主控芯片，但地区固件在系统层移除了多项核心能力。在硬件同平台、存在对应海外官方包的前提下，切换到原厂海外 Google TV 的价值非常直接：

1. **保原厂绿锁，保留底层安全校验链**
   走索尼自有签名升级通道，不碰 Bootloader 解锁与 Root。回读确认 `vbmeta.device_state=locked`、`verifiedbootstate=green`、`veritymode=enforcing`，规避了解锁机型常见的底层校验破坏与降级问题（注：本仓库仅验证安全状态与核心组件在机，未对全部海外流媒体做逐片源 4K 实播测试）。
2. **找回国行阉割的原生苹果生态（AirPlay 2 + HomeKit）**
   国行全系移除了原生 AirPlay 2 与 HomeKit。刷完后真机已自带 `com.sony.dtv.airplayapp`、`com.sony.dtv.homekit` 与 `Apple TV+` 原厂应用。社区在同类索尼机型上的实践提示：若苹果端投屏或 HomeKit 配网异常，需在网络侧放行 `unlock.me.sony.com`（本仓库尚未做苹果端逐项联动实测）。
3. **完整的原生 Google TV 生态，告别“残血安卓”**
   系统原生具备 Google TV 桌面、Google Play 商店、完整 GMS 框架、Chromecast built-in 投屏（支持待机网络唤醒）、Google 助理以及 Android TV 原生遥控协议。海外应用、局域网播放器、游戏串流与正版付费 TV 工具可直接通过商店安装并自动更新，不再到处找来路不明的安装包。
4. **告别国行定制桌面与本土广告后台**
   国行预装的本土应用商店、第三方收费投屏、瀑布流广告首页与常驻推送彻底退场。海外原厂包同样包含少量合作品牌预装，但边界克制、不抢桌面也不弹贴片广告，不用的可直接卸载或精简；国内主流视频 App 仍可按需侧载，回归纯粹的工具角色。
5. **切入海外官方系统分支**
   系统指纹与版本已切为亚太 `PAA 682491`，更新组件已指向亚太服务（后续是否无缝接收下一版亚太推送待下一次官方发版实测）。

---

## 如何使用本仓库（分工明确 + 成本估算）

- **给人看**：本页 `README.md` 讲清来龙去脉、前置条件与实测证据。
- **给 Agent 执行**：如果你认可这套思路并准备在自己的电视上尝试，**直接把 [`prompt.md`](prompt.md) 整个文件丢给具备本机终端与 ADB 能力的 AI Agent**（国内门槛最低的组合之一是免费的 **DeepSeek Harness** + **DeepSeek-V4.1 Flash**，也完全兼容 Claude Code、Codex 等）。

[`prompt.md`](prompt.md) 已打包全部实测路径、参考链接、禁走死路清单与打包命令模板——对方的 AI 读完后**无需再全网乱搜踩坑**，直接进入「本机只读体检 → 核对同平台海外官方包 → 列出命令与后果等你确认 → 执行写槽与回读验收」流程。

### Token 与费用估算（按 DeepSeek-V4.1 Flash 测算）

- **按本仓库提示词直走（推荐）**：全程约 **10～15 轮**工具调用，累计约 **25 万～45 万 tokens**（其中 80%+ 命中上下文缓存，实际新增输入约 3.5 万～6 万、输出约 1 万～3 万），按 DeepSeek-V4.1 Flash 官方费率折合人民币通常仅需 **¥0.2 ～ ¥1**（闲时更低，具体取决于是否开启高强度思考与排查轮次）。
- **对比从零让 AI 摸索**：容易反复踩 `dumpsys package` 找不到服务、`UpdateSessionManagerService` 签名报错、`SEAECH_TYPE` 拼错、全量倾倒 `logcat` 等弯路，动辄 40～60 轮、消耗 150 万+ tokens 且容易走偏。

---

## 开始前的必要条件

- **电视本身具备稳定海外网络**：不只是电脑能访问，电视自身必须能直通 Google 与 Sony 海外服务；恢复出厂后首次进入 Google TV 初始化向导依赖该网络，出口地区建议与目标固件地区一致（例如新加坡 / 香港）。
- **同平台海外官方签名包**：必须是硬件、主控平台完全对应的海外同代机型官方包（本例 `XR-85X95EL` → 亚太 `XR-85X95L`），切勿跨平台混用。
- **能跑终端与 ADB 的电脑**：普通网页聊天框无法操作 ADB，需要本机命令行或带终端工具的 AI Agent（如 DeepSeek Harness）。
- **物理够得到机身电源键与电源插头**：首次切槽重启通常需要实体按键触发一次强制恢复出厂。

> **关于风险与底线**：强制恢复出厂会清空用户数据，且**不会切回旧槽**；如果当前国行最新 build 号与目标海外包一致（例如本例均为 `682491`），短期内视为单程票，动手前务必先关闭电视的「自动检查更新」以防国行自动升级堵死版本窗口。本仓库不提供原版固件文件或带时效 token 的直链，请从索尼官方支持页用浏览器下载并核验 SHA-256。

---

## 本次成功基线与回读证据（2026-12-24 / 25）

| 项 | 实测值 |
| --- | --- |
| 本机硬件 | Sony XR-85X95EL（`BRAVIA_VH22`，MediaTek MT5895，Android 12） |
| 执行环境 | DeepSeek Harness + DeepSeek-V4.1 Flash（本机终端 + 网络 ADB） |
| 起始版本 | 国行 `STT2.230505.001.S158` / `682461`，活动槽 `_b` |
| 目标版本 | 亚太 XR-85X95L `PKG6.8249`（PAA，`STT2.230505.001.S176` / `682491`） |
| 官方支持入口 | [Sony Singapore 支持页](https://www.sony.com.sg/electronics/support) 搜索 `XR-85X95L`（v6.8249，2026-12-16 发布） |
| 外层包 SHA-256 | `58d60db1f58f56339f3461ced3a58562b9c9a20a78c5aa96e5b788996024f7e1` |
| 内层包文件名与大小 | `sony_dtv0FA80A0CA0AC_00004200_16082491000978.zip`（1,893,102,535 bytes） |
| 内层包 SHA-256 | `52015a2b01ea3297ea3ff8ad4a6a5b33c0635e9e5254b576999ed3a09d5d77d0` |
| `vbmeta` rollback index | `16082491000978` |
| 写入耗时与日志 | 约 6 分钟，`status 2→3→4→5→6`（`UPDATED_NEED_REBOOT`），`onPayloadApplicationComplete(errorCode=0)` |
| 切槽表现 | 重启后出现 `SONY ↔ Google TV` 循环；实体电源键强制恢复出厂后顺利进入 Google TV |

### 最终 ADB 回读（2026-12-25）

- `ro.build.fingerprint`：`Sony/BRAVIA_VH22_M_PA/BRAVIA_VH22:12/STT2.230505.001.S176/682491:user/release-keys`
- `ro.product.name`：`BRAVIA_VH22_M_PA` · `ro.build.product`：`Valhalla_PAD` · `ro.boot.slot_suffix`：`_a`
- `ro.boot.verifiedbootstate=green` · `ro.boot.vbmeta.device_state=locked` · `ro.boot.veritymode=enforcing`
- 安全补丁：`2026-10-01` · 内核：`4.19.260-ab682491` · 硬件 SKU 保持 `XR-85X95EL`
- 关键组件在机：Google Play 商店（`com.android.vending` 54.8.13-31）、GMS（`com.google.android.gms` 26.49.34）、Google TV 桌面（`launcherx`）、Chromecast（`mediashell`）、Google 助理（`katniss`）、AirPlay 2（`com.sony.dtv.airplayapp`）、HomeKit（`com.sony.dtv.homekit`）、YouTube、Netflix、Apple TV+

### 实机脱敏截图

**切换完成后的「关于」页面（亚太 `BRAVIA_VH22_M_PA / 682491`）：**

![切换完成后的关于页面](screenshots/after-about-build.png)

<details>
<summary>展开查看切换前国行更新菜单截图（对照参考）</summary>

- 国行原厂「系统软件更新」页仅提供联网检查，无本地 USB 入口：
  ![国行系统软件更新菜单](screenshots/before-software-update-menu.png)
- 检测到国行更新提示时**切勿点击「更新电视软件」**，以免把国行升到同版本 `682491`：
  ![国行检测到可用更新提示](screenshots/before-update-available.png)

</details>

---

## 参考线索与社区先例

- **Chiphell A90J 国行刷港版先例实录**：[AI刷机，让 Codex 把SonyTV A90J 国行刷成了港版](https://www.chiphell.com/thread-2915377-1-1.html)
- **索尼官方海外支持页入口**（请用浏览器访问检索对应海外型号，官网对命令行 `curl` 有防护拦截）：
  - [Sony Singapore](https://www.sony.com.sg/electronics/support) · [Sony Asia Pacific](https://www.sony-asia.com/electronics/support) · [Sony Hong Kong](https://www.sony.com.hk/en/electronics/support)

---

## 许可

本仓库文字内容采用 [CC BY 4.0](LICENSE) 协议共享。
