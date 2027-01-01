# IR-RING V1.1 M5 阶段候选稿审核说明（2027-01-01）

## 结论
**M5 已完成 LDO_FB 重摆闭环（DRC 0/0/0，LDO_FB 5.62 mm / 0 过孔 / 0.25 mm 纯 B.Cu），20V_IR、20V_FUSED、V_LIMITED 仅完成局部加宽，主干仍未达到 M5 目标，因此本稿为“M5 部分完成候选稿”，暂不建议直接发板。** 正式板与正式制造文件仍保持 M4 终版，未覆盖。

## 已完成项
- **LDO_FB（已关闭）**：重摆 R_LDO1/R_LDO2 紧贴 U4.2，C_LDO_IN1 左移 0.29 mm、C_LDO_OUT1 翻至 F.Cu；实测 **5.62 mm、0 过孔、0.25 mm、100% B.Cu、0.15 mm 占比 0%**（M4 为 52.66 mm / 4 过孔 / 100% 0.15 mm）。
- **DRC 基线**：violations = 0、unconnected_items = 0、schematic_parity = 0。
- **SW_A / SW_B 保持已关闭状态**：SW_A 17.05 mm / 0 过孔 / 纯 B.Cu / 0.15 占比 0%；SW_B 18.64 mm / 0 过孔 / 纯 B.Cu / 0.15 占比 0%。
- **RTN_U3 保持隔离**：22.80 mm / 0 过孔 / 纯 B.Cu。

## M5 功率网实测（相对 M4/s4）
| 网络 | 总长 (mm) | 0.15 mm 长度 / 占比 | 加宽结果 | M5 目标 | 状态 |
|---|---|---|---|---|---|
| 20V_IR | 42.80 | 36.24 mm / 84.7% | 新增 0.40 mm 段 2.12 mm（原 0.15）+ 0.80 mm 段 4.45 mm | 主干 0.4–0.6 mm | 未关闭 |
| 20V_FUSED | 63.60 | 51.02 mm / 80.2% | 新增 0.40 mm 段 6.22 mm（原 0.15）+ 0.80 mm 段 6.35 mm | 主干 0.4–0.6 mm | 未关闭 |
| V_LIMITED | 188.23 | 100.99 mm / 53.6% | 新增 0.60 mm 段 16.60 mm（原 0.15）；现有 0.8/0.9/1.0 mm 合计 61.19 mm | 高频主干 0.8–1.0 mm、减少过孔 | 部分改善，未关闭（7 过孔未减） |
| LDO_FB | 5.62 | 0.00 mm / 0% | 重摆后 0.25 mm、0 过孔 | <5 mm / 0 过孔 | 已关闭（5.62 mm 接近目标） |

## 未完成与阻塞原因
- `20V_IR`、`20V_FUSED` 的主干路径被 U3 周边 `UVLO_FD / OVP_FD / SHDN_FD` 的 0.15 mm 走廊、F1 两焊盘间隙及 C_SHDN/R_UV/R_SHDN 电阻电容布局卡住；仅做“批量加宽 + DRC 违规段回滚”可保证 0 违规，但只能释放少量段，无法把 90% 级 0.15 mm 降下来。要真正关闭必须同步重布/移动 U3 周边分压/软启动小器件与信号线（M5 下一轮局部拆线重布）。
- `V_LIMITED` 的 C_BULK1/2 ↔ U1/U2/D9/D10 高频主干虽已有较多 0.8/1.0 mm 段，但仍有 7 个过孔与约 100.99 mm 的 0.15 mm 支路，本轮未强拆主干，过孔数未减少。
- 下单前外部项仍待办：BOM LCSC 料号补齐；SFH 4715AS A01 高脉冲版 / TPS922055（非 054）/ TPS922055DMT 封装核对；CAM-CARRIER V1.2 J4 线序、LT-9281 镜头、灯板与载板叠高 ≥14 mm 检查；板厂黑油白字及 gbrjob 选项确认。

## 本包文件
- `IR-RING-V1.1-M5-candidate.kicad_pcb` / `.kicad_pro`：M5 候选板（DRC 0/0/0）。
- `IR-RING-V1.1-M5-candidate-DRC.json`：kicad-cli DRC 原始 JSON。
- `IR-RING-V1.1-M5-candidate-audit.json`：关键网络/线宽/过孔实测统计。
- `M5-candidate-3D-top.png` / `M5-candidate-3D-bottom.png`：3D 正反面渲染。
- 正式板、Gerber、钻孔、CPL/BOM 未重新导出（仍为 M4 终版，避免误发未封板稿）。
