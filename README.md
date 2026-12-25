# An Bot 技能仓

给 An Bot 技能包页「从 GitHub 安装」用的现成技能。每个目录一个技能，目录里是标准的 `SKILL.md`（开头的 frontmatter 写 `name`、`description`、`description_en`，正文是技能说明）。

## 怎么装

在 An Bot 里：**设置 → 扩展 → 技能包 → 右上「从 GitHub 安装」** → 填 `rml4791lol-lang/An-Bot-skills`，可以点「浏览」先看有哪些技能再挑着装，或者直接「安装全部」。装完在同一页可以停用或移除。

也可以在会话里让助手装：`ui-cli skill install --source rml4791lol-lang/An-Bot-skills --skill <名字> --scope global`。

## 现有技能

| 目录 | 做什么 |
|---|---|
| [`skills/acceptance-card/`](skills/acceptance-card/SKILL.md) | 验收卡：给项目定「怎么算做完」，交付前由没写这份活的人按卡查 |
| [`skills/process-handoff/`](skills/process-handoff/SKILL.md) | 流程交接：一次一问访谈六要素，出流程卡，可存成技能或建例行 |
| [`skills/project-foundations/`](skills/project-foundations/SKILL.md) | 项目四件套：产品原则、设计原则、安全边界与我的判断，加真相地图 |
| [`skills/routines-menu/`](skills/routines-menu/SKILL.md) | 定时活菜单：被问「有哪些活可以定时做」时出一张 12 条现成例行的卡，勾一条才建一条 |

## 收什么

- 一个目录一个技能，目录名和 `SKILL.md` 里的 `name` 一致，用小写和连字符。
- 中文为主；`description_en` 供英文会话触发用。
- 原样照做就能用：不依赖某个人的本机路径、账号或私人资料；不放密钥、令牌、邮箱地址。
- 另起新技能就在 `skills/` 下加一个目录，并在上表补一行。
