# skills

把 Matt Pocock 的原生 skill 串成开发工作流，并为 GitHub/GitLab Issue 提供适配。

## 开发流程

```mermaid
flowchart LR
  A["需求"] --> B["Grill<br/>grilling + domain-modeling"]
  B --> C["go<br/>确定分支"]
  C --> D["Spec<br/>to-spec"]
  D --> E["Tickets<br/>to-tickets + frontier"]
  E --> F{"实现方式"}
  F -->|"TDD"| G["matt-dev-workflow<br/>implement = tdd"]
  F -->|"直接交付"| H["matt-direct-dev-workflow"]
  G --> I["项目门禁<br/>按仓库要求"]
  H --> I
  I --> J["Review<br/>Standards + Spec"]
  J --> K["Commit / 验收记录"]
  K -->|"下一张"| F
  K -->|"全部完成"| L["总验收"]
```

`matt-dev-workflow` 在各阶段之间做编排，并内建完整的 grill、spec、tickets、TDD、review 和 commit 规则。原生阶段技能可调用时用来补充细节，不可调用时不会阻断流程；该技能还会在需求存在阻塞式歧义时先停下来确认。`matt-direct-dev-workflow` 复用同一条前半流程，只把实现改成直接交付。

| 流程节点 | 原生 skill | 产出 |
| --- | --- | --- |
| Grill | 内建 grill；可用时参考 `/grill-with-docs` | 共识、术语、ADR |
| Spec | 内建 spec；可用时参考 `/to-spec` | 可验收的 spec 与 seam |
| Tickets | 内建拆分；可用时参考 `/to-tickets` | tracer-bullet tickets、阻塞边、frontier |
| TDD 实现 | 内建 implement 合同；可用时参考 `/implement`、`/tdd` | 红 → 绿的代码切片 |
| Review | 内建双轴 review；可用时参考 `/code-review` | `Standards`、`Spec` 两轴结论 |

同一时间只推进一张 frontier ticket；完成、审查和记录之后，才进入下一张。

## Issue 扩展

```mermaid
flowchart LR
  I["GitHub / GitLab Issue"] <-->|"当前范围"| A["github-issues<br/>gitlab-issues"]
  A <-->|"查询 / 新建 / 更新 / 评论"| W["github-matt-workflow<br/>gitlab-matt-workflow"]
  W -->|"go 前同步<br/>go 后冻结"| M["matt-dev-workflow"]
```

这两个扩展的主要目的不只是创建一个 Issue，而是在需求逐渐说清时，持续修改 Issue 正文，让它始终表达当前准确的范围：

- `*-issues` 只负责平台读写：创建、搜索、更新正文、评论；不实现需求，也不提交代码。
- `*-matt-workflow` 把 Issue 作为需求锚点：澄清期间的答案会改写正文，`go` 前同步成当前共识，`go` 后冻结，不再修改。
- 两种 workflow 都只操作当前仓库 `origin` 对应的项目，不跨仓库改 Issue。

| Skill | 用途 |
| --- | --- |
| `matt-dev-workflow` | 完整 TDD 开发流程 |
| `matt-direct-dev-workflow` | 非 TDD 的直接交付流程 |
| `github-issues` | GitHub Issue 读写 |
| `gitlab-issues` | GitLab Issue 读写 |
| `github-matt-workflow` | GitHub Issue 锚点 + TDD 开发 |
| `gitlab-matt-workflow` | GitLab Issue 锚点 + TDD 开发 |

## 使用条件

Matt workflow 需要目标仓库先运行 `/setup-matt-pocock-skills`。原生阶段技能不可直接调用时，`matt-dev-workflow` 使用内建规则继续。Issue workflow 还需要当前目录有 git `origin`，并已登录对应的 `gh` 或 `glab`。目前 Issue 适配只组合 `matt-dev-workflow`，没有直接交付版本。
