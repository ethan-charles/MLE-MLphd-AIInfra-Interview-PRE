# ML 知识库

按统计学习、神经网络、语言模型和搜推系统组织面试笔记。复习时先讲问题与假设，再讲目标函数、实现和评估。

[返回首页](../README.md) · [AI Infra](../02-AI-Infra%E7%9F%A5%E8%AF%86%E5%BA%93/README.md) · [简历与项目](../03-%E5%BD%93%E5%89%8D%E7%AE%80%E5%8E%86/README.md)

## 复习顺序

| 专题 | 重点 |
|---|---|
| [统计机器学习](01-%E7%BB%9F%E8%AE%A1%E6%9C%BA%E5%99%A8%E5%AD%A6%E4%B9%A0/README.md) | 回归与分类、树与集成、概率、聚类、特征工程 |
| [深度学习基础](02-%E6%B7%B1%E5%BA%A6%E5%AD%A6%E4%B9%A0%E5%9F%BA%E7%A1%80/README.md) | 网络结构、训练优化、归一化、泛化与调参 |
| [Transformer 与多模态](03-Transformer%E4%B8%8E%E5%A4%9A%E6%A8%A1%E6%80%81/README.md) | Attention、模型结构对比、CLIP |
| [NLP 与语言模型](04-NLP%E4%B8%8E%E8%AF%AD%E8%A8%80%E6%A8%A1%E5%9E%8B/README.md) | 表示、预训练、生成、文本任务与对话 |
| [信息检索](05-%E4%BF%A1%E6%81%AF%E6%A3%80%E7%B4%A2/README.md) | 召回、向量索引、匹配、排序与评估 |
| [推荐系统](06-%E6%8E%A8%E8%8D%90%E7%B3%BB%E7%BB%9F/README.md) | 特征交叉、召回、序列、多任务、反馈偏差 |

## 每个知识点的复习方式

- **讲清楚**：解决什么问题，假设是什么，和相近方法有什么差别。
- **推出来**：目标函数、关键公式、梯度或计算过程。
- **写出来**：伪代码、张量形状、复杂度与边界条件。
- **用起来**：适用数据、评价指标、失败情况，以及与项目的联系。

## 交叉复习

- [基础模型算法流程](01-%E7%BB%9F%E8%AE%A1%E6%9C%BA%E5%99%A8%E5%AD%A6%E4%B9%A0/%E6%A8%A1%E5%9E%8B%E7%AE%97%E6%B3%95%E9%80%9F%E6%9F%A5.md)：配合对应模型正文做手写练习。
- [Transformer 组件与硬件基础](../02-AI-Infra%E7%9F%A5%E8%AF%86%E5%BA%93/01-%E5%89%8D%E7%BD%AE%E7%9F%A5%E8%AF%86/README.md)：把数学表达落实到张量和执行过程。
- [CUDA 算子实践](../02-AI-Infra%E7%9F%A5%E8%AF%86%E5%BA%93/02-CUDA%E4%B8%8E%E5%B9%B6%E8%A1%8C%E7%BC%96%E7%A8%8B/README.md)：沿 Reduce、GEMM、Softmax 和 Attention 练实现。

## 参考阅读

部分笔记参考 [hannawong/MLE-interview](https://github.com/hannawong/MLE-interview)。延伸阅读：[RES-Interview-Notes](https://github.com/km1994/RES-Interview-Notes)、[搜推面试整理](https://mp.weixin.qq.com/s/hYr4PDh9rgsBx18YcKX8eg)。
