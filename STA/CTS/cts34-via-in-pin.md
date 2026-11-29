# CTS_34：Post-CTS ViaInPin

**已核对：** OneNote 中两张截图记录的是 `CTS_34` 的 `ViaInPin` marker。报告截图中的 bounding box 为 (901.035, 412.975) 到 (901.165, 413.195)。原笔记标注蓝色 Metal1、红色 Metal2。

![CTS_34 的 Verify marker，类型 ViaInPin](assets/cts34-via-in-pin/marker.png)

![CTS_34 的局部版图，蓝色 M1、红色 M2](assets/cts34-via-in-pin/layout.png)

**待验证：** 截图没有给出准确 rule deck 条件，也没有证明短路、跨 net 接触或哪个 via enclosure 边触发规则。先在同一 checkpoint 叠加 pin shape、via cut 与上下层 enclosure，核对对象所属 net；以相同检查配置复查 post-CTS、post-CTS opt 和 post-route。不要把本例的 `CTS_34` 与 [Test 10 中的 CTS_145](../../DEBUG_CASES/postroute-drc-test10.md) 合并成同一根因。

来源：OneNote《APR各阶段后报告 / CTS / CTS》，原图两张。
