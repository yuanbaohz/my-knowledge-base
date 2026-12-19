# 知识库维护约定

本文件供 AI 助手在协助维护本仓库时遵循。人和 AI 修改内容时都应遵守以下规则。

## 内容分层

- 本仓库是**公开**知识库：只放可以公开展示的内容。
- 账号、Token、密码、隐私、内部资料一律放私有库 `notes-private`，不要写进本仓库任何文件。

## 笔记规范

- 新笔记放入 `notes/`，一篇只讲一个主题，便于 AI 精确检索。
- 文件名用小写英文 + 短横线，见名知意，如 `github-account-security.md`。
- 每篇开头写 frontmatter：`title` / `date` / `tags` / `updated`。
- 正文用纯 Markdown，避免复杂 HTML。

## 链接规范

- `llms.txt` / `llms-full.txt` 中的链接一律用绝对 URL：
  `https://raw.githubusercontent.com/yuanbaohz/my-knowledge-base/main/...`
- 不要用相对路径，避免 AI 复制或转载后链接失效。

## 强制同步

- 每次新增、删除或改名笔记后，**必须同步更新**根目录的 `llms.txt` 和 `llms-full.txt`。
- `llms.txt` 每条链接附 10-30 词的具体说明，按重要性降序排列。
- 过期的索引比没有索引更糟。

## 安全

- 不要提交 `.env`、`config.json`、任何 `*.key`、Token 或密码文件。
- 若误提交敏感信息，第一时间吊销/更换该凭据，再清理 git 历史（仅删除当前文件不够）。
