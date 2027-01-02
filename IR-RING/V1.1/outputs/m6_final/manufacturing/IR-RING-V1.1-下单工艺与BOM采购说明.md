# IR-RING V1.1（M6）下单工艺与 BOM 采购说明（2027-01-02）

## 1. 结论

- `IR-RING-V1.1-BOM-assembly.csv` 的 **44/44 组 LCSC 料号已补齐**，覆盖 SMT 87 颗（顶面 9 / 底面 78）；`J1` 手焊采购料号 **C144395** 已补入 `IR-RING-V1.1-BOM-excluded.csv`。
- **PCB / Gerber / 钻孔 / CPL 均未改动**：`IR-RING-V1.1.kicad_pcb` 与 `IR-RING-V1.1-M6.kicad_pcb` 一致（规范 LF 内容 SHA-256 `c586c1eeca6bf9a3c916a61abf58b363be6afda3fd0c6dab3109449c08efe5a5`）；DRC 仍为 **0 violations / 0 unconnected / 0 schematic_parity**。
- **下单工艺已固化**（见第 2 节）：2 层 1.6 mm、FR4 默认叠层外层 1 oz、**HAL lead-free**、**黑色阻焊 + 白色丝印**、过孔盖油、保留 LED 焊盘开窗。
- **唯一需要结构确认的 BOM 偏差**：`C_BULK1/2` 选用 470uF/50V **D10×L12.5 mm** 的 `C22469994`；直径仍是 10 mm，但高度比原 `CP_Elec_10x10.5` 标称多 **+2.0 mm**。装机前必须确认灯板背面净空 ≥ **12.5 mm**；若净空不足，只能改用 35V 降额料 `C3350`（D10×L10.2，需电气评审）或改结构，不能直接强装 12.5 mm 器件。

## 2. 下单工艺（固化）

| 项目 | 固化值 | 说明 |
| --- | --- | --- |
| 板厂 | 嘉立创 / JLCPCB | 首版验证板 |
| 层数 / 尺寸 / 板厚 | 2 层 / 55.15 × 55.15 mm / 1.6 mm | 与 Gerber、gbrjob 一致；中心孔 Ø18.00 mm、4×Ø3.2 mm 按 Drill |
| 材料 / 叠层 | FR4，2 层默认叠层（介质 1.51 mm），外层 **1 oz / 35 µm 双面** | 不升铜厚、不做阻抗控制；gbrjob 材质栈已固化 |
| 表面处理 | **HAL lead-free（无铅喷锡）** | 与 `IR-RING-V1.1-job.gbrjob` 的 `"Finish": "HAL lead-free"` 一致；首版控成本不选 ENIG。若后续改 ENIG，在订单选择即可，Gerber 不变，但需同步修改 gbrjob 字段 |
| 阻焊颜色 | **黑色** | 减少 850 nm 杂散反射，利于红外追踪 |
| 丝印颜色 | **白色（双面）** | 与黑油高对比；警示丝印与 J1 针序保留 |
| 过孔处理 | **盖油 / 塞油（tented）** | 除裸露测试焊盘外，不让过孔开窗形成杂散反射点；下单备注要求过孔盖油 |
| LED 焊盘开窗 | **保留，不得整板盖油** | D1–D8 每个 `LED_SFH_4715AS_A01` 封装含 **3 个独立 F.Mask 开窗多边形**（共 24 个）与相应 F.Paste，用于 A1/A2/C 焊盘上锡与散热；Gerber 已包含 |
| 拼板 / 工艺边 | 单片交付（不拼板） | 55.15 mm 圆环小板，首版单片打样；如需拼版另行确认 |
| 特殊工艺 | 无阻抗控制、无半孔/边缘电镀、无埋盲孔 | 2 层通孔板 |

**下单备注建议原文：**

> 2 层 1.6 mm，FR4 默认叠层，外层 1 oz 双面；HAL lead-free；黑色阻焊 + 白色丝印；过孔盖油；保留 D1–D8 LED 焊盘开窗（按 Gerber F_Mask/F_Paste 原样）；无阻抗要求。

