# CheckinBuddy 云端代签 · Cloud Auto Check-in for AI Platforms

CheckinBuddy 支持 **Windows 桌面客户端** 与 **Android 客户端**，用**软件账号**统一管理多个 AI 平台的多个 AI 账号：在客户端内置浏览器登录各平台网页版，登录状态加密上传云端，之后每天在云端自动签到，电脑关机也不影响，结果推送到微信。

**当前版本：1.0**（Windows 10 / 11 x64 安装版；Android 7.0+）

---

## 下载 Download

- **GitHub 最新版（Windows 安装包 + Android APK）：** https://github.com/QuietValley-Studio/CheckinBuddy-Releases/releases/latest
- **官网（项目主页）：** https://quietvalley.website/checkinbuddy/
- **Android 版 APK（GitHub Release 资产）：** https://github.com/QuietValley-Studio/CheckinBuddy-Releases/releases/download/v1.0/CheckinBuddy-Android-1.0.apk
- **Windows 安装包（GitHub Release 资产）：** https://github.com/QuietValley-Studio/CheckinBuddy-Releases/releases/download/v1.0/CheckinBuddy-Setup-1.0.exe
- **购买使用期限 / 账号名额：** 打开 CheckinBuddy 客户端 → 「卡密 / 续费」页 → 「购买卡密」区域（网页版购买页已下线）
- **用户协议：** https://quietvalley.website/checkinbuddy/agreement.html
- **隐私政策：** https://quietvalley.website/checkinbuddy/privacy.html

> **下载渠道说明**：客户端应用内更新与官网下载页统一走官网下载；GitHub 公开下载页（本仓库 Releases）保持 GitHub 资产下载。两边提供同一版本、同一 SHA256 的安装包。

### Windows 安装包

- 文件名：`CheckinBuddy-Setup-1.0.exe`
- 大小：23,388,265 字节
- SHA256：`10af39ed2dda8b17262c972eb931f7c754b6c25ff86286989b993d417c0ed1bd`

下载后双击安装即可（安装时可自选目录，当前用户安装，无需管理员权限）。安装包未签名，如出现 SmartScreen 提示请选择「更多信息 → 仍要运行」。已安装用户可在客户端「检查更新」中自动升级（从官网下载并经 SHA256 校验）。

### Android 安装包

- 文件名：`CheckinBuddy-Android-1.0.apk`
- 大小：3,571,264 字节
- SHA256：`4576fcc955c71b6b8ffec05c7c79e623f6de4c2124f1a3a5e8c1fa6b57e7a406`
- GitHub Release 下载地址：https://github.com/QuietValley-Studio/CheckinBuddy-Releases/releases/download/v1.0/CheckinBuddy-Android-1.0.apk

支持 Android 7.0 及以上系统。下载后按系统提示允许安装来自此来源的应用即可安装；首次启动会自动检查新版本。

> **版本说明**：当前发布版本为 **v1.0**（Windows 与 Android 双端版本号一致，Android versionCode 18）。GitHub Releases 与官网落地页提供同一版本的安装包与同一 SHA256；Releases 仅保留当前最新版本，**请勿下载任何非官方页面提供的旧安装包。**

---

## 1.0 更新内容（下载渠道统一定版）

- **下载渠道统一官网**：Windows 应用内更新、Android 应用内更新、官网落地页等所有应用下载入口统一走官网下载（`quietvalley.website`）；仅 GitHub 公开下载页保持 GitHub 资产下载。
- **更新器与下载校验加固**：双端更新地址白名单与后台发布地址校验均收紧为仅允许官网域名，防止发布地址被改为第三方渠道；保留 SHA256 强制校验。
- **版本定版**：Windows / Android 双端版本号统一为 `1.0`（Android versionCode 18，可覆盖此前 1.0 / 1.0.1 测试包）。

## 1.0 首发版更新内容

- **双端统一首发版 1.0**：Windows 与 Android 客户端统一版本号为 1.0，整合此前全部功能与体验改进。
- **签到与风控**：每天 07:00 / 14:00 / 23:00（北京时间）三个时段自动签到，错峰随机执行、请求频率控制；平台明确返回风控或设备限制时该账号自动暂停 24 小时且不反复重试。
- **界面与体验**：官网首页精简为应用卡片列表，应用详情与双端下载统一到 https://quietvalley.website/checkinbuddy/ ；客户端应用内更新下载支持「缩小到后台」并悬浮显示实时进度；登录/注册页、使用说明与官网统一为正向的「账号安全与风控保障」说明，保留真实平台规则风险与免责声明。

---

## 功能 Features

