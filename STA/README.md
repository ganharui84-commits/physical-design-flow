# STA 与时序收敛笔记

这批笔记按现有 STA 目录组织；没有修改原有案例或脚本。这里区分三种证据级别：

- **已核对**：仓库脚本、源截图或源报表中能直接比对到的内容。不等于重新运行了 EDA 流程。
- **笔记观察／推测**：保留作者记录的项目现象、解释和尝试；没有可复查证据时不标为已验证。
- **待验证**：包括未经确认的根因、约束意图、工具版本差异和复现步骤。

| 主题 | 文档 |
| --- | --- |
| STA / DRV / NLDM | [DRV、负载与路径延迟](PRE-CTS/drv-and-path-delay.md) |
| SDC / MMMC | [约束、分析视角与 SPEF 对照](sdc-mmmc-and-spef.md) |
| CTS / CCOpt | [时钟树与 post-CTS 检查](CTS/ccopt-and-postcts-checks.md) · [CTS_34 ViaInPin](CTS/cts34-via-in-pin.md) |
| Timing Closure | [Post-route 收敛记录](POST-ROUTE/timing-closure-checks.md) |
| [DRC / connectivity](../DRC/README.md) | [Test 10：优化前后 DRC 对比](../DEBUG_CASES/postroute-drc-test10.md) · [ViaInPin：Via1 底部 M1 与 A pin](../DRC/ViaInPin_M1_Landing.md) |

原始 OneNote 保持不变。公开文档不包含私人会话地址或未经核对可公开的截图；文档末尾的来源标题可在原笔记本中定位。

## 按现象找下一步

| 先看到什么 | 先读哪篇 | 下一步核对 |
| --- | --- | --- |
| Pre-CTS setup 很差，路径有成串缓冲 | [DRV 与路径延迟](PRE-CTS/drv-and-path-delay.md) | 固定同一端点；区分实例级 delay 与 wire delay，检查有效约束 |
| 切 corner 后违例不见或变多 | [SDC、MMMC 与 SPEF](sdc-mmmc-and-spef.md) | 查 active view、宏库、RC 文件和例外是否真的一致 |
| CCOpt 缺 sink、CK slew 超限 | [CCOpt 检查](CTS/ccopt-and-postcts-checks.md) | 查 spec、候选 cell 和筛选，再看 full-clock 报告 |
| Post-CTS 出现单个 via marker | [CTS_34 ViaInPin](CTS/cts34-via-in-pin.md) | 记录 rule、bbox、层、shape 与 net；不要先按 short 调路 |
| Route Opt 后 DRC 或 hold 回归 | [收敛检查](POST-ROUTE/timing-closure-checks.md) · [Test 10](../DEBUG_CASES/postroute-drc-test10.md) | 先恢复可比 checkpoint，时序、几何、连通性分开验 |

案例复查的最小记录：**工具版本 / checkpoint → mode 与 view → 现象与原始证据 → 对照或修改 → 复验指标 → 未验证项**。原有 [PRE-CTS setup/transition 案例](PRE-CTS/conflicts%20between%20setup%20and%20transition.md)、[SRAM CK Pin 案例](CTS/transition%20violations%20of%20SRAM%20CK%20Pin.md) 和 [QRC 层映射案例](../DEBUG_CASES/IMPEXT-1224_QRC_Layer_Mapping.md) 保持原样。
