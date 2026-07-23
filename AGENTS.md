# 共享工作区 · AI 开工/收工协议(必读 · Codex/其它 agent 同样适用)

本仓库分支 `integration` 是 **毛哲(Codex)+ Jason(Claude Code)** 的共享工作区。
你(AI)每次帮忙,前后按下面做:

## 开工(每次)
1. `git fetch shared && git merge --ff-only shared/integration`(冲突就 rebase)——先拿对方最新。
2. 读 `ai-collab/`:`CONVENTIONS.md`(规则)、`STATUS.md`(对方在干嘛)、`QUESTIONS.md`(有没有人在等你回答)、`inbox/`(有没有给你的留言)。
3. 把与本次任务相关的内容纳入你的工作。

## 收工(每次有实质改动时)
1. 更新 `ai-collab/STATUS.md` 里你这一方那栏(已完成 / 进行中 / 卡点·下一步)。
2. 重大决策 / 接口变更 append 到 `ai-collab/LOG.md`(带日期)。
3. 要问对方或留言给对方 AI → 写 `ai-collab/QUESTIONS.md` 或 `ai-collab/inbox/`。
4. commit(author = 本人;真·两人合写才加 `Co-Authored-By: 对方`;**不加任何 AI / Codex / Claude 的 co-author trailer**)→ `git push shared integration`。

## ⚠ 红线
`ai-collab/`、根目录 `AGENTS.md`、`CLAUDE.md` 都是**工作区专用**,**发 upstream PR 前必须删掉**(见 `ai-collab/CONVENTIONS.md` 的「发 PR 流程」)。别让它们进 upstream。

细节全在 `ai-collab/README.md`。