- **支持以下平台（10 家）**：Trae、WorkBuddy / CodeBuddy、Qoder、MiniMax、豆包、WPS 灵犀、百度搭子 DuMate、讯飞 AStudio、天翼 AI TeleAgent、LobsterAI 有道龙虾（均支持剩余总额度 / 7 天内即将到期额度查询）；ZCode / 即梦 / 智谱清言等已下线平台不再支持。
- 每个平台默认 1 个 AI 账号；购买名额卡后**每个支持平台（含 Trae）各自可绑账号数 +1**（30 / 90 / 180 / 365 天，到期自动回落，超额账号转为「超名额暂停」而非删除）。**Trae 注意**：签到依赖本机 Trae CN 客户端设备号，同一台设备每天只能签到一次；多个 Trae 账号请分别在不同电脑/设备上绑定（Android 版暂不支持绑定 Trae）。
- 内置浏览器登录网页版抓取凭据，登录完成后点「读取并保存」即完成绑定（Trae 需本机安装并启动过一次 Trae CN 客户端以读取真实设备号；其余平台无需安装 AI 桌面客户端）。
- Trae / MiniMax 走**官方 OAuth 长效授权**（授权码 + PKCE / 设备码），拿到可续期的长期凭据，绑定后不必反复登录。
- **卡片直接显示当前绑定的平台账号名**（登录时自动取平台真实昵称），同平台多个账号一眼可辨；历史与状态按平台/账号隔离。
- 云端每天 **07:00 / 14:00 / 23:00（北京时间）** 三个时段自动签到，按时段内随机延后错峰执行、同用户多账号间隔发起；支持账号级失效标记与两级熔断保护。平台明确返回风控或设备限制时，该账号自动暂停 24 小时（期间不再重试，重新登录可解除）。
- 微信推送（PushPlus）在 3 个签到时段按用户汇总推送结果（成功账号只推一次，失败自动重试；超时/熔断等异常每日最多一次）。
- **账号额度查询**：各平台剩余额度与「7 天内到期额度」，直接在客户端卡片上查看。
- 平台卡片显示各账号最近一次签到结果与时间；签到历史（分页）、使用期限与名额记录逐笔可查、登录设备管理与远程下线。
- 白天 / 黑夜 / 按时间自动翻转主题；应用内图文使用说明。

---

## 说明 Notes

- 软件只上传各平台登录状态（cookie / token），不保存平台账号密码、聊天记录或本机文件；凭据经客户端与会话密钥双层加密后落库，可随时删除。
- **软件账号密码无法自助找回**，请妥善保管；忘记密码只能联系管理员重置。账号内已购权益绑定在该账号上，不支持转移。
- 使用期限以云端记录为准，到期即停止签到（无宽限期）；名额卡按各自有效期独立生效，到期只回落自己那一份。
- **账号安全与风控说明**：本软件仅在你授权下代你执行每日签到，已采取错峰随机执行、请求频率控制、平台风控信号自动止损（暂停该账号 24 小时且不反复重试）等保护措施；部分 AI 平台对自动化签到的规则并不一致，仍存在被限流、取消活动资格、冻结或封禁的可能，建议优先使用次要账号，是否使用及由此产生的后果由你自行评估并承担。

问题反馈：请在客户端内使用「问题反馈」提交（未登录可在登录页「遇到问题？点问题反馈」提交）。

---

## 常见问题 FAQ

**Q：为什么更新后账号卡片名字不一样了？**
A：客户端会优先显示从平台读取到的真实账号昵称；取不到时退回平台默认名。重绑时会自动排除自身旧标签，不会再出现「豆包 (2)」这类自身重名账号。

**Q：Trae 为什么提示设备绑定失败或被拒（9074/9095）？**
A：Trae 依赖本机 Trae CN 客户端的设备号，请确认本机已安装并启动过 Trae CN 客户端；同一设备每天只能签到一次 Trae 账号（9095），多账号请在不同设备分别绑定。

**Q：更新时下载失败怎么办？**
A：客户端会从官网返回的地址下载并经 SHA256 校验；GitHub Release 页面保持 GitHub 资产下载，两者与 `/v1/version` 的 SHA256 一致。若持续失败，请到官网下载页或 GitHub Releases 手动下载最新安装包覆盖安装。

**Q：Android 版在哪里下载？**
A：GitHub Releases 与官网落地页 https://quietvalley.website/checkinbuddy/ 均提供 `CheckinBuddy-Android-1.0.apk`（Android 端应用内更新统一走官网）。Android 端支持除 Trae 外的 9 家平台，登录方式与桌面端一致。