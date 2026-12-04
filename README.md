# chrome-act

[![skills.sh](https://img.shields.io/badge/skills.sh-chrome--act-000000)](https://skills.sh/btnkr/chrome-act/chrome-act)

让 Codex 或 Claude Code 用你已经登录的 Chrome 查资料、填表和核对结果。

## 环境要求

- Chrome 144 或更新版本，用于通过 `--autoConnect` 连接已有会话。
- Node.js LTS，终端能运行 `npx`。

## 安装

### 1. 通过 Skills CLI 安装

需要 Node.js 22.20 或更高版本：

```bash
npx skills add btnkr/chrome-act -g
```

更新已安装的 Skill：

```bash
npx skills update chrome-act -g
```

### 2. 手动安装 Skill

复制 `chrome-act` 目录，保留 `chrome-act/SKILL.md` 这一层路径。Codex 可放到 `~/.codex/skills/` 或 `~/.agents/skills/`，Claude Code 放到 `~/.claude/skills/`。

### 3. 配置 Chrome DevTools MCP

按客户端选择一条命令。已有 `chrome-devtools` 服务时，编辑原启动参数，将连接方式改为 `--autoConnect`。

**Codex**

```sh
codex mcp add chrome-devtools -- npx -y chrome-devtools-mcp@latest --autoConnect
```

**Claude Code**

```sh
claude mcp add --scope user chrome-devtools -- npx -y chrome-devtools-mcp@latest --autoConnect
```

**JSON 配置**

支持 `mcpServers` 的客户端可以合并以下配置。Claude Code 可放在项目根目录的 `.mcp.json`。

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": ["-y", "chrome-devtools-mcp@latest", "--autoConnect"]
    }
  }
}
```

Windows 启动问题和其他客户端见 [官方 MCP 配置指南](https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/main/docs/client-configurations.md)。

### 4. 连接 Chrome

在已打开的 Chrome 中访问 `chrome://inspect/#remote-debugging`，启用远程调试。重新启动 Agent，首次调用浏览器工具时，在 Chrome 弹窗中允许连接。多用户配置下，Chrome 决定连接哪个配置。[官方连接说明](https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/main/docs/advanced-usage.md#automatically-connecting-to-a-running-chrome-instance)

## 试用

打开中文维基百科后，对 Agent 说：

> 用 chrome-act 在当前打开的维基百科标签页搜索「无障碍网页」，告诉我首条结果的标题。

授权后，Chrome DevTools MCP 可访问所连浏览器配置下的所有标签页。涉及发送、删除、购买等敏感操作时，可以要求 Agent 在执行前等你确认。

## 排查连接

- **连不上 Chrome**。确认 Chrome 已启动、远程调试已开启，并查看浏览器是否在等待批准连接。
- **连上了但找不到原来的标签页**。核对 MCP 是否用了 `--autoConnect`，以及 Chrome 是否选中了已有登录状态的浏览器配置。

## 许可证

MIT
