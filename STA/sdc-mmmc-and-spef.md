# SDC、MMMC 与 SPEF 对照

## 已核对：仓库里的 LEON 示例

[viewDefinition.tcl](../scripts/tcl/viewDefinition.tcl) 已有完整定义，避免另抄一份不同版本。核对顺序：`library set + RC corner → delay corner`，再把 `constraint mode` 和 `delay corner` 合成 analysis view；最后看 `set_analysis_view` 实际激活什么。

| 对象 | 仓库示例 | 排查要点 |
| --- | --- | --- |
| Functional constraint mode | 读取 functional SDC | 确认时钟、端口约束和例外属于预期的模式 |
| Slow/Fast library set | 标准单元库不同，两个 SRAM 都引用 slow 模型 | 原笔记记载没拿到 fast memory model；这不是已覆盖 fast SRAM 的证明 |
| RC corner | `rc_best` 指向 typical QRC 文件；`rc_worst` 指向 rcworst | 不能只凭 corner 名字判断提取模型 |
| 当前激活视角 | setup 为 `func_slow_rcworst`，hold 为 `func_fast_rcbest` | [三视角实验](POST-ROUTE/timing-closure-checks.md) 属于另一段记录，未写回现有脚本 |

**待验证原文：**「关于rc的-T怎么写：rc_best对应library的fast hvt.lib」。该句保留作原笔记线索；`-T`、提取模型和 Liberty PVT 不宜根据名字推断，须对照工艺文件和项目配置。

## SDC：主时钟到分频时钟的例外

**笔记观察：** 记录里 `my_clk` 与 `div_clk` 的 setup/hold slack 约为 −17（原导出正文此处未列单位）；skew group 报表没有把两者归为一组。原笔记倾向于同步多周期而非 false path，但不把这一点升级为已验证结论。

**原笔记命令，待验证，不是可直接套用的修复：**

```tcl
reset_path_exception -from [get_clocks my_clk] -to [get_clocks div_clk]
set_multicycle_path -setup 2 -end -from [get_clocks my_clk] -to [get_clocks div_clk]
set_multicycle_path -hold 1 -end -from [get_clocks my_clk] -to [get_clocks div_clk]
```

先核对 generated clock 的源及边沿、RTL/接口是否真的允许第二个捕获边沿，再检查例外匹配的对象范围及 setup/hold 的起捕边沿。仅凭组合逻辑或不同 skew group 不足以证明例外成立。原笔记还记载约 11 ns skew、约 4 ns hold 违例作为复查信号；这不是通用阈值。

## PrimeTime：逐 corner 的导入记录

原笔记以 mac16 为例，建议在 post-route 导出网表和 SPEF 后分析。以下保留典型 corner 命令片段；执行前应先完成读库、读网表及 link。

```tcl
read_sdc mac16_signoff.sdc
read_parasitics mac16_tt.spef
update_timing
check_timing -verbose
report_timing -delay_type max -max_paths 5
report_timing -delay_type min -max_paths 5
```

慢角笔记记录了 `remove_design -all`、重新指定库、重新读网表与约束，再反标 `mac16_ss.spef`。**待验证：** 原笔记将其描述为「彻底清空内存中的旧设计和库数据」；这里不把该命令等同于已卸载所有库。逐角匹配逻辑库、网表、SDC 和 SPEF，检查寄生标注覆盖，以及异步复位对应的 recovery/removal 路径。笔记提到需导出三个 RC corner，但这不代表三个角均已通过签核。

来源：OneNote《IC后端学习 / 流程简介，编写时钟约束文件，PVT MEM概念》《IC后端学习 / 时钟树综合》《ECO / PT / 需要导出三个corner的rc SPEF》。基础对象定义亦见 [仓库 Tcl 指南](../scripts/tcl/README.md)。
