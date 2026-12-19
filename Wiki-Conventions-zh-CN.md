[English](Wiki-Conventions) | 简体中文

# Wiki 约定

本 Wiki 页面的命名、链接与同步方式。

## 页面命名

- 英文页：无后缀，单词以连字符连接，例如 `Known-Issues`。
- 中文页：同名加 `-zh-CN`，例如 `Known-Issues-zh-CN`。
- 首页：`Home` 与 `Home-zh-CN`。

## 语言切换行

两种语言都有的页面，第一行是切换行：

- 英文页：`English | [简体中文](Known-Issues-zh-CN)`
- 中文页：`[English](Known-Issues) | 简体中文`

仅中文的页面没有切换行。

## 侧边栏与页脚

- 一个 `_Sidebar.md` 同时服务两种语言，分为 **English** 块与 **简体中文** 块。
- 仅中文的页面也列在 English 块中，标注「(中文)」。
- 每个新页面都要列入两个块，并列入对应语言的首页。
- `_Footer.md` 链接回代码仓库。

## 链接

- Wiki 页面之间：直接写页面名，例如 `[Demos](Demos)`。
- 指向代码：文件用 `https://github.com/barrenechea/lg110-open-gpu-rs/blob/main/<path>`，目录用 `.../tree/main/<dir>`。
- 图片留在代码仓库，用 `https://raw.githubusercontent.com/barrenechea/lg110-open-gpu-rs/main/<path>` 链接。

## 语言

- 英文是主语言。不要添加关于哪种语言为准的说明。
- 页面有两种语言时，在同一次提交中同时修改两者并保持同步。英文为主版本：先写英文，再让中文页与之对齐。

## 提交

与代码仓库规则相同：Conventional Commits 格式，需签名。
