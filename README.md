# RDMA 网卡工作流程与 PCIe Relaxed Ordering (RO) 可视化

两个自包含的 HTML 页面（无外部依赖，浏览器直接打开）：

- [`rdma_ro_visualization.html`](rdma_ro_visualization.html)：RDMA WRITE 完整工作流程动画，以及 PCIe RO 开启 / 关闭的对比模拟。
- [`rdma_numa_ro_quant.html`](rdma_numa_ro_quant.html)：定量解释「网卡亲和 CPU0，同时写 CPU0 和 CPU1 时带宽下降，开启 RO 后恢复」。排队模型 + 动画 + 时序对比 + 公式 + 敏感性分析，参数可调。

## 要点

- 单独写 CPU0 或 CPU1：目的地不变，RC 连续放行，在途 TLP 足够即可打满。
- 同时写、RO 关闭：每次切换目的地都要等前面的写全部确认，等待期间 RC 缓冲不释放、信用不返还，网卡被反压停发。默认参数下周期 520 ns，带宽约 126 Gb/s（63%）。
- RO 开启：去掉这次保序等待，带宽恢复到线速。

页面数值来自简化模型，用于说明机制和趋势，不代表具体网卡或 CPU 的实测值。
