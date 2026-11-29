# CCOpt 与 Post-CTS 检查

## CTS 前后分别看什么

1. **构树前：** 检查 ideal clock 的设定、候选 buffer/inverter、don't-use、NDR 和 route type。NDR 宽度以实际 tech LEF 为依据；没有在这份笔记中给出通用数值。已有 [仓库 CTS 脚本](../../scripts/tcl/05_innovus_clock.tcl)，不复制其实现。
2. **构树后：** 查看 clock tree、skew group、warning/error 和时钟是否为 propagated。路径报告展开 launch/capture clock path；分别核对当前 view 和 setup/hold 的检查类型。
3. **发现 sink 未被追踪：** 先验证 clock topology、特殊逻辑处是否能追踪、through pin 类型与 don't-touch。笔记记载过 clock DAG 为 0 与 `IMPCCOPT-2314`；don't-touch 是当次排查方向，不推断所有相同报错都由它导致。
4. **做 post-CTS 优化：** 确认 hold view 已激活。原笔记记录了允许 DLY 单元参与优化的命令；仍要检查实际匹配单元与面积变化。
5. **复查 reset：** 笔记把一组 hold 违例归因于 reset 的 ideal 属性。**待验证：** 核对复位报告、endpoint 及其 recovery/removal、例外和传播属性后再修改，不把所有异步复位都套入同一处理方式。

```tcl
report_timing -path_type full_clock -net -nworst 1 -format {instance arc cell fanout slew delay arrival}
timeDesign -drvReports -postCTS
setDontUse *DLY* false
optDesign -expandedViews -setup -hold -drv -outDir "myreports/postcts_reports/innovus_clockopt" -postCTS -prefix "innovus_clockopt"
```

这些是笔记里的命令摘录，未在本次整理中运行。原笔记里的另一条 `optDesign` 示例重复给出 `-postCTS`；保留在私人源稿，不另造一条命令。

**笔记观察：** 某份 CTS hold 报告 slack 为 `0.004`，原文未在该句列单位。它是单次结果，不能据此判断全集是否闭合。分频时钟例外的原始命令与证据边界见 [SDC / MMMC](../sdc-mmmc-and-spef.md#sdc主时钟到分频时钟的例外)。已有 [SRAM CK transition](transition%20violations%20of%20SRAM%20CK%20Pin.md) 案例不重复。

来源：OneNote《IC后端学习 / 时钟树综合》《IC后端学习 / 时序优化 / 修HOLD》。
