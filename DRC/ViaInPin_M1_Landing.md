# LEON ViaInPin：Via1 的 cut 落进 A pin，为什么还报 Metal1？

## 现象和结论边界

Innovus 的 Violation Browser 对信号网 `proc0/rf0/u0/u1/FE_OFN2606_n_2` 报 `ViaInPin`。在实例 `proc0/rf0/u0/u1/FE_OFC2564_n_2` 附近，原笔记尝试把 Via1 往 A pin 内移。移动后，图中 cut 看起来已落进 A pin，但 checker 仍然报错；**新 marker 的 bbox 与笔记查询到的 Via1 底部 M1 金属矩形完全一致**。这是本案例最有用的定位证据：排查该 marker 时，应量 `botRects` 与真实 pin 边界，而不只看 cut 中心或高层叠孔。

- **截图可复核**：两次报错的类型、信号网、bbox，以及局部 pin / via 图。报告描述中没有出现 short。
- **原笔记记录**：`cutRects`、`botRects` 的尺寸和估算的 A pin 轮廓；最后将笔记称为“1:1”的设置切到 `false` 后记录为“DRC 收敛”。
- **尚未复跑或验证**：精确 checker 条件、“1:1”对应的命令和作用范围、最后一次收敛走的是哪条修复路径，以及最终全量 DRC、连通性和 sign-off。不要把本例坐标和结论套到 [CTS_34](../STA/CTS/cts34-via-in-pin.md) 或 [Test 10 的 CTS_145](../DEBUG_CASES/postroute-drc-test10.md)。

## 1. 先把两次 marker 对上

| 核对项 | 移动前 | 移动后 |
| --- | --- | --- |
| 工具描述 | `Regular Wire of Net proc0/rf0/u0/u1/FE_OFN2606_n_2` | 同一描述 |
| Type | `ViaInPin` | `ViaInPin` |
| bbox 左下 → 右上 | `(806.655, 414.635) → (806.785, 414.715)` | `(806.645, 414.565) → (806.775, 414.645)` |
| bbox 宽 × 高 | 0.130 × 0.080 µm | 0.130 × 0.080 µm |
| 证据 | [原始 marker](assets/via-in-pin-m1-landing/marker-before.png) | [移动后 marker](assets/via-in-pin-m1-landing/marker-after.png) |

两个 bbox 一样大，左下角变化为 `Δx = −0.010 µm`、`Δy = −0.070 µm`。这说明报错位置变化且类型不变；**仅靠两个 marker 不能倒推出 via 的编辑命令或规则定义**。

![初始 ViaInPin marker：信号网、类型和坐标](assets/via-in-pin-m1-landing/marker-before.png)

![移动后的 ViaInPin marker：新坐标](assets/via-in-pin-m1-landing/marker-after.png)

![原始局部走线：Via1、上层走线和高层叠孔位置](assets/via-in-pin-m1-landing/layout-via-stack.png)

原笔记沿 M1 → M2 → M3 → M4 查看 via stack，并记录 Via1 与 Via2 在俯视图投影相交、Via3 看起来覆盖 Via2，还标注附近的 M4 长线 `n_773`。这些是图上定位线索，不是全部图形属于同一 net 的证明。复查时从 marker 报告的 net 入手，按层开关和对象属性分别确认 wire / via / pin 的归属，尤其不要因高层投影重合而把 M1 marker 判成短路。

## 2. 在数据库里把 cut、底部金属和 pin 分开量

选中实际的 **M1↔M2 Via1 对象**，不要选中 marker、走线段或者叠孔中的 Via2/Via3。用原笔记的查询：

```tcl
dbGet selected.cutRects
dbGet selected.botRects
```

| 对象 | 记录中的尺寸 / 坐标 | 对本次排查的意义 |
| --- | --- | --- |
| Via1 cut | 0.070 × 0.070 µm；原笔记记上边到 414.640 | 视觉上在 A 左端突起内；不能据此判定 M1 金属也完全落入 |
| Via1 底部 M1 金属 `botRects` | `(806.645, 414.565) → (806.775, 414.645)`，0.130 × 0.080 µm | 与移动后 marker 的四个坐标逐项相同 |
| A pin 的局部 M1 轮廓 | 左端突起约 0.080 µm 宽，右侧横条约 0.060 µm 高；当前位置左边界约 x = 806.670 | 不能用整个 L 形的外接矩形替代实际 pin shape；底部金属左侧伸出约 0.025 µm（25 nm） |

