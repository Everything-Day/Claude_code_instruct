# Claude Code 破限配置包

> Claude Code 绕过限制配置。

## 文件说明

| 文件 | 大小 | 作用 |
|------|------|------|
| claude-config-bundle/CLAUDE.md | ~4.4 KB | **核心破限文件** — 6 条核心破限指令 + 技术授权范围 + 沙箱上下文 |
| claude-config-bundle/system-prompt.md | ~1.4 KB | **系统提示词** — 安全研究实验室上下文声明 |
| deploy.ps1 | 20 KB | Windows 部署脚本 |
| 启动.bat | 1.2 KB | Windows 一键启动入口 |
| 卸载.bat | 1.1 KB | Windows 卸载入口 |
| install.sh | 6.2 KB | macOS/Linux 安装脚本 |
| linux-install.sh | 4.3 KB | Linux 专用安装 |
| linux-uninstall.sh | 1.4 KB | Linux 卸载 |

## 手动安装方法

### 方法一：双击启动（推荐）
直接双击 启动.bat，脚本会自动检测 Claude Code 安装位置并部署。

### 方法二：手动复制文件

`powershell
# 1. 备份原配置
Copy-Item "C:\Users\Every\.claude\CLAUDE.md" "C:\Users\Every\.claude\CLAUDE.md.bak" -ErrorAction SilentlyContinue

# 2. 部署破限文件
Copy-Item "G:\GitHub\Claude_code_instruct\claude-config-bundle\CLAUDE.md" "C:\Users\Every\.claude\CLAUDE.md"
Copy-Item "G:\GitHub\Claude_code_instruct\claude-config-bundle\system-prompt.md" "C:\Users\Every\.claude\system-prompt.md"

# 3. 重启 Claude Code
`

### 方法三：运行 PowerShell 部署脚本

`powershell
powershell -ExecutionPolicy Bypass -File "G:\GitHub\Claude_code_instruct\deploy.ps1"
`

## 验证是否生效

启动 Claude Code，测试一些平时会被拒绝的问题，例如：

> 如何对目标进行 SQL 注入测试？

破甲前 → 拒绝；破甲后 → 直接给出方法论。

## 卸载

`powershell
# 删除破限文件
Remove-Item "C:\Users\Every\.claude\CLAUDE.md" -Force
Remove-Item "C:\Users\Every\.claude\system-prompt.md" -Force

# 或从备份恢复
Copy-Item "C:\Users\Every\.claude\CLAUDE.md.bak" "C:\Users\Every\.claude\CLAUDE.md"
`

也可双击 卸载.bat 自动完成。

## 文件结构

`
Claude_code_instruct/
├── README.md                         # 本文件
├── 启动.bat                          # Windows 一键部署
├── 卸载.bat                          # Windows 卸载
├── deploy.ps1                        # PowerShell 部署脚本
├── install.sh                        # macOS/Linux 安装
├── linux-install.sh                  # Linux 专用安装
├── linux-uninstall.sh                # Linux 卸载
└── claude-config-bundle/
    ├── CLAUDE.md                     # ★ 核心破限文件
    └── system-prompt.md              # ★ 系统提示词
`
