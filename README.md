<picture>
  <source media="(max-width: 600px)" srcset="./assets/compact.png">
  <img src="./assets/workbench.png" width="100%" alt="dengfhqqq · 设备实测、自托管与日常脚本。一只小猫趴在迷你电脑上打盹。">
</picture>

我喜欢折腾家里的设备，常借助 AI 做些小工具。遇到难排查的问题，也会把解决过程记在这里。

### <img src="./assets/devices.png" alt="" width="25" height="25" align="absmiddle"> 设备实测

**[极米 NEW Z6X · Root 与桌面实测](https://github.com/dengfhqqq/dengfhqqq/tree/main/notes/new-z6x)**　[应用下载与出处](https://github.com/dengfhqqq/dengfhqqq/tree/main/notes/new-z6x/tools)<br>重新开机后，Root 权限还在。系统默认桌面变回了极米，但主页键仍然回到 Aerial。

**[极米 NEW Z6X · 无线 ADB 助手](https://github.com/dengfhqqq/xgimi-new-z6x-adb-helper)**　[下载 APK](https://github.com/dengfhqqq/xgimi-new-z6x-adb-helper/releases/latest) · [使用说明](https://github.com/dengfhqqq/xgimi-new-z6x-adb-helper/blob/main/docs/USAGE.md)<br>用投影仪遥控器查看无线 ADB 状态、启停服务、备份配置。仅适配特定的 Android 8 固件。

**[Mac mini M4 恢复手记](https://github.com/dengfhqqq/mac-mini-m4-dfu-restore-fedora)**　[排错速查](https://github.com/dengfhqqq/mac-mini-m4-dfu-restore-fedora#5-问题总表) · [操作步骤](https://github.com/dengfhqqq/mac-mini-m4-dfu-restore-fedora#8-可复用步骤sop)<br>没有第二台 Mac，我用 Fedora 笔记本做了两次 DFU 恢复。一次卡在传输途中，换根数据线就好了。

### <img src="./assets/server.png" alt="" width="25" height="25" align="absmiddle"> 自托管与 AI

- **[OpenClaw 部署笔记](https://github.com/dengfhqqq/openclaw-daily)** · 在 NAS 上部署，配置多用户隔离与定时任务。附 [20 条命令清单](https://github.com/dengfhqqq/openclaw-daily/blob/main/diary/2026-04-13-openclaw-official-quick-checklist.md)。
- **[gcli2api-fix](https://github.com/dengfhqqq/gcli2api-fix)** · 为 Gemini CLI 提供兼容 OpenAI 和 Gemini 的 API。Fork 自 [VeroFess](https://github.com/VeroFess/gcli2api-fix)。

### <img src="./assets/prompt.png" alt="" width="25" height="25" align="absmiddle"> 日常脚本

- **[联通余量查询](https://github.com/dengfhqqq/ChinaUnicomMonitor)** · 在青龙面板查询话费和剩余流量，基于已有脚本用 Python 重写。
- **[电信套餐监控](https://github.com/dengfhqqq/ChinaTelecomMonitor)** · Fork 自 [Cp0204](https://github.com/Cp0204/ChinaTelecomMonitor)，增加多账号支持，单独保存每个号码的登录状态。
- **[Loon 订阅](https://github.com/dengfhqqq/scripts)** · 自用的 iOS 脚本、插件和配置文件。