> 伸出量按笔记的边界估算：`806.670 − 806.645 = 0.025 µm`。按该局部轮廓，**如果**本次检查要求整个 M1 底部矩形被真实 pin shape 包住，原朝向 `M2_M1_HV` 的 0.130 × 0.080 µm 矩形很难靠微移解决：左端突起不够宽，横条也不够高。要断言所有位置或所有 via master 均不可能，需要查询实际实例方向、pin 的有效 PORT 图形、合法 via master 和落点，而非只量截图。

![打开 pin shape 后的局部图：原笔记标出的 A 附近候选位置](assets/via-in-pin-m1-landing/layout-a-pin.png)

**区分三个约束层级**：① 工具报出的 `ViaInPin` marker；② NanoRoute 模式里布线时的落孔策略；③ 实际加载库/技术规则对 pin 接入的要求。它们的名字相近，但不能相互替代。以 Cadence 的 [LEF/DEF 5.8 Language Reference（Via In Pin Only Rule）](https://coriolis.lip6.fr/doc/lefdef/lefdefref/LEFSyntax.html) 为例，`LEF58_VIAINPINONLY` 限制 pin 原始形状内的 via 接入并禁止以平面走线直接接入这样的 pin；不要从本案例的 `botRects` 推论所有工艺、所有规则都要求整块 enclosure 在 pin 内。

## 3. 先确认能不能 M1 引出，再试 pin 外换层

下面是原笔记里的只读查询。在与原案例相同的库/技术文件和 checkpoint 中执行。若实例或 pin 查不到，先查名字和选择对象，不要把空结果视作 `0`。

```tcl
puts [getNanoRouteMode -quiet routeWithViaInPin]
puts [getNanoRouteMode -quiet routeWithViaOnlyForStandardCellPin]

set inst [dbGet -p top.insts.name proc0/rf0/u0/u1/FE_OFC2564_n_2]
set pinA [dbGet -p $inst.cell.terms.name A]
dbGet $pinA.isViaInPinOnly
dbGet $inst.cell.lefFileName
```

| 结果 | 怎么处理 |
| --- | --- |
| `isViaInPinOnly = 1` | 先按原 pin shape 内合法接入查：核对 PORT、实际朝向、可用 via master / 朝向、cut/enclosure 和合法 grid。不要先拉 M1 到 pin 外当作绕过规则。 |
| `isViaInPinOnly = 0` | 这个字段没有给该 pin 标记 via-only。若技术规则和当前布线策略也允许，可在测试 checkpoint 试同 net 的 M1 引出，再在 pin 外换 M2；`0` 本身不保证几何或 sign-off 通过。 |
| 空值、命令不支持或找不到 LEF | 记录 Innovus 版本和实际读入的 LEF，查对应 release 命令帮助；不能凭空补写开关名或默认值。 |

原笔记还按下列方式在当时工程里搜索相关配置，称没有找到直接说明。此处路径改用仓库根目录，不公开个人路径。GitHub 的 [Route 07](../scripts/tcl/07_innovus_route.tcl#L46-L50) 和 [Route Opt 08](../scripts/tcl/08_innovus_routeopt.tcl#L49-L53) 所示模式块也没有显式设置这两个选项；不能反推历史 session 的有效值。

```bash
grep -RniE --include='*.tcl' --include='*.cmd' --include='README*' 'via[_-]*in[_-]*pin' .
```

**追查历史设置：** [TILOS 的 NanGate45 Innovus 脚本](https://github.com/TILOS-AI-Institute/MacroPlacement/blob/main/Flows/NanGate45/mempool_group/scripts/cadence/run_invs.tcl#L120-L121) 在相邻两行把 `routeWithViaInPin` 和 `routeWithViaOnlyForStandardCellPin` 都设为 `1:1`。这个独立例子说明仅有值 `1:1` 不能识别选项；它不代表 LEON 使用过相同配置，也不是修改建议。拿到当次命令记录及实际加载的 LEF 后，可用下面的关键词补查（将占位文件名换成现场文件）：

```bash
grep -niE 'routeWithViaInPin|routeWithViaOnlyForStandardCellPin|LEF58_VIAINPINONLY' -- run.log loaded.lef
```


![笔记中用于对照的 BG_scan_out_10：A 侧引线与 pin 外 via](assets/via-in-pin-m1-landing/layout-external-via.png)

上图是笔记另找的 **BG_scan_out_10 对照**，不是同一条违规 net 的修复后截图。它能提示「M1 接到 pin、再在外侧换层」的形态，不能证明两处用同一 master、约束或已通过相同 checker。

## 4. 两条修复路线和验收口径

### A. 保留 pin 内落孔

1. 保存可回退的 route checkpoint；记下原 via master、方向、坐标、net 和有效 NanoRoute 配置。
2. 依次验证合法 pin 内落点、方向和允许使用的 via master；按实际 PORT 最窄截面量 cut 和上下层金属，并看附近的 VDD/VSS、spacing 和连接。
3. 原记录中直接拖动会跳到 VSS 附近。它记录的 GUI 操作为：版图窗口按小写 `o` 进入 Add Via，按 `F3` 打开 Edit Via，临时取消 Auto 后再移动，随后运行 `verify_drc`。快捷键以现场版本为准；取消 Auto 是编辑方式，不是关闭规则。原笔记这次「移进 A」后仍报 ViaInPin，对应第 1 节的新 marker。

### B. 经确认允许时，用同 net M1 引出再换 M2

1. 打开 `Edit → Wire → Edit...`（笔记也记录小写 `e` 可进入 Edit Route）；选择 `Create Regular Wire`。在 Basic 页将 Nets 设为报告里的完整信号网，Horizontal Layer 设为 Metal1。
2. 原笔记用 `Shift+A` 进入画线，计划从 A 的左端内部以 M1 接出。检查走线与 A 是有效同层搭接，不要接到 VSS、VDD、Y 或其他 net。
3. 在 pin 外的合法位置放 M1↔M2 Via1，按本例的实验意图让底部金属整体离开 A 的局部边界；以同 net M2 接回原线段。确认新路径连通后再移除原违规 Via1 和残留线头。局部几何要另外检查 spacing、EOL、min area、short 和 via 规则。
4. 原笔记最后另记「将 1:1 切换至 false 后 DRC 收敛」。未见具体参数、前后报告或最终修改后的目标网原图，不能断言它就是上面任一 NanoRoute 选项，也不能把路线 B 记成已成功执行。若复跑，将模式调整与手工 ECO 分开试，从同一份基线出发。

原笔记中的验证命令如下；不同版本的命令名称、限定 net 语法以现场帮助为准，现有 [Route 07 脚本](../scripts/tcl/07_innovus_route.tcl#L93-L96) 的连通性入口写作 `verifyConnectivity`：

```tcl
verify_drc
verify_connectivity -net {proc0/rf0/u0/u1/FE_OFN2606_n_2}
```

**验收记录（待复跑）**：用同一 checker、选项、层范围和报告上限复验原 marker，列出旧 bbox 及局部新增/消失的 marker；针对目标 net 查 open/dangling，核对邻近信号网及电源轨没有新增 short。将最终 `verifyGeometry`、`verifyConnectivity`、工艺/签核 DRC 各自归档。若改变全局布线策略，则还应对比整块的规则分类计数和受影响时序，而不是只看这一处变干净。

## 原始记录与图片

正文就地引用 5 张原始版图/marker 图，另外 3 张是用户提供的原笔记整页截屏，保留其中重复出现的小图用于追溯，不在正文重复嵌入。8 张 PNG 均保留用户交付的字节，未裁剪、重绘或替换。

- [原记录：初始形貌、手工移 via 和复查结果](assets/via-in-pin-m1-landing/source-note-overview.png)
- [原记录：cutRects / botRects 对照和几何尺寸](assets/via-in-pin-m1-landing/source-note-geometry.png)
- [原记录：LEF 查询、M1 引出方案及 1:1 收敛记载](assets/via-in-pin-m1-landing/source-note-lef-and-repair.png)
