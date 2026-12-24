# 落花3（Shower of Flowers 3）2026 年 12 月修改汇总

本分支（`update-2026-12`）汇总了 2026 年 12 月 21 日至 22 日的国军（CHI）相关修改，保留原有 `main` 分支（2025-12-23）不动，方便对比查看。

> **编码说明**：游戏脚本文件（`*.txt`）保持 HOI3 原生的 **GB18030 / CRLF** 编码，避免进游戏乱码；因此在 GitHub 网页里直接点开 `.txt` 预览中文注释可能显示乱码，下载到本地使用完全正常。以下修改明细均以 UTF-8 Markdown 提供。

## 本次主要改动

### 1. 将领出场时间史实修正（2026-12-22）
- 文件：`history/leaders/CHI.txt`（共 566 名将领，仅修改出场年份日期，未改动任何 ID 或 OOB 挂职）
- 共修正 **72 名将领**（diff 共 76 行，蔡廷锴、陈纳德、赫留金起始日当天有多条 rank 阶梯已一并对齐）：
  - 出场晚于阵亡 → `1936.1.1`：**4 人**（朱赤、尉迟凤岗、乐以琴、黄梅兴）
  - 明显偏晚 → `1936.1.1`：**42 人**
  - 偏晚 → 建议年份：**17 人**
  - 派系副本出场年异常 → 派系批次日期：**3 人**
  - 出场过早 → 推迟：**6 人**
- 逐人对照表见 [`docs/chi_leaders_dates_changes.md`](docs/chi_leaders_dates_changes.md)

### 2. 党化部队（`chi_star_destroyer`）城市防御修正（2026-12-21）
- 文件：`units/chi_star_destroyer.txt`
- 将 `urban` 地形修正的 `defence` 从 `-0.10` 调整为 `0.15`（`attack = 0.15` 保留不动）。

### 3. 将领库、1936 开局编制与派系整编事件同步（2026-12-21）
- 补入 11 名高优先级将领（钟彬、石觉、刘玉章、陈克非、阙汉骞、潘裕昆、林遵、王叔铭、阎海文、沈崇诲、陈怀民）及 14 名东北抗联将领，调整部分中央将领军衔，清理重复/跨派系异常引用。
- 桂系两次整编（`CGX_guixi_zhengb1.txt` / `CGX_guixi_zhengb2.txt`）、川军（`CSC2.txt`）、滇军（`CYN2.txt`）编制文件配属对应派系将领，并修复 `decisions/SF_guixi_zhengbian.txt` 中的事件编号与括号配对问题。
- `units/partisan_bergsjaeger.txt` 补足国民党权限。
- 涉及文件：`history/units/CHI_1936.txt`、`units/partisan_bergsjaeger.txt`、`decisions/SF_guixi_zhengbian.txt`、`events/SF_*.txt` 及上述 4 份派系编制文件。

## 更新文件清单（共 15 个 Mod 文件）

| 路径 | 大小 (B) | SHA256 前 12 位 |
|---|---|---|
| `decisions/SF_guixi_zhengbian.txt` | 975 | `e40ed46bef38` |
| `events/SF_Chongqing_negotiation.txt` | 13983 | `4ff77888edc8` |
| `events/SF_KuomintangArmy.txt` | 1072 | `3a122b82db31` |
| `events/SF_LiangGuangShibian.txt` | 3553 | `ea36fe31df3e` |
| `events/SF_News.txt` | 7075 | `ea7992d4f261` |
| `events/SF_TME.txt` | 5685 | `1d76c3557754` |
| `events/SF_chinaNA.txt` | 3425 | `2e48779204d8` |
| `history/leaders/CHI.txt` | 123305 | `2bd493fdda9c` |
| `history/units/CGX_guixi_zhengb1.txt` | 2875 | `c437ca9ba6f7` |
| `history/units/CGX_guixi_zhengb2.txt` | 4170 | `9fff1e1e2da5` |
| `history/units/CHI_1936.txt` | 77101 | `a0d3cc8d44ac` |
| `history/units/CSC2.txt` | 5810 | `3600098012cd` |
| `history/units/CYN2.txt` | 1439 | `75fa17408d6d` |
| `units/chi_star_destroyer.txt` | 1562 | `ea022bed8693` |
| `units/partisan_bergsjaeger.txt` | 1282 | `9f9d5031c03c` |
