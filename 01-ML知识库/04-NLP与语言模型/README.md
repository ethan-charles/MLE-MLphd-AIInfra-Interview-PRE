# NLP 与语言模型

按文本表示、预训练目标、生成方法和具体任务复习；比较模型时同时说清结构、目标和使用方式。

[返回知识库](../README.md)

## 要能回答的问题

- Word2vec、Subword 和句向量各自表示什么？如何评价表示效果？
- BERT 与 GPT 的注意力约束和预训练目标如何不同？T5、BART 等如何组织输入输出？
- 解码策略如何控制确定性、多样性、重复和生成长度？
- 分类、序列标注、摘要和任务型对话分别怎样构造训练数据与评估？

## 阅读顺序与笔记

### 词、子词与句子表示

- [句向量模型综述](%E5%8F%A5%E5%90%91%E9%87%8F%E6%A8%A1%E5%9E%8B%E7%BB%BC%E8%BF%B0.md)
- [Word2vec](%E8%AF%AD%E8%A8%80%E6%A8%A1%E5%9E%8B/0.%20Word2vec/Word2vec.md) · [PDF](%E8%AF%AD%E8%A8%80%E6%A8%A1%E5%9E%8B/0.%20Word2vec/Word2vec.pdf)
- [早期预训练模型：LSA, Word2vec, GLoVe, FastText, Elmo](%E8%AF%AD%E8%A8%80%E6%A8%A1%E5%9E%8B/1.%E6%97%A9%E6%9C%9F%E9%A2%84%E8%AE%AD%E7%BB%83%E6%A8%A1%E5%9E%8B%EF%BC%9ALSA%2C%20Word2vec%2C%20GLoVe%2C%20FastText%2C%20Elmo/%E6%97%A9%E6%9C%9F%E9%A2%84%E8%AE%AD%E7%BB%83%E6%A8%A1%E5%9E%8B%EF%BC%9ALSA%2C%20Word2vec%2C%20GLoVe%2C%20FastText%2C%20Elmo.md) · [PDF](%E8%AF%AD%E8%A8%80%E6%A8%A1%E5%9E%8B/1.%E6%97%A9%E6%9C%9F%E9%A2%84%E8%AE%AD%E7%BB%83%E6%A8%A1%E5%9E%8B%EF%BC%9ALSA%2C%20Word2vec%2C%20GLoVe%2C%20FastText%2C%20Elmo/%E6%97%A9%E6%9C%9F%E9%A2%84%E8%AE%AD%E7%BB%83%E6%A8%A1%E5%9E%8B%EF%BC%9ALSA%2C%20Word2vec%2C%20GLoVe%2C%20FastText%2C%20Elmo.pdf)
- [subword](%E8%AF%AD%E8%A8%80%E6%A8%A1%E5%9E%8B/subword/subword.md) · [PDF](%E8%AF%AD%E8%A8%80%E6%A8%A1%E5%9E%8B/subword/subword.pdf)

### Transformer 实现与复杂度

- [Transformer](%E8%AF%AD%E8%A8%80%E6%A8%A1%E5%9E%8B/2.Transformer/Transformer.md) · [PDF](%E8%AF%AD%E8%A8%80%E6%A8%A1%E5%9E%8B/2.Transformer/Transformer.pdf)
- [Transformer核心代码+细节](%E8%AF%AD%E8%A8%80%E6%A8%A1%E5%9E%8B/5.Transformer%E6%A0%B8%E5%BF%83%E4%BB%A3%E7%A0%81%2B%E7%BB%86%E8%8A%82/Transformer%E6%A0%B8%E5%BF%83%E4%BB%A3%E7%A0%81%2B%E7%BB%86%E8%8A%82.md) · [PDF](%E8%AF%AD%E8%A8%80%E6%A8%A1%E5%9E%8B/5.Transformer%E6%A0%B8%E5%BF%83%E4%BB%A3%E7%A0%81%2B%E7%BB%86%E8%8A%82/Transformer%E6%A0%B8%E5%BF%83%E4%BB%A3%E7%A0%81%2B%E7%BB%86%E8%8A%82.pdf)
- [z. 降低Transformer复杂度的方法](%E8%AF%AD%E8%A8%80%E6%A8%A1%E5%9E%8B/z.%20%E9%99%8D%E4%BD%8ETransformer%E5%A4%8D%E6%9D%82%E5%BA%A6%E7%9A%84%E6%96%B9%E6%B3%95.md) · [PDF](%E8%AF%AD%E8%A8%80%E6%A8%A1%E5%9E%8B/z.%20%E9%99%8D%E4%BD%8ETransformer%E5%A4%8D%E6%9D%82%E5%BA%A6%E7%9A%84%E6%96%B9%E6%B3%95.pdf)

### 预训练模型与压缩

