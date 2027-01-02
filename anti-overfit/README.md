# anti-overfit 3.0.0

A Chinese-language skill for coding agents. Review patches for overfitting and test frozen implementations against independently designed holdout cases.

让编程助手检查补丁是否只对可见样例有效。复杂任务由独立 Agent 根据公开契约设计多条隐藏用例，在实现和用例都锁定后执行。高风险任务还会在临时副本中引入已知错误，检验测试能否发现它们。

## 安装或更新

```sh
npx skills add jobop/skills --skill anti-overfit
```

在 Codex 中全局安装或更新可使用以下命令。

```sh
npx skills add jobop/skills --skill anti-overfit -a codex -g
```

## 使用

> $anti-overfit 审查当前改动，给出独立用例和针对可疑分支的最小反例。

> $anti-overfit 修复这个缺陷，并委派独立 Agent 做多用例盲测。修复后把已公开的反例加入回归测试，再用新题验证。

> $anti-overfit 按高风险档验证这次改动，报告哪些变异没有被测试发现。

## 如何理解结果

- 独立用例的预期来自契约。反例能证明某个具体实现违反契约。一条用例可以同时满足两点。
- 盲测还要求信息隔离。开发者冻结实现前看不到题目，测试者锁题前看不到候选和开发推理。已反馈过的用例单列为回归验证。
- 3.0.0 提供工作流程和委派模板。独立盲测依赖宿主允许创建独立上下文并运行测试。缺少这些能力时，助手应报告限制，只列实际执行的检查。
- 通过数只描述本轮验证范围。请同时查看未覆盖规则、跳过的检查和存活的变异。

[完整规则与委派模板](SKILL.md)
