# Post-route 时序收敛记录

**原笔记流程：** 查看 route opt 后的违例，优先验证引擎自动修复的结果；把纯 DRV 优化、深度优化和 ECO 区分开；对无法收敛的路径用 timingDebug 定位。

## 三视角实验配置

```tcl
set_analysis_view -setup {func_slow_rcworst func_typical_rctypical func_fast_rcbest} -hold {func_fast_rcbest func_typical_rctypical func_slow_rcworst}
```

**待验证：** 三个名称必须在当前数据库中实际存在；运行前后列出 active setup/hold views。本段是原笔记中的实验命令，不等于 [仓库现有 viewDefinition](../../scripts/tcl/viewDefinition.tcl) 默认启用了三个 view，也不代表所有 view 已通过。

复查时固定 checkpoint、约束、提取配置与报告口径，记录每个 view 的 setup/hold WNS/TNS、违例端点数和 DRV 变化。对自动修不动的路径再检查详细 launch/capture 关系、cell/net delay、slew/load 和主要瓶颈。把几何 DRC 和 connectivity 独立记录；即使时序变好也不能忽略新增 short/open。

来源：OneNote《IC后端学习 / 绕线后优化 / Rout_opt之后遇到的violation问题》。相关：[MMMC / SPEF](../sdc-mmmc-and-spef.md)、[Test 10 DRC](../../DEBUG_CASES/postroute-drc-test10.md)。
