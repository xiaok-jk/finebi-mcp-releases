<div align="center">

# FineBI MCP

**FineBI 商业智能看板 MCP Server 二进制分发仓库**

[![Release](https://img.shields.io/github/v/release/xiaok-jk/finebi-mcp-releases?style=flat-square&color=blue)](https://github.com/xiaok-jk/finebi-mcp-releases/releases)
[![Platform](https://img.shields.io/badge/platform-Windows%20x64-0078D6?style=flat-square)](https://github.com/xiaok-jk/finebi-mcp-releases/releases)
[![Python](https://img.shields.io/badge/python-3.12%20(uvx%20managed)-3776AB?style=flat-square)](https://docs.astral.sh/uv/)
[![Protocol](https://img.shields.io/badge/MCP-stdio%20%7C%20HTTP-10B981?style=flat-square)](https://modelcontextprotocol.io/)

仅提供预编译原生二进制安装包（`.whl`），供本地 AI 客户端通过 `uvx` 零配置运行。

</div>

---

## 环境要求

| 项目 | 要求 | 说明 |
| :--- | :--- | :--- |
| **操作系统** | Windows x64 | 原生二进制模块适配平台 |
| **包管理器** | [`uv`](https://docs.astral.sh/uv/) | 自动拉取隔离的 Python 3.12 运行时，无需手动安装 Python |
| **浏览器** | Edge / Chrome | 自动复用本机已安装浏览器，无需额外下载内核 |

---

## 快速接入

### 方式零：AI 一键配置（推荐）

如使用具备本地终端与文件读写能力的 AI 客户端（Cursor、Claude Code、Antigravity 等），直接复制以下提示词发送给 AI（代码块右上角可一键复制）：

```text
请帮我在当前 Windows 电脑上配置 FineBI MCP 服务，按以下步骤执行：
1. 环境检查：检查 `uvx --version` 是否可用；若未安装，执行 `powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"` 安装 `uv`，并在当前会话刷新 PATH（或使用 `%USERPROFILE%\.local\bin\uvx.exe`）。
2. 获取最新版本：查询 `https://github.com/xiaok-jk/finebi-mcp-releases/releases/latest`（或请求 GitHub API `https://api.github.com/repos/xiaok-jk/finebi-mcp-releases/releases/latest`），提取最新 Release 中以 `win_amd64.whl` 结尾的附件直链（记为 `<WHL_URL>`）。
3. 预热与校验：设置环境变量 `UV_INDEX_URL=https://pypi.tuna.tsinghua.edu.cn/simple`，执行一次 `uvx --python 3.12 --from <WHL_URL> finebi-mcp --help` 预热依赖缓存并确认可正常启动；若 GitHub 下载超时，停止重试并提示我手动下载 `.whl` 后提供本地路径。
4. 写入 MCP 配置：定位当前客户端的 MCP 配置文件，在保留原有 `mcpServers` 配置的前提下，增量添加或更新 `"finebi"` 节点：
   - `command`: `"uvx"`
   - `args`: `["--python", "3.12", "--from", "<WHL_URL>", "finebi-mcp"]`
   - `env`: `{"UV_INDEX_URL": "https://pypi.tuna.tsinghua.edu.cn/simple"}`
   （若当前客户端需在图形界面手动添加，请直接输出上述配置项并说明填写位置。）
5. 收尾确认：完成后告知我配置结果，以及是否需要重启客户端使 MCP 生效。
```

---

### 手动配置

#### 1. 安装 `uv`（仅首次需要）

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

#### 2. 注册 MCP 服务

在支持 MCP 的客户端（Cursor、Claude Desktop、Cherry Studio 等）配置中添加 `"finebi"` 节点：

<details open>
<summary><b>方式一：通过 Release 直链运行（在线环境）</b></summary>

```json
{
  "mcpServers": {
    "finebi": {
      "command": "uvx",
      "args": [
        "--python", "3.12",
        "--from", "https://github.com/xiaok-jk/finebi-mcp-releases/releases/download/v0.2.0/finebi_mcp-0.2.0-cp312-cp312-win_amd64.whl",
        "finebi-mcp"
      ],
      "env": {
        "UV_INDEX_URL": "https://pypi.tuna.tsinghua.edu.cn/simple"
      }
    }
  }
}
```

</details>

<details>
<summary><b>方式二：通过本地安装包运行（受限网络 / 离线环境）</b></summary>

从 [Releases](https://github.com/xiaok-jk/finebi-mcp-releases/releases) 下载对应版本的 `.whl` 文件至本地目录后，将 `--from` 参数替换为文件绝对路径：

```json
{
  "mcpServers": {
    "finebi": {
      "command": "uvx",
      "args": [
        "--python", "3.12",
        "--from", "D:\\Tools\\finebi_mcp-0.2.0-cp312-cp312-win_amd64.whl",
        "finebi-mcp"
      ],
      "env": {
        "UV_INDEX_URL": "https://pypi.tuna.tsinghua.edu.cn/simple"
      }
    }
  }
}
```

</details>

---

## 凭据与数据持久化

> [!NOTE]
> 首次调用未配置 FineBI 凭据时，服务将自动启动本地 Web 控制台（`http://127.0.0.1:8000`）引导完成账号配置，配置立即生效且持久化保存。

| 配置项 / 路径 | 默认值 | 说明 |
| :--- | :--- | :--- |
| **默认持久化目录** | `~/.finebi-mcp/` | 存储 `.env`、资产库及查询记忆，不随 `uvx` 缓存清理丢失 |
| `FINEBI_HOME` | — | 可选，覆盖默认持久化目录路径 |
| `FINEBI_BASE_URL` | — | 可选，直接注入 FineBI 平台地址 |
| `FINEBI_USERNAME` | — | 可选，直接注入登录用户名 |
| `FINEBI_PASSWORD` | — | 可选，直接注入登录密码 |

---

## 版本更新与缓存刷新

更新配置中的版本号与 `.whl` 文件名，或执行以下命令强制刷新 `uvx` 缓存并验证可用性：

```powershell
uvx --refresh --python 3.12 --from https://github.com/xiaok-jk/finebi-mcp-releases/releases/download/v0.2.0/finebi_mcp-0.2.0-cp312-cp312-win_amd64.whl finebi-mcp --help
```
