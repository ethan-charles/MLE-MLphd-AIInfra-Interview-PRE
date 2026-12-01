# 分布式训练

从显存账本和通信原语出发，再决定数据、张量、流水线、上下文与专家并行如何组合。

[返回知识库](../README.md)

## 要能回答的问题

- 模型参数、梯度、优化器状态与激活各占多少显存？怎样判断主要瓶颈？
- AllReduce、AllGather、ReduceScatter、All-to-All 的输入输出语义是什么？
- DDP 与 ZeRO 各自切分什么？通信与显存之间如何权衡？
- TP、PP、CP、EP 与混合并行如何影响通信拓扑、流水线气泡和扩展效率？

## 阅读顺序与笔记

### 启动与训练全景

- [分布式训练总论](1.1%20%E5%88%86%E5%B8%83%E5%BC%8F%E8%AE%AD%E7%BB%83%E6%80%BB%E8%AE%BA.md)
- [环境搭建与分布式启动](1.2%20%E7%8E%AF%E5%A2%83%E6%90%AD%E5%BB%BA%E4%B8%8E%E5%88%86%E5%B8%83%E5%BC%8F%E5%90%AF%E5%8A%A8.md)
- [第1章-分布式训练总论](%E7%AC%AC1%E7%AB%A0-%E5%88%86%E5%B8%83%E5%BC%8F%E8%AE%AD%E7%BB%83%E6%80%BB%E8%AE%BA.md)

### 通信原语、MPI 与 NCCL

- [集合通信原语详解](2.1%20%E9%9B%86%E5%90%88%E9%80%9A%E4%BF%A1%E5%8E%9F%E8%AF%AD%E8%AF%A6%E8%A7%A3.md)
- [第2章-集合通信原语](%E7%AC%AC2%E7%AB%A0-%E9%9B%86%E5%90%88%E9%80%9A%E4%BF%A1%E5%8E%9F%E8%AF%AD.md)
- [MPI编程与通信](%E9%9B%86%E5%90%88%E9%80%9A%E4%BF%A1/MPI/MPI%E7%BC%96%E7%A8%8B%E4%B8%8E%E9%80%9A%E4%BF%A1.md)
- [NCCL通信原理](%E9%9B%86%E5%90%88%E9%80%9A%E4%BF%A1/NCCL/NCCL%E9%80%9A%E4%BF%A1%E5%8E%9F%E7%90%86.md)

### 优化器、精度与显存

- [优化器原理与显存开销分析](3.1%20%E4%BC%98%E5%8C%96%E5%99%A8%E5%8E%9F%E7%90%86%E4%B8%8E%E6%98%BE%E5%AD%98%E5%BC%80%E9%94%80%E5%88%86%E6%9E%90.md)
- [第3章-优化器](%E7%AC%AC3%E7%AB%A0-%E4%BC%98%E5%8C%96%E5%99%A8.md)
- [第8章-混合精度与显存优化](%E7%AC%AC8%E7%AB%A0-%E6%B7%B7%E5%90%88%E7%B2%BE%E5%BA%A6%E4%B8%8E%E6%98%BE%E5%AD%98%E4%BC%98%E5%8C%96.md)
- [训练显存与并行概览](%E8%AE%AD%E7%BB%83%E4%B8%8E%E6%98%BE%E5%AD%98%E5%9F%BA%E7%A1%80/%E8%AE%AD%E7%BB%83%E6%98%BE%E5%AD%98%E4%B8%8E%E5%B9%B6%E8%A1%8C%E6%A6%82%E8%A7%88.md)

### 数据并行与 ZeRO

- [数据并行详解](4.1%20%E6%95%B0%E6%8D%AE%E5%B9%B6%E8%A1%8C%E8%AF%A6%E8%A7%A3.md)
- [PyTorch 数据并行从原理到实战](4.2%20PyTorch%20%E6%95%B0%E6%8D%AE%E5%B9%B6%E8%A1%8C%E4%BB%8E%E5%8E%9F%E7%90%86%E5%88%B0%E5%AE%9E%E6%88%98.md)
- [第4章-数据并行](%E7%AC%AC4%E7%AB%A0-%E6%95%B0%E6%8D%AE%E5%B9%B6%E8%A1%8C.md)
- [第5章-ZeRO系列](%E7%AC%AC5%E7%AB%A0-ZeRO%E7%B3%BB%E5%88%97.md)

### 张量与流水线并行

- [第6章-张量并行与序列并行](%E7%AC%AC6%E7%AB%A0-%E5%BC%A0%E9%87%8F%E5%B9%B6%E8%A1%8C%E4%B8%8E%E5%BA%8F%E5%88%97%E5%B9%B6%E8%A1%8C.md)
- [第7章-流水线并行](%E7%AC%AC7%E7%AB%A0-%E6%B5%81%E6%B0%B4%E7%BA%BF%E5%B9%B6%E8%A1%8C.md)

### 长序列、MoE 与混合并行

- [第9章-长序列训练与上下文并行](%E7%AC%AC9%E7%AB%A0-%E9%95%BF%E5%BA%8F%E5%88%97%E8%AE%AD%E7%BB%83%E4%B8%8E%E4%B8%8A%E4%B8%8B%E6%96%87%E5%B9%B6%E8%A1%8C.md)
- [第10章-MoE并行](%E7%AC%AC10%E7%AB%A0-MoE%E5%B9%B6%E8%A1%8C.md)
- [第11章-3D并行与混合并行策略](%E7%AC%AC11%E7%AB%A0-3D%E5%B9%B6%E8%A1%8C%E4%B8%8E%E6%B7%B7%E5%90%88%E5%B9%B6%E8%A1%8C%E7%AD%96%E7%95%A5.md)

## 通信代码练习

[MPI 示例：点对点、Broadcast 与 Gather](%E9%9B%86%E5%90%88%E9%80%9A%E4%BF%A1/MPI/src)
