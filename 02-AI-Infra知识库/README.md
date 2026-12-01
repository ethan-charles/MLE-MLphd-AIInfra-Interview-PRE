# AI Infra 知识库

围绕“模型如何执行、资源花在哪里、怎样保证正确并提高效率”整理复习材料。

[返回首页](../README.md) · [ML 知识库](../01-ML%E7%9F%A5%E8%AF%86%E5%BA%93/README.md) · [简历与项目](../03-%E5%BD%93%E5%89%8D%E7%AE%80%E5%8E%86/README.md)

## 复习主线

| 阶段 | 专题 | 要讲清的主线 |
|---|---|---|
| 1 | [前置知识与硬件](01-%E5%89%8D%E7%BD%AE%E7%9F%A5%E8%AF%86/README.md) | 模型组件 → 软件栈 → GPU/互联 |
| 2 | [CUDA 与并行编程](02-CUDA%E4%B8%8E%E5%B9%B6%E8%A1%8C%E7%BC%96%E7%A8%8B/README.md) | 线程映射 → 访存/同步 → 算子 → 性能分析 |
| 3 | [分布式训练](03-%E5%88%86%E5%B8%83%E5%BC%8F%E8%AE%AD%E7%BB%83/README.md) | 显存账本 → 通信 → 各种并行与组合 |
| 4 | [推理优化](04-%E6%8E%A8%E7%90%86%E4%BC%98%E5%8C%96/README.md) | 请求与 KV → 调度 → 量化/并行 → 服务目标 |
| 5 | [面试题库](05-%E9%9D%A2%E8%AF%95%E9%A2%98%E5%BA%93/README.md) | 知识点自测 → 手写实现 → 公司模拟面试 |

[展开完整学习路线](%E5%AD%A6%E4%B9%A0%E8%B7%AF%E7%BA%BF.md)

## 按目标方向复习

- **算子与编译优化**：硬件和执行模型 → 访存/同步 → Reduce/GEMM/Softmax/Attention → Profiling → 正确性与性能对照。
- **训练系统**：优化器与显存 → 集合通信 → DDP/ZeRO → TP/PP/CP/EP → 拓扑与扩展效率。
- **推理部署**：Prefill/Decode → KV Cache → 批处理调度 → 量化与投机解码 → 分布式部署与服务指标。

## 准备项目追问

每个优化案例准备好：输入与模型、硬件和软件版本、基线、瓶颈证据、改动、精度对照、收益及适用范围。涉及个人经历时回到[当前简历](../03-%E5%BD%93%E5%89%8D%E7%AE%80%E5%8E%86/README.md)。

## 参考阅读

[ai-infra-hpc](https://github.com/jinbooooom/ai-infra-hpc) · [AIInfraGuide](https://github.com/caomaolufei/AIInfraGuide)。各笔记中的作者、论文和技术参考保留在正文中。
