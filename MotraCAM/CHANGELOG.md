# Changelog

## v1.3.0 — 2027-01-02

首版验证板打样发布版本（90 × 90 mm，4 层 ENIG），基线为分支 `motracam-v1.3-relayout90` 提交 `654419a`；2027-01-02 在不改板框/布局/铜皮的前提下完成 P0 电源保护与 DNP 整改（V1.3 同版号制造包更新）。

### 2027-01-02 P0 整改（V1.3 临时无铜皮改法）

- 5V_BUCK 设定点由约 4.98 V 下移到约 4.888 V：`R4=51.1k 0.1%`、`R5=10k 0.1%`（最坏静态约 4.83–4.95 V，满足 CM0 4.75–5.25 V）。
- 5V OVP 下限抬到约 5.01 V、上限约 5.20 V：`R14=100k 0.1%`、`R15=30.9k 0.1%`，与 5V_BUCK 最坏上限保留约 60 mV 以上间隔。V1.4 建议加独立精密 OVP 以恢复 5.00 V 标称。
- UVLO：`R8=36.5k 1%`，最坏 EN 约 1.28 V > TPS25947 `V_UVLO(max)` 1.228 V，开启门限标称约 4.49 V。
- 限流：`R19=931R 1%`，按 TPS25947 `ILIM≈3334/R(kΩ/A)`，典型约 3.58 A、最小约 3.2 A，满足 ICD ≥3 A 峰值（不采用 `问题0102.md` 的 1.27k，其最小约 2.4 A 不满足 ≥3 A）。
- DNP：`R32`（120R RX 端接）、`R40`（0R STROBE_SENSOR→SEL）原理图改 DNP + `in_bom no`，PCB 置 DNP/不进 BOM/不进位置文件，从 BOM 与 CPL 排除。
- 复验：`kicad-cli pcb drc --severity-all --schematic-parity` 仍为 0/0/0；版图几何未改，仍为 142 footprints / 543 pads / 3349 tracks / 512 vias。
- 未在本轮修改：`R1/R2` 20V 开启窗口仍约 14–17 V（规格 15.5–16.5 V，V1.4 加比较器）；J1/J6 仍为 PENDING 占位封装。

### 封板与核验

- KiCad 10.0.9 DRC：violations=0、unconnected_items=0、schematic_parity=0（沿用既有 7 项 ignored_checks）。
- 版图：142 footprints / 543 pads / 3349 track segments（F.Cu 2056 / B.Cu 1208 / In2.Cu 85）/ 512 vias。
- 内层：In1.Cu GND 1 个完整轮廓、0 信号走线；In2.Cu 85 段直流/低速线，5V_CM0 1 个轮廓，5V_BUCK 2 个轮廓（约 519.4 mm²，无孤立碎铜，独立核验接受）。
- 高速：CSI 6 线 23.625 mm / 0 过孔 / 0 偏斜；USB 26.524/26.397 mm、Δ0.127 mm；SDIO F.Cu 0 过孔、最大偏斜 4.764 mm。
- 模拟反馈：COMP_BUCK 4.515 mm、COMP_RC 1.797 mm，全程 F.Cu、0 过孔。
- 制造包：`manufacturing/V13_final/`（11 层 Gerber + job、PTH 535 / NPTH 8 拆分钻孔、BOM_grouped 95 行/101 颗、BOM_components 140 行、CPL 101 行、Assembly.pdf、DRC_final.json、顶面渲染、报告、MANIFEST 与 zip）。

### 首板验证重点

- CAM RS-422 总长 TX 42.333/41.307 mm、RX 32.888/32.209 mm（CAM_RX_N 10.90 mm 在 In2.Cu），实测 8 MBaud / 5 m 误码率。
- 功率线宽以 0.25 mm 为主，满载实测 U1/L1/D3、20V_PROTECTED、SW_BUCK 温升；V1.4 评估加宽至 0.5–0.8 mm。
- 下单前确认 J1 FPC15 上接/下接与 J6 CTRL5 实物针序；并行完成 piCore-16.0.0 的 bcm2835-unicam.ko 采集验证。

## v1.2.0 — 2026-12-31

首个 routed_polish 审签通过版本（90 × 80 mm，4 层）。

### 审签状态

- KiCad 9.0.9 DRC：violations=0、schematic_parity=0、unconnected_items=0。
- 3624 → 3632 段走线（收尾 USB 折返 8 段），653 个过孔，总长 4390.3 mm；via-in-pad=0；最小线宽 0.15 mm。
- 布局冻结：142 个封装全部 F.Cu，坐标/旋转与 opt6 一致。

### P0 / P1 整改

- SW_BUCK 全部回 F.Cu：0 过孔、19.16 mm、0.40/0.50 mm。
- CSI_D2 等长：56.99 / 57.00 mm（Δ0.01，原 11.92），过孔 4/4 对称。
- CSI_CK 跨分割消除：In2.Cu 增加 5V_CM0 左上 0.3–8.8 × 18.0–20.5 mm 半岛，5V_BUCK 左边界收至 x=9.4；CK 底层全程在连续 5V_CM0 上。
- 5V_BUCK：L1.2→C6/C8 新增 F.Cu 0.80 mm 直连，过孔引线 0.50 mm，长竖段 0.40 mm。
- 20V_PROTECTED / 20V_IR / PORT_VCC 收尾加粗：113 段；20V_PROTECTED 无 0.30 mm 段（最小 0.35 mm）；PORT_VCC_RAW 仅 6 段 0.25 mm 引脚扇出保留。
- USB_DP / DN 等长：32.90 / 32.88 mm（Δ0.025，原 3.62），过孔 4/4。
- 底部板名丝印：1.0 mm 高，中心 (55, 77.0)，无叠字/无压焊盘。
- job.gbrjob：Finish 改 LF-HASL，Revision V1.2；Gerber/钻孔/坐标/BOM/DFM 预检同步。

### 仍保留项

- CAM_TX_P/N Δ4.97 mm、CAM_RX_P/N Δ4.83 mm（RS-422 低速，可接受）。
- CSI_CK/D1 过孔 8/8（跨 20V 主干与 CSI 束必需，P1 保留）。
- 4 项外部/结构确认待打样前闭环：CM0 CSI 映射（当前 D1+D2）、J1 FPC15 上下接、J6 CTRL5 型号针序、J5-L1 0.28 mm 间隙与插卡方向。

