# CAM-CARRIER / IR-RING V1.1 审查批注（r2）

**审查日期：** 2026-12-23  
**对象：** `cam-carrier-v1-1-cm0-施工规格.md`、`ir-ring-v1-1-参考dacha-施工规格.md`、`CAM-CARRIER-IR-RING-V1.1-功率与串数核算表.md`、`CTRL-8PORT-CAM-CARRIER-ICD-v0.1.md`  
**结论：** 两份 V1.1 的架构与量化成立；已把 2 个硬伤和 3 个对齐项写入文档。**当前仍不是“可直接冻结原理图”的状态**：先完成 CM0 软件栈 Phase 0，并实测 A01 Vf，再冻结 CAM-CARRIER 原理图与 ICD v1.0。

---

## 一、必须修正的 2 项（已写入文档）

### 1. IR-RING 灯珠型号与 Vf 最坏值不一致

- **问题：** V1.1 原稿写 `SFH 4715AS`，却按 3.2V@2.5A、最坏 3.6V/颗核算；普通 `SFH 4715AS` 的脉冲上限仅 3A，@3A 脉冲 Vf typ 3.6V / max 4.5V，4 串最坏 18V，叠加压降后 18V 输入必然掉出恒流区。
- **修正（已写入 IR-RING V1.1 r2）：**
  - BOM 锁定 **`SFH 4715AS A01`**（与 dacha 一致）；普通版不得替代。
  - 按 A01 的 1.5A max 3.55V / 5A max 4.4V 之间保守取 **3.9V/颗**；4 串最坏 15.6V。
  - 8 颗配置基线降为 **2.0A/串、0.25–0.30ms、880µF**；18V 输入、880µF 压降 1.36V → 16.64V，余量约 1.0V。
  - **2.5A 仅作 20V 标称/台架验证项**（880µF 压降 1.70V，18V 余量仅 0.7V）；若 18V 全量程必须恒流或实测 Vf 高于 3.9V/颗，8 颗降为 **2×3（6 颗）**。
  - 增加脉冲降额核对：A01 的 5A 条件是 `tp≤3ms, D≤0.004`，本项目 D=3.6% 不覆盖；未按“最大允许正向电流”曲线核对前峰值上限按 2.0A。

### 2. CM0 5V 上限 5.25V + 软件栈未验证

- **问题：** EDATEC CM0 5V 输入 4.75–5.25V（严格）；控制器 U18 的 `5V_DEFAULT=5.30V`（备选 5.40V）只能用于端口补偿，不能直通 CM0。
- **修正（已写入 CAM-CARRIER V1.1 r2 / ICD）：**
  - 锁定 `5V_CM0 = 5.00V ±3%（4.85–5.15V）`，Buck 峰值能力 ≥3A，增加 **OVP ≤5.25V**。
  - 明确 `GLOBAL_EN` 内部 10k 上拉到 5V，预留测试点/0Ω 跳线，与 `nRPIBOOT`、断电时序配合；`CM0_3.3V`/`CM0_1.8V` 输出总限 600mA，`3V3_SENSOR` 独立 LDO。
  - 增加 **Phase 0 Go/No-Go**：CM0 官方 IO 板烧 AsterTrack 相机镜像，验证 piCore 16.x CM0 设备树、内核 6.12.25 / `ARCHS=("" "-v7")` 兼容性、OV9281 V4L2、QPU 邮箱/blob 检测、`gpiod` 线号映射、8 MBaud UART 全链路；未通过不冻结 CAM-CARRIER 原理图。

---

## 二、对齐/补充 3 项（已写入文档）

### 3. 0.4A vs 0.5A 口径

- 统一为：**8 颗 2×4 配置 = CTRL-8PORT R28–R35 改 24k / 0.5A/口**；**0.4A/30k 只配 6 颗（2×3）或 4 颗降功率档**。
- 8 口 ×0.5A + 板载约 0.85A ≈ **4.85A**，距 5A 输入仅约 0.15A；已建议 **6A/120W 输入或加总流监测**。
- 注：`CTRL-8PORT-BOM-V2.3.csv` 已改 **24k/0.5A**（8 颗 IR 配置）；`CTRL-8PORT.kicad_pcb` 骨架尚未放 R28–R35 footprint，投板前须补并锁 24k（6/4 颗降功率档才换 30k/0.4A）。

### 4. TPS26625 预充与补电余量

- 8 颗配置 `R_ILim` 改为 **27kΩ ≈ 250mA**（不是 33.2k/200mA），输入电容 **880µF/50V**；6/4 颗仍可 33.2k/200mA + 660µF。
- 2×4、2.0A、0.30ms：每帧 1.2mC，120Hz 平均 0.144A，250mA 余量约 40%。
- 2×4、2.5A、0.30ms：平均 0.18A，余量约 28%；0.35ms 时 0.21A，余量约 16%，建议限 0.30ms。
- 880µF 预充到 20V：250mA 约 70ms，200mA 约 88ms；在 CM0 启动前完成。

### 5. 跨文档小一致

- 功率核算表 §7 的 dacha 路径已改为 `E:\workspace20261221\WorkBuddy\dacha\dacha\pkg\vision\mocap\boards\led\index.md`；本项目文件统一整理到 `hardware/CAM-CARRIER/`、`hardware/IR-RING/`、`hardware/INTERCONNECT/`，审查批注保存在 `doc/`。
- ICD §6：`20V→5V Buck` 统一为 **5.00V ±3% / ≥3A 峰值**，与 CAM-CARRIER 一致。
- ICD §4：终端统一为 **100–120Ω 台架二选一**，原理图按 0603 兼容焊盘预留，未定稿前不写死 120Ω。

---

## 三、仍待完成（不属于文档修改）

1. **CM0 软件栈 Phase 0**（最高优先级）：CM0 官方 IO 板烧 AsterTrack 相机镜像，跑通 piCore 16.x 设备树 → OV9281 出图 → QPU/blob 检测 → 8 MBaud UART。
2. **A01 实测 Vf / 脉冲降额**：2.0A/0.3ms/120fps 下测 4 串最坏 Vf 是否 ≤15.6V，并按数据手册曲线确认 2.0A 工作点；未通过则 8 颗降 2×3。
3. **1–2 路台架**：8 颗按 0.5A/24k 验收，0.4A/30k 仅配 6/4 颗；5V_CM0 实测、LED 终端 100/120Ω、5V_DEFAULT 端口电压，回填后再冻结 ICD v1.0。
4. **CTRL-8PORT BOM/PCB**：BOM 已改 R28–R35=24k/0.5A（8 颗 IR 配置）；PCB 骨架仍缺 R28–R35 footprint，投板前补齐并锁 24k。

---

## 四、相关文件

- `../hardware/CAM-CARRIER/cam-carrier-v1-1-cm0-施工规格.md`
- `../hardware/IR-RING/ir-ring-v1-1-参考dacha-施工规格.md`
- `../hardware/INTERCONNECT/CAM-CARRIER-IR-RING-V1.1-功率与串数核算表.md`
- `../hardware/INTERCONNECT/CTRL-8PORT-CAM-CARRIER-ICD-v0.1.md`
- `../hardware/CTRL-8PORT/CTRL-8PORT-V2.3-120x120-施工规格.md`