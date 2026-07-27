> ⚠️ **ARCHIVED(2026-07-27 · 仓库治理归档行动)**
> 归档原因:一次性任务完成/超14天未动。继任仓:`yuanli-os-max-governance`。
> 本仓只读保留作历史证据;如需恢复请联系仓主 unarchive。

# yuanli-strategic-data-workbook

> 把 SQL 实测战略洞察 → **多 sheet xlsx 套表**(顶层聚合层)。

[![Claude Code Skill](https://img.shields.io/badge/Claude%20Code-Skill-c9a96a?style=flat-square)](https://claude.com/claude-code) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE) [![N=1 Verified](https://img.shields.io/badge/N=1-Verified-7fb88a?style=flat-square)](#n1-已实测案例)

## 核心信念

**战略报告 ≠ 战略数据。**
- 战略报告 = 一篇文字 + 几张图表(线性叙事)
- 战略数据 = 结构化多 sheet xlsx(随便挑一格都是决策入口)

厉害的战略交付是后者 — **每个 sheet 自包含 + 跨工具可复用**。

## 25 Sheet 标准结构

按"索引 → 维度 → 主体 → 趋势 → 异常 → 决策"5 段式组织:

1. **段 1 索引**:00_README / 01_数据底盘 / 02_时间地图
2. **段 2 主体**:03_价值金字塔 / 04_业务大类 / 05_用户×权益矩阵 / 06_错配
3. **段 3 时序**:07_长曲线 / 08_世代 LTV / 09_月度热力 / 10_渠道
4. **段 4 深度**:11_钱包份额 / 12_爆款 / 13_跨类铁证 / 14_首触留存 / 15_首二间隔 / 16_Top N
5. **段 5 异常+决策**:17_状态异常 / 18_风控 / 19_N 破局点 / 20_对照 / 21_RACI / 22_Rubric / 23_空格 / 24_约束

## 8 条设计原则

详见 [`SKILL.md`](SKILL.md)。

## N=1 已实测案例

玉佛禅寺信众资产×权益资产战略洞察 v3.0 · 25 sheet · 50 KB · 124k 真实信众 / ¥5.46 亿真实交易

## 关联

- [`high-info-density-dashboard-designer`](https://github.com/moonstachain/high-info-density-dashboard-designer) — HTML 驾驶舱版
- [`yuanli-dual-layer-data-workbook`](https://github.com/moonstachain/yuanli-dual-layer-data-workbook) — 顶层+底层双 xlsx

## 安装

```bash
git clone https://github.com/moonstachain/yuanli-strategic-data-workbook ~/.claude/skills/yuanli-strategic-data-workbook
```

## License

MIT
