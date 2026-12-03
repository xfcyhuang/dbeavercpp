# 领域文档

各工程技能在探索代码库时，应如何使用本仓库的领域文档。

## 探索之前先阅读

- 仓库根目录的 **`GLOSSARY.md`**，或者
- 仓库根目录的 **`GLOSSARY-MAP.md`**（若存在）：它指向每个上下文各自的 `GLOSSARY.md`，阅读与当前主题相关的那几个。
- **`docs/adr/`**：阅读与即将动手的区域相关的 ADR。在多上下文仓库中，还要查看 `src/<context>/docs/adr/` 中的作用域内决策。

以上文件若不存在，**直接继续，不必提示**。不要指出它们缺失，也不要主动建议创建。`/domain-modeling` 技能（经 `/grill-with-docs` 与 `/improve-codebase-architecture` 进入）会在术语或决策真正确定时按需创建。

## 文件结构

单上下文仓库（大多数仓库）：

```
/
├── GLOSSARY.md
├── docs/adr/
│   ├── 0001-event-sourced-orders.md
│   └── 0002-postgres-for-write-model.md
└── src/
```

多上下文仓库（根目录存在 `GLOSSARY-MAP.md`）：

```
/
├── GLOSSARY-MAP.md
├── docs/adr/                          ← 系统级决策
└── src/
    ├── ordering/
    │   ├── GLOSSARY.md
    │   └── docs/adr/                  ← 特定上下文的决策
    └── billing/
        ├── GLOSSARY.md
        └── docs/adr/
```

## 使用词汇表中的术语

输出中提到某个领域概念时（issue 标题、重构提案、假设、测试名称），使用 `GLOSSARY.md` 中定义的术语。不要漂移到词汇表明确回避的同义词。

若所需概念尚不在词汇表中，这是一个信号：要么你在生造项目并不使用的说法（应重新考虑），要么确实存在缺口（记下来交给 `/domain-modeling`）。

## 标出与 ADR 的冲突

若输出与现有 ADR 相矛盾，要显式指出，不要悄悄覆盖：

> _与 ADR-0007（事件溯源的订单）相矛盾，但值得重新讨论，因为……_
