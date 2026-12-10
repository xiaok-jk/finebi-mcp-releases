# FineBI MCP 客户端接入指南（二进制分发版）

本仓库仅用于发布 **FineBI MCP** 的编译版 `.whl` 安装包（已编译为原生机器码），供本地 AI 客户端通过 `uvx` 直接调用。

---

## 1. 前置准备（仅需一次）

> **适用平台**：当前二进制分发包适用于 **Windows x64**（`uvx` 会自动拉取隔离的 Python 3.12 运行时）。

用户电脑**无需安装 Python 或手动下载 Playwright 浏览器**（运行时自动复用本机 Edge / Chrome），只需安装 `uv`：

### Windows（PowerShell 执行）
```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

安装完成后重启一下 AI 客户端或终端，确保 `uvx` 命令可用。

---

## 2. 在 AI 客户端中配置 MCP

在 Cherry Studio、Cursor、Claude Desktop 或其他支持 MCP 的客户端中添加如下配置（将 `v0.2.0` 替换为实际 Release 版本，如 `v0.2.0` 与 `0.2.0`）：

### 方式 A：在线直连 Release（推荐）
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

### 方式 B：下载 `.whl` 到本地后运行（适合网络受限或内网环境）
1. 从本仓库 **Releases** 页面下载 `finebi_mcp-xxx-cp312-cp312-win_amd64.whl` 到本地固定目录（如 `D:\Tools\`）。
2. 将配置中的 `--from` 参数替换为本地绝对路径：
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

---

## 3. 首次使用与账号持久化

1. 配置完成后，直接在客户端对话（例如：“帮我查看 FineBI 有哪些看板”）。
2. 首次使用未配置 FineBI 账号时，智能体会自动弹出本地配置页面（`http://127.0.0.1:8000`），在页面中填写 FineBI 地址与账号密码并启用即可。
3. 账号 `.env` 与看板资产库持久化保存在本机用户目录 `~/.finebi-mcp/` 下，升级版本或清理 `uvx` 缓存不会丢失。

