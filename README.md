# 图片扫描Pro · 更新仓库

这个仓库只干一件事：给安卓版「图片扫描Pro」提供更新清单。App 每次打开会读 `update.json`（先后试 jsDelivr 和 raw.githubusercontent），发现 `versionCode` 比手机上装的大，就弹出更新提示。

## update.json 字段

| 字段 | 说明 |
| --- | --- |
| `versionCode` | 整数，必须比旧版大（9、10、11…） |
| `versionName` | 显示给用户看的版本号，如 `1.9` |
| `url` | 安装包直链；也可以改用 `parts` 数组分段下载 |
| `encoding` | 安装包是 base64 文本时写 `base64`，直链 apk 就不写 |
| `size` | 安装包字节数，仅作记录 |
| `notes` | 更新说明，直接显示在提示框里 |

## 发一个新版本

1. 把新的 apk 传到一个能直链下载的地方，拿到 URL。
2. 改 `update.json`：`versionCode` +1，`versionName` 改成新版本号，`url` 换成新链接，`notes` 写这次改了什么。
3. 保存提交。用户下次打开 App 就会看到「发现新版本」。

## 注意

- 新版必须用同一个签名（`签名密钥-scanpro.jks`，alias `scanpro`），否则手机拒绝覆盖安装。
- App 侧读取顺序：`https://fastly.jsdelivr.net/gh/cxcc012/scanpro-update@main/update.json` → `https://raw.githubusercontent.com/cxcc012/scanpro-update/main/update.json`，两个都连不上就当没更新，不打扰用户。
