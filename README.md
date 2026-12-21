# ClaudeBuddy · Windows 独立时区

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)

<img src="src/desktop_timezone/assets/claudebuddy.png" alt="ClaudeBuddy 橙色像素小螃蟹" width="80" height="80">

让飞书、微信和 Windows 11 主屏任务栏分别显示不同时区。比如让飞书显示北京时间、微信显示东京时间，任务栏显示伦敦时间，同时保留电脑原来的系统时区。

[下载 Windows x64 版本](https://github.com/ifzc/ClaudeBuddy/releases/latest) · [验证记录](./docs/validation.md) · [实现原理](./docs/architecture.md)

> 实验性桌面工具。对飞书和微信的调整在应用进程内生效，任务栏使用独立显示层。下表列出已验证的版本和界面，其他功能及客户端升级后的表现请单独确认。

## 第一次使用

1. 在 Releases 下载 Windows x64 的 ZIP 包，完整解压到可写目录，运行 `ClaudeBuddy.exe`。发布包未签名，下载页提供 `SHA256SUMS.txt` 供核对。
2. 只想看另一个时区的时间时，打开「任务栏时钟」，选择时区并点击「应用任务栏时区」。这个功能可以独立使用。
3. 需要调整聊天时间时，先从对应应用的托盘菜单完全退出，再在 ClaudeBuddy 中选择「飞书」或「微信」、设置时区并启动。已经运行的应用会沿用当前会话的时区。

## 如何切换或恢复

| 想做什么 | 操作 |
| --- | --- |
| 切换聊天应用的时区 | 完全退出该应用，选好新时区后从 ClaudeBuddy 重新启动 |
| 恢复聊天应用原来的时间 | 完全退出该应用，改用原来的快捷方式启动 |
| 恢复 Windows 时钟 | 在「任务栏时钟」中点击「关闭独立时钟」 |
| 退出 ClaudeBuddy | 退出受管理的应用并关闭独立时钟，再关闭设置窗口 |

还有受管理的应用或时钟时，关闭设置窗口会收起到托盘。点击托盘图标可重新打开设置。托盘不可用时，窗口会最小化到任务栏。若工具意外退出，请完全退出受影响的应用后再通过原快捷方式启动。

## 功能与范围

| 应用 | 已验证范围 | 覆盖的进程 |
| --- | --- | --- |
| 飞书 8.2.0.73 | 聊天列表时间、日历 GMT+8 显示 | 主进程、界面 renderer |
| 微信 4.1.7.59（`Weixin.exe`） | 聊天列表时间 | 聊天主进程 |
| Windows 11 主屏任务栏时钟 | 时间与日期、实时切换时区、鼠标点击穿透 | 工具自己的显示窗口，未注入 Explorer |

- 飞书、微信、任务栏时钟可以选择不同的时区，分别启用和关闭。
- 点击主界面右上角的 GitHub 图标按钮，在默认浏览器中打开项目仓库。
- 可选北京、东京、亚利桑那、纽约、洛杉矶、伦敦、UTC；按 Windows 时区规则处理夏令时。
- 配置自动保存；不修改系统时区、注册表或应用安装文件，不改变 UTC 时间戳。
- 不开放网络调试端口，不收集或上传聊天内容、登录凭据。

微信小程序、内置网页、OCR、音视频和辅助进程，以及飞书后台、GPU、utility 进程不在覆盖范围。旧版 `WeChat.exe` 暂不支持。实际消息发送、日程创建、提醒与音视频行为未全面验证，应用升级后也需要重新验证。

## 任务栏时钟

- 在主屏原时钟位置显示 24 小时时间和月日。取消「显示日期」可只保留时间，再次应用时区即可切换显示。
- 鼠标点击穿透到原时钟，展开的日历、通知和文件时间保持原样。显示层采用深色或浅色背景。
- 启用状态会保存，下次启动工具时自动恢复。工具不会添加 Windows 开机启动项。
- 已验证 Windows 11 26H2（26300.9711）主屏布局。任务栏重建后会重新定位，全屏窗口覆盖时钟时隐藏。布局识别失败时会提示错误，暂不支持副屏时钟。

## 从源码运行

需要 **Windows x64、Python 3.12 或更新版本**。以下命令在仓库根目录执行：

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e ".[dev,build]"
.\.venv\Scripts\python.exe -m desktop_timezone
```

也可运行虚拟环境中的 `claudebuddy.exe`。加 `--weixin` 或 `--taskbar` 可默认显示对应标签页。旧的 `desktop-timezone` 命令保留为兼容入口。

## 配置

源码运行时，`config.json` 保存在当前工作目录；独立 EXE 运行时保存在 EXE 旁边。首次运行使用北京时间，不需要先复制示例。

```json
{
  "apps": {
    "feishu": { "timeZone": "Asia/Shanghai" },
    "weixin": { "timeZone": "America/Phoenix" }
  },
  "taskbar": { "timeZone": "Asia/Shanghai", "enabled": false, "showDate": true }
}
```

默认查找常见安装位置。自定义路径可在对应应用项中添加 `"executable": "D:\\Applications\\Weixin\\Weixin.exe"`。配置示例在 [examples/config.json](examples/config.json)；用户运行配置被 Git 忽略。

## 测试与构建

```powershell
.\.venv\Scripts\python.exe -m ruff check .
.\.venv\Scripts\python.exe -m ruff format --check .
.\.venv\Scripts\python.exe -m unittest discover -s tests -p "test_*.py" -v
.\.venv\Scripts\python.exe tests/integration/selftest.py
.\.venv\Scripts\python.exe tests/integration/window_lifecycle.py
.\scripts\build.ps1 -Python .\.venv\Scripts\python.exe
```

默认构建输出位于 `dist/`。原生测试只创建并操作自己的 Python 测试进程，不启动或重启已安装的飞书、微信。它验证真实 Windows API 的时区转换、冬夏令时、UTC 不变、释放后恢复及双控制器隔离。GitHub Actions 在 Windows 上执行检查、测试和构建。

任务栏实际显示测试需在有可见 Windows 11 主屏任务栏的桌面手动运行 `python tests/integration/taskbar_lifecycle.py`，会短暂覆盖任务栏时钟并自动移除，验证点击穿透、收起到托盘、实时切换和关闭。此项不在无交互桌面的 CI 中运行；跨日及夏令时转换由普通单元测试覆盖。

也可以从 [Windows 构建记录](https://github.com/ifzc/ClaudeBuddy/actions/workflows/windows.yml) 下载成功构建的 `ClaudeBuddy-windows-x64` 测试产物。下载可能需要登录 GitHub。

## 结构

```text
src/desktop_timezone/
  app.py                 界面与应用生命周期
  configuration.py       配置校验和保存
  profiles.py            应用范围、路径和时区映射
  tray.py                Windows 系统托盘与设置窗口恢复
  taskbar_clock.py        主屏时钟定位、独立时间转换和点击穿透显示层
  native_timezone.py     原生进程控制与 Frida 会话
  agent.js               Windows / ICU 时区接口覆盖
tests/                   配置和进程范围测试
tests/integration/       真实 Windows API 测试
scripts/                 独立 EXE 构建入口
docs/                    实现原理与验证边界
```

更多说明见 [实现原理](docs/architecture.md) 和 [验证记录](docs/validation.md)。

图标资源位于 [assets](./src/desktop_timezone/assets)，可通过 `python scripts/generate_icon.py` 重新生成。

## 反馈兼容性问题

请说明 Windows 版本、ClaudeBuddy 版本、受影响的客户端版本、目标时区和实际显示时间。任务栏问题请注明屏幕数量及缩放比例。截图前请遮挡聊天内容、联系人和账号信息。

## 许可证

本项目代码使用 [MIT License](LICENSE)。Frida 等依赖保留各自许可证，详见 [第三方声明](THIRD_PARTY_NOTICES.md)。本项目不包含飞书或微信程序，也不与其厂商关联。
