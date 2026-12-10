# PACE-RAG · 按需检索评测

*PACE-RAG: A Protocol-Aware Framework for Adaptive Retrieval-Augmented Generation*  
独立作者，ICIIEE 2026 全文录用。

我想检验在共用同一检索索引和生成模型时，按需检索能节省多少端到端时间，以及答案质量的差异有多大。

`Python` `Elasticsearch BM25` `Llama 3.1 8B` `配对 Bootstrap`

## 实验设计

- 在 Natural Questions、TriviaQA 和 HotpotQA 上各固定 500 道题。五种策略共用 BM25 索引和生成模型，同一数据集内逐题比较。
- 用 7,500 条预测评估答案质量，另做 3,000 次观测测量从提问到返回完整答案的耗时。
- 对同一道题的答案 F1 做配对比较。端到端耗时和答案 F1 分别报告。

## 逐题检索与按需检索的比较

| 数据集 | 逐题检索平均耗时 | Adaptive-RAG 等价实现平均耗时 | 耗时降幅 |
| --- | ---: | ---: | ---: |
| Natural Questions | 4.45 秒 | 4.07 秒 | 8.5% |
| TriviaQA | 4.92 秒 | 4.11 秒 | 16.4% |
| HotpotQA | 5.13 秒 | 4.32 秒 | 15.7% |

在这套实验条件下，按需检索在三个数据集上都缩短了平均耗时。按题配对后，三个数据集的 F1 差值的 95% 置信区间均包含 0，回答质量差异的方向仍有不确定性。

数据来自论文终稿表 I 和第 IV 节。

## 项目文档

| 文档 | 内容 |
| --- | --- |
| [评测协议](../docs/pace-rag/experiment-protocol.md) | 五种对照策略、数据集与参数、计分和计时的口径 |

[返回 GitHub 主页](https://github.com/AlistarTour)
