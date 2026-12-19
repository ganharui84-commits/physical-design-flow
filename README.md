# LEON 物理设计与时序调试

[实现脚本](scripts/tcl/) · [环境与使用说明](scripts/tcl/README.md) · [时序分析](STA/) · [扫描链工具](https://github.com/ganharui84-commits/Innovus-Tcl-Utils)

这里记录了 LEON 处理器在 GPDK045 上的物理实现过程。可以按阶段阅读 Innovus Tcl 脚本，也可以从下面的报错和时序报告入手，查看一次排查中做了哪些对照实验。

## 从现象查案例

| 遇到的问题 | 看什么 | 案例 |
| --- | --- | --- |
| Post-route 优化启动时提示 `IMPEXT-1224` | 对照自动生成的 layer map 与工艺层定义。改用显式映射后，单独运行 `extractRC` 验证提取。 | [LEF 与 QRC 层映射](DEBUG_CASES/IMPEXT-1224_QRC_Layer_Mapping.md) |
| CTS 后 SRAM 的 CK 引脚出现 transition 违例 | 拆分 pin 与 wire 电容，核对 `buffer_cells` 配置和 CCOpt 筛选原因。 | [SRAM CK 负载与驱动选择](STA/CTS/transition%20violations%20of%20SRAM%20CK%20Pin.md) |
| 布局后 DRV 检查正常，setup 却有很大负裕量 | 比较调整 transition 约束前后同一终点的缓冲级数、到达时间和要求时间。 | [Pre-CTS 路径对比](STA/PRE-CTS/conflicts%20between%20setup%20and%20transition.md) |
| Floorplan 出现 `IMPFP-10013` | 查看 halo 尺寸、site 网格与对齐提示。 | [原始告警与处理笔记](WARNINGS/IMPFP-10013) |

**建议先读层映射案例。** 外层报错发生在 `optDesign`，更早的日志却指向寄生提取初始化。把提取单独拿出来验证后，能确认显式映射恢复了这一步。实验同时修改了多处映射，具体由哪一项触发仍待验证。

## 按阶段读脚本

| 阶段 | 入口 | 对照检查 |
| --- | --- | --- |
| 设计导入 | [00 环境](scripts/tcl/00_common_initial_settings.tcl) · [01 网表与电源](scripts/tcl/01_innovus_import.tcl) · [MMMC](scripts/tcl/viewDefinition.tcl) | 顶层名、LEF 读取顺序、约束模式与分析视图 |
| 物理规划 | [面积估算](scripts/tcl/floorplan_calculate.tcl) · [02 Floorplan](scripts/tcl/02_innovus_floorplan.tcl) · [03 电源网络](scripts/tcl/03_innovus_powerplan.tcl) | 宏单元间距、halo、供电连通性 |
| 布局优化 | [04 Place Opt](scripts/tcl/04_innovus_placeopt.tcl) | 路径分组、可用单元、时钟与数据路径的 transition 约束 |
| 时钟树 | [05 CTS](scripts/tcl/05_innovus_clock.tcl) · [06 Post-CTS](scripts/tcl/06_innovus_clockopt.tcl) | 时钟单元列表、传播时钟、setup 与 hold |
| 布线与修复 | [07 Route](scripts/tcl/07_innovus_route.tcl) · [08 Post-route](scripts/tcl/08_innovus_routeopt.tcl) · [ECO 片段](scripts/tcl/ECO.scripts) | 提取环境、early/late 路径、连通性和天线检查 |
| 整理输出 | [09 Chip Finish](scripts/tcl/09_innovus_chipfinish.tcl) | Filler、DEF、逻辑网表与带电源地的网表 |

## 复现实验前

层映射案例记录的工具版本为 Innovus 20.10-p004_1 和 Integrated Quantus 19.1.3-s155。脚本保留了实验环境的目录、工艺设置和阶段依赖。设计网表、工艺库、SDC 和部分辅助文件需自行准备。

先读 [运行前检查](scripts/tcl/README.md)。部分脚本会修改设计、保存检查点或退出会话，请在独立工作目录中按阶段验证。当前 `09` 脚本写出 DEF 和两类网表，GDS/OASIS 部分只保留了注释。
