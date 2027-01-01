# MotraHub-8PORT V5.0 制造交付包（丝印整理定稿版）

日期：2027-01-01

## 状态

- 基于 AsterTrack 开源固件/软件自研硬件，8 口 20V 直出 RJ45 集线板。
- PCB：160×130 mm，4 层嘉立创 JLC04161H-3313（外层 1oz / 内层 0.5oz），板名 `MotraHub-8PORT V5.0`。
- DRC：**0 error / 0 unconnected / 16 warning**；16 条 warning 全部是 16 个 TPM/TPF 测试点封装丝印圆圈移 `F.Fab` 导致的 `lib_footprint_mismatch`（有意 ECO），丝印类与悬空类 warning 已清零。
- 丝印：275/275 个元器件位号全部可见，统一 `F.Silkscreen`、0.8×0.8 mm、线宽 0.12 mm、0°；36 条板级标识文字保留；9 条重复板级位号文本已移至 `F.Fab`；旧板名已更新为 `MotraHub-8PORT V5.0`。

## 文件索引

| 路径 | 内容 |
|---|---|
| `MotraHub-8PORT-V5.0.kicad_pcb/.kicad_pro/.kicad_sch/.kicad_dru` | KiCad 10 可编辑工程 |
| `Gerber/` | 4 层铜、阻焊、钢网、丝印、Edge.Cuts 与 job 文件 |
| `Drill/` | Excellon 钻孔与钻孔图 |
| `BOM_components.csv` | 元器件 BOM/坐标表（275 项） |
| `CPL_TOP.csv` / `CPL_BOTTOM.csv` | 贴片坐标 |
| `DRC_final.json` | 最终 DRC 原始结果 |
| `V5_*.png` | 7 张定稿版渲染图 |
| `交付说明与最终报告.md` | 本轮丝印整理说明、DRC、投产注意事项 |
| `CHANGELOG.md` | 版本变更记录 |
