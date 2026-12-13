# 思考搭档 · Thinking Partner

当你拿不准一个重要决定时，让 AI 每次只问一个问题。先说清你在乎什么，再用你自己的话核对前后的判断，最后写出两个「如果」。

[查看完整规则](skills/thinking-partner/SKILL.md) · [打开纯文本](https://raw.githubusercontent.com/RaymondLiu-co/thinking-partner/main/skills/thinking-partner/SKILL.md) · [下载 ZIP](https://github.com/RaymondLiu-co/thinking-partner/archive/refs/heads/main.zip)

## 直接试用

没有安装工具也可以用。打开上面的纯文本，复制从「# 思考搭档」开始的正文，粘到一段新的 AI 对话里，末尾加上自己的问题。

> 请按这套规则和我对话。我在考虑要不要把店里服务评分最高的小陈提拔为前台主管。

第一轮你会收到一个问题，例如「你最希望这个主管上任后，前台发生什么变化？」

## 安装到 Codex 或 Claude Code

把下面这句话发给能访问 GitHub 和本地文件的 Codex 或 Claude Code。

```text
请从 https://github.com/RaymondLiu-co/thinking-partner 安装 skills/thinking-partner 到当前工具的个人技能目录。如果已经有同名技能，请先告诉我，不要覆盖。安装后检查 SKILL.md 能否被读取。
```

也可以[下载 ZIP](https://github.com/RaymondLiu-co/thinking-partner/archive/refs/heads/main.zip)，解压后把 `skills` 里的 `thinking-partner` 文件夹复制到对应的个人技能目录。以下是 macOS 和 Linux 的路径。

| 工具 | 安装后的文件 | 在新对话里调用 |
| --- | --- | --- |
| [Codex](https://learn.chatgpt.com/docs/build-skills) | `~/.agents/skills/thinking-partner/SKILL.md` | `$thinking-partner` 加上你的问题 |
| [Claude Code](https://code.claude.com/docs/zh-CN/skills) | `~/.claude/skills/thinking-partner/SKILL.md` | `/thinking-partner` 加上你的问题 |

遇到重要且需要自己取舍的选择时，工具也可以自动调用。你可以随时说「先总结我已经说清的部分」或「退出提问，给我你的建议」。

## 一段示例对话

**你**　店里服务评分最高的小陈，我要不要提他当前台主管？

**思考搭档**　你最希望这个主管上任后，前台发生什么变化？

**你**　最重要的是，哪怕他休假，新人也能独立处理投诉。

**思考搭档**　你看到过什么事情，能帮你判断他在这方面的表现？

**你**　他总是自己接手投诉。可他服务评分第一，这是我现在想提拔他的主要理由。

**思考搭档**　你希望他休假时新人也能独立处理投诉。小陈自己的服务评分，能告诉你多少关于新人独立处理投诉的情况？

**你**　光看评分还不知道。如果他带过的新人能在他休假时独立解决投诉，我愿意让他试任。

**思考搭档**　如果目前只有他个人的评分，你会怎么做？

**你**　那我会先暂缓，等看到新人独立处理投诉的表现。

**思考搭档**

> 如果小陈带过的新人能在他休假时独立解决投诉，那么我愿意让他试任前台主管。
>
> 如果目前只有小陈个人的服务评分，那么我会暂缓，等看到新人独立处理投诉的表现。
