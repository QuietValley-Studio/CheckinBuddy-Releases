# CheckinBuddy 云端代签 · Cloud Auto Check-in for AI Platforms

CheckinBuddy 支持 **Windows 桌面客户端** 与 **Android 客户端**，用**软件账号**统一管理多个 AI 平台的多个 AI 账号：在客户端内置浏览器登录各平台网页版，登录状态加密上传云端，之后每天在云端自动签到，电脑关机也不影响，结果推送到微信。

**当前版本：1.2**（Windows 10 / 11 x64 安装版；Android 7.0+）

---

## 下载 Download

- **GitHub 最新版（Windows 安装包 + Android APK）：** https://github.com/QuietValley-Studio/CheckinBuddy-Releases/releases/latest
- **官网：** https://quietvalley.website/checkinbuddy/
- **应用详情与下载页（Windows + Android，含 SHA256 与安装说明）：** https://quietvalley.website/checkinbuddy/
- **Android 版 APK（官网直链）：** https://quietvalley.website/checkinbuddy/downloads/CheckinBuddy-Android-1.2.apk
- **购买使用期限 / 账号名额：** 打开 CheckinBuddy 客户端 → 「卡密 / 续费」页 → 「购买卡密」区域（网页版购买页已下线）
- **用户协议：** https://quietvalley.website/checkinbuddy/agreement.html
- **隐私政策：** https://quietvalley.website/checkinbuddy/privacy.html

### Windows 安装包

- 文件名：`CheckinBuddy-Setup-1.2.exe`
- 大小：23,331,831 字节
- SHA256：`c7eb22bb2abb84c3bd685b3b342fab30274ee5682654b7d31e318bfd66c3ac58`

下载后双击安装即可（安装时可自选目录，当前用户安装，无需管理员权限）。安装包未签名，如出现 SmartScreen 提示请选择「更多信息 → 仍要运行」。已安装用户可在客户端「检查更新」中自动升级。

### Android 安装包

- 文件名：`CheckinBuddy-Android-1.2.apk`
- 大小：3,513,920 字节
- SHA256：`5a9a225c456bcd759d2326bf02d1dc475479894e40ca42e60f5db9a7b8202cd3`
- 官网下载地址：https://quietvalley.website/checkinbuddy/downloads/CheckinBuddy-Android-1.2.apk
- GitHub Releases 同时提供 APK 资产（与官网为同一文件、同一 SHA256）

支持 Android 7.0 及以上系统。下载后按系统提示允许安装来自此来源的应用即可安装；首次启动会自动检查新版本。

> **版本说明**：当前发布版本为 **v1.2**（Windows 与 Android 双端版本号一致）。GitHub Releases 与官网落地页提供同一版本的安装包与同一 SHA256；Releases 仅保留当前最新版本，**请勿下载任何非官方页面提供的旧安装包。**

---

## 1.2 更新内容

- **官网首页改版**：首页改为应用卡片列表（目前展示 CheckinBuddy 卡片与简介，右侧「去下载」新页签进入应用详情页，底部「更多应用敬请期待」）。
- **应用详情页直接下载**：`https://quietvalley.website/checkinbuddy/` 直接提供 Windows 与 Android 下载按钮、版本号与两平台 SHA256，不再需要跳转独立下载页。
- **客户端更新可后台进行**：应用内检查更新并开始下载后，弹窗新增「缩小到后台」按钮，收起后会在右下角（手机端为底部页签上方）持续显示悬浮下载进度；点击悬浮条可重新打开更新详情，下载不阻塞继续使用其他功能。
- **站点与旧路径清理**：独立下载页 UI 下线（`/checkinbuddy/downloads/` 仅作安装包与 `android-version.json` 静态目录），管理端规范地址为 `/admin/`，清理 `/checkinbuddy/admin/`、`/downloads/`、`/agreement.html`、`/privacy.html` 等旧跳转；只保留首页、应用详情页、`/admin/`、用户协议与隐私政策。

---

## 功能 Features

