# Test 10：Post-route 优化前后的 DRC 和连通性

## 笔记记录的对比

下表转录 OneNote 中的报告对比，未重新运行检查。

| Verify Geometry | Routed | Optimized | 增量 |
| --- | ---: | ---: | ---: |
| ViaInPin | 74 | 136 | +62 |
| Metal Spacing | 19 | 57 | +38 |
| Short | 15 | 29 | +14 |
| EOL Spacing | 2 | 18 | +16 |
| CShort | 0 | 9 | +9 |
| Minimum Area | 0 | 1 | +1 |
| 合计 | 110 | 250 | +140 |

笔记将 Optimized 的 Verify 299 分为 Geometry 250 与 Connectivity 49；NanoRoute 259 是单独一套统计，不与 Verify 相加。原记录称 Connectivity 的 `IMPVFC-94` 共 49 项，集中在 CTS net，类别为 dangling wire，不直接等同于 antenna ratio 违例，也不等同于已经确认的 open。

## 线索与待验证的根因

- **已核对截图：** Metal Short 报告列出 `CTS_145`；数据库查询中该 buffer 的 A 对应 `CTS_145`、Y 对应 `CTS_147`。同一 net 也出现在 Dangling Wire 中是原笔记记录，不能由下面两张截图单独证实。
- **原笔记推测：** 若 `CTS_145` 金属接触 `CTS_147` 所属 Y pin，可能物理旁路这个 buffer；仅同一 clock domain 不能令跨 net 接触合法。
- **待验证：** 对 post-CCOpt、Routed、Optimized 使用相同 checker 设置和同一坐标，比较 short、pin shape、金属归属与 dangling wire；只有确定哪一阶段首次出现，才区分 pin access、NanoRoute 或 post-route ECO 变化。优化后计数上升不单独证明工具移动或替换了 buffer。
- **证据隔离：** [CTS_34 ViaInPin](../STA/CTS/cts34-via-in-pin.md) 是独立 marker，不用来证明 `CTS_145` 的 short。

![Metal Short 报告的局部摘图](assets/postroute-drc-test10/short-report.png)

![数据库查询中 buffer 的 A/Y 对应的 net](assets/postroute-drc-test10/buffer-pin-mapping.png)

## 环境与报告口径

这是 LEON 的 Test 10 记录，比较同一轮试验的 Routed 和 Optimized 数据库。项目当前的 [post-route 脚本](../scripts/tcl/08_innovus_routeopt.tcl) 分开调用 `verifyConnectivity`、`verifyGeometry`、`verifyProcessAntenna`；脚本仅用作排查入口，不能反推历史两份报表使用了完全相同的选项。

当前脚本的检查入口也不一样：[07 Routed](../scripts/tcl/07_innovus_route.tcl#L93-L96) 使用 `verify_drc -limit 99999`，并给 `verifyConnectivity` 指定 `-error 99999 -report …`；[08 Optimized](../scripts/tcl/08_innovus_routeopt.tcl#L94-L100) 的 `verify_drc` 行已注释，实际调用 `verifyConnectivity`、`verifyGeometry`、`verifyProcessAntenna`。这只证明当前脚本口径不同，不能拿来推断 Test 10 当时的参数。

| 取证项 | 当前证据 | 尚缺 |
| --- | --- | --- |
| M1 short | 原截图里两行均为 `Metal1(1)`，对象列分别列出 NET `CTS_145` 与 CTS buffer instance；两处 marker 的坐标略有不同 | 实例对象列不是具体 pin。应确认每条 marker 内的实际相交 shape、pin 名称和所属 net |
| 逻辑连接 | 数据库查询显示该 buffer 的 A/Y 对应 `CTS_145`/`CTS_147` | 不能仅凭 pin-net 映射推出物理金属已经短接 |
| Dangling wire | 原笔记记录 Optimized 有 49 项 `IMPVFC-94`，称集中在 CTS net | 缺同口径的 Routed 完整清单；即便两份报告总数相等，也可能有不同 net 或 marker |
| 几何计数 | 六个类别合计 110 → 250，增量 140；其中 ViaInPin +62、Metal Spacing +38 | 缺按层、net 和坐标拆分的增量，不能从总数推断全部集中在 M1 |

![Test 10 原始局部版图：CTS_145 附近的几何与标记](assets/postroute-drc-test10/cts145-layout.png)

图用于找到要核对的几何范围；不同层颜色的图形在屏幕上重叠，不能单独证明短接。

## 对照步骤

1. **锁定数据库。** 分别恢复 post-CCOpt、Routed、Optimized checkpoint，以同一套 checker、层范围和报告上限重新检查。不要把脚本里的不同检查命令直接当成同一口径。
2. **按对象而不是总数比对。** Geometry 按 `rule + layer + object/net + bbox` 对照；Connectivity 按 `problem code + net + segment/位置` 对照。有坐标偏移时先看同一逻辑对象和局部图形，再判断是否为同一条。
3. **分开验证逻辑与物理。** 先用下列原笔记查询确认 A/Y，再在 Violation Browser 展开 OBJECT1/OBJECT2 和 Description，只显示 marker 对应层、pin 与 via。只有当同层合法导体或有效 via 实际连接不同 net，才能把这处分开记录的线索收敛为物理短接。
4. **追踪首次出现的阶段。** 若 post-CCOpt 就有，检查 clock routing 与 pin access；若 Routed 首次出现，对照详细布线；若仅 Optimized 有，再对照该区域的实例位置、wires/vias 状态、优化日志和 ECO 布线记录。原笔记提到 `unfixClkInstForOpt`、`usefulSkewPostRoute`、`fixClockDrv`，它们只是调查入口，不是已证明的触发开关。

```tcl
# 在对应 checkpoint 中执行；用报表对象列复制完整实例名
set inst [get_cells {<full_clock_buffer_instance>}]
foreach_in_collection p [get_pins -of_objects $inst] {
    set n [get_nets -of_objects $p]
    puts "[get_object_name $p] -> [get_object_name $n]"
}
```

**修复验收（尚未执行）：** 首先复验目标 short/连通性和同一区域新增 marker，再看全局 Geometry、Connectivity、Antenna 与同 view 的 clock transition、skew、setup/hold。不要为了把计数降下来而用不同检查范围。当前资料证明有回归和可定位的对象，但不支持宣布已修复或已签核。

来源：OneNote《APR各阶段后报告 / POST_ROUTE / test_10DRC分析》。其余截图留在私人审阅材料。