- [GPT](%E8%AF%AD%E8%A8%80%E6%A8%A1%E5%9E%8B/3.GPT/GPT.md) · [PDF](%E8%AF%AD%E8%A8%80%E6%A8%A1%E5%9E%8B/3.GPT/GPT.pdf)
- [BERT](%E8%AF%AD%E8%A8%80%E6%A8%A1%E5%9E%8B/4.BERT/BERT.md) · [PDF](%E8%AF%AD%E8%A8%80%E6%A8%A1%E5%9E%8B/4.BERT/BERT.pdf)
- [BERT细节](%E8%AF%AD%E8%A8%80%E6%A8%A1%E5%9E%8B/6.BERT%E7%BB%86%E8%8A%82/BERT%E7%BB%86%E8%8A%82.md) · [PDF](%E8%AF%AD%E8%A8%80%E6%A8%A1%E5%9E%8B/6.BERT%E7%BB%86%E8%8A%82/BERT%E7%BB%86%E8%8A%82.pdf)
- [Roberta_ALBERT_XLNet](%E8%AF%AD%E8%A8%80%E6%A8%A1%E5%9E%8B/7.Roberta_ALBERT_XLNet/Roberta_ALBERT_XLNet.md) · [PDF](%E8%AF%AD%E8%A8%80%E6%A8%A1%E5%9E%8B/7.Roberta_ALBERT_XLNet/Roberta_ALBERT_XLNet.pdf)
- [BERT压缩](%E8%AF%AD%E8%A8%80%E6%A8%A1%E5%9E%8B/BERT%E5%8E%8B%E7%BC%A9.md) · [PDF](%E8%AF%AD%E8%A8%80%E6%A8%A1%E5%9E%8B/BERT%E5%8E%8B%E7%BC%A9.pdf)
- [ERNIE](%E8%AF%AD%E8%A8%80%E6%A8%A1%E5%9E%8B/ERNIE.md)
- [SpanBERT](%E8%AF%AD%E8%A8%80%E6%A8%A1%E5%9E%8B/SpanBERT.md)
- [T5 - Transfer Text-to-Text Transformer](%E8%AF%AD%E8%A8%80%E6%A8%A1%E5%9E%8B/T5%20-%20Transfer%20Text-to-Text%20Transformer.md)
- [介绍几个语言生成的预训练模型](%E8%AF%AD%E8%A8%80%E6%A8%A1%E5%9E%8B/%E4%BB%8B%E7%BB%8D%E5%87%A0%E4%B8%AA%E8%AF%AD%E8%A8%80%E7%94%9F%E6%88%90%E7%9A%84%E9%A2%84%E8%AE%AD%E7%BB%83%E6%A8%A1%E5%9E%8B.md)
- [跨语言模型](%E8%AF%AD%E8%A8%80%E6%A8%A1%E5%9E%8B/%E8%B7%A8%E8%AF%AD%E8%A8%80%E6%A8%A1%E5%9E%8B.md)

### 生成、解码与提示学习

- [Decoding 方法](Decoding%20%E6%96%B9%E6%B3%95.md)
- [Prompt-Learning](Prompt-Learning.md)
- [语言生成中的copy mechanism简介](%E8%AF%AD%E8%A8%80%E7%94%9F%E6%88%90%E4%B8%AD%E7%9A%84copy%20mechanism%E7%AE%80%E4%BB%8B.md)

### 分类、标注与摘要

- [LSTM+CRF\[2015\]](%E5%91%BD%E5%90%8D%E5%AE%9E%E4%BD%93%E8%AF%86%E5%88%AB/LSTM%2BCRF%5B2015%5D.md)
- [词性标注(POS tagging) 入门级教程 -- HMM和CRF](%E5%91%BD%E5%90%8D%E5%AE%9E%E4%BD%93%E8%AF%86%E5%88%AB/%E8%AF%8D%E6%80%A7%E6%A0%87%E6%B3%A8%28POS%20tagging%29%20%E5%85%A5%E9%97%A8%E7%BA%A7%E6%95%99%E7%A8%8B%20--%20HMM%E5%92%8CCRF.md)
- [文本分类](%E6%96%87%E6%9C%AC%E5%88%86%E7%B1%BB.md)
- [关键词提取](%E6%96%87%E6%9C%AC%E6%91%98%E8%A6%81/%E5%85%B3%E9%94%AE%E8%AF%8D%E6%8F%90%E5%8F%96.md)
- [文本摘要经典模型综述](%E6%96%87%E6%9C%AC%E6%91%98%E8%A6%81/%E6%96%87%E6%9C%AC%E6%91%98%E8%A6%81%E7%BB%8F%E5%85%B8%E6%A8%A1%E5%9E%8B%E7%BB%BC%E8%BF%B0.md)

### 对话系统

- [\[🤖机器对话\] 对话理解：意图识别 & 槽位填充](%E6%9C%BA%E5%99%A8%E5%AF%B9%E8%AF%9D/%5B%F0%9F%A4%96%E6%9C%BA%E5%99%A8%E5%AF%B9%E8%AF%9D%5D%20%E5%AF%B9%E8%AF%9D%E7%90%86%E8%A7%A3%EF%BC%9A%E6%84%8F%E5%9B%BE%E8%AF%86%E5%88%AB%20%26%20%E6%A7%BD%E4%BD%8D%E5%A1%AB%E5%85%85.md)
- [GALAXY：基于半监督学习的任务型对话预训练模型](%E6%9C%BA%E5%99%A8%E5%AF%B9%E8%AF%9D/GALAXY%EF%BC%9A%E5%9F%BA%E4%BA%8E%E5%8D%8A%E7%9B%91%E7%9D%A3%E5%AD%A6%E4%B9%A0%E7%9A%84%E4%BB%BB%E5%8A%A1%E5%9E%8B%E5%AF%B9%E8%AF%9D%E9%A2%84%E8%AE%AD%E7%BB%83%E6%A8%A1%E5%9E%8B.md)
- [Task-Oriented Dialog 端到端生成](%E6%9C%BA%E5%99%A8%E5%AF%B9%E8%AF%9D/Task-Oriented%20Dialog%20%E7%AB%AF%E5%88%B0%E7%AB%AF%E7%94%9F%E6%88%90.md)
