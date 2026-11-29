# DRV、负载与路径延迟

## 报告中的两类延迟

在常见的 NLDM 查表中，输入 slew 与输出负载是 cell delay 和输出 transition 的输入量。带串联电阻的互连不能简单看成一个总电容；原笔记以电阻屏蔽、有效电容 `Ceff` 和戴维南等效来理解 driver 与接收端波形。此处保留这个模型解释，不据此断定某个工具或某个库实际使用了哪一种算法。

路径报告中，cell 输入到输出是 cell arc；driver 输出到负载输入是 net arc。以原笔记的示意数值为例：

$$
T_{net} = t_{sink} - t_{source} = 88.2\,\mathrm{ps} - 100\,\mathrm{ps} = -11.8\,\mathrm{ps}.
$$

这是在报告定义的测量阈值上做差，不应解读为信号违反因果关系。**待验证：** 对同一 arc、同一 view 核对 pin threshold、分析模式、SI delta 与波形模型。原笔记同时列出了串扰和阈值／波形模型两种解释，没有证据判定哪一种导致该读数。原笔记提到的手册负数示例是 **cell delay**，不能当成这个 **net delay** 的直接证据。

## SRAM 输出路径：先分开看 macro arc 和下游缓冲

- **笔记观察：** 一条路径的 SRAM clock-to-Q 项为 `1.605 ns`；下游还有多个缓冲。先核对库与 view、SRAM CK slew 和输出负载，再看逐段增量。
- **原笔记结论：**「结合插入buffer的名字和setup中rpt有关sram的部分，可以判定是max_length没设置好」。
- **待验证：** 保留该原判断，但 cell 命名不能证明插入原因。用同一 place checkpoint 仅改变 `max_length`，核对约束是否真正生效，比较缓冲数量、原端点的 max/min 路径、DRV、WNS/TNS、面积及拥塞。不要把另一条路径的正 hold slack 当作这批 buffer 的插入证据。
- **待验证的原笔记经验值：** 40/45/55 nm 约 300–500、28 nm 及以下约 150–300；原 Markdown 导出中的单位符号不完整，且这些不是工艺规范。先核对工具单位、金属层、负载与设计实际需求，不建议直接照抄。

## 排查 DRV 与 setup/hold 的优先级

先核对生效的 max transition、max capacitance、max fanout，以及 slew/load 是否落在库表覆盖范围。严重 DRV 可能改变查表质量，也可能迫使优化器改动路径；反过来，约束过紧会增加 buffer、面积或拥塞。把「先处理影响时序估算的 DRV」当作排查顺序，不当成所有阶段都优先于 setup/hold 的硬规则。

现有仓库已记录 [PRE-CTS setup / transition 冲突](conflicts%20between%20setup%20and%20transition.md) 和 [SRAM CK Pin transition 违例](../CTS/transition%20violations%20of%20SRAM%20CK%20Pin.md)。这页只保留互补的 macro 输出延迟、`max_length` 和负增量诊断。

来源：OneNote《ic后端一些基本定义 / STA / 为什么修DRV的优先级高于修setup/hold》。
