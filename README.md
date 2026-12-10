# AlistarTour

福州大学软件工程本科生。我做 RAG 检索评测，也参与文档工作台的界面设计、Agent 工具开发和接口联调。

## 代表项目

### PACE-RAG · 检索策略评测

独立作者，ICIIEE 2026 全文录用。我在 3 个公开数据集上比较 5 种检索策略，分别评估回答质量与从提问到返回完整答案的耗时。

[实验设计与结果](projects/pace-rag.md)

### Second Ink · 文档核验与 Agent 派单

团队项目。我负责工作台界面与交互，参与 TypeScript 查表与派单工具开发。联调时复测了人工确认流程，同一笔派单确认两次只生成一条待办。

[工程案例与验收](projects/second-ink.md)

### Pathfinding · 网格寻路可视化

Java / Processing 团队课程项目。我实现了 BFS 和路径回溯，把 Dijkstra 改为按地形计价，并实现最多四组起终点的独立寻路。

[团队仓库](https://github.com/xuan20070819/CS183-Pathfinding-demonstrator) · [已合并的多组寻路 PR](https://github.com/xuan20070819/CS183-Pathfinding-demonstrator/pull/17)

### DocSure · 单据差异复核

我接手团队的既有原型，实现差异字段与两份单据原文的并排复核，并交付可编辑的 Figma 原型和前端交互清单。

## 其他实践

- 在 **RAGFlow 暑期科研项目**中，我按问题类型调整知识库检索参数。逐题复核发现 44 道测试题中有 19 道与分类示例重合，并在答辩中说明了它对评测的影响。
- **卫戍协议**是基于 Node.js 和 WebSocket 的非官方同人联机原型，包含房间同步、断线恢复与 Windows 打包。[项目仓库](https://github.com/AlistarTour/GarrisonProtocol-Simulation)
