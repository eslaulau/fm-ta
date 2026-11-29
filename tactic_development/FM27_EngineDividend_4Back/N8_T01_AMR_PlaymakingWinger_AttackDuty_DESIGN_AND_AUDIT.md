# N8-T01｜AMR 组织型边锋有球职责 A/B 测试｜设计与审计

**版本身份：** N8 的单变量测试子版本，不替代 N8，不作为新的正式赛季候选  
**目的：** 检验 FM27 原生候选空间计算中 IP AttackDuty 与 SupportDuty 的差异，是否改变右边锋进攻位置行为，并最终提高己方机会质量与进球产量。

## 1. 父版与构建目标

- A 组基线：N8
- B 组：N8-T01
- 父 Recipe：`N8.json`，SHA-256（D3报告记录）：`2443dab19b31f2c73f92814208b02b9c11f636cef5d166b28792a8f064e29d4f`
- 父 FMF：`builds/N8.fmf`，SHA-256：`9bbac0ec4f5d0fe046e36a73c966e290bf61850ce147e06647d21eea4b563b7d`（4,540 bytes）
- 父版本谱系：N8 的正式父版本是 N3；本次受控实验的直接父版本是 N8。
- IP：4-2-3-1；OOP 固定位置映射；原生心态 4；15 项红框 TI 不变。
- 本实验不修改 N8 的任何其他角色、PI、TI 或球员位置。

## 2. 唯一战术配置差异

| 槽位 | 阶段 | 项目 | A：N8 | B：N8-T01 |
|---:|---|---|---|---|
| 7 | IP / 有球 | AMR 组织型边锋（PlaymakingWinger）职责 | 策应（Support，`0x400000`） | 进攻（Attack，`0x800000`） |

除上表一项职责差异外：
- AMR 角色保持 `PlaymakingWinger`；位置保持 `AMR`。
- AMR 原有 PI「传球距离：短传」保持不变。
- AMR 的 OOP「MR 回防边前卫 / 防守」与其两项 OOP PI 保持不变。
- 其他 10 个槽位的 20 个阶段全部与 N8 相同。
- 29 组 TI 完整向量、原生风格/FourCC、心态4、IP/OOP位置映射全部与 N8 相同。

## 3. 原生引擎依据（已确认部分）

- 原生 IP duty compact IDs：SupportDuty `0x5E`（`0x400000`），AttackDuty `0x5F`（`0x800000`）。
- 原生共享空间候选生成/变换函数 `0x48B68D0` 会读取球员战术上下文与候选位置。反编译已确认 IP AttackDuty 与 IP SupportDuty 进入不同的评分/缩放分支。
- 因此，职责变化会进入实际原生候选空间计算，不只是 UI 标签变化。
- AMR `PlaymakingWinger` 两种职责在原生 catalog 均有独立 policy key；该角色没有源证据支持的默认职责，因此配方显式指定。
- 两组都保留 PI `PASSING_STRATEGY:SHORTER`，不通过增删 PI 引入第二个变量。

## 4. 证据边界

**已确认：** AttackDuty 与 SupportDuty 进入不同的 native spatial-candidate branch。  
**待测试：** AttackDuty 是否让 AMR 更经常进入高价值进攻位置、增加禁区触球/射门质量，并提高全队进球。  
**未破解：** 两分支的最终系数数值、归一化单位、候选最终竞争/采纳概率，以及与 xG/shot/正式 goal outcome 的直接量化关系。

不得预先将 B 组称为更强，也不得仅凭 Attack 职责名称推断会进球更多。

## 5. D1–D3 技术审计

- D1：AMR / IP / PlaymakingWinger / Attack duty 必须由当前原生 catalog preflight 验证；原有 Shorter PI 必须同样通过权限校验。
- D2：11 个槽位、22 个阶段、IP四后卫、OOP固定槽位、心态4、15项红框TI和29项TI完整向量核对。
- D3：以本次 Actions 同次 FMF + report 为准；核对8项原生独立回读和 FMF SHA-256/字节数。
- D4：游戏内导入和中文显示待实测。
- D5：比赛效果待 A/B 数据；D3 不是战术效果证明。

## 6. 比赛 A/B 试验协议

### A 组
使用 N8 原版 FMF；保持原首发、球员和 N8 全部设置。

### B 组
使用 N8-T01；只把 AMR 组织型边锋由策应切换为进攻。其他设置与 A 组完全相同。

### Pilot
每组先记录 10 场联赛样本。尽可能保持阵容、球员状态、对手强弱、主客场和比赛策略可比。若不能在同一赛季同一条件下重复比赛，应按对手强弱/主客场分层记录，避免把不同赛程差异误当成职责效果。

每组比较：
1. 全队 xG/90、实际进球/90；
2. 禁区内射门/90、总射门/90、射正/90；
3. xG/shot、非点球 xG/shot；
4. 禁区触球/90；
5. AMR 球员个人 xG、射门、关键传球、进入禁区触球；
6. 右侧进攻输出（传中、关键传球、成功进入进攻三区次数，如导出数据提供）。

**判读：**
- B 若同时改善 xG/90、禁区射门/90、禁区触球/90 中至少两项，且 xG/shot 不明显下降，可列为正向信号，进入更长验证。
- 若只增加射门量而 xG/shot、禁区射门占比下降，不判定为提升。
- 若进球差异但 xG 和机会质量无改善，视为小样本终结波动，不将 duty 判为有效。
- 10场是筛选，不是最终准入；最好扩展到至少 20–30 场或完整赛季。

## 7. 四类配置决策

### 继承保留（结构性沿用，尚非效果准入）
- 继承 N8 的 IP 阵型 4-2-3-1、OOP 11 个固定位置、心态4、29组 TI 全向量和15项红框TI。
- 继承 22 个阶段中的其余21个阶段配置。
- 继承 slot 7 / IP / AMR / PlaymakingWinger 角色和 PI `PASSING_STRATEGY:SHORTER`；仅职责作为测试变量。
- 所有继承项只标记为结构性沿用，不宣称单项进球效果已被 D5 证明。

### 替换淘汰（仅在 B 测试配方中）
- slot 7 / IP / AMR / PlaymakingWinger：Support duty `0x400000` 不再写入 B 配方；被 Attack duty `0x800000` 替换。
- 该替换不表示 Support 在其他位置/阵容中普遍无效。

### 新增待验证
- slot 7 / IP / AMR / PlaymakingWinger / Attack duty `0x800000`。
- 可证伪假设：相较 N8 Support duty，Attack duty 会改变 AMR 的位置候选/实际位置分布，且可能提高禁区参与度与高质量机会。

### 证据不足
- Attack duty 是否提高进球、xG 或比赛胜率。
- `0x48B68D0` 两分支的完整系数/方向及它们对 AMR 的最终净影响。
- 其他任何 PI/TI/角色变化的进球效果；本实验没有测试它们。

## 8. 参考

- 引擎报告：`FM27-Exporter/docs/reverse-engineering/FM27_27.1.1_PositionCache_CandidateHandoff_Run_461494_20261128.md` 第 21 节（`0x48B68D0` role/duty 分支）及第 23 节（实际位置提交链）。
- N8 baseline：`N8.json`、`N8_DESIGN_AND_AUDIT.md`、`builds/N8.report.json`。
- 进球向研究：`FM27-Exporter/docs/reverse-engineering/FM27_27.1.1_GoalAttack_Test_01_AttackDuty_vs_SupportDuty.md`。

