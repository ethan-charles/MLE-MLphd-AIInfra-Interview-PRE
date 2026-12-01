# 信息检索

围绕召回、匹配、排序和评估梳理检索系统，而不是逐篇背模型名。

[返回知识库](../README.md)

## 要能回答的问题

- 稀疏检索、向量检索与交互式匹配各有什么成本和适用场景？
- BM25、双塔与 ColBERT 怎样处理 query/document 交互？
- Faiss 的索引和量化方案如何影响内存、查询速度与召回率？
- Pointwise、Pairwise、Listwise 与排序指标如何对应？离线提升如何验证？

## 阅读顺序与笔记

### 检索基础与经典方法

- [BM25](BM25/BM25.md) · [PDF](BM25/BM25.pdf)
- [IR经典模型](IR%E7%BB%8F%E5%85%B8%E6%A8%A1%E5%9E%8B/IR%E7%BB%8F%E5%85%B8%E6%A8%A1%E5%9E%8B.md) · [PDF](IR%E7%BB%8F%E5%85%B8%E6%A8%A1%E5%9E%8B/IR%E7%BB%8F%E5%85%B8%E6%A8%A1%E5%9E%8B.pdf)
- [IR综述](IR%E7%BB%BC%E8%BF%B0.md) · [PDF](IR%E7%BB%BC%E8%BF%B0.pdf)
- [pagerank&HIT](pagerank%26HIT/pagerank%26HIT.md) · [PDF](pagerank%26HIT/pagerank%26HIT.pdf)

### 向量表示、索引与交互

- [Faiss](Faiss/Faiss.md) · [PDF](Faiss/Faiss.pdf)
- [ColBERT](%E4%B8%8A%E4%B8%8B%E6%96%87%E8%BF%9F%E4%BA%A4%E4%BA%92-ColBERT/ColBERT.md) · [PDF](%E4%B8%8A%E4%B8%8B%E6%96%87%E8%BF%9F%E4%BA%A4%E4%BA%92-ColBERT/ColBERT.pdf)
- [句子相似度对比学习-SimCSE](%E5%8F%A5%E5%AD%90%E7%9B%B8%E4%BC%BC%E5%BA%A6%E5%AF%B9%E6%AF%94%E5%AD%A6%E4%B9%A0-SimCSE/%E5%8F%A5%E5%AD%90%E7%9B%B8%E4%BC%BC%E5%BA%A6%E5%AF%B9%E6%AF%94%E5%AD%A6%E4%B9%A0-SimCSE.md) · [PDF](%E5%8F%A5%E5%AD%90%E7%9B%B8%E4%BC%BC%E5%BA%A6%E5%AF%B9%E6%AF%94%E5%AD%A6%E4%B9%A0-SimCSE/%E5%8F%A5%E5%AD%90%E7%9B%B8%E4%BC%BC%E5%BA%A6%E5%AF%B9%E6%AF%94%E5%AD%A6%E4%B9%A0-SimCSE.pdf)

### 排序目标与评价指标

- [Learning-to-Rank指标](Learning-to-Rank%E6%8C%87%E6%A0%87/Learning-to-Rank%E6%8C%87%E6%A0%87.md) · [PDF](Learning-to-Rank%E6%8C%87%E6%A0%87/Learning-to-Rank%E6%8C%87%E6%A0%87.pdf)
- [Learning-to-Rank损失函数](Learning-to-Rank%E6%8D%9F%E5%A4%B1%E5%87%BD%E6%95%B0/Learning-to-Rank%E6%8D%9F%E5%A4%B1%E5%87%BD%E6%95%B0.md) · [PDF](Learning-to-Rank%E6%8D%9F%E5%A4%B1%E5%87%BD%E6%95%B0/Learning-to-Rank%E6%8D%9F%E5%A4%B1%E5%87%BD%E6%95%B0.pdf)

### 个性化搜索

- [京东个性化搜索](%E4%BA%AC%E4%B8%9C%E4%B8%AA%E6%80%A7%E5%8C%96%E6%90%9C%E7%B4%A2/%E4%BA%AC%E4%B8%9C%E4%B8%AA%E6%80%A7%E5%8C%96%E6%90%9C%E7%B4%A2.md) · [PDF](%E4%BA%AC%E4%B8%9C%E4%B8%AA%E6%80%A7%E5%8C%96%E6%90%9C%E7%B4%A2/%E4%BA%AC%E4%B8%9C%E4%B8%AA%E6%80%A7%E5%8C%96%E6%90%9C%E7%B4%A2.pdf)
