# WinTimeMaster

Windows 电脑自律锁机工具 —— 定时锁定电脑，强制休息，帮你管理时间。

## 简介

WinTimeMaster 是一款基于 Qt6 的 Windows 桌面应用，通过设定时间规则来自动锁定电脑，适用于需要强制时间管理、防止沉迷、保护未成年人等场景。锁屏期间会屏蔽键盘鼠标输入、禁用任务管理器，有效阻断使用。

## 功能特性

- **时间规则** — 支持一次性/每天/每周自定义重复的锁机时间段，灵活配置
- **锁屏界面** — 全屏锁屏，支持纯色/透明/自定义图片/视频背景，可自定义提示文字、文字颜色及位置
- **输入屏蔽** — 锁屏期间通过全局钩子屏蔽键盘鼠标操作
- **任务管理器禁用** — 可禁用任务管理器，防止强制结束进程；支持强制关闭 taskmgr.exe
- **密码保护** — 设置密码保护设置入口与退出操作
- **紧急退出** — 锁屏界面可通过指定次数的点击来紧急退出（需密码验证）
- **NTP 自动校时** — 定期同步网络时间，防止通过篡改系统时间绕过锁机
- **远程配置更新** — 从远程 URL 拉取配置，支持批量下发规则（适合家长/管理者）
- **多语言** — 支持简体中文、繁体中文、英文、韩语、日语，可随时切换
- **系统托盘** — 最小化到托盘运行，支持开机自启（`--autostart` 参数）
- **配置导入/导出** — 设置项可导出为 JSON 文件，方便备份或批量部署

## 系统要求

- Windows 10 或更高版本（64 位）
- 管理员权限（程序会自动请求提权）

## 构建

### 前置依赖

- [Qt](https://www.qt.io/) 6.10+
- CMake 3.21+
- 支持 C++20 的编译器（MSVC 2022）

### 构建步骤

```bash
git clone https://github.com/venti1112/WinTimeMaster.git
cd WinTimeMaster
cmake -B build
cmake --build build
```

## 使用

1. 启动程序（会自动请求管理员权限）
2. 在设置窗口中添加锁机时间规则
3. 点击 **启动服务** 按钮开始监控
4. 到达设定时间后，电脑将自动锁定
5. 在锁屏界面输入正确密码可提前解锁

### 命令行参数

- `--autostart` — 以最小化到托盘的方式启动（配合开机自启使用）

## 技术栈

| 组件 | 技术 |
|------|------|
| UI 框架 | Qt 6.10 (QML / Qt Quick / Quick Controls 2) |
| 后端语言 | C++20 |
| 构建系统 | CMake |
| 样式 | FluentWinUI3 |
| 校时协议 | NTP (RFC 5905) |
| 密码加密 | PBKDF2-SHA256（Windows BCrypt API） |

## 项目结构

```
WinTimeMaster/
├── Core/                  # 后端 C++ 逻辑
│   ├── ConfigManager      # JSON 配置管理
│   ├── LockController     # 锁屏控制（钩子、窗口、规则检查）
│   ├── TrayManager        # 系统托盘管理
│   ├── TimeRuleModel      # 时间规则数据模型
│   ├── TimeSyncManager    # NTP 校时
│   ├── SettingsController  # 设置项控制
│   ├── PasswordHasher     # 密码哈希
│   ├── LanguageManager    # 多语言切换
│   ├── UpdateChecker      # 更新检查
│   ├── RemoteConfigUpdater # 远程配置拉取
│   ├── AboutController    # 关于信息
│   └── AsyncLogger        # 异步日志
├── UI/                    # QML 前端界面
│   ├── Settings.qml       # 主设置窗口
│   ├── AdvancedSettings.qml # 高级设置对话框
│   ├── LockScreen.qml     # 锁屏界面
│   ├── RuleEditor.qml     # 规则编辑对话框
│   ├── PasswordWindow.qml # 密码验证窗口
│   └── AboutDialog.qml    # 关于对话框
├── Translations/          # 多语言翻译文件
├── Main.cpp               # 程序入口
├── CMakeLists.txt         # CMake 构建配置
└── Resources.qrc          # Qt 资源文件
```

## 许可

本项目基于 [GNU General Public License v3](LICENSE) 开源。
