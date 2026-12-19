# Innovus 脚本使用说明

[返回 LEON 主页](../../README.md) · [阶段脚本](./) · [层映射案例](../../DEBUG_CASES/IMPEXT-1224_QRC_Layer_Mapping.md)

编号表示实验阶段。建议先挑一个阶段，核对它读取的设计、约束和检查点，再决定如何在自己的工作区执行。保留原始检查点，在副本上验证改动。

## 运行前检查

| 检查项 | 需要处理的内容 |
| --- | --- |
| 输入 | 在 [00](00_common_initial_settings.tcl) 和 [分析视图](viewDefinition.tcl) 中替换本机的网表、LEF、Liberty、QRC 和 SDC 路径。同步核对 [01](01_innovus_import.tcl) 的 `init_mmmc_file`。 |
| 脚本目录 | 本仓库的路径是 `scripts/tcl/`。各阶段保留了 `scripts/` 和 `Desktop/project_data/scripts/` 等写法。逐项核对 `source`，并检查 [辅助过程文件](yanfuti_procs.tcl) 中未注释的中文说明。 |
| 工作目录 | 对齐 `data` 与 `mydata`、`reports` 与 `myreports`，让当前阶段的 `saveDesign` 路径与下一阶段的 `restoreDesign` 一致。部分脚本末尾会执行 `exit`。 |
| 会话状态 | 01 的公共配置载入行、03 的初始化和恢复片段、05 的阶段变量和恢复命令保留为注释。按需补齐变量，核对当前数据库和前序检查点。 |
| 未随仓库提供的文件 | 02 引用 `place_hard_macros.tcl`。06、07、08 分别引用 `viewDefinition.postcts.tcl`、`viewDefinition.prects.tcl` 和 `viewDefinition.postroute.tcl`。请先核对每个阶段预期的视图，特别是 07 引用的 pre-CTS 文件。 |

## 按问题定位

