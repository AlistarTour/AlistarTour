# AlistarTour

福州大学软件工程本科生。我做 RAG 检索评测，也参与文档工作台的界面设计、Agent 工具开发和接口联调。

## 代表项目

### PACE-RAG · 检索策略评测

独立作者，ICIIEE 2026 全文录用。在 3 个公开数据集上比较 5 种检索策略，分别评估回答质量和端到端耗时。

`Python` `Elasticsearch BM25` `Llama 3.1 8B` `配对 Bootstrap`

[实验设计与结果](projects/pace-rag.md) · [评测协议](docs/pace-rag/experiment-protocol.md)

### Second Ink · 文档核验与 Agent 派单

负责团队工作台的界面与交互，参与查表、派单工具开发和接口联调。复测中，同一笔派单确认两次只生成一条待办。

`TypeScript` `Node.js` `Express` `MySQL` `Agent 工具调用`

[工程案例](projects/second-ink.md) · [架构与交互](docs/second-ink/architecture.md) · [回归验证](docs/second-ink/validation.md)

### Pathfinding · 网格寻路可视化

在团队课程项目中实现 BFS 与路径回溯，将 Dijkstra 改为按地形计价，并实现最多四组起终点的独立寻路。

`Java` `Processing` `BFS` `Dijkstra` `A*`

[运行与复现](projects/pathfinding.md) · [已合并的多组寻路 PR](https://github.com/xuan20070819/CS183-Pathfinding-demonstrator/pull/17)

### DocSure · 单据差异复核

接手团队的既有原型，实现差异字段与两份单据原文的并排复核，交付可编辑的 Figma 原型与前端交互清单。

`Figma` `Lottie` `界面状态` `原文证据定位`

[复核流程与设计交付](projects/docsure.md)

## 其他实践

### RAGFlow · 知识库检索策略

按问题类型调整检索参数。逐题复核发现 44 道测试题中有 19 道与分类示例完全重合，并在答辩中说明了它对评测的影响。

`RAGFlow` `bge-small-zh-v1.5` `混合检索` `Rerank` `Recall@10`

[动态路由与评测复盘](projects/ragflow.md)

### 卫戍协议 · 同人联机原型

非官方联机原型，支持房间同步与断线恢复，提供 Windows 便携版。

`Node.js` `WebSocket` `Electron` `Windows 打包`

[项目仓库](https://github.com/AlistarTour/GarrisonProtocol-Simulation) · [开发文档](https://github.com/AlistarTour/GarrisonProtocol-Simulation/blob/main/docs/%E5%BC%80%E5%8F%91%E6%96%87%E6%A1%A3.md)
