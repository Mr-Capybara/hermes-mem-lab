# 部署记录

## 当前部署状态

Hermes 和 mem0 尚未部署。

当前工作区只有项目文档。

## 预期本地布局

除非后续选择并记录更合适的布局，否则暂定：

```text
third_party/
├── hermes/
└── mem0/
```

备选方式：

- 将 Hermes 源码放在 `third_party/hermes/`
- 如果 mem0 只作为库使用，则用 Python package 方式安装
- 在本文件中记录准确 package version

## Hermes 部署计划

等待来源确认。

准确仓库或来源明确后：

1. 记录 source URL 和所选版本/commit。
2. 将 Hermes clone 或导入到 `third_party/hermes/`。
3. 阅读其安装文档。
4. 确认运行时语言、包管理器和所需服务。
5. 为非 secret 配置创建 `.env.example`。
6. 执行最小本地启动。
7. 运行 smoke tests：
   - 基础用户对话
   - 任务执行
   - 工具调用
   - 如果可用，测试原生记忆写入/读取
8. 在本文件记录命令和结果。

## mem0 部署计划

等待 Hermes 集成形态明确。

初始选项：

1. 将 mem0 作为 package dependency 安装。
2. 将 mem0 源码 clone 到 `third_party/mem0/`。
3. 如果所选设置需要，则以服务形式运行 mem0。

第一次集成应做到：

- 显式的记忆开关
- 在对话/任务事件后写入记忆
- 在 agent 回复/任务规划前检索记忆
- 记录记忆操作，服务于评测

## 环境变量

尚未确定环境变量。

预期类别：

- model provider API keys
- embedding provider API keys 或本地 embedding 配置
- 记忆数据库路径/URL
- agent 运行时配置
- 评测输出目录

等准确依赖明确后，创建 `.env.example`。
