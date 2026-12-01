# CUDA 与并行编程

复习主线：线程映射 → 访存 → 同步与资源 → 经典算子 → Profiling。

[返回知识库](../README.md)

## 要能回答的问题

- Grid、Block、Thread 和 Warp 如何映射到数据？边界条件如何处理？
- 合并访存、Shared Memory、Bank Conflict、寄存器和 Occupancy 如何相互影响？
- Reduce、GEMM、Softmax 怎样从朴素实现逐步优化？哪些同步是必要的？
- FlashAttention 与算子融合减少了什么开销？如何验证精度和性能？
- 一次 Kernel 变慢，如何区分访存、计算、同步和启动开销？

## 阅读顺序与笔记

### 全景与实践笔记

- [CUDA编程笔记](CUDA%E5%AE%9E%E8%B7%B5/CUDA%E7%BC%96%E7%A8%8B%E7%AC%94%E8%AE%B0.md)
- [CUDA编程入门指南](CUDA%E7%BC%96%E7%A8%8B%E5%85%A5%E9%97%A8%E6%8C%87%E5%8D%97.md)
- [并行计算与并行编程课程](%E5%B9%B6%E8%A1%8C%E8%AE%A1%E7%AE%97%E4%B8%8E%E5%B9%B6%E8%A1%8C%E7%BC%96%E7%A8%8B%E8%AF%BE%E7%A8%8B.md)

### 编程模型与内存模型

- [CUDA开发环境搭建](1.1-CUDA%E5%BC%80%E5%8F%91%E7%8E%AF%E5%A2%83%E6%90%AD%E5%BB%BA.md)
- [CUDA编程模型](1.2-CUDA%E7%BC%96%E7%A8%8B%E6%A8%A1%E5%9E%8B.md)
- [CUDA内存模型](1.3-CUDA%E5%86%85%E5%AD%98%E6%A8%A1%E5%9E%8B.md)
- [第一个实用Kernel](1.4-%E7%AC%AC%E4%B8%80%E4%B8%AA%E5%AE%9E%E7%94%A8Kernel.md)
- [第1章-CUDA编程入门](%E7%AC%AC1%E7%AB%A0-CUDA%E7%BC%96%E7%A8%8B%E5%85%A5%E9%97%A8.md)

### 执行、访存与资源约束

- [Warp与执行模型](2.1-Warp%E4%B8%8E%E6%89%A7%E8%A1%8C%E6%A8%A1%E5%9E%8B.md)
- [内存访问优化](2.2-%E5%86%85%E5%AD%98%E8%AE%BF%E9%97%AE%E4%BC%98%E5%8C%96.md)
- [Occupancy与资源分配](2.3-Occupancy%E4%B8%8E%E8%B5%84%E6%BA%90%E5%88%86%E9%85%8D.md)
- [同步与原子操作](2.4-%E5%90%8C%E6%AD%A5%E4%B8%8E%E5%8E%9F%E5%AD%90%E6%93%8D%E4%BD%9C.md)
- [第2章-CUDA性能优化基础](%E7%AC%AC2%E7%AB%A0-CUDA%E6%80%A7%E8%83%BD%E4%BC%98%E5%8C%96%E5%9F%BA%E7%A1%80.md)

### Reduce

- [CUDA Reduce算子优化](3.1-CUDA%20Reduce%E7%AE%97%E5%AD%90%E4%BC%98%E5%8C%96.md)
- [第3章-经典算子实现-Reduce](%E7%AC%AC3%E7%AB%A0-%E7%BB%8F%E5%85%B8%E7%AE%97%E5%AD%90%E5%AE%9E%E7%8E%B0-Reduce.md)

### GEMM

- [CUDA GEMM算子性能优化](4.1-CUDA%20GEMM%E7%AE%97%E5%AD%90%E6%80%A7%E8%83%BD%E4%BC%98%E5%8C%96.md)
- [第4章-经典算子实现-GEMM](%E7%AC%AC4%E7%AB%A0-%E7%BB%8F%E5%85%B8%E7%AE%97%E5%AD%90%E5%AE%9E%E7%8E%B0-GEMM.md)

### Softmax 与融合

- [CUDA Softmax朴素实现优化](5.1-CUDA%20Softmax%E6%9C%B4%E7%B4%A0%E5%AE%9E%E7%8E%B0%E4%BC%98%E5%8C%96.md)
- [CUDA Online Softmax实现](5.2-CUDA%20Online%20Softmax%E5%AE%9E%E7%8E%B0.md)
- [第5章-经典算子实现-Softmax与算子融合](%E7%AC%AC5%E7%AB%A0-%E7%BB%8F%E5%85%B8%E7%AE%97%E5%AD%90%E5%AE%9E%E7%8E%B0-Softmax%E4%B8%8E%E7%AE%97%E5%AD%90%E8%9E%8D%E5%90%88.md)

### Attention

- [FlashAttention V1详解](6.1-FlashAttention%20V1%E8%AF%A6%E8%A7%A3.md)
- [FlashAttention V2详解](6.2-FlashAttention%20V2%E8%AF%A6%E8%A7%A3.md)
- [第6章-Attention算子](%E7%AC%AC6%E7%AB%A0-Attention%E7%AE%97%E5%AD%90.md)

### Triton 与编译器

- [Triton编程框架](7.1-Triton%E7%BC%96%E7%A8%8B%E6%A1%86%E6%9E%B6.md)
- [第7章-AI编译器](%E7%AC%AC7%E7%AB%A0-AI%E7%BC%96%E8%AF%91%E5%99%A8.md)

### 性能分析工具

- [第8章-性能分析工具链](%E7%AC%AC8%E7%AB%A0-%E6%80%A7%E8%83%BD%E5%88%86%E6%9E%90%E5%B7%A5%E5%85%B7%E9%93%BE.md)

## 代码练习

- [线程索引与最小 Kernel](CUDA%E5%AE%9E%E8%B7%B5/1.helloWorld/hello.cu)
- [归约与执行模型](CUDA%E5%AE%9E%E8%B7%B5/3.cudaExecutionModel/3.4.2reduceInteger.cu)
- [矩阵转置与全局访存](CUDA%E5%AE%9E%E8%B7%B5/4.globalMemory/4.4.2transpose.cu)
- [Shuffle 归约](CUDA%E5%AE%9E%E8%B7%B5/5.sharedMemoryAndConstantMemory/reduceIntegerShfl.cu)
- [CUDA-GDB 调试](CUDA%E5%AE%9E%E8%B7%B5/98.cuda-gdbTutorial/example.cu)
- [Nsight 分析](CUDA%E5%AE%9E%E8%B7%B5/99.nsightTutorial/nsightTutorial.cu)

每次练习记录输入形状、dtype、正确性对照、计时方法和瓶颈判断；先解释优化依据，再比较前后结果。
