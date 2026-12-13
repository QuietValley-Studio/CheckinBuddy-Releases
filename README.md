# CheckinBuddy 云端代签 · Cloud Auto Check-in for AI Platforms

CheckinBuddy 是一个 Windows 安装版桌面客户端，用**软件账号**统一管理多家 AI 平台的多个 AI 账号：在客户端内置浏览器登录各平台网页版，登录状态加密上传云端，之后每天由云端自动签到，电脑关机也不影响，结果推送到微信。

**当前版本：1.1.0**（Windows 10 / 11 x64，安装版）

---

## 下载 Download

- **GitHub 最新版：** https://github.com/QuietValley-Studio/CheckinBuddy-Releases/releases/latest
- **官网：** https://quietvalley.website/checkinbuddy/
- **下载页（含 SHA256 与安装说明）：** https://quietvalley.website/checkinbuddy/downloads/
- **购买使用期限 / 账号名额：** https://quietvalley.website/checkinbuddy/shop/

**1.1.0 安装包：** `CheckinBuddy-Setup-1.1.0.exe`

**SHA256：** `1bf83ad8585f74693b663acdb021904cbc9b82a0fd3df572da55e2da15a381aa`

下载后双击安装即可（安装时可自行选择目录，当前用户安装，无需管理员权限）。安装包未签名，如出现 SmartScreen 提示请选择「更多信息 → 仍要运行」。已安装用户可在客户端「检查更新」中自动升级。

---

## 功能 Features

- **支持以下平台**：豆包、Trae、WorkBuddy / CodeBuddy、Qoder、MiniMax、WPS 灵犀、即梦 AI、ZCode、百度搭子 DuMate
- 每个平台默认 1 个 AI 账号；购买名额卡后**所有支持平台同步扩容**（30 / 90 / 180 / 365 天，到期自动回落，超额账号转为「超名额暂停」而非删除）
- 内置浏览器登录网页版抓取凭据，**无需安装任何 AI 桌面客户端**；登录完成后点「读取并保存」即完成绑定
- Trae / MiniMax 走**官方 OAuth 长效授权**（授权码 + PKCE / 设备码），拿到可续期的长期凭据，绑定后不必反复登录
- **卡片直接显示当前绑定的平台账号名**（登录时自动取平台真实昵称），同平台多个账号一眼可辨
- 云端每天 **00:00 / 12:00 / 23:00（北京时间）**自动签到，按用户错峰执行、同用户多账号间隔发起；支持窗口重试、账号级失效标记与两级熔断保护
- 微信推送（PushPlus）每天汇总签到结果
- **账号额度查询**：各平台剩余额度与「7 天内到期额度」，直接在客户端卡片上查看
- 签到历史（分页）、使用期限与名额记录逐笔可查、登录设备管理与远程下线
- 白天 / 黑夜 / 按时间自动翻转主题；应用内图文使用说明

---

## 说明 Notes

- 软件只上传各平台登录状态（cookie / token），不保存平台账号密码、聊天记录或本机文件；凭据经客户端与会话密钥双层加密后落库，可随时删除。
- **软件账号密码无法自助找回**，请妥善保管；忘记密码只能联系管理员重置。账号内已购权益绑定在该账号上，不支持转移。
- 使用期限以云端记录为准，到期即停止签到（无宽限期）；名额卡按各自有效期独立生效，到期只回落自己那一份。
- 部分平台可能认为自动签到不符合其用户规则，可能导致账号被限流、取消活动资格、冻结或封禁。请自行评估并承担相应风险。

问题反馈：quiet_valley@yeah.net
