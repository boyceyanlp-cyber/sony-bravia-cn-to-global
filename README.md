# sony-bravia-cn-to-global

**分享标题建议**：国行索尼免拆机、免解锁、保绿锁直刷原厂亚太 Google TV（别叫“越狱 / root”，这次没有解锁 Bootloader，也不丢 4K 流媒体所需的认证链）。

Sony BRAVIA XR-85X95EL（国行，VH22 / Android 12）换到亚太 XR-85X95L Google TV 的一次实测记录，以及一段给 DeepSeek/AI 助手的提示词。

> **状态：2026-12-25 已回读验证。** 活动槽 `_a`、亚太 `BRAVIA_VH22_M_PA` / 682491、`verifiedbootstate=green`、Bootloader locked、`veritymode=enforcing`；Google TV launcher、Play Store、GMS/GSF、Chromecast（mediashell）均在机。限制见下。

## 先读

- 不是 Bootloader 解锁，不是 root，也不修改 Sony 签名。用的是 Sony 原厂升级服务 + Sony 自有签名的跨区 OTA，写入非活动的 A/B 槽。
- **只对特定同平台组合有证据**：本机 XR-85X95EL 对应海外 XR-85X95L；不要把 A90J、X90L 或其他平台的包拿来用。
- **单程票风险**：切槽后新系统可能要求强制恢复出厂；恢复出厂只清用户数据，**不切回旧槽**。CN 6.8246 与 APAC 6.8249 的 build 都是 682491，不能指望 CN 6.8246 作为即时回退包。
- 没有本型号的第二个公开复现；不适合无经验用户照抄。
- 原版固件和带 token 的下载链接不在本仓库内，只给出 Sony 官方支持页线索与校验值。

## 这次成功基线（2026-12-24/25）

| 项 | 值 |
| --- | --- |
| 本机 | Sony XR-85X95EL，`BRAVIA_VH22`，Android 12 |
| 起始构建 | `STT2.230505.001.S158` / `682461`，slot `_b` |
| 目标构建 | `STT2.230505.001.S176` / `682491`，PKG6.8249 PAA |
| 目标型号 | XR-85X95L（Asia Pacific） |
| 内层包 | `sony_dtv0FA80A0CA0AC_00004200_16082491000978.zip`（1,893,102,535 bytes） |
| 内层包 SHA-256 | `52015a2b01ea3297ea3ff8ad4a6a5b33c0635e9e5254b576999ed3a09d5d77d0` |
| 外层包 SHA-256 | `58d60db1f58f56339f3461ced3a58562b9c9a20a78c5aa96e5b788996024f7e1` |
| vbmeta rollback index | `16082491000978` |
| 用户可见结果 | 切槽后先出现 SONY ↔ Google TV 循环；强制恢复出厂后进入 Google TV |
| 写入日志 | `onPayloadApplicationComplete(errorCode=0)`；status=6（UPDATED_NEED_REBOOT） |

官方来源线索：Sony Singapore 的 XR-85X95L 支持页（v6.8249，2026-12-16）。固件以 Sony 官方发布为准；本仓库不转载固件本体或带 token 的下载地址。

### 回读实测（2026-12-25）

- `ro.build.fingerprint`：`Sony/BRAVIA_VH22_M_PA/BRAVIA_VH22:12/STT2.230505.001.S176/682491:user/release-keys`
- `ro.product.name`：`BRAVIA_VH22_M_PA`；`ro.product.device`：`BRAVIA_VH22`；`ro.boot.slot_suffix`：`_a`
- `ro.boot.verifiedbootstate=green`；`ro.boot.vbmeta.device_state=locked`；`ro.boot.veritymode=enforcing`；安全补丁 `2026-10-01`
- `ro.boot.product.hardware.sku=XR-85X95EL`（SKU 未变）
- 在机：`com.android.vending` 54.8.13-31、`com.google.android.gms` 26.49.34、`com.google.android.gsf`、`com.google.android.apps.tv.launcherx`、`com.google.android.apps.mediashell`（Chromecast）、`com.netflix.ninja`
- 机主现场确认：Google 登录、Play 商店、投屏、Netflix、Disney+、亚太原厂 OTA 通道可用。Disney+ 在回读前已被机主在另一个窗口卸载，所以回读时的包列表里没有它；不是固件缺失。

### 截图

