# 深度学习基础

按网络结构、训练过程、稳定性和泛化能力串起基础问题。

[返回知识库](../README.md)

## 要能回答的问题

- MLP、CNN、RNN、LSTM 和 GRU 的结构差异是什么？参数和梯度如何流动？
- 损失函数、激活函数、初始化和学习率如何配合？训练不收敛从哪里排查？
- BatchNorm 与 LayerNorm 的统计维度、训练/推理行为有什么区别？
- 残差连接、Dropout 和超参数调整分别针对什么问题？如何区分欠拟合与过拟合？

## 阅读顺序与笔记

### 前馈网络与视觉骨干

- [CNN](%E5%9F%BA%E6%9C%AC%E5%8D%95%E5%85%83%20-%20CNN/CNN.md)
- [MLP](%E5%9F%BA%E6%9C%AC%E5%8D%95%E5%85%83%20-%20MLP/MLP.md)
- [残差网络 (Resnet)](%E6%AE%8B%E5%B7%AE%E7%BD%91%E7%BB%9C%20%28Resnet%29.md)

### 序列建模

- [seq2seq+attention](seq2seq%2Battention/seq2seq%2Battention.md)
- [LSTM, GRU](%E5%9F%BA%E6%9C%AC%E5%8D%95%E5%85%83%20-%20LSTM%2C%20GRU/LSTM%2C%20GRU.md)
- [RNN](%E5%9F%BA%E6%9C%AC%E5%8D%95%E5%85%83%20-%20RNN/RNN.md)

### 损失、梯度与优化

- [优化器](%E4%BC%98%E5%8C%96%E5%99%A8/%E4%BC%98%E5%8C%96%E5%99%A8.md)
- [学习率调整策略](%E5%AD%A6%E4%B9%A0%E7%8E%87%E8%B0%83%E6%95%B4%E7%AD%96%E7%95%A5/%E5%AD%A6%E4%B9%A0%E7%8E%87%E8%B0%83%E6%95%B4%E7%AD%96%E7%95%A5.md)
- [交叉熵笔记](%E6%8D%9F%E5%A4%B1%E5%87%BD%E6%95%B0/%E4%BA%A4%E5%8F%89%E7%86%B5%E7%AC%94%E8%AE%B0.md)
- [损失函数](%E6%8D%9F%E5%A4%B1%E5%87%BD%E6%95%B0/%E6%8D%9F%E5%A4%B1%E5%87%BD%E6%95%B0.md)
- [权重初始化](%E6%9D%83%E9%87%8D%E5%88%9D%E5%A7%8B%E5%8C%96/%E6%9D%83%E9%87%8D%E5%88%9D%E5%A7%8B%E5%8C%96.md)
- [激活函数](%E6%BF%80%E6%B4%BB%E5%87%BD%E6%95%B0/%E6%BF%80%E6%B4%BB%E5%87%BD%E6%95%B0.md)

### 归一化、正则化与调参

- [BatchNorm](BatchNorm/BatchNorm.md)
- [layer-norm比BatchNorm好在哪里](BatchNorm/layer-norm%E6%AF%94BatchNorm%E5%A5%BD%E5%9C%A8%E5%93%AA%E9%87%8C.md)
- [Trick-Dropout](Trick-Dropout/Trick-Dropout.md)
- [超参数调优](%E7%82%BC%E4%B8%B9%E7%BB%8F%E9%AA%8C%20-%20%E8%B6%85%E5%8F%82%E6%95%B0%E8%B0%83%E4%BC%98/%E8%B6%85%E5%8F%82%E6%95%B0%E8%B0%83%E4%BC%98.md)

### 生成模型与强化学习

- [对抗生成网络](%E5%AF%B9%E6%8A%97%E7%94%9F%E6%88%90%E7%BD%91%E7%BB%9C/%E5%AF%B9%E6%8A%97%E7%94%9F%E6%88%90%E7%BD%91%E7%BB%9C.md)
- [强化学习](%E5%BC%BA%E5%8C%96%E5%AD%A6%E4%B9%A0.md)
