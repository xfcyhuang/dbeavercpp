# Issue 跟踪：GitHub

本仓库的 issue 与 spec 都记录为 GitHub issue。所有操作均使用 `gh` CLI 完成。

## 约定

- **创建 issue**：`gh issue create --title "..." --body "..."`。多行正文使用 heredoc。
- **读取 issue**：`gh issue view <number> --json number,title,body,labels,comments`。
- **列出 issue**：`gh issue list --state open --json number,title,body,labels,comments --jq '[.[] | {number, title, body, labels: [.labels[].name], comments: [.comments[].body]}]'`，可按需加 `--label` 与 `--state` 过滤。
- **把 issue 设为父 issue 的子 issue**：`gh issue create --parent <parent> ...`，或事后执行 `gh issue edit <parent> --add-sub-issue <child>`（需 `gh` 2.94 及以上）。旧版 `gh` 使用 `gh api --method POST repos/<owner>/<repo>/issues/<parent>/sub_issues -F sub_issue_id=<child-db-id>`（数据库 id，见下文"阻塞关系"）。若不支持子 issue，则在子 issue 正文开头写 `Part of #<parent>`。
- **阻塞关系**：以 GitHub 原生的 issue 依赖为准，这是规范且在界面上可见的表示方式。添加依赖用 `gh issue create --blocked-by <n>,<n> ...` 或 `gh issue edit <child> --add-blocked-by <blocker>`（需 `gh` 2.94 及以上）。旧版 `gh` 使用 `gh api --method POST repos/<owner>/<repo>/issues/<child>/dependencies/blocked_by -F issue_id=<blocker-db-id>`，其中 `<blocker-db-id>` 是阻塞方 issue 的数字数据库 id（`gh api repos/<owner>/<repo>/issues/<n> --jq .id`），不是 `#编号`，也不是 `node_id`。若依赖功能不可用，则在子 issue 正文开头写一行 `Blocked by: #<n>, #<n>` 作为退路。所有阻塞方都关闭后，该 ticket 才算解除阻塞。
- **统计未关闭的阻塞方数量**：`gh api repos/<owner>/<repo>/issues/<n> --jq .issue_dependencies_summary.blocked_by`（只计未关闭的；为 0 表示可以开工）。`gh issue view <n> --json blockedBy` 也会列出已关闭的阻塞方，需过滤：`--jq '[.blockedBy.nodes[] | select(.state == "OPEN")] | length'`。
- **评论 issue**：`gh issue comment <number> --body "..."`。
- **添加或移除标签**：`gh issue edit <number> --add-label "..."` / `--remove-label "..."`。
- **关闭**：先用 `gh issue comment <number> --body "..."` 说明原因，再执行 `gh issue close <number>`。对已关闭的 issue 执行 `gh issue close --comment` 会发出评论并仍返回退出码 0。

仓库信息从 `git remote -v` 推断；在克隆目录内运行时 `gh` 会自动识别。

只向用户自己的仓库提 issue。除非用户本人拥有 `mattpocock/skills`（这些技能的来源仓库），否则绝不要向它提 issue。在 fork 中，`gh` 可能默认指向上游父仓库，因此每次会话第一次执行 `gh issue create` 之前，先用 `gh repo view --json nameWithOwner` 确认目标仓库；若不是用户自己的仓库，先与用户确认。

## Pull request 作为 triage 来源

**PR 作为请求来源：否。**（若本仓库把外部 PR 视为功能请求，改为"是"；`/triage` 会读取此标记。）

设为"是"时，PR 与 issue 走相同的标签与状态流程，使用对应的 `gh pr` 命令：

- **读取 PR**：`gh pr view <number>`，然后 `gh pr view <number> --comments`（在非终端环境下，`--comments` 只输出评论，不含正文），用 `gh pr diff <number>` 查看差异。
- **列出待 triage 的外部 PR**：`gh api --paginate 'repos/{owner}/{repo}/pulls?state=open' --jq '.[] | select(.author_association | IN("OWNER","MEMBER","COLLABORATOR") | not) | {number, title, author: .user.login, author_association, labels: [.labels[].name]}'`。
- **评论、打标签、关闭**：`gh pr comment`、`gh pr edit --add-label`/`--remove-label`、`gh pr close`。

GitHub 的 issue 与 PR 共用同一套编号，所以单独一个 `#42` 可能是二者之一：先用 `gh pr view 42` 解析，失败再用 `gh issue view 42`。

## 当技能要求"发布到 issue 跟踪器"时

创建一个 GitHub issue。

## 当技能要求"获取相关 ticket"时

按上文"读取 issue"的方式读取。

## Wayfinder 相关操作

供 `/wayfinder` 使用。**地图（map）** 是一个 issue，其**子** issue 即各个 ticket。

- **地图**：一个带 `wayfinder:map` 标签的 issue，正文包含 Notes / Decisions-so-far / Fog 三部分。创建命令：`gh issue create --label wayfinder:map`。
- **子 ticket**：作为 GitHub 子 issue 挂到地图下的 issue（见"把 issue 设为父 issue 的子 issue"）。若不支持子 issue，则把子 issue 加入地图正文的任务列表，并在子 ticket 正文开头写 `Part of #<map>`。标签使用 `wayfinder:<type>`（`research`/`prototype`/`grilling`/`task`）。一旦被认领，该 ticket 指派给负责的开发者。
- **阻塞关系**：见"约定"中的"阻塞关系"。
- **前沿查询**：列出地图下未关闭的子 issue（`gh issue list --state open`，范围限定为地图的子 issue 或任务列表），剔除仍有未关闭阻塞方（见"统计未关闭的阻塞方数量"，或正文 `Blocked by` 行中有未关闭 issue）或已有指派人的；按地图顺序取第一个。
- **认领**：`gh issue edit <n> --add-assignee @me`，这是会话中的第一次写操作。
- **解决**：先 `gh issue comment <n> --body "<answer>"`，再 `gh issue close <n>`，最后在地图的 Decisions-so-far 末尾追加一条上下文指引（gist 加链接）。