## 3. 重点核对项（用户点名）

| 位号 | 选用 LCSC | 型号 / 封装 | 核对结论 |
| --- | --- | --- | --- |
| D1–D8 | **C2900408** | OSRAM **SFH 4715AS A01**，850 nm，高脉冲 A01 版 | ✅ 与 BOM 完全一致；**不是**普通 SFH 4715AS（C2880156）。LCSC 参数 desc 明确 850 nm；JLC ERP 名称误标“940nm带透镜”，勿被误导。库存 75（首版需 8 颗，量产需提前锁货） |
| U1, U2 | **C22360629** | TI **TPS922055DMTR**，DMT / VSON-14 3×4.5 mm P0.65 | ✅ 是 055 不是 054；DMT 卷带尾缀 R 与原封装匹配；库存 183 |
| U3 | **C2862873** | TI **TPS26625DRCR**，DRC / SON-10 3×3 mm P0.5 | ✅ 60V eFuse，匹配 VSON-10 3×3 封装；库存 7194 |
| U4 | **C55006** | TI **TPS7A4001DGNR**，DGN / MSOP-8-EP 3×3 mm | ✅ 匹配原 DGN0008B 封装；库存 3719 |
| U5 | **C352969** | TI **SN74LVC1G123DCUR**，DCU / VSSOP-8 2.3×2.0 mm P0.5 | ✅ 原封装为 P0.5 的 VSSOP-8，必须选 **DCU** 版；原先候选 DCTR（DCT/SSOP-8）封装不对，已弃用；库存 2835 |
| U7 | **C91874** | TI **SN74LVC2G32DCUR**，DCU / VSSOP-8 P0.5 | ✅ 同上，必须选 **DCU** 版；弃用 DCTR（DCT/SSOP-8）；库存 24739 |
| C_BULK1, C_BULK2 | **C22469994** | FOLLON **EFVM050ADA471M10C0**，470uF ±20% 50V，SMD D10×L12.5 mm | ⚠️ 470uF/50V、Φ10 mm 直径与原 10 mm 焊盘系列一致；**高度 12.5 mm（比标称 10.5 多 2.0 mm）**，装机前确认背面净空 ≥12.5 mm；库存 46766 |
| F1 | **C54934513** | Shenzhen JDT Fuse **JFC1206-0750TS**，0.75A 63V 慢断 1206 | ✅ 1206 / 63V / 0.75A / 慢断全部匹配；库存 1982 |
| L1, L2 | **C2687402** | BOURNS **SRP7028A-100M**，10 µH ±20%，7.3×6.6 mm | ✅ Isat 6 A ≥ 3.5 A，Irms 3.5 A ≥ 3 A，DCR 75 mΩ；库存 1772 |
| J1（手焊） | **C144395** | JST **B4B-XH-A(LF)(SN)**，2.5 mm 1×4P 直插 | ✅ 与原 JST-XH 封装一致；库存 316974 |

## 4. BOM-assembly 全部 44 组料号

> 库存为 2027-01-02 查询 JLCPCB/LCSC SMT 元件接口的快照，下单前请复核实时库存；`Notes` 列同步包含在 `IR-RING-V1.1-BOM-assembly.csv` 中。

