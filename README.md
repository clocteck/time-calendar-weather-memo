# Assistant

面向 Cubic 320×240 设备的桌面信息助手，在一屏内显示本地时间、农历、实时天气、月历和三条备忘录。

由群友🥶开发。当前 App 版本为 `1.0.7`。

`1.0.7` 在首次运行且 `memos.json` 不存在时自动创建三条空备忘录，便于小智 MCP 直接联动。

`1.0.6` 增加蓝牙手柄退出：按 `SELECT` 或 `HOME` 返回 Launcher。

设备资料：[HoloCubic 平台介绍](https://clocteck.com/pages/holocubic) · [ClocTeck 官网](https://clocteck.com/)

## 目录结构

```text
time-calendar-weather-memo/
├─ package/              # 可直接部署到设备的运行包
│  ├─ app.info
│  ├─ main.lua
│  ├─ main.png
│  ├─ info.html          # Launcher 中显示的双语介绍页
│  ├─ assets/icons/set2/ # 本地天气图标
│  └─ font/              # 本地 LVGL 字体
└─ src/                  # 开发说明
```

## 部署

将 `package/` 中的内容复制到设备的 `/sd/apps/time-calendar-weather-memo/`，不要复制 `package` 目录本身。入口文件和全部运行素材均已包含在包内。

运行时会从当前 App 的入口路径自动解析安装目录，因此字体、天气图标、备忘录和 WebUI 路由不会再依赖硬编码的文件夹名称。

## 配置

应用读取 `/sd/apps/settings.json`：

- `weather_address`（兼容 `weatherAddress`、`weather_city`、`city_name`、`city`）：天气位置或城市 ID。
- `timezone`：POSIX 时区字符串，默认 `CST-8`。支持带夏令时规则的写法，例如 `EST5EDT,M3.2.0/2,M11.1.0/2`；运行时会在 `time.getlocal()` 前应用该时区，使 DST 切换生效。

备忘录保存在当前 App 目录的 `memos.json`，也可通过应用 WebUI 修改。应用运行时会监听
以当前 App ID 命名的 IPC endpoint；收到 `memos.reload` 后重新读取文件并立即刷新界面。
旧固件没有 IPC 时仍可正常运行，外部写入的备忘录会在下次进入应用时显示。
首次运行且文件不存在时会自动创建 `{ "memos": ["", "", ""] }`。

## 素材

- 应用图标：`package/main.png`
- 天气图标：`package/assets/icons/set2/`
- 字体：`package/font/`

天气图标集的授权文件与字体授权说明均随素材保留在对应目录中。

## 开源协议

GPL-3.0，详见 `LICENSE`。