- **支持以下平台（10 家）**：Trae、WorkBuddy / CodeBuddy、Qoder、MiniMax、豆包、WPS 灵犀、百度搭子 DuMate、讯飞 AStudio、天翼 AI TeleAgent、LobsterAI 有道龙虾（均支持剩余总额度 / 7 天内即将到期额度查询）；ZCode / 即梦 / 智谱清言等已下线平台不再支持。
- 每个平台默认 1 个 AI 账号；购买名额卡后**每个支持平台（含 Trae）各自可绑账号数 +1**（30 / 90 / 180 / 365 天，到期自动回落，超额账号转为「超名额暂停」而非删除）。**Trae 注意**：签到依赖本机 Trae CN 客户端设备号，同一台设备每天只能签到一次；多个 Trae 账号请分别在不同电脑/设备上绑定（Android 版暂不支持绑定 Trae）。
- 内置浏览器登录网页版抓取凭据，登录完成后点「读取并保存」即完成绑定（Trae 需本机安装并启动过一次 Trae CN 客户端以读取真实设备号；其余平台无需安装 AI 桌面客户端）。
- Trae / MiniMax 走**官方 OAuth 长效授权**（授权码 + PKCE / 设备码），拿到可续期的长期凭据，绑定后不必反复登录。
- **卡片直接显示当前绑定的平台账号名**（登录时自动取平台真实昵称），同平台多个账号一眼可辨；历史与状态按平台/账号隔离。
- 云端每天 **00:00 / 12:00 / 23:00（北京时间）** 自动签到，按用户错峰执行、同用户多账号间隔发起；支持窗口重试、账号级失效标记与两级熔断保护。
- 微信推送（PushPlus）在 3 个签到时段按用户汇总推送结果（成功账号只推一次，失败自动重试；超时/熔断等异常每日最多一次）。
- **账号额度查询**：各平台剩余额度与「7 天内到期额度」，直接在客户端卡片上查看。
- 平台卡片显示各账号最近一次签到结果与时间；签到历史（分页）、使用期限与名额记录逐笔可查、登录设备管理与远程下线。
- 白天 / 黑夜 / 按时间自动翻转主题；应用内图文使用说明。

---

## 说明 Notes

- 软件只上传各平台登录状态（cookie / token），不保存平台账号密码、聊天记录或本机文件；凭据经客户端与会话密钥双层加密后落库，可随时删除。
- **软件账号密码无法自助找回**，请妥善保管；忘记密码只能联系管理员重置。账号内已购权益绑定在该账号上，不支持转移。
- 使用期限以云端记录为准，到期即停止签到（无宽限期）；名额卡按各自有效期独立生效，到期只回落自己那一份。
- 部分平台可能认为自动签到不符合其用户规则，可能导致账号被限流、取消活动资格、冻结或封禁。请自行评估并承担相应风险。

问题反馈：请在客户端内使用「问题反馈」提交（未登录可在登录页「遇到问题？点问题反馈」提交）。

---

## 常见问题 FAQ

**Q：为什么更新后账号卡片名字不一样了？**
A：客户端会优先显示从平台读取到的真实账号昵称；取不到时退回平台默认名。重绑时会自动排除自身旧标签，不会再出现「豆包 (2)」这类自身重名账号。

**Q：Trae 为什么提示设备绑定失败或被拒（9074/9095）？**
A：Trae 依赖本机 Trae CN 客户端的设备号，请确认本机已安装并启动过 Trae CN 客户端；同一设备每天只能签到一次 Trae 账号（9095），多账号请在不同设备分别绑定。

**Q：更新时下载失败怎么办？**
A：客户端会优先从 GitHub Release 下载并经 SHA256 校验，失败时回退官网下载；两者与 `/v1/version` 的 SHA256 一致。若持续失败，请到下载页手动下载最新安装包覆盖安装。

**Q：Android 版在哪里下载？**
A：GitHub Releases 与官网落地页 https://quietvalley.website/checkinbuddy/ 均提供 `CheckinBuddy-Android-1.2.apk`。Android 端支持除 Trae 外的 9 家平台，登录方式与桌面端一致。