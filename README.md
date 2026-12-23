# anti-overfit

A Chinese-language skill for coding agents. It helps reviewers spot patches that pass visible tests while violating the intended behavior.

让编程助手在修复和审查代码时，找出能通过现有测试、却违反需求的实现，并设计能识别它的检查。

## 安装

```sh
npx skills add jobop/skills --skill anti-overfit
```

只想在 Codex 中全局使用时，可在命令末尾加上 `-a codex -g`。

## 在 Codex 中使用

> $anti-overfit 审查当前改动。找出一个现有测试可能漏掉的反例，说明预期行为的依据，并运行相关测试。

助手会检查新增条件的依据，区分需求和假设，并报告实际验证的范围。若多个规则都符合已知样例，它会尝试找出能区分这些规则的输入。

[查看完整指令](skills/anti-overfit/SKILL.md) · 此技能仅包含文字指令，无需额外运行时依赖。验证效果取决于需求和可用测试。
