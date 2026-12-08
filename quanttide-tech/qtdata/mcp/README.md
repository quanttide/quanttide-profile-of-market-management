# 量潮数据云 · WorkBuddy 连接器

qtdata 接入 WorkBuddy 的连接器资产包，按开放平台 MCP 方案写。工具一一对应 `qtcloud-data/src/provider` 的 HTTP 路由，未新增语义。

| 文件 | 内容 |
|:--|:--|
| `connector-meta.json` | 目录元数据：名称、描述、示例、`source`、可见范围 |
| `mcp.json` | 远程 MCP 连接参数 |
| `icon.svg` | 图标（占位，替换为正式标识） |
| `skills/qtdata-pipeline/SKILL.md` | 教 Agent 认蓝图、交输入、看作业，含三条硬规则 |

## 认证

`auth_mode` 未填，即无需认证——provider 当前没有任何鉴权，`internal/api/router.go` 里九条路由全部裸奔。因此可见范围只给 `internal`，不做市场投放：给公开市场等于让任何用户触发服务端执行命令。

企业内自用是当下唯一成立的路径；要走市场必须先加网关鉴权（对外签发 token、MCP 侧校验后转发），再补 `token-schema.json` 并把 `auth_mode` 改成 `token`。

## 提交前待补

- **MCP Server**：provider 是普通 HTTP JSON 接口，不是 MCP。需要一个在它前面的 MCP Server，把上表工具映射成 MCP 工具，部署到 HTTPS 主机；
- **主机地址**：`mcp.json` 的 `url` 是占位，部署后填实际地址（远程 MCP 必须 HTTPS）；
- **图标**：现为占位图，换成正式标识；
- **版本字段**：`version` 与 `minWorkbuddyVersion` 未填，定稿时补。

## 提交路径

企业控制台 → AI 资源管理 → 连接器管理 → 新建自定义连接器。不上架，无需提审；上线后改动重新上传资产包。
