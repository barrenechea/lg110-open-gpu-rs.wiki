English | [简体中文](Wiki-Conventions-zh-CN)

# Wiki conventions

How pages in this wiki are named, linked and kept in sync.

## Page naming

- English page: no suffix, words joined by hyphens, for example `Known-Issues`.
- Chinese page: the same name plus `-zh-CN`, for example `Known-Issues-zh-CN`.
- Home pages: `Home` and `Home-zh-CN`.

## Language switcher

Every page that exists in both languages starts with a switcher line:

- English page: `English | [简体中文](Known-Issues-zh-CN)`
- Chinese page: `[English](Known-Issues) | 简体中文`

Chinese-only pages have no switcher.

## Sidebar and footer

- One `_Sidebar.md` serves both languages. It has an **English** block and a **简体中文** block.
- Chinese-only pages are listed in the English block too, marked "(中文)".
- List every new page in both blocks, and on the matching Home page.
- `_Footer.md` links back to the code repo.

## Links

- Between wiki pages: the bare page name, for example `[Demos](Demos)`.
- To code: `https://github.com/barrenechea/lg110-open-gpu-rs/blob/main/<path>` for files, `.../tree/main/<dir>` for directories.
- Images stay in the code repo. Link them with `https://raw.githubusercontent.com/barrenechea/lg110-open-gpu-rs/main/<path>`.

## Languages

- English is the primary language. Do not add any note about which language wins.
- When a page has both languages, change both in the same commit and keep them in sync. English is the main version: write it first, then bring the Chinese page to parity.

## Commits

The same rule as the code repo: Conventional Commits, signed.
