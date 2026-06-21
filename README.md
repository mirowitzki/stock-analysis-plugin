# mirowitzki-stock-analysis

个股估值与多 agent 分析工具 —— 一个 Claude Code 插件。

把一套「人主导、工具辅助」的个股深度价值分析方法论，配上**五道独立对抗式质检 agent**（防幻觉 / 防成见 / 防写水 / 防浅析 / 红队攻击结论）和一个交互器维护 agent，打包成可一键安装的 Claude Code 插件。

## 它给你什么

安装后你会得到：

- 一个入口技能 `stock-analysis`：个股分析的总纲与编排（取数 → 深读 → 写机构级报告 → 五道质检关 → 出估值交互器 → 复盘），自动在你说"分析某只股票/帮我估值/写投研报告"时触发。
- 六个可直接调用的子代理（这就是「多 agent 能力」）：

| Agent | 角色 | 一句话 |
|---|---|---|
| `fact-check` | 防幻觉 | 每个数字、每句事实回查原文，默认"无据"，揪幻觉 |
| `discipline-check` | 防成见 | 查有没有套模板、一边倒、贴人格标签、单一目标价、乐观成见 |
| `depth-check` | 防写水（事实轴） | 逐章判"深挖 vs 放大版摘要"、有料没用 |
| `insight-check` | 防浅析（分析轴） | 有没有形成价值判断、认知差、价值阶梯，还是只在堆事实 |
| `red-team` | 红队 | 专门论证"你的结论是错的"，要行动前才跑 |
| `explorer-updater` | 维护 | 只刷新现价/市值/财报日等会变的数据，不碰判断内核 |

五道质检关的精髓是**独立上下文**：每道关起一个干净的子代理，只喂它原始材料 + 报告草稿、不喂作者的推理——这样它不会和作者共享盲点。两条正交轴：`depth-check` 管事实够不够深、`insight-check` 管分析够不够深。

## 安装

```
/plugin marketplace add <你的-github-用户名>/mirowitzki-stock-analysis
/plugin install mirowitzki-stock-analysis
```

安装后：入口技能在你提到个股分析时自动触发，也可手动 `/mirowitzki-stock-analysis:stock-analysis`；六个 agent 出现在 `/agents` 里、并可被 Claude 按需调用。无需重启。

> 把 `<你的-github-用户名>` 换成你把这个仓库推上去后的 GitHub `owner/repo`。本仓库的 `marketplace.json` 用相对路径指向插件，所以无论仓库地址是什么都能装。

## 仓库结构

这是一个「单仓库即市场（marketplace）+ 一个插件」的标准布局：

```
mirowitzki-stock-analysis/
├── .claude-plugin/
│   └── marketplace.json                 # 市场清单（列出本仓库的插件）
└── plugins/
    └── mirowitzki-stock-analysis/
        ├── .claude-plugin/
        │   └── plugin.json              # 插件清单
        ├── agents/                      # 6 个子代理（自动发现）
        │   ├── fact-check.md
        │   ├── discipline-check.md
        │   ├── depth-check.md
        │   ├── insight-check.md
        │   ├── red-team.md
        │   └── explorer-updater.md
        ├── skills/
        │   └── stock-analysis/
        │       ├── SKILL.md             # 入口技能（编排）
        │       └── references/          # 方法论库（按需深读）
        │           ├── 价值分析总纲.md
        │           ├── business-understanding.md
        │           ├── moat-analysis.md
        │           ├── valuation.md
        │           ├── value-judgment.md
        │           ├── analysis-depth.md
        │           ├── report-writing.md
        │           └── postmortem.md
        └── README.md
```

## 范围说明

本插件提供的是**方法论 + 多 agent 质检框架**——可移植、装完即用，能作为任何个股报告的分析框架与质检员。

它**不含**完整的取数/算数/出 PDF/出交互器的 Python 执行管线（fetch / compute_metrics / valuation / render_explorer 等），那套依赖 akshare（A 股）/ SEC（美股）和固定的数据目录布局，属于配套仓库 [ms-stock-tool](https://github.com/<你的-github-用户名>/ms-stock-tool)。skills 与 agents 在引用到那套脚本时都标了"若使用配套取数管线"，没有它也能独立把这套思路与质检用起来。

产业链研究（industry-chain）是另一套独立工作流，不在本个股分析插件内。

## 许可

MIT
