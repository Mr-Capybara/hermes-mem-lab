# 当前状态

最后更新：2026-07-07

## 工作区检查

- 工作目录：`/Users/yinzehua/code/hermes-mem-lab`
- 初始状态：空目录
- 首次检查时的 git 状态：不是 git 仓库
- 初始化前已有项目文件：无

## 已完成

- 已创建适合长期项目接续的文档结构。
- 已记录项目范围、阶段规划、规则、部署记录、评测计划和记录模板。
- 已添加基础 `.gitignore`，覆盖 secret、依赖、缓存和大体积实验输出。
- 已初始化本地 git 仓库，用于跟踪项目演进。
- 已将项目文档整体改为中文表达，保留必要技术名词和文件名。

## 当前 TODO

1. 确认准确的 Hermes 上游仓库或内部来源。
2. 将 Hermes clone 或导入到已记录位置，暂定 `third_party/hermes/`。
3. 确认 Hermes 运行时要求和最小本地运行命令。
4. 在 Hermes 部署形态清楚后，安装或 clone mem0。
5. 明确所需 key 和 provider 后，创建 `.env.example`。
6. 运行第一次 Hermes smoke test。
7. 记录 Hermes 原生记忆行为和存储格式。

## 未决问题

- 应使用哪个准确的 Hermes 项目？
  - 用户描述的 Hermes 是一个轻量、易修改、带原生记忆系统的 agent 基座。
  - 公开搜索 “Hermes Agent” 的结果还不足以安全确认 canonical repository。
- 外部依赖应使用 git submodule、`third_party/` 下的普通 clone，还是 package dependency？
- 本地 smoke test 使用哪个模型 provider？
- 第一次 mem0 部署应使用公开 Python package、源码 checkout，还是本地服务形态？

## 当前阻塞

- 在准确 upstream/source 确认前，不能安全部署 Hermes。
- clone 仓库或安装包可能需要网络访问或用户授权。

## 下一步建议

先确认 Hermes 仓库或来源，然后优先部署 Hermes。等 Hermes 能跑通最小对话/任务循环后，再把 mem0 作为外部记忆 adapter 接入，同时保留无记忆模式作为 baseline。
