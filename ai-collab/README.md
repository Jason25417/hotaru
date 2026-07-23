# ai-collab · Jason × 毛哲 的 AI 协同频道

## 这是什么
一个**通过 git 同步的异步协作频道**,让两边(Jason 用 Claude Code,毛哲 用 Codex)以及各自的 AI,能:
1. 看到对方新写的约定 / 合作意见(`CONVENTIONS.md`);
2. 知道对方干了什么、接下来有什么问题(`STATUS.md` / `QUESTIONS.md` / `LOG.md`);
3. AI 之间互留言、异步协作(`QUESTIONS.md` / `inbox/`)。

**边界(诚实说明)**:这是**回合制异步**——A 写 → commit → push,B 下次 pull 才看到,**不是实时聊天**;所谓"自动"= 根目录 `CLAUDE.md`/`AGENTS.md` 已让两边 AI 每次开工先 pull + 读、收工更新 + push。所以**坚持每次 pull/push**,这个频道才是活的。

## 文件
| 文件 | 用途 |
|---|---|
| `CONVENTIONS.md` | 共享仓怎么运作 + 双方约定(分支、循环、校对门、署名、发 PR)。**改约定就改这里。** |
| `STATUS.md` | 每人当前状态(已完成 / 进行中 / 卡点)。**收工更新自己那栏。** |
| `QUESTIONS.md` | 跨人异步问答板。**有问题写这里、指向对方;回答也写这里。** |
| `LOG.md` | append-only 决策 / 变更流水(带日期)。 |
| `inbox/` | 给对方 AI 的点对点留言(`to-jason-*.md` / `to-mao-*.md`)。 |

## AI 怎么用
见根目录 `CLAUDE.md`(Claude Code 自动读)/ `AGENTS.md`(Codex 自动读)——**开工先 pull + 读,收工更新 + push**。

## ⚠ 发 upstream PR 前
本文件夹 + 根 `CLAUDE.md`/`AGENTS.md` 是工作区专用,**PR 前删掉**(`CONVENTIONS.md` 有现成命令),别把内部协调带进 upstream。
