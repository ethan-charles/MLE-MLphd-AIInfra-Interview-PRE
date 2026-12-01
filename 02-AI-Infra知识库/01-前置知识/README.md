# 前置知识与硬件

先建立模型计算、软件执行和硬件资源之间的对应关系，再进入 CUDA、通信与部署。

[返回知识库](../README.md)

## 要能回答的问题

- Python/C++ 对象、内存和调用边界如何影响性能？GPU 环境问题怎样逐层定位？
- 能否沿 Transformer 前向过程写出关键张量形状，并估算参数与计算量？
- CPU、GPU、NPU 的并行方式有什么差异？SM、Warp、Cache 和显存分别负责什么？
- PCIe、NVLink、GPUDirect、RDMA 与集合通信分别位于哪一层？

## 阅读顺序与笔记

### 编程、数学与环境

- [环境搭建](%E7%8E%AF%E5%A2%83%E6%90%AD%E5%BB%BA/%E7%8E%AF%E5%A2%83%E6%90%AD%E5%BB%BA.md)
- [第1章-编程语言基础](%E7%AC%AC1%E7%AB%A0-%E7%BC%96%E7%A8%8B%E8%AF%AD%E8%A8%80%E5%9F%BA%E7%A1%80.md)
- [第2章-数学基础](%E7%AC%AC2%E7%AB%A0-%E6%95%B0%E5%AD%A6%E5%9F%BA%E7%A1%80.md)

### Transformer 组件与前向过程

- [AI Infra工程师为什么必须懂Transformer](Transformer/3.1%20AI%20Infra%E5%B7%A5%E7%A8%8B%E5%B8%88%E4%B8%BA%E4%BB%80%E4%B9%88%E5%BF%85%E9%A1%BB%E6%87%82Transformer.md)
- [Transformer全貌及代码实现](Transformer/3.2%20Transformer%E5%85%A8%E8%B2%8C%E5%8F%8A%E4%BB%A3%E7%A0%81%E5%AE%9E%E7%8E%B0.md)
- [Self-Attention机制深入理解](Transformer/3.3%20Self-Attention%E6%9C%BA%E5%88%B6%E6%B7%B1%E5%85%A5%E7%90%86%E8%A7%A3.md)
- [Transformer前馈网络FFN深入理解](Transformer/3.4%20Transformer%E5%89%8D%E9%A6%88%E7%BD%91%E7%BB%9CFFN%E6%B7%B1%E5%85%A5%E7%90%86%E8%A7%A3.md)
- [Transformer位置编码深入理解](Transformer/3.5%20Transformer%E4%BD%8D%E7%BD%AE%E7%BC%96%E7%A0%81%E6%B7%B1%E5%85%A5%E7%90%86%E8%A7%A3.md)
- [LayerNorm与残差连接深入理解](Transformer/3.6%20LayerNorm%E4%B8%8E%E6%AE%8B%E5%B7%AE%E8%BF%9E%E6%8E%A5%E6%B7%B1%E5%85%A5%E7%90%86%E8%A7%A3.md)
- [Transformer Decoder Block完整解析](Transformer/3.7%20Transformer%20Decoder%20Block%E5%AE%8C%E6%95%B4%E8%A7%A3%E6%9E%90.md)
- [从Transformer到LLM自回归生成深入理解](Transformer/3.8%20%E4%BB%8ETransformer%E5%88%B0LLM%E8%87%AA%E5%9B%9E%E5%BD%92%E7%94%9F%E6%88%90%E6%B7%B1%E5%85%A5%E7%90%86%E8%A7%A3.md)
- [Tokenization与词嵌入](Transformer/3.9%20Tokenization%E4%B8%8E%E8%AF%8D%E5%B5%8C%E5%85%A5.md)
- [Transformer架构快速入门](Transformer/Transformer%E6%9E%B6%E6%9E%84%E5%BF%AB%E9%80%9F%E5%85%A5%E9%97%A8.md)
- [第3章-Transformer架构详解](%E7%AC%AC3%E7%AB%A0-Transformer%E6%9E%B6%E6%9E%84%E8%AF%A6%E8%A7%A3.md)