| # | Comment | 位号 / 数量 | LCSC | 型号 / 规格 / 备注 |
| ---: | --- | --- | --- | --- |
| 1 | 470uF/50V | C_BULK1、C_BULK2 ×2 | **C22469994** | FOLLON EFVM050ADA471M10C0；470uF ±20% 50V SMD D10×L12.5mm；Φ10 可落原 10mm 焊盘（按规格书复核推荐焊盘）；高度 12.5mm 比封装标称 10.5mm 多 2.0mm→装机前须确认背面净空≥12.5mm（库存46766，2027-01-02） |
| 2 | 1nF | C_COMP_A1、C_COMP_B1、C_CSP_A1、C_CSP_B1 ×4 | **C100040** | YAGEO CC0603KRX7R9BB102；1nF ±10% 50V X7R 0603（库存662016） |
| 3 | 100nF | C_DBG1、C_DIG2、C_DVDT1、C_U5、C_U6、C_U7、C_U8、C_U9 ×8 | **C14663** | YAGEO CC0603KRX7R9BB104；100nF ±10% 50V X7R 0603（库存34.7M） |
| 4 | 4.7uF/10V | C_DIG1、C_LDO_OUT1 ×2 | **C109456** | YAGEO CC0603KRX5R6BB475；4.7uF ±10% 10V X5R 0603（库存52832） |
| 5 | 10uF/50V | C_IN1、C_VLIM1 ×2 | **C6119889** | HRE CGA0805X5R106K500MT；10uF ±10% 50V X5R 0805（库存205072） |
| 6 | 100nF/50V | C_IN2、C_VIN_A2、C_VIN_B2 ×3 | **C14663** | YAGEO CC0603KRX7R9BB104；100nF ±10% 50V X7R 0603（与通用100nF同料，库存34.7M） |
| 7 | 1uF/50V | C_LDO_IN1 ×1 | **C519978** | YAGEO CC0805KKX5R9BB105；1uF ±10% 50V X5R 0805（库存11027） |
| 8 | 2.2uF/50V | C_LED_A1、C_LED_B1、C_VIN_A1、C_VIN_B1 ×4 | **C326581** | YAGEO CC0805KKX5R9BB225；2.2uF ±10% 50V X5R 0805（库存16926） |
| 9 | 3.9nF C0G | C_OS1 ×1 | **C415537** | Murata GRM1885C1H392JA01D；3.9nF ±5% 50V C0G 0603（库存11999） |
| 10 | 2.7nF | C_OSC1 ×1 | **C107085** | YAGEO CC0603KRX7R9BB272；2.7nF ±10% 50V X7R 0603（库存107611） |
| 11 | 10nF | C_SHDN1 ×1 | **C100042** | YAGEO CC0603KRX7R9BB103；10nF ±10% 50V X7R 0603（库存3.36M） |
| 12 | 100pF | C_STB1 ×1 | **C14665** | YAGEO CC0603JRNPO9BN101；100pF ±5% 50V C0G/NP0 0603（库存1.69M） |
| 13 | 1uF/10V | C_VCC_A1、C_VCC_B1 ×2 | **C106215** | YAGEO CC0603KRX5R7BB105；1uF ±10% 16V X5R 0603（16V 高于 10V 规格，兼容；库存237936） |
| 14 | SFH 4715AS A01 | D1、D2、D3、D4、D5、D6、D7、D8 ×8 | **C2900408** | OSRAM SFH 4715AS A01；850nm 高脉冲 A01 版（勿用普通 SFH 4715AS/C2880156）；LCSC 参数为 850nm，JLC ERP 名称误标 940nm；库存75（首版需8颗，量产请锁货） |
| 15 | V8PM10S-M3/I | D10、D9 ×2 | **C6738487** | Vishay V8PM10S-M3/I；TO-277A（库存160） |
| 16 | BAT54 | D_OSC1 ×1 | **C86299** | STMicroelectronics BAT54JFILM；SOD-323 单肖特基（库存64192） |
| 17 | SMBJ24A | D_TVS1 ×1 | **C87268** | Brightking SMBJ24A；SMB(DO-214AA) 单向 TVS 24V（库存13010） |
| 18 | PESD5V0S1BA | ESD1、ESD2 ×2 | **C19224** | Nexperia PESD5V0S1BA,115；SOD-323 双向 ESD 5V（库存230025） |
| 19 | 0.75A 63V slow-blow 1206 | F1 ×1 | **C54934513** | Shenzhen JDT Fuse JFC1206-0750TS；0.75A 63V 慢断 1206（库存1982） |
| 20 | 10uH Isat>=3.5A Irms>=3A | L1、L2 ×2 | **C2687402** | BOURNS SRP7028A-100M；10uH ±20% Isat 6A Irms 3.5A DCR 75mΩ 7.3×6.6mm（库存1772） |
| 21 | 10k 0.5W | R_BLEED1 ×1 | **C307923** | ROHM ESR18EZPF1002；10kΩ ±1% 500mW 1206（库存4338） |
| 22 | 100R | R_COMP_A1、R_COMP_B1、R_CSP_A1、R_CSP_B1、R_DBG_SER1、R_STB_SER1 ×6 | **C22775** | UNI-ROYAL 0603WAF1000T5E；100Ω ±1% 100mW 0603（库存12.5M） |
| 23 | 100k | R_DBG_PD1、R_STB_PD1 ×2 | **C25803** | UNI-ROYAL 0603WAF1003T5E；100kΩ ±1% 100mW 0603（库存13.7M） |
| 24 | 28k 1% | R_FSET_A1、R_FSET_B1 ×2 | **C22989** | UNI-ROYAL 0603WAF2802T5E；28kΩ ±1% 100mW 0603（库存96710） |
| 25 | 0R | R_GNDA1、R_GNDB1、R_GNDL1 ×3 | **C21189** | UNI-ROYAL 0603WAF0000T5E；0Ω ±1% 100mW 0603（库存16.3M） |
| 26 | 26.7k 1% | R_ILIM1 ×1 | **C22923** | UNI-ROYAL 0603WAF2672T5E；26.7kΩ ±1% 100mW 0603（库存4538） |
| 27 | 53.6k 1% | R_LDO1 ×1 | **C23074** | UNI-ROYAL 0603WAF5362T5E；53.6kΩ ±1% 100mW 0603（库存92600） |
| 28 | 100k 1% | R_LDO2 ×1 | **C25803** | UNI-ROYAL 0603WAF1003T5E；100kΩ ±1% 100mW 0603（与通用100k同料，库存13.7M） |
| 29 | 1M | R_LDO_EN1、R_SHDN1 ×2 | **C22935** | UNI-ROYAL 0603WAF1004T5E；1MΩ ±1% 100mW 0603（库存4.96M） |
| 30 | 105k 1% | R_OS1 ×1 | **C16840** | UNI-ROYAL 0603WAF1053T5E；105kΩ ±1% 100mW 0603（库存252404） |
| 31 | 1k | R_OSC1 ×1 | **C21190** | UNI-ROYAL 0603WAF1001T5E；1kΩ ±1% 100mW 0603（库存28.7M） |
| 32 | 30k | R_OSC2 ×1 | **C22984** | UNI-ROYAL 0603WAF3002T5E；30kΩ ±1% 100mW 0603（库存1.02M） |
| 33 | 14.7k 1% | R_OV1 ×1 | **C203308** | BOURNS CR0603-FX-1472ELF；14.7kΩ ±1% 100mW 0603（库存5869） |
| 34 | 200mOhm 1% 0.5W | R_S1A1、R_S1B1、R_S2A1、R_S2B1 ×4 | **C160920** | TA-I Tech RL12FTNR200；200mΩ ±1% 500mW 1206 合金采样电阻（库存857341） |
| 35 | 287k 1% | R_UV1 ×1 | **C22972** | UNI-ROYAL 0603WAF2873T5E；287kΩ ±1% 100mW 0603（库存11749） |
| 36 | 8.25k 1% | R_UV2 ×1 | **C23113** | UNI-ROYAL 0603WAF8251T5E；8.25kΩ ±1% 100mW 0603（库存6172） |
| 37 | TPS922055DMT | U1、U2 ×2 | **C22360629** | TI TPS922055DMTR；DMT/VSON-14 3×4.5mm P0.65（非 TPS922054；匹配原封装；库存183） |
| 38 | TPS26625 | U3 ×1 | **C2862873** | TI TPS26625DRCR；DRC/SON-10 3×3mm P0.5（匹配原封装；库存7194） |
| 39 | TPS7A4001DGNR | U4 ×1 | **C55006** | TI TPS7A4001DGNR；DGN/MSOP-8-EP 3×3mm（匹配原封装；库存3719） |
| 40 | SN74LVC1G123 | U5 ×1 | **C352969** | TI SN74LVC1G123DCUR；DCU/VSSOP-8 2.3×2.0mm P0.5（必须用 DCU 版匹配原封装，勿选 DCT/SSOP-8；库存2835） |
| 41 | SN74LVC1G08 | U6 ×1 | **C7666** | TI SN74LVC1G08DBVR；DBV/SOT-23-5（库存164242） |
| 42 | SN74LVC2G32 | U7 ×1 | **C91874** | TI SN74LVC2G32DCUR；DCU/VSSOP-8 P0.5（必须用 DCU 版匹配原封装，勿选 DCT/SSOP-8；库存24739） |
| 43 | SN74LVC1G04 | U8 ×1 | **C7827** | TI SN74LVC1G04DBVR；DBV/SOT-23-5（库存8705） |
| 44 | SN74LVC1G14 | U9 ×1 | **C7835** | TI SN74LVC1G14DBVR；DBV/SOT-23-5（库存2476） |