- **运行到 03 前**，检查 [电源脚本](03_innovus_powerplan.tcl) 开头的 `editDelete`。它会移除选定类型的已有电源布线。脚本依次调用 `sroute`、`addRing`、`addStripe`，文中按供电拓扑介绍各层。
- **检查扫描链时**，[04](04_innovus_placeopt.tcl) 传入了 `-generate_only`。检查生成的命令和实际连接状态。仓库里的 `detach_scan_term.tcl` 含特定设计的实例名。另一个仓库的 [端口配对脚本](https://github.com/ganharui84-commits/Innovus-Tcl-Utils) 处理扫描链起止点。
- **检查时序时**，将 [05](05_innovus_clock.tcl) 的时钟单元和 [06](06_innovus_clockopt.tcl) 的传播时钟设置与当前设计对照。看 [08](08_innovus_routeopt.tcl) 的 `report_timing.late.full.rpt` 和 `report_timing.early.full.rpt`，分别核查 setup 与 hold。
- **做 ECO 和导出时**，[ECO.scripts](ECO.scripts) 中有待替换的目标 pin、net 和坐标，按需选取单条命令。[09](09_innovus_chipfinish.tcl) 的导出部分可用于核对 DEF 与两类网表。

## 设计导入与时序视图 · 設計の初期化

[00 环境配置](00_common_initial_settings.tcl) 给出设计名 `leon`、输出目录和工艺文件。[01 设计导入](01_innovus_import.tcl) 组装 `init_verilog`、`init_lef_file` 和 `init_mmmc_file`，调用 `init_design` 后将 VDD、VSS 接至对应的 PG 引脚。

| 输入 | 在这个项目中检查什么 |
| --- | --- |
| Tech LEF | 先读取 `gsclib045_tech.lef`，核对层名、过孔和 site |
| 单元与宏 LEF | 核对标准单元、SRAM 和 I/O 的尺寸、引脚、阻挡及网表中的引用名 |
| Liberty | 检查标准单元与存储器的时序库是否覆盖当前工艺角 |
| QRC 技术文件 | 对照实际层映射和 RC corner，遇到 `IMPEXT-1224` 时先隔离提取步骤 |
| SDC | 核对功能模式下的时钟、端口延迟和单位 |

在 [viewDefinition.tcl](viewDefinition.tcl) 中，library set 和 RC corner 组成 delay corner，再与引用 SDC 的 constraint mode 组合成 analysis view。

| 检查 | 视图 | 单元库集合 | RC corner |
| --- | --- | --- | --- |
| Setup | `func_slow_rcworst` | `slow` | `rc_worst` |
| Hold | `func_fast_rcbest` | `fast` | `rc_best` |

这份配置有两处容易从名称上误读。两个 library set 都引用了 `MEM1` 和 `MEM2` 的 slow 模型，`rc_best` 则指向 `typical/qrcTechFile` 并配置了缩放参数。迁移时请按实际库内容确认每个角的含义。

## 面积与宏单元布局 · フロアプラン

[估算脚本](floorplan_calculate.tcl) 用标准单元面积除以 0.65、宏单元面积除以 0.82，再相加估算总面积。最后输出的平方根可作为正方形方案的边长参考。

1. **定尺寸。** 先量出宏单元间距、宏到边界的距离及电源环需要的空间。约束一边后，用估算面积反推另一边。[02 Floorplan](02_innovus_floorplan.tcl) 使用 `CoreSite`，Die 为 `930 × 600.28`，左右留量为 0，上下各 1.71。
2. **摆放与走线。** 结合数据流调整 SRAM 引脚方向，给标准单元留下连续区域。检查宏间通道、placement halo 和 routing halo，再核对左右两侧的 I/O 分配。
3. **边界与井接触。** 查看 `setEndCapMode` 和 `addWellTap` 的单元选择。实验脚本中的 `FILL1`、`FILL2` 和 `DECAP8` 都要按目标工艺库的单元用途重新核实。

## 电源网络 · 電源網設計

[03 Powerplan](03_innovus_powerplan.tcl) 围绕选中的宏单元设置电源环。从供电路径看，可以分别检查下面三层结构。

| 结构 | 实验设置 | 核对项 |
| --- | --- | --- |
| Macro ring | 上下 Metal9，左右 Metal8 | 宏间通道、与信号引脚的间距、环的偏移 |
| Stripe | Metal9 横向，Metal8 纵向 | 起点、间距、`-break_at {block_ring}` 以及异网交叉处 |
| Rail | `sroute -connect {corePin}` | Macro 附近的 Metal1 阻挡、引脚接入和 VDD/VSS 的 open 或 short |

完成后对照 `verify_drc.rpt`、`verifyConnectivity.rpt` 和 `checkPlace.rpt`。供电完整性还要结合电流分布和 IR/EM 分析判断。

**布线资源的取舍。** 若高层到 Metal1 的过孔堆叠挤占中间层，可以另做一版增加 M5/M6 过渡条带的实验。比较两版的低层供电距离、过孔分布、压降与局部拥塞。当前脚本中的主条带位于 Metal8 和 Metal9。

## 布局、时钟树与 ECO · 配置とタイミング最適化

### 布局前的约束

[04 Place Opt](04_innovus_placeopt.tcl) 使用 OCV 和 CPPR，按寄存器和端口划分路径组。迁移实验时，先检查以下四处设置。

- **可用单元。** 核对 `setDontUse` 对 `*X1`、`*X20` 和 `*DLY*` 的限制，以及 `setTieHiLoMode` 中的 TIEHI、TIELO 和最大扇出 2。
- **Transition。** 脚本分别对 clock 和 data 设置 200、400，并使用 `-override`。先对照当前时间单位、库限制与生效的约束，再看 [Pre-CTS 路径对比](../../STA/PRE-CTS/conflicts%20between%20setup%20and%20transition.md)。
- **时序裕量。** 将 jitter、预估 skew、布线相关性与额外余量分别记录。切换到传播时钟后重新核对预算。脚本中的 `set_clock_uncertainty` 示例目前被注释。
- **扫描链。** 确认加载的网表是否已有 ScanDEF 或链定义。若要调整 SI 连接，记录变更前的检查点、恢复流程和核对结果。

### 布局后如何定位问题

按预优化、全局摆放、合法化和摆放后优化四步阅读 `place_opt_design` 的日志。遇到拥塞，先对照 overflow、热点分布与宏单元位置，再决定调整哪一层密度限制。

| 现象 | 下一项检查 |
| --- | --- |
| 全局密度高 | 核对面积预算，区分 `setPlaceMode` 与 `setOptMode` 的作用阶段 |
| 拥塞集中在 SRAM 周边 | 对照 `reportCongestion` 与 pin 分布，尝试局部 placement blockage 或 cell padding |
| 热点集中在单个模块 | 对照模块密度、路径组与邻近单元，比较局部调整前后的时序 |
| 只改动少量实例 | 检查 `refinePlace -eco` 的目标实例或区域，复查放置合法性和连接 |
| 需要预留备用单元 | 在布局前评估 `placeSpareModule` 的模块数、步长和可用空间，核对当前版本中 `-numModules` 与 `-util` 的关系 |

单元跨行移动后，重点复查翻转方向、PG 引脚和现有 rail 的对齐与连通性。是否重做局部供电连接取决于检查结果。

### 时钟树到最终输出

1. [05 CTS](05_innovus_clock.tcl) 生成并读入 CCOpt spec。遇到 CK 引脚的 slew 问题，先核对负载与候选单元，参考 [SRAM CK 案例](../../STA/CTS/transition%20violations%20of%20SRAM%20CK%20Pin.md)。
2. [06 Post-CTS](06_innovus_clockopt.tcl) 设置传播时钟。比较 setup、hold 和 DRV，记录检查使用的 view。
3. [07 Route](07_innovus_route.tcl) 调用 `routeDesign -globalDetail`。[08 Post-route](08_innovus_routeopt.tcl) 分别输出 early 与 late 路径，并运行连通性、几何和天线检查。
4. [09 Chip Finish](09_innovus_chipfinish.tcl) 插入 filler，保存检查点并导出 DEF 和网表。核对 `.vnet.gz`、`.vnet.lvs.gz` 的物理单元过滤选项与电源地端口。

[查看整理前的完整实验记录](https://github.com/ganharui84-commits/physical-design-flow/blob/552bae8c4742f3c4ca5b04e3ba3f29dae743f5ea/scripts/tcl/README.md)
