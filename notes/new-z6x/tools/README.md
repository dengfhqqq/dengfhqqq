# NEW Z6X · 实测工具与出处

[← 返回实测记录](../)　·　2026-12-11 实测，2026-12-12 复核文件

下面两个下载链接直达**原作者发布的 APK**，版本固定为这次实测所用的版本。它们分别是文件管理器和桌面，都不是 Root 工具。

| 应用 | 下载实测版 | 作者与版本说明 |
| :--- | :--- | :--- |
| Material Files · 文件管理 | [1.7.4 · fdroid 构建](https://github.com/zhanghai/MaterialFiles/releases/download/v1.7.4/app-release-fdroid.apk) | [zhanghai / MaterialFiles](https://github.com/zhanghai/MaterialFiles/releases/tag/v1.7.4) |
| Aerial · 桌面与屏保 | [2.28 · 标准版](https://github.com/pengchujin/aerial-tv/releases/download/v2.28/aerial-standard.apk) | [pengchujin / aerial-tv](https://github.com/pengchujin/aerial-tv/releases/tag/v2.28) |

## 核对下载的文件

我读取了两个安装包的包名、版本和文件大小，重新从上面的发布地址下载后逐一比对，SHA-256 均与实测留存文件一致。

| 原始文件名 | 包名 | 字节数 |
| :--- | :--- | ---: |
| `app-release-fdroid.apk` | `me.zhanghai.android.files` | 9,751,305 |
| `aerial-standard.apk` | `app.orchard.tv` | 3,263,444 |

- **用浏览器**：打开[离线校验页的源文件](./check-apks.html)，点右上角的 **Download raw file**，再双击下载好的 HTML。选择 APK 即可比对，文件不会上传，改过文件名也可以检查。
- **用命令行**：把 [SHA256SUMS](./SHA256SUMS) 和两个原名 APK 放在同一目录，macOS 运行 `shasum -a 256 -c SHA256SUMS`，Linux 运行 `sha256sum -c SHA256SUMS`。

校验一致只说明文件和这次测试用的版本相同，不代表适用于所有设备，也不是安全审计。

## 固件和论坛资料

**极米官方全量固件**：在[极米 NEW Z6X 型号页](https://shop.xgimi.com/host_list/91?name=NEW%20Z6X)核对机型。[官方版本记录](https://xgimi-mall-gateway.xgimi.com/mall/firmware/hostEdition/91)中，`V12.15.180` 对应 `XGIMI_IRONMAN_XH25L.bin`。下面是我对实测文件计算的值，不是厂商签名。

```text
大小     2,672,910,368 字节
SHA-256  a943ae895e1da8448c5d5da9cbec6251c737190eaafd4e1626eebb5809fdb365
```

**论坛参考**：[ZNDS · zerde · 极米New Z6X系统root精简及反root](https://www.znds.com/tv-1245697-1-1.html)。这是我参考的付费主题，不是上面两个 APK 的来源。这里只列公开入口，不提供固件、增量包、个人调试配置或论坛受限附件。
