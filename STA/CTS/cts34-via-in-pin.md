# CTS_34：Post-CTS ViaInPin

**已核对：** OneNote 中两张截图记录的是 `CTS_34` 的 `ViaInPin` marker。报告截图中的 bounding box 为 (901.035, 412.975) 到 (901.165, 413.195)。原笔记标注蓝色 Metal1、红色 Metal2。

![CTS_34 的 Verify marker，类型 ViaInPin](assets/cts34-via-in-pin/marker.png)

![CTS_34 的局部版图，蓝色 M1、红色 M2](assets/cts34-via-in-pin/layout.png)

**待验证：** 截图没有给出准确 rule deck 条件，也没有证明短路、跨 net 接触或哪个 via enclosure 边触发规则。先在同一 checkpoint 叠加 pin shape、via cut 与上下层 enclosure，核对对象所属 net；以相同检查配置复查 post-CTS、post-CTS opt 和 post-route。不要把本例的 `CTS_34` 与 [Test 10 中的 CTS_145](../../DEBUG_CASES/postroute-drc-test10.md) 合并成同一根因。

## 用两张原图复查，不先猜“是否短路”

| 核对项 | 证据 | 下一步 |
| --- | --- | --- |
| Rule | Marker 属性是 `ViaInPin`，对象提示为 `Regular Wire of Net CTS_34` | 把 checker 的原始 Description、技术规则版本和该 bbox 上的对象一起记下 |
| 层与位置 | 原笔记标注蓝色 M1、红色 M2；几何截图给出了局部叠层 | 单独开关 M1、M2、cut 层，核对 cut 与上下金属 enclosure，不把颜色或视觉交叠当成规则解释 |
| Pin 与归属 | 两张图没有可靠标出具体违规 pin 的有效几何边界 | 查实例方向变换后的 LEF pin shape，并分别记录 pin、wire、via 各自的 net；必要时同时检查连接属性 |
| 阶段 | 原截图是 Post-CTS，后续阶段结果不在这两张图里 | 固定 checker 选项，对 Post-CTS、Post-CTS opt、Routed 三个 checkpoint 重复定位并保存结果 |

**对照判据：** 同一 net 也可以触发 pin-access 几何规则；如果另有跨 net 导通证据，应作为独立 short/连通性问题核查。先用同口径检查确认通过，再比较 clock slew/skew 及相关端点 slack。这里没有已验证的修复参数，也没有将其他 clock net 的结果套到 `CTS_34`。

另一个独立例子：[LEON 信号网 ViaInPin：用 cutRects 和 botRects 对照 marker](../../DEBUG_CASES/ViaInPin_M1_Landing.md)。该例提供查几何的办法，不代表 CTS_34 的根因或修复已验证。

来源：OneNote《APR各阶段后报告 / CTS / CTS》，原图两张。
