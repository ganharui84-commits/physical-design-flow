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

## 将根因猜测做成可复验的 A/B 实验

1. **固定对象：** 恢复同一 pre-CTS checkpoint，固定 view、端点、库、RC 与约束版本。先记录 top path 和原路径的 full-clock 报告、该 macro 的 CK slew / Q load、对应 net 的 fanout、DRV 以及缓冲链。
2. **拆分读数：** 以 `Q1[23]` 为分界，分别记录 SRAM clock-to-Q 和下游 cell/net 增量。不要把宏的 `1.605 ns` 当成全链延迟，也不要从终点 slack 反推出某个 buffer 的插入原因。
3. **先证明状态、再改一项：** 在 [pre-CTS 脚本](../../scripts/tcl/04_innovus_placeopt.tcl) 中，展示 `-maxLength 500` 的配置行是注释；这不能证明实际 run 没有限值，也不能证明限值就是 500。先从该 run 的有效设置和日志确认基线，再单独改变线长上限，重跑同一步并比对同一端点、路径增量、缓冲数量、WNS/TNS、DRV 和拥塞。必要时另开一组只改 max transition，不把两项混在一起。
4. **验证负 net delay：** 原笔记的 `−11.8 ps` 不能自动和下文 setup 报表视为同一个 view / edge。先记 driver/sink/edge、阈值和报表视角，再在同条件分别核对基础延迟、SI 增量和 slew。用于示意的 100 ps 和 88.2 ps 不是额外测得的时间戳。

**什么不算证据：** `FE_OFC` 命名只能提示去查插入阶段；另一条路径的正 hold slack 不能说明工具是否为这个端点修过 hold；一次改变多个参数后的好转也不能确定是线长约束导致的。对照尚未运行。

来源：OneNote《ic后端一些基本定义 / STA / 为什么修DRV的优先级高于修setup/hold》。

## 报表复算：Required Time 如何沿同一条路径回传

**已核对原始报表：** 这是同一份 LEON pre-CTS setup 报表中的一条路径，analysis view 为 `func_ssg_rcworst_CCworst_T_125`。以下是报表数值的转录与复算，未重新运行工具。

| 报表位置或量 | 时间（ns） |
| --- | ---: |
| Endpoint Required Time | 3.710 |
| Endpoint Arrival Time | 4.203 |
| Endpoint Slack | −0.493 |
| SRAM Q1[23] 的 Required Time | 1.112 |
| SRAM 的 clock-to-Q 增量 | 1.605 |

终点的 setup 预算：$0.000 + 4.000 - 0.190 + 0.000 - 0.100 = 3.710\ \mathrm{ns}$，各项分别是捕获侧到达时间、phase shift、setup、CPPR adjustment 和 uncertainty。终点 slack 为 $3.710 - 4.203 = -0.493\ \mathrm{ns}$。

沿这条报告路径往前倒推，SRAM 输出至终点的增量合计为 $4.203 - 1.605 = 2.598\ \mathrm{ns}$。因此 SRAM 输出的 Required Time 为 $3.710 - 2.598 = 1.112\ \mathrm{ns}$；往前再减去 SRAM 的 clock-to-Q，得到 $1.112 - 1.605 = -0.493\ \mathrm{ns}$。

中间节点的 Required Time 是为了满足该终点检查而回推的时间预算，不是该节点独有的 setup 约束。该例中它恰好与终点 slack 同为 −0.493 ns，因为该处 Arrival Time 是 0 ns；不能据此只凭一个负的 Required Time 就定位到具体 cell 或 net。判断根因仍需看同一 view 的逐级增量、约束及对照实验。

原图留在私人审阅包第 4 页的图片索引中。此处只转录必要数值，未公开原始截图中的本机路径和完整实例名。
