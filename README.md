# Hermes 记忆实验室

本仓库是一个长期技术探索项目的工作区，主题是 agent 记忆系统及其自进化能力。

当前阶段只关注：

1. 部署并跑通一个基于 Hermes 的本地 agent。
2. 接入一个可扩展的记忆层，起点使用 mem0。
3. 构建或接入评测场景，对比有记忆 agent 与无记忆 baseline 的实际效果。

记忆系统优化、生产级稳定性、真实业务场景验证等后续阶段，当前先不展开。

## 后续 Codex 会话快速入口

请按顺序先读这些文件：

1. [项目简介](docs/00-project-brief.md)
2. [当前状态](docs/03-current-status.md)
3. [阶段规划](docs/01-stage-plan.md)
4. [项目规则](docs/02-project-rules.md)
5. [部署记录](docs/06-deployment.md)

然后从 [当前状态](docs/03-current-status.md) 里的“当前 TODO”继续推进。

## 仓库结构

```text
.
├── README.md
├── docs/
│   ├── 00-project-brief.md
│   ├── 01-stage-plan.md
│   ├── 02-project-rules.md
│   ├── 03-current-status.md
│   ├── 04-decisions.md
│   ├── 05-experiment-log.md
│   ├── 06-deployment.md
│   ├── 07-evaluation-plan.md
│   └── templates/
│       ├── decision-record.md
│       └── experiment-record.md
├── experiments/
│   └── README.md
├── scripts/
│   └── README.md
└── third_party/
    └── README.md
```

## 当前状态

工作区目前只完成了项目文档初始化。Hermes 和 mem0 尚未部署。

在 clone 或安装 Hermes 前，需要先确认准确的上游仓库或内部来源。mem0 可以在本地 agent 部署形态确定后，再选择通过公开包或源码仓库接入。
