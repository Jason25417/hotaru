# 共享工作区约定(Conventions)

> 改规则请改本文件,并在 `LOG.md` 记一笔。

## 仓库与角色
- **shared**(共享仓)= `Jason25417/hotaru`(公开 fork,也是 PR 源)。工作分支 = `integration`。
- **upstream** = `Field-of-Dreams-Studio/hotaru`(只有 Jerry/红石往这 merge;平时别打扰他们)。
- **Jason**(Claude Code):MQTT 消费侧、`io_embedded` 对齐、live QA defend MQTT。
- **毛哲**(Codex):`hotaru_rt_embassy` / `hotaru_io_embedded` 运行时实现。

## Remotes(统一用 `shared` 这个名)
两人各自本地都加一个叫 `shared` 的 remote 指向共享 fork,命令就统一了:
```sh
git remote add shared git@github.com:Jason25417/hotaru.git   # Jason 已有 origin 同 URL,再加个 shared 别名无妨
git remote add upstream git@github.com:Field-of-Dreams-Studio/hotaru.git
```

## 分支模型
- `integration` = 联合主干,**永远保持编译 + 测试绿**。
- 大块活各开 feature 分支(`jason/xxx` / `mao/yyy`),做完并回 `integration`;小改直接推 `integration`。

## 日常循环
1. 开工:`git fetch shared && git merge --ff-only shared/integration`(冲突就 `git rebase shared/integration`)。
2. 干活、commit(见「署名」)。
3. `git push shared integration`(或你的 feature 分支)。
4. 对方 `git fetch shared` 即同步。

## 联合校对门
- 一块活并入 `integration` 前,**两人一起过一遍**(你们的 QA 式对代码)。
- `integration` 必须**编过 + 测过**才并。

## 署名(governance 关键)
- 每台机器 `git config user.name/email` 设对,谁写 commit 就 author 谁。
- 真·两人合写的 commit 加 `Co-Authored-By: <对方名> <邮箱>`(真实人类共同署名,live QA 时"谁写的"清清楚楚)。
- **不加任何 AI 的 co-author trailer(Claude / Codex 都不加)。**

## 发 upstream PR 流程(只有这一刻改动才对 Jerry/红石公开)
```sh
git checkout -b pr/<主题> integration
git rm -r ai-collab CLAUDE.md AGENTS.md
git commit -m "chore: strip workspace-only files"     # 保证 upstream 看不到内部协调
git push shared pr/<主题>
# 到 GitHub 开 PR:Jason25417:pr/<主题>  →  Field-of-Dreams-Studio:master,描述注明联合开发
```

## 与 upstream 同步
定期 `git fetch upstream && git merge upstream/master` 进 `integration`,别漂移太远。