### PyTorch 与执行框架

- [PyTorch框架入门](PyTorch/PyTorch%E6%A1%86%E6%9E%B6%E5%85%A5%E9%97%A8.md)
- [第4章-PyTorch框架](%E7%AC%AC4%E7%AB%A0-PyTorch%E6%A1%86%E6%9E%B6.md)

### 硬件架构与 GPU

- [gpu-basics](GPU/gpu-basics.md)
- [nvidia-gpu-evolution](GPU/nvidia-gpu-evolution.md)
- [CPU](%E7%A1%AC%E4%BB%B6%E4%BD%93%E7%B3%BB%E7%BB%93%E6%9E%84/CPU.md)
- [GPU](%E7%A1%AC%E4%BB%B6%E4%BD%93%E7%B3%BB%E7%BB%93%E6%9E%84/GPU.md)
- [NPU](%E7%A1%AC%E4%BB%B6%E4%BD%93%E7%B3%BB%E7%BB%93%E6%9E%84/NPU.md)
- [第5章-GPU硬件概论](%E7%AC%AC5%E7%AB%A0-GPU%E7%A1%AC%E4%BB%B6%E6%A6%82%E8%AE%BA.md)

### 互联与通信基础

- [第6章-集合通信基础](%E7%AC%AC6%E7%AB%A0-%E9%9B%86%E5%90%88%E9%80%9A%E4%BF%A1%E5%9F%BA%E7%A1%80.md)
- [GPUDirect](%E9%80%9A%E4%BF%A1%E4%B8%8E%E4%BA%92%E8%81%94/GPUDirect/GPUDirect.md)
- [rdma](%E9%80%9A%E4%BF%A1%E4%B8%8E%E4%BA%92%E8%81%94/InfiniBand%E4%B8%8ERDMA/rdma.md)
- [RDMA_Aware_Programming_user_manual](%E9%80%9A%E4%BF%A1%E4%B8%8E%E4%BA%92%E8%81%94/InfiniBand%E4%B8%8ERDMA/RDMA_Aware_Programming_user_manual.md) · [PDF](%E9%80%9A%E4%BF%A1%E4%B8%8E%E4%BA%92%E8%81%94/InfiniBand%E4%B8%8ERDMA/RDMA_Aware_Programming_user_manual.pdf)
- [roce](%E9%80%9A%E4%BF%A1%E4%B8%8E%E4%BA%92%E8%81%94/InfiniBand%E4%B8%8ERDMA/roce.md)
- [参考资料](%E9%80%9A%E4%BF%A1%E4%B8%8E%E4%BA%92%E8%81%94/InfiniBand%E4%B8%8ERDMA/%E5%8F%82%E8%80%83%E8%B5%84%E6%96%99.md)
- [PCIe](%E9%80%9A%E4%BF%A1%E4%B8%8E%E4%BA%92%E8%81%94/PCIe/PCIe.md)
- [互联拓扑](%E9%80%9A%E4%BF%A1%E4%B8%8E%E4%BA%92%E8%81%94/%E4%BA%92%E8%81%94%E6%8B%93%E6%89%91/%E4%BA%92%E8%81%94%E6%8B%93%E6%89%91.md)
- [片上互联NoC](%E9%80%9A%E4%BF%A1%E4%B8%8E%E4%BA%92%E8%81%94/%E7%89%87%E4%B8%8A%E4%BA%92%E8%81%94NoC/%E7%89%87%E4%B8%8A%E4%BA%92%E8%81%94NoC.md)
- [集合通信入门](%E9%80%9A%E4%BF%A1%E4%B8%8E%E4%BA%92%E8%81%94/%E9%9B%86%E5%90%88%E9%80%9A%E4%BF%A1%E5%85%A5%E9%97%A8.md)
