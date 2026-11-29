# DRC 排查索引

按看到的违例选择入口。实际根因和修复结果以每篇的证据为准，不把不同 net、阶段或 checker 的 marker 合并解释。

| 现象 | 案例 | 先核对什么 |
| --- | --- | --- |
| Via1 的 cut 已进入 A pin，移动后仍报 `ViaInPin` | [LEON：Via1 底部 M1 与 A pin](ViaInPin_M1_Landing.md) | 对照 marker、`cutRects`、`botRects` 与实际 pin shape，再确认库规则是否允许 M1 引出 |
| Post-CTS 时钟网出现 `ViaInPin` | [CTS_34](../STA/CTS/cts34-via-in-pin.md) | 分层检查 pin、via 和 net 归属；在不同 checkpoint 用同一口径复验 |
| Post-route 优化后 DRC 数量上升，且伴随 short 或 dangling wire | [Test 10](../DEBUG_CASES/postroute-drc-test10.md) | 分开比较几何和连通性；按 rule、layer、net、bbox 对照，不只看总数 |

复查至少记录：**checkpoint、checker 与选项、规则、层、net、bbox、几何证据、修改与同口径复验结果**。阶段相关记录保留原位置，避免一份案例维护两份正文。
