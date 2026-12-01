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

**笔记观察：** 某份 CTS hold 报告 slack 为 `0.004`，原文未在该句列单位。它是单次结果，不能据此判断全集是否闭合。分频时钟例外的原始命令与证据边界见 [SDC / MMMC](../sdc-mmmc-and-spef.md)。已有 [SRAM CK transition](transition%20violations%20of%20SRAM%20CK%20Pin.md) 案例不重复。

## 对照现有脚本：构树、传播、局部布线、优化是四件事

| 检查点 | 脚本证据 | 复查记录 |
| --- | --- | --- |
| 构树候选 | [05_innovus_clock.tcl](../../scripts/tcl/05_innovus_clock.tcl) 配置 `buffer_cells`、don't-use、clock gating，且设 `use_inverters false` | 记录实际候选与 filter reason；候选列表中有大驱动不保证优化器最终可用 |
| NDR 和拓扑 | 同脚本把 `cts_route` 分配给 `top`、`trunk`，未在该段给 `leaf` 指定同一 route type | 查出问题的是哪类 net，把 tech LEF、实际 route type、prefer layer 和 pin access 分开 |
| 生成并落地时钟树 | 同脚本先生成并 source spec，再 `ccopt_design -cts`；随后设 propagated、局部 detail route，最后把所选时钟线与 via 标为 fixed | 分开记录树拓扑、传播状态及 marker 首次出现的阶段；不要假定 CCOpt 完成就等于几何检查完成 |
| Post-CTS opt | [06_innovus_clockopt.tcl](../../scripts/tcl/06_innovus_clockopt.tcl) 固定时钟 routing，切换视角并重设 propagated，出 setup/hold full-clock 报告 | 核对实际启用的 view、clock/data transition、OCV/CPPR；脚本中 `setDontUse *DLY* true` 是注释，不等于主动取消旧状态 |

跑前先核对脚本引用的 `scripts/viewDefinition.postcts.tcl`：当前仓库树中未见该文件。需要从实际运行环境补齐依赖，再核对 active views；不要把 [已跟踪的 viewDefinition.tcl](../../scripts/tcl/viewDefinition.tcl) 直接当成 post-CTS 配置。

**切换 view 时另存一份前后快照。** [06 clockopt](../../scripts/tcl/06_innovus_clockopt.tcl#L31-L37) 和 [08 routeopt](../../scripts/tcl/08_innovus_routeopt.tcl#L25-L31) 都在 `source` 之前选取当时的 active constraint modes，之后才设置 propagated clock 和 clock/data transition override。分别保存 `source` 前后的 active views 及其 constraint modes，再检查目标 mode 实际生效的传播状态和 transition 上限。阶段视角文件未纳入仓库，目前不能断定 mode 是否真的发生变化。

**建议的复查顺序：** 先确认时钟树和 skew group 的 sink 数；再看 insertion delay/skew、clock transition 与同一 sink 的 full clock path；最后成对看 setup/hold，并复查 DRC 和面积。分清时钟传播断点、cell 过滤、库上限与 SDC 上限；尤其不要先大范围放宽 transition 约束来掩盖高负载。看完只记录能从该 checkpoint 输出证明的项目。

## Hold 排查：区分单条路径、复位归因和优化器动作

- **已核对代表性报告：** 报告标题是 `MET Hold Check`，路径组为 `reg2reg`，view 为 `func_fast_rcbest`。首行时钟 `Slew` 栏的 `0.004` 不是该路径的 `Slack Time`。原笔记另记有 `0.004` 的 slack，但暂无匹配报告确认对应路径和单位。这张报告也不是后文要核对的复位输入路径。Closure 必须重新核对所有目标 hold view 的 WNS、TNS 和违例条数，不能靠单条路径。
- **复位是待验证归因：** 从 `in2reg` 抽取最差路径，核对实际 startpoint 是否为 reset、endpoint 接的是数据端还是异步控制端、报告检查的是 hold 还是 recovery/removal。再核对当前 view 下生效的 SDC，确认 reset 的 ideal 属性及例外；在同一 checkpoint 上一次只改一个因素，并记录修复动作及同口径的 setup/hold 结果。不把整组 `in2reg` 违例直接归给 reset。
- **区分阶段和目的：** [Post-CTS 脚本](../../scripts/tcl/06_innovus_clockopt.tcl) 设置 `POSTCTS_` 实例前缀，且在一次 `optDesign` 中同时启用 setup、hold 和 DRV。用前后 checkpoint 的实例和连接差分确认一颗 cell 是否在这个阶段新增；前缀本身不能证明是 hold 修复。原笔记中的 `setDontUse *DLY* false` 也不证明历史运行实际开放或选用了 DLY；需核对当时的生效设置及优化日志。

来源：OneNote《IC后端学习 / 时钟树综合》《IC后端学习 / 时序优化 / 修HOLD》。
