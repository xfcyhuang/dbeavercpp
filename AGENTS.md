# AGENTS.md

## 语言

始终用简体中文思考和回复。给子代理（Agent/workflow）下发的 prompt 也用中文写，并要求其以中文返回结果。

## Agent skills

### Issue tracker

issue 记录在 GitHub 仓库 `xfcyhuang/dbeavercpp` 的 Issues 中，通过 `gh` CLI 读写。详见 `docs/agents/issue-tracker.md`。

### Triage labels

使用默认的五个 triage 标签：`needs-triage`、`needs-info`、`ready-for-agent`、`ready-for-human`、`wontfix`。详见 `docs/agents/triage-labels.md`。

### Domain docs

单上下文布局：仓库根目录的 `GLOSSARY.md` 加 `docs/adr/`。详见 `docs/agents/domain.md`。