## 5. 风险与注意事项

1. **C_BULK 高度 +2.0 mm**：本板背面两颗 `CP_Elec_10x10.5` 原设计按 10.5 mm 高估算；实际可采购的 50V 470uF 贴片电解（Φ10 mm）中，库存最大的 D10 系列为 **10×12.5 mm**。若相机底座/镜座净空 <12.5 mm，需在投单前决定：a) 接受 12.5 mm 并留足净空；b) 改用 35V 470uF `C3350`（Honor，D10×L10.2，库存 67002）并评审 20V 轨的电压降额；c) 改结构/改封装（需改 PCB）。
2. **LED 库存 75 颗**：首版 8 颗足够，但 `SFH 4715AS A01` 属扩展库且库存偏低，量产前需提前锁货；切勿用普通 `SFH 4715AS`（C2880156）替代高脉冲 A01 版。
3. **关键 IC 库存**：U1/U2 `TPS922055DMTR` 183 颗、D9/D10 `V8PM10S-M3/I` 160 颗、L1/L2 1772 颗、F1 1982 颗，均可覆盖首版；如要备料多套建议提前下单。
4. **封装修正留痕**：U5/U7 已从误选的 DCTR（DCT/SSOP-8）改为 DCUR（DCU/VSSOP-8 P0.5），与 PCB 的 `VSSOP-8_2.3x2mm_P0.5mm` 一致；BOM 的 Comment 仍保持原设计值 `SN74LVC1G123` / `SN74LVC2G32`，采购请按 LCSC 列与 Notes。
5. **LED 焊盘开窗**：Gerber 的 `F_Mask`/`F_Paste` 已含 D1–D8 焊盘开窗，不需要在 CAM 中补窗；下单只要求黑油白字、过孔盖油，同时保留 LED 开窗。
6. **机械复核**：背面 C_BULK 高度、J1 直插 JST-XH 顶部高度、灯板与载板叠高 ≥14 mm 仍需在装机前实物确认；电气 DRC 0/0/0 不代表结构自动通过。

## 6. 相关文件

- `IR-RING-V1.1-BOM-assembly.csv` — 44 组 SMT 装配 BOM（LCSC 已补齐）
- `IR-RING-V1.1-BOM-excluded.csv` — 13 项排除清单（J1 已补 C144395）
- `IR-RING-V1.1-CPL-SMT.csv` / `IR-RING-V1.1-CPL-hand-THT.csv` — 贴装坐标
- `IR-RING-V1.1-job.gbrjob` — 制板工艺参数（HAL lead-free / 2 层 / 1.6 mm）
- `IR-RING-V1.1-M6-DRC.json` — DRC 0/0/0 实测
- `IR-RING-V1.1-投单包-20270102.zip` — 本说明与更新后制造包的投单归档（若已生成）
