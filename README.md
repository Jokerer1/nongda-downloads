# 农大校园 下载节点

本仓库用于分发「农大校园」Android 客户端（个人制作，非官方，与湖南农业大学官方无关）。

- 最新版本：1.7.49（96）
- ABI：arm64-v8a · Android 7.0+（minSdk 24）
- 下载页：https://fufubot.xyz/dl/nongda/
- 自建镜像直链：https://fufubot.xyz/nongda/download/nongda-campus-1.7.49-arm64.apk
- GitHub 直链：https://github.com/Jokerer1/nongda-downloads/releases/download/v1.7.49/nongda-campus-1.7.49-arm64.apk
- SHA-256：79fd482cf3ed8b04659460042765aaa881eaafe5b0f4194af48fc2405af6e3af
- 官网：https://fufubot.xyz/
- 隐私说明：https://fufubot.xyz/privacy/
- 反馈 QQ 群：1106099478

## 发布新版本

1. 构建 arm64-v8a APK，记录 SHA-256 与大小。
2. 新建 GitHub Release（tag 用版本号），上传资产 `nongda-campus-<version>-arm64.apk`。
3. 用发布脚本上传自建镜像并更新 `/nongda/api/version` 接口（版本、大小、SHA-256、更新说明、下载地址）；下载页与官网从接口动态回填，无需手改静态页。