- [screenshots/after-about-build.png](screenshots/after-about-build.png)：回读后“关于”页，`BRAVIA_VH22_M_PA` / `S176` / `682491`，内核 `4.19.260-ab682491`。
- [screenshots/before-software-update-menu.png](screenshots/before-software-update-menu.png)：更新前国行“系统软件更新”菜单（只有联网检查）。
- [screenshots/before-update-available.png](screenshots/before-update-available.png)：更新前 CN 通道提示有可用更新；**不要点“更新电视软件”**。

Google TV 首页截图含账户头像和推荐内容，未入库。

## 执行摘要

1. **先关闭“自动检查更新”**（或临时停 `com.sony.dtv.otaurlprovisioning`，防止国行在线升到 682491 同版本堵死退路），再确认 `ro.build.version.incremental=682461`、slot `_b`、`verifiedbootstate=green`、`veritymode=enforcing`；备份应用、设置。
2. 准备 APAC XR-85X95L 的 Sony 官方包，校验 SHA-256 后解出内层 zip 与 `.dep`，推到 `/storage/emulated/0/sony-update/`。
3. `pm grant com.sony.dtv.systemupdate android.permission.READ_EXTERNAL_STORAGE`；`pm disable-user --user 0 com.sony.dtv.otaurlprovisioning`。
4. 通过 ADB 启动 `com.sony.dtv.systemupdate/.service.NddManualAgentService`，action `com.sony.dtv.intent.action.START_UPDATE`，Extra `com.sony.dtv.intent.extra.URL`（内层 zip 的 `file://` 路径）和 `com.sony.dtv.intent.extra.SEAECH_TYPE=0`。**`SEAECH_TYPE` 就是 Sony 原厂的错拼，别改成 `SEARCH_TYPE`**。
5. 看 logcat 到 `onPayloadApplicationComplete(errorCode=0)` 与 status=6 才确认写完；本次实测从 status 2→3→4→5→6，约 6 分钟。
6. `SwitchSlotActivity`（action `com.sony.dtv.intent.action.SHOW_UPDATE_CONFIRMATION`）切槽重启；出现 SONY ↔ Google TV 循环后，断电并按住机身电源键同时插电，直到白色 LED 亮或屏幕出现清除圆圈 / Erasing 就松手（按久了自动关机也别慌，遥控器正常开机即可）。
7. 进入 Google TV 后重新开启网络 ADB，回读验证。

## 三个照抄容易翻车的点

1. **初始化必须能访问 Google / Sony 海外服务**。恢复出厂后第一次进 Google TV 向导，要能正常联网（代理出口最好与所选地区一致；本例 PAA 可选香港/新加坡）。卡住先查网络和电视日期（日期不对 Google 服务会异常），不一定是变砖。
2. **强制重置的松手时机**：按住机身电源键的同时插电，直到白色 LED 亮起或出现清除圆圈 / Erasing 再松手；按太久自动关机也别慌，用遥控器正常开机即可。
3. **`SEAECH_TYPE` 是 Sony 原厂拼写（拼错的）**：`com.sony.dtv.intent.extra.SEAECH_TYPE`，别自动“纠正”为 `SEARCH_TYPE`，否则指令失效。

## 实测细节（重要）

- `NddManualAgentService` 在 `dumpsys package` 的 service resolver 里看不到（没有 intent-filter），但 `dumpsys activity services` 能看到，且可由 ADB `am start-foreground-service` 启动。
- `com.sony.dtv.update`（`Update.apk`）的 `UpdateSessionManagerService` 虽然 exported=true，但 Binder 方法里有 `SignatureVerifier.hasValidSignature(Binder.getCallingUid())`；自签 helper / ADB 调用会被拒，不要走这条路。
- 本次 `systemupdate` 读 `/storage/emulated/0/...` metadata 时打印过 `Permission denied`（version 为空），系统 UID 的 `UpdateSessionManager` 仍成功接手并 apply；这意味着本次没有可靠证明 `isValidTarget` / 严格版本检查实际执行。
- `pre-device`：APAC 包是 `Valhalla_PAD`，国行是 `Valhalla_CHD`；`model_id` 字段 APAC `00004200`、国行 `00004600`。这些字段存在，但本次没有被拒绝。
- 系统设置里的“软件更新”菜单只做联网检查，不提供 USB 入口；不要在它提示“有可用更新”时点“更新电视软件”，那会把 CN 更新装上。
- 恢复出厂后会关闭网络 ADB；需要重新在“关于 → 版本”连点 7 次并打开网络调试。

## 给 AI 的提示词

见 [prompt.md](prompt.md)。

## 许可

文字内容：CC BY 4.0（见 LICENSE）。
