# Post-route 时序收敛记录

**原笔记流程：** 查看 route opt 后的违例，优先验证引擎自动修复的结果；把纯 DRV 优化、深度优化和 ECO 区分开；对无法收敛的路径用 timingDebug 定位。

## 三视角实验配置

```tcl
set_analysis_view -setup {func_slow_rcworst func_typical_rctypical func_fast_rcbest} -hold {func_fast_rcbest func_typical_rctypical func_slow_rcworst}
```

**待验证：** 三个名称必须在当前数据库中实际存在；运行前后列出 active setup/hold views。本段是原笔记中的实验命令，不等于 [仓库现有 viewDefinition](../../scripts/tcl/viewDefinition.tcl) 默认启用了三个 view，也不代表所有 view 已通过。

复查时固定 checkpoint、约束、提取配置与报告口径，记录每个 view 的 setup/hold WNS/TNS、违例端点数和 DRV 变化。对自动修不动的路径再检查详细 launch/capture 关系、cell/net delay、slew/load 和主要瓶颈。把几何 DRC 和 connectivity 独立记录；即使时序变好也不能忽略新增 short/open。

## 从哪个 checkpoint 开始，比较才有意义？

将同一个 Routed checkpoint 当作基线，先不执行优化，只保存时序、寄生和物理检查报告。测试某个修复时，由这个 checkpoint 另存试验分支，每次只改一类因素；不要拿更换过 RC/view 或已运行过一轮 ECO 的数据库当基线。

[08_innovus_routeopt.tcl](../../scripts/tcl/08_innovus_routeopt.tcl) 实际执行 `optDesign -postRoute -setup -hold -drv`，分别输出 late/early summary 与 full-clock 报告，随后独立做 Connectivity、Geometry 和 Process Antenna 检查。脚本还 source 了仓库中未跟踪的 `scripts/viewDefinition.postroute.tcl`，所以从仓库只能核对流程，不能证明某个历史运行采用了上面三个视角或该配置可以直接重跑。

| 步骤 | 记录 | 何时先停下来 |
| --- | --- | --- |
| 1. 环境核验 | checkpoint、active view、Liberty/RC、分析模式、clock 是否 propagated、OCV/CPPR/SI 以及单位 | active view 缺失、提取失败或时钟归为 ideal 时先修环境；若日志先报 IMPEXT，再区分后续报错。见 [QRC 案例](../../DEBUG_CASES/IMPEXT-1224_QRC_Layer_Mapping.md) |
| 2. 选代表路径 | 每个 view 的 WNS/TNS/违例端点数，固定代表端点；对比 cell/net 增量、slew/load、launch/capture 和 CPPR | 全局 WNS 的最差端点换了，也要回查原端点；反之只修一个端点不能代表全局变好 |
| 3. 单因素修改 | upsize、缓冲、局部布线或约束修正分开试；记录同一 view 的前后报告 | 调整约束前先证明功能意图；遇到新的 short/open，不能只以 slack 改善判断可以接受 |
| 4. 收尾与签核 | setup/hold、DRV、Geometry、Connectivity、Antenna、寄生覆盖和面积，对应同一存盘版本 | 未做独立 sign-off 或库角不完整就明确写未验证，不用一次工具通过代替签核 |

推荐记录一行：`checkpoint | view | check | endpoint | WNS/TNS | 违例端点数 | 关键 cell/net 增量 | 修改 | DRC/Connectivity 副作用`。表格是复查模板，不代表已经有三角齐全或完成修复。

来源：OneNote《IC后端学习 / 绕线后优化 / Rout_opt之后遇到的violation问题》。相关：[MMMC / SPEF](../sdc-mmmc-and-spef.md)、[Test 10 DRC](../../DEBUG_CASES/postroute-drc-test10.md)。
