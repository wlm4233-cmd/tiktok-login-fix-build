# TikTok Login Fix Build (Personal Minimalist Build)

> **版权与来源声明 / Attribution & Disclaimer**
>
> - 本仓库**仅为基于上游开源补丁与官方原版 APK 的个人最小化构建存档与 Release 分发**，**并非原创补丁项目，不声明对原版应用或任何上游补丁代码的著作权**。
> - **原版应用**：TikTok (`com.zhiliaoapp.musically`) 版权归 **TikTok Pte. Ltd. / ByteDance** 所有。
> - **补丁来源（GPLv3）**：[SysAdminDoc/HushFeed](https://github.com/SysAdminDoc/HushFeed) (`v0.87.0`)
> - **构建工具**：[MorpheApp/morphe-desktop](https://github.com/MorpheApp/morphe-desktop) (`v2.7.0`)
> - **问题分析参考**：[thelok1s/tiktok-rv](https://github.com/thelok1s/tiktok-rv)
> - 本仓库遵循上游补丁的 **GNU General Public License v3.0 (GPLv3)** 协议（见 [`LICENSE`](./LICENSE)）。所有修改均可基于公开源码与官方原版 APK 完整复现。

---

## 为什么做这个构建？

在使用部分自动化构建版 TikTok（如 `tiktok-rv v2026.12.01 / 48.0.4`）时，虽然联网与视频播放正常，但正常登录入口会出现 **“无法授权，请重试”** 或登录异常，原因在于：
1. 启用了 `Disable login requirement`（免登录补丁），其上游文档已明确说明会破坏常规登录按钮；
2. 构建中未启用 `Fix Google login`，重签名后原生 Google Play Services 校验签名失败；
3. 重签名 APK 无法通过 Android Credential Manager 的 Passkey 校验。

本构建采用**最小化修改方案**，基于官方原版 **TikTok 48.1.3** 重新构建，**移除免登录补丁**，仅打入解决**联网、正常登录、评论回复与英文评论翻译**所必需的 7 个开源补丁，其余 154 个无关补丁全部禁用，私信与核心播放保留原版实现。

---

## 当前版本信息 (`v48.1.3-login-fix`)

- **安装包下载**：请前往本仓库右侧 **[Releases](../../releases/latest)** 下载 `TikTok-Login-Fix.apk`
- **目标包名**：`com.zhiliaoapp.musically`（TikTok 国际版）
- **基础版本**：`48.1.3`（`versionCode: 2024801030`，`minSdk: 23`）
- **原版 APK 官方 SHA-256 核验**：`4836d67b9e7debea0fe4e760fbbb17e49059311eec3578ad05cb1984dd064a10`（与 HushFeed 官方基准完全一致）
- **产物架构**：纯 **ARM64 (`arm64-v8a`)**（已剥离未使用的 32 位 `armeabi-v7a` 库，可直接安装，无需额外安装补丁工具）
- **产物大小**：`377,096,683` 字节（约 `359.63 MB`）
- **产物 SHA-256**：`0eb24dedccc0e203f87f0b5397fd602eaa9f55609055f295c2e9fba913a615cd`（详见 [`SHA256.txt`](./SHA256.txt)）

---

## 实际应用的 7 个上游补丁（来自 HushFeed `v0.87.0`）

使用 `morphe-desktop v2.7.0` 的 `--exclusive` 排他模式构建，**仅启用以下 7 项**：

| 补丁名称 | 预设参数 | 作用 |
|---|---|---|
| `Fix Google login` | 默认生效 | 回退到官方 Web OAuth 流程，修复重签名后的 Google 登录授权 |
| `Skip passkey sign-in` | 默认开启 | 跳过不兼容重签名 APK 的 Passkey 检测，保障邮箱/密码/验证码正常登录 |
| `SIM spoof` | `simspoof=true`（默认 `US / 310260 / T-Mobile`） | 开箱直接联网（注意：TikTok 已退出香港，SIM 地区请勿设为 `HK`；代理链路可保持香港不变） |
| `Comment send fix` | 默认生效 | 修复客户端偶发静默丢弃评论/回复的问题 |
| `Comment publish diagnostics` | 必需依赖 | `Comment send fix` 的依赖项 |
| `Translate comments` | `comment_batch_translation=true`、`comment_translate_button=true`、`show_translation_settings=true` | 调用 TikTok 官方内置翻译器自动翻译外语评论（不走第三方服务器；私信翻译保持关闭） |
| `Settings` | 必需依赖 | 在“设置与隐私”顶部提供 Hushfeed 开关入口 |

- **明确排除**：`Disable login requirement`、`Hide CAPTCHA popups` / `Hide the risk control CAPTCHA`、所有私信改动、去广告/下载/界面美化等无关补丁。
- 详细说明见 [`补丁及版本说明.md`](./补丁及版本说明.md)，完整二进制与源码安全复查见 [`安全检查报告.md`](./安全检查报告.md)。

---

## 透明复现命令

任何人均可使用官方原版 `TikTok 48.1.3`（SHA-256 `4836d67b...4a10`）、`SysAdminDoc/HushFeed` `v0.87.0`（`patches-0.87.0.mpp`）与 `MorpheApp/morphe-desktop` `v2.7.0` 自行复现本构建：

```bash
java -Xmx4g -jar morphe-desktop-2.7.0-all.jar patch \
  --exclusive \
  --striplibs=arm64-v8a \
  -o TikTok-Login-Fix.apk \
  -p patches-0.87.0.mpp \
  -e "Fix Google login" \
  -e "Skip passkey sign-in" \
  -e "Settings" \
  -e "SIM spoof" -Osimspoof=true \
  -e "Comment publish diagnostics" \
  -e "Comment send fix" \
  -e "Translate comments" -Ocomment_batch_translation=true -Ocomment_translate_button=true -Oshow_translation_settings=true \
  tiktok-48.1.3-stock.apk
```

> **安全说明**：本仓库不包含任何签名私钥（`.keystore`）、账号凭据或敏感信息；全包 295 个 `arm64-v8a` 原生 `.so` 库 0 修改，新增权限 0 项。
