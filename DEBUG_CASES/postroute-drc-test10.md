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

来源：OneNote《APR各阶段后报告 / POST_ROUTE / test_10DRC分析》。其余截图留在私人审阅材料。
