# MeshDesk Airlock

Airlock 让 Gemini 等 MCP 客户端在你授权的项目目录中查找文件、阅读文档、查看 Git 状态和请求 API。每个项目单独设置权限。

**[下载 Windows、macOS 和 Linux 安装包](https://github.com/fjl-gj/airlock-releases/releases)**

## 怎么选安装包

| 系统 | 选择 |
| --- | --- |
| Windows | 多数电脑选 x64 的 EXE，ARM 设备选 ARM64。需 WebView2 Runtime |
| macOS | M 系列芯片选 ARM64，Intel 选 x64。使用 DMG，需 macOS 12 或更高版本 |
| Linux | Debian 系发行版可用 DEB，其他兼容桌面可试 AppImage。基于 Ubuntu 24.04 构建 |

文件名中的 `x86_64` 对应 x64，`aarch64` 对应 ARM64。下载后可对照同一版本的 `SHA256SUMS` 校验文件。GitHub 自动生成的 Source code 压缩包只包含本仓库的下载说明。

## 首次使用

1. 打开「权限管理」，选择一个示例目录，先以只读模式授权。
2. 在「快速连接」中配置连接方式，完成自检。使用官方中继需要单独配置中继密钥，也可选择自己的中继或 Cloudflare 隧道。
3. 关联客户端，先让它列出已授权目录。需要访问带认证的 API 时，在对应项目的「网络访问 → 本机凭据」中设置密钥。

安装包不附带账号、项目数据或中继密钥。请在本机输入凭据，勿将密钥发到聊天中。终端和脚本按当前系统用户权限运行，只批准看得懂的命令。
