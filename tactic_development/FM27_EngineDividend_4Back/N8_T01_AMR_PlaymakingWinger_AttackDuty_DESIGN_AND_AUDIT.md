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

## 5. D1–D3 技术审计（已通过）

第一次 B 组构建尝试使用旧的 `FM27 Native Parent Snapshot (V0.5)` 名称，失败于当前 style registry 已移除该旧载体（Run `46212467146`，失败发生在载体解析；角色/职责预检测试已通过）。没有交付该次失败产物。

为得到严格可比的 A/B 文件，最终 A、B 两组都改用同一个当前登记且已验证的 V0.9 native carrier：
- Carrier：`FM27 Native Parent Snapshot (V0.9)`
- Carrier FMF SHA-256：`5dc33a05f032345ca9c674b02d48e7619b32303e3e0eb54930598941df3456a1`
- 它只作为同一二进制格式载体；实际战术基线仍为 N8。A/B 的22个阶段均由完整 recipe 覆盖，29组TI显式配置。

### A 组：Support duty（控制组）
- Run `46212585424`（run #178），[Actions](https://github.com/eslaulau/fm-ta/actions/runs/46212585424)
- Artifact ID：`15290262538`
- FMF：`N8_T01_AMR_PlaymakingWinger_Support_BUILD_REQUEST_run178.fmf`
- 大小：4,648 bytes
- FMF SHA-256：`2fba1eab5016e2e325a29fa291401b193687c9be221ef5b2496784371a105044`
- 同次 report SHA-256：`b0733a49a9f43b8230caa699f040d3a0a5eb8a39f66891c4ce366d0d36fc5970`
- 回读 AMR duty：`4194304`（Support）

### B 组：Attack duty（测试组）
- Run `46212566424`（run #177），[Actions](https://github.com/eslaulau/fm-ta/actions/runs/46212566424)
- Artifact ID：`15290645468`
- FMF：`N8_T01_AMR_PlaymakingWinger_Attack_BUILD_REQUEST_run177.fmf`
- 大小：4,644 bytes
- FMF SHA-256：`2fbb3d4f0026454c4060f5b6c79d1f5ebc9b9d6e26fc43f0517488c69a1d4d46`
- 同次 report SHA-256：`6789447cb05c0bed83c2339eb3a63c9fe4691b124ee1446e41ddeac11c040490`
- 回读 AMR duty：`8388608`（Attack）

### D3 独立回读与 A/B 结构对照
两次 run 均通过：
- FMF outer roundtrip
- 所有成员解密与 Zstandard checksum
- TAC 完整解析
- 11组 IP/OOP phase pairs
- 22阶段 positions/roles/duty/PI 精确回读
- 当前 catalog PI 权限
- team-instruction vector 回读
- native style string / FourCC 回读

报告逐字段比较结果：
- A、B 的22阶段 readback map **只有一项不同**：slot `7` / IP / AMR / PlaymakingWinger / duty（A `4194304`，B `8388608`）。
- 其他21个阶段的 position/role/duty/PI 全部一致。
- 29组TI配方相同；readback team-instruction bit vector完全相同。
- 心态4、4-2-3-1、OOP槽位、style code `4c4c554e` 和共同 V0.9 carrier完全相同。
- 不透明结构 preservation：22个 ID entries、3个 footer lists、12个 footer records；image member byte-identical。
- D4 游戏内导入、D5比赛效果仍未执行。

## 6. 比赛 A/B 试验协议

### A 组
导入 `N8_T01_A_AMR_PlaymakingWinger_Support.fmf`，AMR 组织型边锋 / 策应。

### B 组
导入 `N8_T01_B_AMR_PlaymakingWinger_Attack.fmf`，AMR 组织型边锋 / 进攻。

### Pilot
每组先记录 10 场联赛样本。尽可能使用同一初始存档的两个副本、相同赛程、相同首发阵容和相同比赛管理方式，以降低主客场、对手强弱、球员状态和阵容变化的干扰。记录：

1. 全队 xG/90、实际进球/90；
2. 禁区内射门/90、总射门/90、射正/90；
3. xG/shot；
4. 禁区触球/90；
5. AMR 个人 xG、射门、关键传球、进入禁区触球；
6. 右路传中与进攻三区推进数据（导出数据有对应字段时）。

10 场仅为方向性筛选。若 B 组 xG/90、禁区射门/90、禁区触球/90 中至少两项改善且 xG/shot 不下降，再扩展到20–30场或完整赛季；单凭短期进球数不作结论。



## 9. 与已破解 XG 加权模型的直接联系（2026-11-29更新）

FM27原生分析已确认：
- `0x48B68D0) 对 IP AttackDuty `0x5F) 与 SupportDuty `0x5E) 走不同的候选空间评分/缩放分支。
- `0x15050) 构建 XG_SHOT_DATA 时，射手输入位置会根据分支条件取当前活动位置或 accepted movement/action record 的候选位置；同时读取玩家朝向、进攻锚点、射门通道内对手和 MATCH_BALL future samples。
- `0x170A0) 将 XG_SHOT_DATA 中配置选中的7类特征按模型权重加权、加bias，并作指数倒数型 sigmoid/logistic 变换，写入对象 `+0x2C/+0x30)。配置还按 MATCH `+0xA3A) 和 object `+0x34) 分类选择。

因此本测试的输入到评分链为：

`AMR IP duty (Support vs Attack) → native candidate/action position branch → 0x15050射门几何/朝向/通道遮挡特征 → 0x170A0 category-conditioned weighted sigmoid score`

**为什么这项 A/B 有价值：** 它可以在保持全部其他战术设置相同的情况下，检验 duty 改变是否把 AMR 放到更有利的距离/角度、身体朝向和较少防守遮挡的射门位置，进而改变 XG model score 以及真实比赛的 xG/射门/进球指标。

**仍不能预判方向：** 实际 feature subset、权重、bias、模型key映射尚未从Registry数据表提取；因此不能说Attack duty必然提高分数或进球。A/B仍是可证伪实验，不能预先给B组加分。

XG专题报告：`FM27_27.1.1_ShotZoneSpatialGate_Run_46212070549_20261129.md` 第9节；下一轮Registry数据扫描Run `46214434242` 进行中。


## 10. 状态变更：用户已停止单变量测试（2026-11-29）

本文件只保留N8-T01历史设计与D3构建审计。用户已明确要求不做单变量测试，因此：
- 不执行本文件第6节A/B比赛协议；
- 不再要求导入A/B文件或提供两组pilot数据；
- N8-T01不再作为当前研发分支，也不作为正式战术升级的前置步骤；
- 两个已生成FMF和相应哈希仅保留作可追溯的技术记录，不视为推荐战术。

后续按用户要求直接设计完整战术版本，将多个位置、角色职责、PI和允许调整的TI作为联动组合整体优化，再以整套战术的比赛/赛季表现验证。
