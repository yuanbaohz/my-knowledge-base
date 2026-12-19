---
title: 让不同 AI 调用知识库
date: 2026-12-20
tags: [AI, GitHub, 知识库, MCP]
updated: 2026-12-20
---

# 让不同 AI 调用知识库

把知识库存成 GitHub 仓库，并让它能被多个 AI 工具读取，核心是三件事：纯 Markdown 组织、根目录 `llms.txt` 索引、通过 MCP 或 raw 链接接入。

## 三种调用方式

1. **直接贴 raw 链接**：任何 AI 都能读，零配置。适合临时取用。
2. **GitMCP**：把仓库地址 `github.com/{owner}/{repo}` 换成 `gitmcp.io/{owner}/{repo}`，注册到 Cursor / Claude / Windsurf 的 MCP 配置。GitMCP 会优先读取 `llms.txt`。
3. **Gitingest**：把 `github.com` 换成 `gitingest.com`，把整个仓库转成一份文本摘要，适合一次性投喂。

## llms.txt 写法

固定格式：一个 H1 标题、一段 blockquote 简介、若干 H2 分组，组内每条为 `- [标题](绝对URL): 说明`。

- 链接必须用绝对 URL（raw.githubusercontent.com），不要用相对路径。
- 说明写具体，按重要性排序。
- 这是给 AI 的"地图"，改了笔记要同步更新，过期索引比没有更糟。

## 公开 vs 私有

- 公开仓库：三种方式都能零配置调用，还能当技术作品集，但敏感信息一律不能放。
- 私有仓库：能放隐私内容，但 GitMCP / Gitingest 不支持，需要配 GitHub Token，跨 AI 调用更麻烦。
- 推荐：公开库放技术笔记，私有库放敏感内容。

## 安全

不要提交 `.env`、`config.json`、Token、密码。误提交时第一时间吊销凭据，再清理 git 历史。
