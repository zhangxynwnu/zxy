# Claude Code 安装指南

本文档详细介绍 Claude Code 的安装方法，涵盖所有平台和安装方式。

---

## 目录

1. [系统要求](#系统要求)
2. [安装方法](#安装方法)
3. [身份验证](#身份验证)
4. [验证安装](#验证安装)
5. [IDE 集成](#ide-集成)
6. [配置选项](#配置选项)
7. [常见问题排查](#常见问题排查)

---

## 系统要求

### 支持的操作系统

| 操作系统 | 最低版本 |
|----------|----------|
| macOS | 13.0+ |
| Windows | 10 1809+ 或 Windows Server 2019+ |
| Ubuntu | 20.04+ |
| Debian | 10+ |
| Alpine Linux | 3.19+ |

### 硬件要求

- **内存：** 4 GB 以上
- **处理器：** x64 或 ARM64

### 其他要求

- 需要互联网连接
- Shell 环境：Bash、Zsh、PowerShell 或 CMD
- Windows 用户必须安装 [Git for Windows](https://git-scm.com/downloads/win)
- 需要有效的 Anthropic 账户（Pro、Max、Team、Enterprise 或 Console）
- **注意：** Claude.ai 免费计划不包含 Claude Code 访问权限

---

## 安装方法

### 方法一：原生安装（推荐）

原生安装会自动在后台更新，无需额外依赖。

**macOS 和 Linux（包括 WSL）：**

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

**Windows PowerShell：**

```powershell
irm https://claude.ai/install.ps1 | iex
```

**Windows CMD：**

```batch
curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd
```

> **Windows 提示：** 如果看到 `The token '&&' is not a valid statement separator` 错误，说明你在 PowerShell 中（提示符显示 `PS C:\`），请使用上面的 PowerShell 命令。

---

### 方法二：Homebrew（macOS/Linux）

```bash
brew install --cask claude-code
```

> **注意：** Homebrew 安装不会自动更新。手动更新：
> ```bash
> brew upgrade claude-code
> ```

Homebrew 提供两个版本：
- `claude-code`（默认）：跟踪稳定版通道，通常落后约一周
- `claude-code@latest`：跟踪最新通道，立即获取新版本

---

### 方法三：WinGet（Windows）

```powershell
winget install Anthropic.ClaudeCode
```

> **注意：** WinGet 安装不会自动更新。定期更新：
> ```powershell
> winget upgrade Anthropic.ClaudeCode
> ```

---

### 方法四：桌面应用程序（图形界面，无需终端）

下载 Claude Desktop 桌面应用：

| 平台 | 下载链接 |
|------|----------|
| macOS（通用版） | https://claude.ai/api/desktop/darwin/universal/dmg/latest/redirect |
| Windows x64 | https://claude.ai/api/desktop/win32/x64/setup/latest/redirect |
| Windows ARM64 | https://claude.ai/api/desktop/win32/arm64/setup/latest/redirect |
| Linux | 暂不支持 |

桌面应用内置 Claude Code，无需单独安装 CLI。

---

### 方法五：npm（已弃用）

虽然已弃用，但仍然可用：

```bash
npm install -g @anthropic-ai/claude-code
```

> **重要：** 不要使用 `sudo npm install -g`，这会导致权限问题和安全风险。

**要求：** Node.js 18+

**从 npm 迁移到原生安装：**

```bash
# 安装原生二进制文件
curl -fsSL https://claude.ai/install.sh | bash

# 卸载旧的 npm 安装
npm uninstall -g @anthropic-ai/claude-code
```

---

## 身份验证

安装完成后，运行 `claude` 会自动打开浏览器进行登录。如果浏览器没有自动打开，按 `c` 键复制登录链接。

### 支持的账户类型

| 账户类型 | 说明 |
|----------|------|
| **Claude Pro/Max** | 个人订阅，通过 claude.ai 登录 |
| **Claude Team/Enterprise** | 团队管理员邀请后加入，支持 SSO |
| **Claude Console** | API 计费方式，使用预付费额度 |
| **云服务提供商** | Amazon Bedrock、Google Vertex AI、Microsoft Foundry（无需浏览器登录） |

### 切换账户

在 Claude Code 中输入：

```
/logout
```

然后重新运行 `claude` 即可用其他账户登录。

### CI/脚本环境的长期令牌

对于无法使用浏览器登录的环境：

```bash
claude setup-token
```

生成一年有效期的 OAuth 令牌，设置环境变量：

```bash
export CLAUDE_CODE_OAUTH_TOKEN=your-token
```

---

## 验证安装

### 快速检查

```bash
claude --version
```

### 全面检查

```bash
claude doctor
```

`claude doctor` 会检查：
- 安装完整性
- 配置文件
- 系统要求
- 网络连接
- 认证状态

### 启动第一个会话

```bash
cd /path/to/your/project
claude
```

---

## IDE 集成

### VS Code 扩展

**安装方式一：** 在 VS Code 中安装

1. 打开扩展面板（Mac: `Cmd+Shift+X`，Windows/Linux: `Ctrl+Shift+X`）
2. 搜索 "Claude Code"
3. 点击安装

**安装方式二：** 命令行安装

```bash
code --install-extension anthropic.claude-code
```

**要求：** VS Code 1.98.0 或更高版本

**常用快捷键：**

| 快捷键 | 功能 |
|--------|------|
| `Cmd+Esc` / `Ctrl+Esc` | 在编辑器和 Claude 之间切换焦点 |
| `Option+K` / `Alt+K` | 插入文件引用 |
| `Cmd+Shift+Esc` / `Ctrl+Shift+Esc` | 打开新对话标签页 |

---

### JetBrains IDE

**支持的 IDE：** IntelliJ IDEA、PyCharm、Android Studio、WebStorm、PhpStorm、GoLand

**安装步骤：**

1. 进入 Settings → Plugins → Marketplace
2. 搜索 "Claude Code"
3. 点击 Install
4. 重启 IDE

**常用快捷键：**

| 快捷键 | 功能 |
|--------|------|
| `Cmd+Esc` / `Ctrl+Esc` | 打开 Claude Code |
| `Cmd+Option+K` / `Alt+Ctrl+K` | 插入文件引用 |

**WSL 配置：**

在插件设置中，将 Claude 命令设置为：

```
wsl -d Ubuntu -- bash -lic "claude"
```

（将 `Ubuntu` 替换为你的 WSL 发行版名称）

---

## 配置选项

### 更新通道

**最新通道（默认）：**

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

**稳定通道**（落后一周，跳过重大回归问题）：

```bash
curl -fsSL https://claude.ai/install.sh | bash -s stable
```

**指定版本：**

```bash
curl -fsSL https://claude.ai/install.sh | bash -s 2.1.89
```

### 禁用自动更新

在 `~/.claude/settings.json` 中添加：

```json
{
  "env": {
    "DISABLE_AUTOUPDATER": "1"
  }
}
```

### 手动更新

```bash
claude update
```

---

## 常见问题排查

### 安装后找不到 `claude` 命令

**macOS/Linux：**

```bash
# 检查二进制文件是否存在
ls ~/.local/bin/claude

# 将路径添加到 PATH
export PATH="$HOME/.local/bin:$PATH"

# 添加到 shell 配置文件（永久生效）
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

**Windows：**
- 确认已安装 Git for Windows
- 重启终端/PowerShell 窗口
- 运行 `claude --version` 验证

---

### Windows 上找不到 Git Bash

1. 查找 Git Bash 安装位置：
   ```powershell
   Get-Command bash
   ```

2. 在 `~/.claude/settings.json` 中配置：
   ```json
   {
     "env": {
       "CLAUDE_CODE_GIT_BASH_PATH": "C:\\Program Files\\Git\\bin\\bash.exe"
     }
   }
   ```

---

### 身份验证失败

- 确保有互联网连接
- 确认账户类型受支持（Pro、Max、Team、Enterprise 或 Console）
- 尝试 `/logout` 然后重新登录
- 如果使用 API Key，确认其有效且未过期

---

### npm 安装时权限错误

不要使用 `sudo`，改为修复 npm 权限：

```bash
mkdir ~/.npm-global
npm config set prefix '~/.npm-global'
export PATH=~/.npm-global/bin:$PATH

# 然后安装
npm install -g @anthropic-ai/claude-code
```

---

### Alpine Linux 相关问题

安装所需的库：

```bash
apk add libgcc libstdc++ ripgrep
```

在 `~/.claude/settings.json` 中设置：

```json
{
  "env": {
    "USE_BUILTIN_RIPGREP": "0"
  }
}
```

---

### Git Push 返回 403 错误

确认分支名称符合要求：
- 必须以 `claude/` 开头
- 必须包含正确的会话标识符

```bash
# 检查当前分支名
git branch --show-current

# 如需重命名分支
git branch -m <新的正确名称>
```

---

## 常用命令速查

| 命令 | 用途 |
|------|------|
| `claude` | 启动交互式会话 |
| `claude --version` | 查看已安装版本 |
| `claude doctor` | 验证安装和配置 |
| `claude update` | 手动更新到最新版本 |
| `/logout` | 退出登录 |
| `/config` | 打开设置界面 |
| `/help` | 显示可用命令 |
| `exit` 或 `Ctrl+D` | 退出 Claude Code |

---

## 凭证存储

| 平台 | 存储位置 |
|------|----------|
| macOS | 加密存储在 macOS 钥匙串中 |
| Linux/Windows | `~/.claude/.credentials.json`（或 `$CLAUDE_CONFIG_DIR`） |

Linux 文件权限为 0600（仅所有者可读写），确保安全性。

### 认证优先级

Claude Code 按以下顺序检查凭证：

1. 云服务提供商凭证（如果已配置）
2. `ANTHROPIC_AUTH_TOKEN` 环境变量
3. `ANTHROPIC_API_KEY` 环境变量
4. `apiKeyHelper` 脚本（自定义凭证处理器）
5. `CLAUDE_CODE_OAUTH_TOKEN` 环境变量
6. 订阅 OAuth 凭证（默认）

---

## 安装后的下一步

1. **启动第一个会话：** 在项目目录中运行 `claude`
2. **查看帮助文档：** 在 Claude Code 中输入 `/help`
3. **尝试常见工作流：** 修复 bug、代码审查、测试、重构
4. **配置 IDE 集成：** 安装 VS Code 或 JetBrains 插件
5. **自定义设置：** 配置 MCP 服务器、钩子和权限

---

**最后更新：** 2026-04-11
