# write-web-novels｜全题材网文写作 Skill

> 有想法，却总卡在人物失真、大纲松散、情节不够抓人或写到中途失控？
>
> `write-web-novels` 把创意变成可执行的故事系统：从故事承诺、人物欲望和因果大纲，一直推进到章节正文、审稿与连载规划。

[![GitHub stars](https://img.shields.io/github/stars/tianyayu6/write-web-novels?style=flat-square)](https://github.com/tianyayu6/write-web-novels/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/tianyayu6/write-web-novels?style=flat-square)](https://github.com/tianyayu6/write-web-novels/forks)
[![GitHub issues](https://img.shields.io/github/issues/tianyayu6/write-web-novels?style=flat-square)](https://github.com/tianyayu6/write-web-novels/issues)
[![Last commit](https://img.shields.io/github/last-commit/tianyayu6/write-web-novels?style=flat-square)](https://github.com/tianyayu6/write-web-novels/commits/main)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)

## 一行安装

```bash
npx skills add tianyayu6/write-web-novels
```

安装后，可以直接说：

> 用 `$write-web-novels` 把这个故事梗扩展成总纲、分卷大纲和前十章细纲。

## 你会得到什么

- 从模糊灵感提炼题材定位、情绪承诺、核心冲突和差异点。
- 搭建人物弧、关系线、世界规则、金手指限制与伏笔账本。
- 生成总纲、分卷纲、章节细纲和可直接写作的场景卡。
- 创作或续写开篇、章节、对话、战斗、感情戏与结尾。
- 诊断卡文、节奏拖沓、爽点失效、人物降智和设定失控。
- 优化书名、简介、开篇承诺、章节钩子和连载计划。
- 覆盖玄幻仙侠、都市商战、言情、历史权谋、悬疑、科幻与短篇短剧。

## 输出示例

输入：

> 我想写一部现代都市民俗悬疑。主角能看见别人遗忘的记忆，但每使用一次能力，就会失去自己的一段记忆。帮我做故事核心和第一卷大纲。

Skill 会先把设定转成可执行冲突，而不是堆砌世界观：

```markdown
故事承诺：以记忆交换真相的都市调查故事；每次破案都会让主角更接近真相，也更难确认自己是谁。

核心矛盾：
当一名失踪者从所有人的记忆中消失，能看见遗忘记忆的主角必须用自己的记忆作为代价追查真相；
但每使用一次能力，他都会丢失一段与姐姐有关的往事，而姐姐可能正是幕后组织试图抹除的人。

第一卷问题：主角能否证明“一个无人记得的人”曾经存在？

关键节点：
1. 主角在旧地铁站看见不属于任何人的求救记忆，主动介入调查。
2. 第一次使用能力后，他忘记姐姐的生日，却获得失踪者存在的物证位置。
3. 对手利用城市档案系统反向定位主角，调查从解谜变成追捕。
4. 主角必须在保留最后一段家庭记忆与救出失踪者之间选择。
```

每个大纲节点都会说明“发生什么、为何发生、改变什么”，方便继续展开分卷、章节和正文。

## 前置条件

- [ ] 已安装 Node.js 18 或更高版本；运行 `node --version` 验证。可从 [Node.js 官网](https://nodejs.org/)安装。
- [ ] `npx` 可用；运行 `npx --version` 验证，npm 安装后通常会自带。
- [ ] 使用支持 Agent Skills 的工具，如 Codex、Claude Code、Cursor、Gemini CLI 或其他兼容客户端。

## 安装与验证

1. 安装 Skill：

   ```bash
   npx skills add tianyayu6/write-web-novels
   ```

2. 确认能被发现：

   ```bash
   npx skills add tianyayu6/write-web-novels --list
   ```

3. 在 Agent 中触发：

   ```text
   用 $write-web-novels 检查我的小说大纲，找出因果断裂和人物动机问题。
   ```

## 自然语言使用示例

- “我只有一个系统流点子，帮我做一份能连载百万字但不重复打脸的故事圣经。”
- “把这份总纲拆成六卷，每卷给出卷问题、关键转折、高潮代价和伏笔收支。”
- “审一下这三章，按症状、根因、最小修改和示例告诉我为什么不好看。”
- “续写这一章，保留我的叙述视角和语言习惯，不要擅自改变人物关系。”

## Skill 结构

```text
write-web-novels/
├── SKILL.md
├── agents/openai.yaml
└── references/
    ├── story-system.md
    ├── outline-templates.md
    ├── genre-playbooks.md
    ├── scene-craft-and-revision.md
    ├── serialization-and-packaging.md
    ├── source-coverage.md
    └── source-catalog.md
```

核心指令保持简洁，只有在相关任务触发时才按需读取题材、场景、连载或来源参考。

## 素材基础与限制

该 Skill 从一个包含 1,385 个网文教程、大纲模板、题材资料和写作素材的本地资料夹中归纳而来。全量文件均建立了路径、类型、大小、哈希和解析状态清单；可解析内容累计约 1,835 万字符。

- 原始书籍、范文、视频和教程没有随仓库上传，只保留方法论与来源文件清单。
- 32 个视频只读取媒体元数据，没有进行中文语音转写。
- 旧版 Office 文件采用字符串恢复，适合主题归纳，不适合逐字引用。
- 资料中的平台规则、投稿渠道、固定字数和市场判断可能已经过时；涉及当前政策时应查阅平台官方说明。
- Skill 要求创作原创文本，不复制已有作品，也不精确模仿在世作者。

详细覆盖情况见 [`references/source-coverage.md`](references/source-coverage.md)。

## Troubleshooting

| 问题 | 解决方法 |
|---|---|
| `npx: command not found` | 安装 Node.js，并重新打开终端后运行 `node --version` 与 `npx --version`。 |
| 安装后找不到 `$write-web-novels` | 重启 Agent 客户端，确认 Skill 已安装到客户端读取的 skills 目录，再运行 `npx skills add tianyayu6/write-web-novels --list`。 |
| Agent 一次加载太多来源文件 | 不要直接读取完整 `source-catalog.md`；先用关键词搜索，再只打开相关参考文件。 |
| 大纲输出过于通用 | 在提示中补充目标读者、主情绪、篇幅、主角欲望、失败代价和希望避开的套路。 |
| 平台签约或字数建议不准确 | 这些信息变化较快，明确要求 Agent 查询对应平台的官方最新规则。 |

## 致谢

感谢网络文学创作者与编辑社区长期积累的写作经验。本仓库不附带原始资料正文，仅保留经过重组的通用创作方法与覆盖清单。

## English

`write-web-novels` is an Agent Skill for planning, drafting, revising, and diagnosing original Chinese web fiction. It turns a premise into causal character arcs, layered outlines, actionable scene cards, polished chapters, and sustainable serialization plans across major genres.

Install with:

```bash
npx skills add tianyayu6/write-web-novels
```

## License

[MIT](LICENSE)
