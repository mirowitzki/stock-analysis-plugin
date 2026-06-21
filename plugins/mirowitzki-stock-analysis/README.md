# 个股估值与多 agent 分析工具（插件本体）

> 仓库总览与安装见上层 [README](../../README.md)。本文聚焦插件内部。

## 入口技能
- `stock-analysis`（`skills/stock-analysis/SKILL.md`）：个股分析的总纲与编排。说"分析某只股票/帮我估值/写投研报告/过质检关"时触发，也可 `/mirowitzki-stock-analysis:stock-analysis` 手动调。它把方法论串成流水线，并指明何时调哪个 agent。详细方法论在 `skills/stock-analysis/references/`。

## 六个 agent 怎么配合
写完一份个股报告后，主 Claude 依次起独立子代理做质检（各自干净上下文、只挑错不改写）：

```
代码对账(若有取数管线) → fact-check(防幻觉) → discipline-check(防成见)
                        → depth-check(防写水·事实轴) → insight-check(防浅析·分析轴)
                        → [要行动时] red-team(攻击结论本身)
收红黄牌 → 改掉所有 🔴 → 才放行出 PDF
```

- 前两道管事实与立场，中两道是正交的深度双轴（事实 vs 分析），红队升级到攻击论点本身。
- `explorer-updater` 是独立的后续维护 agent，只刷新会变的数据（价/市值/财报日），不碰判断内核——跟上面的质检流水线无关。

调用：`Task(subagent_type: "fact-check" | "discipline-check" | "depth-check" | "insight-check" | "red-team" | "explorer-updater", prompt: ...)`。

## 设计铁律
- 质检 agent 的命门是**独立上下文**：只喂材料 + 草稿、绝不喂作者的推理，否则和作者共享盲点。
- 人主导、工具辅助：agent 只挑错，最终裁决与修改是主 Claude（人）的事。
