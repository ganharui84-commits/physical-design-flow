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

## MMMC 对账与交接检查

| 检查对象 | 实际核对方法 | 常见误判 |
| --- | --- | --- |
| Constraint mode | 确认 SDC 文件和 active mode；检查时钟定义、generated clock、I/O 预算与例外对象集合 | 在交互模式里执行了命令，不代表它落在发生违例的 mode/view |
| Library set | 分开列出 standard cell 与每种 SRAM 的 Liberty；对照 PVT、宏名和有效 timing arc | fast view 中引用 slow macro 库，不代表宏被分析在 fast PVT |
| RC corner | 对照实际 QRC tech file、温度和输出 SPEF；按项目给 PVT、RC 角取对应组合 | 名称叫 `rc_best` 不代表指向 rcbest 文件；LEON 当前跟踪脚本实际指向 typical QRC |
| Activated view | 区分“已定义”和“已激活”；执行仓库案例用过的 `report_analysis_views -type active`，保存 setup/hold 各自的 view 列表 | 只看报表文件名，或只看一个 setup 角就判定整个 MMMC 覆盖完整 |

**多周期复验顺序：** 先记 baseline 的实际 launch/capture edge、source/master clock 和目标路径；核对 RTL/接口的有效周期与例外作用域；如确有多周期，再只对必要对象比较 max 和 min，包括反方向和同域是否受到波及。用同一 view 的边沿与 slack 验证，不能把 `setup 2 / hold 1` 当作不用看 edge 的模板，也不要为了去掉违例创建异步 false path。

**SPEF 交接记录：** 为每个场景写清 `设计/网表版本 | mode/SDC | 标准单元与宏 Liberty | 提取 RC 角/SPEF | 时钟状态 | 寄生未标注网络 | setup/hold 与 recovery/removal 报告`。比较 Innovus 和 PrimeTime 时先核对单位、网表层级及 net 名映射、SPEF 标注和约束/derate/SI 口径，再比较同一端点的增量。上文的 LEON MMMC 示例和 mac16 的 PrimeTime 记录是不同项目，不混用其文件或默认角。

来源：OneNote《IC后端学习 / 流程简介，编写时钟约束文件，PVT MEM概念》《IC后端学习 / 时钟树综合》《ECO / PT / 需要导出三个corner的rc SPEF》。基础对象定义亦见 [仓库 Tcl 指南](../scripts/tcl/README.md)。
