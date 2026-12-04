# Agent Looker plugins — internal test builds

> Staging 與 Develop 環境僅開放 Gogolook 與 Agent Looker 合作夥伴存取，若你是普通用戶，請使用 production 環境即可：[Gogolook-Inc/agent-looker-mcp-plugins](https://github.com/Gogolook-Inc/agent-looker-mcp-plugins)。
>
> The staging and develop environments are open only to Gogolook and Agent Looker partners. If you are a regular user, use production: [Gogolook-Inc/agent-looker-mcp-plugins](https://github.com/Gogolook-Inc/agent-looker-mcp-plugins).

這個 repo 只有一份 Claude Cowork 的 marketplace 清單，plugin 本身不在這裡。兩個項目分別指向 [agent-looker-mcp-plugins](https://github.com/Gogolook-Inc/agent-looker-mcp-plugins) 的 `staging` 與 `develop` 分支上的 `plugins/claude-cowork`。

| Plugin | 分支 | API |
|---|---|---|
| `agent-looker-for-claude-cowork-staging` | `staging` | `https://api-staging.agentlooker.ai/mcp` |
| `agent-looker-for-claude-cowork-develop` | `develop` | `https://api-develop.agentlooker.ai/mcp` |

## 安裝

1. 在 Claude Desktop 開啟 **Customize → Plugins → Add marketplace**，輸入 `Gogolook-Inc/agent-looker-mcp-plugins-internal`。畫面要求時連結 GitHub，並授權 Claude GitHub App 存取這個 repo。
2. 安裝其中一個 plugin。如果已經裝了 production 版（`agent-looker-for-claude-cowork`），先解除安裝：它們註冊的 MCP server 都叫 `agent-looker`，同時裝會互相衝突。
3. 打開 plugin 的 **Connectors** 分頁登入 **agent-looker**。登入頁在 CDN 有 Basic Auth，瀏覽器會在 Google 登入前先問一次帳密。
4. 開一個新的 Cowork 對話。

## 維護

plugin 改版請改 agent-looker-mcp-plugins，這裡不用動。只有新增或移除環境時才需要改 `.claude-plugin/marketplace.json`。
