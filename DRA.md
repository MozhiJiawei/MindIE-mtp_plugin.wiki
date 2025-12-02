资料：

https://zhuanlan.zhihu.com/p/1899120600829632946

在介绍 DRA 之前，我们先回顾 Kubernetes 过去是如何对接 NPU、GPU 等专用硬件的：
- Device Plugin 机制：Kubernetes 1.8 引入的一种可插拔方式，厂商（或第三方）可以编写一个“[守护进程](https://zhida.zhihu.com/search?content_id=256972308&content_type=Article&match_order=1&q=%E5%AE%88%E6%8A%A4%E8%BF%9B%E7%A8%8B&zhida_source=entity)（daemon）”，通过 gRPC 与 kubelet 通信，从而让 kubelet “认识” 并管理该硬件资源。
- 主要局限：调度器只能粗粒度地根据节点标签等做筛选，难以精细到「为某 Pod 分配某块具体型号」；另外，[调度器](https://zhida.zhihu.com/search?content_id=256972308&content_type=Article&match_order=5&q=%E8%B0%83%E5%BA%A6%E5%99%A8&zhida_source=entity)与设备插件之间联动不充分，可能把 Pod 调度到一个“设备仍在准备或不可用”的节点上。

为解决这些问题，Kubernetes 社区在 1.26 开始引入 DRA（Dynamic Resource Allocation） 作为下一代设备管理框架，借鉴了 Persistent Volume 动态供应的思路，并不断迭代，最终在 1.32 版本使用了 “结构化参数” 的新模型取代了早期的 Alpha 实现。这样一来，调度器能够更好地识别 “硬件资源的属性” 并在调度阶段就选出最合适的设备，实现对 GPU、NPU、FPGA、专用网卡等 “通用化” 的资源管理。