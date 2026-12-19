# my-knowledge-base

我的公开知识库：技术笔记、踩坑记录、配置模板。纯 Markdown + `llms.txt` 索引，任何 AI 工具都能直接读取。

> 只放可以公开的内容。账号、Token、密码、隐私信息请放到私有库 `notes-private`。

## 让 AI 读取这个知识库

三种方式，从简单到进阶：

**1. 直接贴 raw 链接（任何 AI 都支持）**

- 索引：https://raw.githubusercontent.com/yuanbaohz/my-knowledge-base/main/llms.txt
- 单篇笔记：把 `notes/` 下对应文件的 raw 链接贴给 AI 即可

**2. GitMCP（Cursor / Claude / Windsurf 等 MCP 客户端）**

在 MCP 配置中加入：

```json
{
  "mcpServers": {
    "my-kb": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://gitmcp.io/yuanbaohz/my-knowledge-base"]
    }
  }
}
```

GitMCP 会优先读取仓库根目录的 `llms.txt`。

**3. Gitingest（一次性投喂整个仓库）**

把 `github.com` 换成 `gitingest.com`：
https://gitingest.com/yuanbaohz/my-knowledge-base

## 仓库结构

```
.
├── README.md          # 本文件，给人看
├── AGENTS.md          # 给 AI 看的维护约定
├── llms.txt           # AI 入口索引（核心，需手工维护）
├── llms-full.txt      # 全文拼接版，供深度摄入 / RAG
├── notes/             # 原子化笔记，一篇一主题
└── .gitignore
```

## 维护约定

新增或修改笔记后，**必须同步更新 `llms.txt` 和 `llms-full.txt`**，否则 AI 会拿到过期索引。详见 `AGENTS.md`。
