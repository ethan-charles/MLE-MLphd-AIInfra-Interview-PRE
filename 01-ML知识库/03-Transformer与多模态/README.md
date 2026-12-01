# Transformer 与多模态

先把 Attention 的输入输出讲清楚，再比较序列模型、视觉 Transformer 和图文对齐。

[返回知识库](../README.md)

## 要能回答的问题

- Self-Attention 与 Cross-Attention 的 Q、K、V 分别来自哪里？
- 怎样画出 Transformer 的编码器、解码器和残差/归一化结构？
- LSTM、Transformer、ViT 与 Swin 怎样处理序列或图像？
- CLIP 如何组织图文编码和训练目标？与图像分类有什么不同？

## 阅读顺序与笔记

### Attention 与基本结构

- [Self-Attention与Cross-Attention](Self-Attention%E4%B8%8ECross-Attention.md)
- [基础结构](%E5%9F%BA%E7%A1%80%E7%BB%93%E6%9E%84.md)

### 视觉与多模态

- [CLIP](CLIP.md)
- [LSTM、Transformer、ViT与Swin对比](LSTM%E3%80%81Transformer%E3%80%81ViT%E4%B8%8ESwin%E5%AF%B9%E6%AF%94.md)
- [Vision Transformer](Vision%20Transformer.md)

## 延伸到工程实现

[Transformer 组件、张量维度与 GPU 基础](../../02-AI-Infra%E7%9F%A5%E8%AF%86%E5%BA%93/01-%E5%89%8D%E7%BD%AE%E7%9F%A5%E8%AF%86/README.md) · [Attention 算子与性能优化](../../02-AI-Infra%E7%9F%A5%E8%AF%86%E5%BA%93/02-CUDA%E4%B8%8E%E5%B9%B6%E8%A1%8C%E7%BC%96%E7%A8%8B/README.md)
