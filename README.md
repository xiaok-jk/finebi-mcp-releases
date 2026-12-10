# FineBI MCP

FineBI 商业智能看板 MCP Server 二进制分发仓库。本仓库仅提供预编译的原生二进制安装包（`.whl`），供本地 AI 客户端通过 `uvx` 直接运行。

## 运行环境要求

- **操作系统**：Windows x64
- **运行时**：[`uv`](https://docs.astral.sh/uv/)（自动管理隔离的 Python 3.12 运行时，无需手动安装 Python）
- **浏览器**：本机已安装的 Microsoft Edge 或 Google Chrome

安装 `uv`（PowerShell）：

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

## 客户端配置

在支持 MCP 的客户端（Cursor、Claude Desktop、Cherry Studio 等）配置文件中注册 `finebi` 服务。

### 方式一：通过 Release 直链运行（推荐）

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

### 方式二：通过本地安装包运行（受限网络 / 离线环境）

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

## 凭据配置与数据持久化

- **首次初始化**：未配置 FineBI 凭据时，调用工具将自动拉起本地 Web 控制台（`http://127.0.0.1:8000`）引导完成配置。
- **持久化目录**：凭据配置（`.env`）、资产数据库及查询记忆默认存储于 `~/.finebi-mcp/`，不随 `uvx` 缓存清理或版本升级丢失。
- **环境变量覆盖**：支持通过 `FINEBI_HOME` 自定义持久化目录，或通过 `FINEBI_BASE_URL`、`FINEBI_USERNAME`、`FINEBI_PASSWORD` 直接注入运行凭据。

## 版本更新与缓存刷新

更新配置中的版本号与文件名，或执行以下命令强制刷新 `uvx` 缓存并验证可用性：

```powershell
uvx --refresh --python 3.12 --from https://github.com/xiaok-jk/finebi-mcp-releases/releases/download/v0.2.0/finebi_mcp-0.2.0-cp312-cp312-win_amd64.whl finebi-mcp --help
```
