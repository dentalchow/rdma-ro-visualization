# RDMA 网卡工作流程与 PCIe Relaxed Ordering (RO) 可视化

两个自包含的 HTML 页面（无外部依赖，浏览器直接打开）：

- [`rdma_ro_visualization.html`](rdma_ro_visualization.html)：RDMA WRITE 完整工作流程动画，以及 PCIe RO 开启 / 关闭的对比模拟。
- [`rdma_numa_ro_quant.html`](rdma_numa_ro_quant.html)：定量解释「网卡亲和 CPU0，同时写 CPU0 和 CPU1 时带宽下降，开启 RO 后恢复」。排队模型 + 动画 + 时序对比 + 公式 + 敏感性分析，参数可调。

## 要点

- 单独写 CPU0 或 CPU1：目的地不变，RC 连续放行，在途 TLP 足够即可打满。
- 同时写、RO 关闭：每次切换目的地都要等前面的写全部确认，等待期间 RC 缓冲不释放、信用不返还，网卡被反压停发。默认参数下周期 520 ns，带宽约 126 Gb/s（63%）。
- RO 开启：去掉这次保序等待，带宽恢复到线速。

页面数值来自简化模型，用于说明机制和趋势，不代表具体网卡或 CPU 的实测值。

## 动画演示（同时写 CPU0 + CPU1，0.25× 慢放）

截取自 `rdma_numa_ro_quant.html` 的「动态图解：TLP、缓冲、信用与保序闸门」，从稳态开始，循环 1040 ns（两个完整的「放行 → 等待」周期），约 16.6 s。参数：200 Gb/s · MPS 256 B · 每 4 KB 切换目的地 · C=64 · L_L=100 ns / L_R=300 ns。

**RO 关闭**：保序闸门被堵住，RC 缓冲占满、信用耗尽、网卡停发，有效带宽约 129 Gb/s（65%）。

![RO 关闭](media/numa_mix_RO_off_0.25x.gif)

**RO 开启**：闸门常开，信用不被占住，带宽稳定在 200 Gb/s（100%）。

![RO 开启](media/numa_mix_RO_on_0.25x.gif)

同内容的 MP4（H.264，1200×726，25 fps）：[RO 关闭](media/numa_mix_RO_off_0.25x.mp4) · [RO 开启](media/numa_mix_RO_on_0.25x.mp4)

## 对照：RO 关闭，只写 CPU0 / 只写 CPU1（0.25× 慢放）

同样的参数和慢放速度，目的地不切换，RO 保持关闭。取稳态约 1025 ns，约 16.4 s。保序闸门一直开着，带宽都是 200 Gb/s（100%），说明掉速只发生在目的地交错的时候。

**只写 CPU0**（本地确认 L_L = 100 ns）：RC 缓冲只占用约 11 / 64，信用很充足。

![只写 CPU0](media/numa_cpu0_RO_off_0.25x.gif)

**只写 CPU1**（跨片确认 L_R = 300 ns）：确认更慢，缓冲占用约 30 / 64，但仍够覆盖延迟，不会反压网卡。

![只写 CPU1](media/numa_cpu1_RO_off_0.25x.gif)

MP4：[只写 CPU0](media/numa_cpu0_RO_off_0.25x.mp4) · [只写 CPU1](media/numa_cpu1_RO_off_0.25x.mp4)
