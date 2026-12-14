# 土壤 DOM–重金属机制判读 skill 文献验证

验证日期：2026-12-14  
验证对象：`soil-dom-metal-mechanism`

## 1. 验证目标

本报告检验 skill 是否能够：

- 从论文的样品条件、操作定义和观测结果中提出竞争机制；
- 区分直接结构证据、控制实验、质量平衡、相关性和模型推断；
- 避免把 DOM 光学指标、荧光淬灭、可过滤金属或模型参数直接等同于分子机制；
- 处理金属种类、pH、离子强度、矿物类型和时间尺度带来的条件性；
- 为论文中的争议或未分离机制提出有区分力的后续实验。

这不是对论文科学结论的同行评审，而是对 skill 判断流程的行为验证。

## 2. 文献集

| 文献 | 期刊 | 主要测试点 |
|---|---|---|
| Weng et al. 2002, *Complexation with Dissolved Organic Matter and Solubility Control of Heavy Metals in a Sandy Soil* | Environmental Science & Technology | 多金属土壤溶液络合、自由离子、模型和固液分配 |
| Karlsson et al. 2006, *Complexation of Copper(II) in Organic Soils and in Dissolved Organic Matter—EXAFS Evidence for Chelate Ring Structures* | Environmental Science & Technology | Cu 的直接配位结构和内圈络合证据 |
| Martínez-Villegas and Martínez 2012, *Importance of Dynamic Soil Properties in Metal Retention* | Environmental Science & Technology | 多固相体系、加入顺序、长期再分配和胶体影响 |
| Ratié et al. 2021, *Cadmium Isotope Fractionation during Complexation with Humic Acid* | Environmental Science & Technology | Cd 内圈/外圈作用、离子强度、同位素和多方法证据 |
| Tao et al. 2025, *Dissolved organic matter (DOM)–Driven Variations of Cadmium Mobility and Bioavailability in Waterlogged Paddy Soil* | Journal of Hazardous Materials | 稻田时间序列、Fe–S 循环、硫化物固定和机制反转 |
| Sun et al. 2026, *An Unexplored Coupling Process Enhances Dark Hg(II) Reduction in Mineral-Hg(II)-DOM Ternary Systems* | Nature Communications | 矿物–Hg–DOM 三元界面、氧化还原、加入顺序和特殊金属边界 |

文献链接：

- https://doi.org/10.1021/es0200084
- https://doi.org/10.1021/es052211f
- https://doi.org/10.1021/es3001932
- https://doi.org/10.1021/acs.est.1c00646
- https://doi.org/10.1016/j.jhazmat.2025.138065
- https://doi.org/10.1038/s41467-026-72424-6

## 3. 逐篇验证

### 3.1 Weng et al. 2002：多金属土壤溶液络合

**论文提供的核心观测**

- 使用砂质土壤溶液 DOM，在 pH 3.7–6.1 内研究 Cu、Cd、Zn、Ni 和 Pb；
- 用 Donnan 膜技术区分自由离子与 DOM 结合态；
- 比较 NICA-Donnan、Model VI 和多表面固液分配模型。

**skill 应作出的判断**

- 主假设为溶液相 DOM–金属络合，但必须按金属分开排序；
- Cu、Pb 的 DOM 结合更显著，Cd、Zn、Ni 较弱；
- 自由离子测量和模型收敛支持 M1，但模型参数不是分子结构证据；
- pH、金属负载、无机配体和 DOM 浓度共同控制溶解度；
- 输出应保留矿物表面和竞争阳离子作为固液分配的控制因素。

**证据分级**

- Donnan 自由离子与溶液组成：P/M；
- 多表面模型与实测收敛：M，但受模型结构和参数不确定性限制；
- 特定羧基/酚羟基配位：没有直接证据，不应升为 D。

**验证结果：通过。** skill 会给出中高置信度的溶液络合假设，同时拒绝把模型拟合写成具体分子结构。

### 3.2 Karlsson et al. 2006：Cu 的直接配位结构

**论文提供的核心观测**

- 有机土 SOM 和土壤/溪流来源 DOM；
- Cu(II) 第一配位层为约四个 O/N 原子，第二配位层含 C 原子；
- 结果支持内圈络合，并提示五元螯合环结构；
- pH 4.8–6.3 时自由 Cu²⁺ 占总 Cu 不足 0.2%。

**skill 应作出的判断**

- EXAFS 配位环境属于 D 层直接结构证据，可支持 M1 内圈络合；
- 自由离子数据可补充溶液分配，但不能单独识别螯合环；
- 高置信度只适用于论文的样品、pH、Cu 负载和配位环境；
- 不能从这一步直接外推到胶体迁移、田间生物有效性或不同土壤；
- 判别实验可继续做 pH/离子强度、竞争配体和尺寸分级。

**验证结果：通过。** skill 既能识别 D 层证据，也能限制其空间外推范围。

### 3.3 Martínez-Villegas and Martínez 2012：长期路径依赖与胶体

**论文提供的核心观测**

- 比较 ferrihydrite、叶堆肥有机质和蒙脱石；
- 先用单一固相平衡 30 天，再加入另外两个固相并继续平衡 8 个月；
- 初始接触顺序改变长期 Cu 分配；
- DOC 生成和胶体 ferrihydrite 扩散被认为影响 Cu 分配；
- 最终有机体系从溶液中移除 Cu 的能力最低。

**skill 应作出的判断**

- 建立 M1 溶液 Cu–有机络合、M4 胶体携带、M8 动力学/老化的组合假设；
- 把“接触顺序”和“长期再分配”作为核心条件，不能用终点热力学模型替代；
- 可过滤 Cu、DOC 和固相 Cu 的质量平衡支持路径依赖，但单靠这些指标仍不能定量区分可溶络合与两种胶体过程；
- 推荐更小孔径分级、AF4/超滤、Fe 与有机碳共洗脱和连续解吸/同位素交换；
- 不把总溶解 Cu 增加自动归因于小分子可溶络合。

**证据分级**

- 多固相质量平衡与序列实验：P/M；
- DOC 和胶体 ferrihydrite 的解释：M 至 C，取决于是否直接分离了胶体；
- 分子结构：无 D 层证据。

**验证结果：通过。** skill 会保留“可溶络合 vs 胶体 vs 慢老化”的竞争关系，并把加入顺序和时间纳入判别实验。

### 3.4 Ratié et al. 2021：Cd 的内外圈共存

**论文提供的核心观测**

- 不同 Cd 浓度、pH 和离子强度的批量实验；
- 结合建模、红外和 X 射线吸收谱；
- Cd 同位素分馏显示轻同位素优先结合到腐殖酸；
- 高离子强度下羧基位点络合更重要；
- 内圈和外圈络合可同时存在；
- 低离子强度下非特异静电作用更重要。

**skill 应作出的判断**

- 合并 M1 溶液络合与 M5 静电/构象调控，而不是只给一个配位模式；
- 证据来自受控扰动、谱学和模型收敛，可给予较高机制置信度；
- 同位素分馏本身不是羧基或内圈络合的唯一判别指标，必须与谱学和变量控制共同解释；
- 输出应列出高/低离子强度下的机制差异；
- 推荐离子强度序列、pH 边缘、竞争阳离子、原位光谱和同位素交换组合。

**验证结果：通过。** skill 能正确保留内外圈共存，不会把离子强度效应机械解释成单一静电机制。

### 3.5 Tao et al. 2025：稻田中的机制反转

**论文提供的核心观测**

- 90 天淹水培养，设置 DOM、硫酸盐和低/高 Cd 土壤；
- 监测 DOC、`pe+pH`、Fe(II)、S²⁻、Fe/S 相关参数、Cd 溶解态、DTPA-Cd 和 HCl 提取态 Cd；
- 第 3 天 DOM 增加 Cd 移动性，归因于 Cd 解吸和 DOM–Cd 络合；
- 第 10 天后，硫化物介导的 Cd 固定增强，Cd 移动性下降；
- 低 Cd 土壤在第 45 天后仍可能出现较高生物有效 Cd；
- 高 Cd 土壤中竞争吸附和 Fe 转化可使移动性与有效性方向不一致。

**初始 skill 的问题**

原版本的 M7 能覆盖 Fe/Mn 还原溶解，但 DOM 作为微生物碳源、硫酸盐还原、AVS/CRS 形成和 Cd 固定没有被单独建模。若不修补，skill 可能把后期固定误归为直接沉淀或普通吸附。

**修补后的判断**

- 早期：M1 络合 + M2 解吸 + M7 Fe 氧化物释放；
- 后期：新增 M9 微生物 Fe–S 循环与硫化物固定；
- 全程叠加 M8 时间演化和 M6 相转化；
- 必须分别报告“移动性”和“生物有效态”，不能假设二者始终同向；
- 证据分级：时间序列、Fe/S 指标和金属分级提供 M；若无微生物抑制/灭菌对照，微生物因果仍需保留为条件性判断；
- 推荐 E6：DOM × 硫酸盐/电子受体 × 灭菌对照 × 时间序列，测 `pe+pH`、Fe(II)、S²⁻、AVS/CRS、SEM 金属和溶解/可交换金属。

**验证结果：修补后通过。** 该案例直接促成了 M9 和 E6 的加入。

### 3.6 Sun et al. 2026：矿物–Hg–DOM 三元氧化还原

**论文提供的核心观测**

- 在 pH 5.5 下研究 goethite–Hg(II)–DOM 体系；
- 设置三种二元体系和不同加入顺序；
- goethite 显著增强暗条件下净 Hg(0) 生成，hematite 和 magnetite 响应不同；
- FT-ICR-MS、SR-XAS 和 DFT 用于解析 DOM 分馏、界面配位和还原路径；
- 结果强调 DOM–Hg 的溶液络合向矿物界面反应转移。

**skill 应作出的判断**

- 由于 Hg 属于默认范围外的特殊氧化还原金属，应先声明边界，再调用 M3 三元作用和 M7 氧化还原；
- 不能把“DOM 改变吸附”当作唯一机制，必须同时考虑 DOM 分子分馏、界面电子传递、Hg 物种和矿物类型；
- 二元体系、加入顺序、不同 Fe 矿物和谱学/计算收敛构成 P/D/M 证据组合；
- 高置信度只适用于 pH 5.5、选定矿物、Hg/DOC 比例和暗条件；
- 不应把 Hg(0) 生成机制外推到 Cu、Pb、Cd、Zn、Ni 的主分析。

**验证结果：修补后通过。** skill 的默认范围边界正确；扩展后的 M3 和 E5 已明确纳入矿物类型、DOM 分馏和界面氧化还原。

## 4. 汇总

| 文献 | 主要机制覆盖 | 证据层级识别 | 实验设计映射 | 结果 |
|---|---|---|---|---|
| Weng 2002 | M1、固液分配 | P/M，拒绝伪 D | free ion、DOM 剂量、pH/I | 通过 |
| Karlsson 2006 | M1 | D + M | pH/I、竞争配体、XAS | 通过 |
| Martínez-Villegas 2012 | M1、M4、M8 | P/M/C 边界 | 分级、AF4、顺序、长期动力学 | 通过 |
| Ratié 2021 | M1、M5 | D/P/M 收敛 | I 序列、pH、竞争、光谱 | 通过 |
| Tao 2025 | M1、M2、M6、M7、M8、新增 M9 | M + 条件性 C | 时间序列、Fe/S、灭菌、AVS/CRS | 修补后通过 |
| Sun 2026 | M3、M7、边界模式 | D/P/M 收敛 | 二元对照、顺序、矿物类型、XAS/DFT | 修补后通过 |

## 5. 本次修补

1. 新增 M9“微生物介导的 Fe–S 循环与硫化物固定”。
2. 在土壤语境清单中加入 `pe+pH`、溶解氧、Fe(II)、硫酸盐、S²⁻、AVS/CRS 和 SEM 金属。
3. 将 DOM 先释放后固定解释为可能的时间性机制切换，而非相互矛盾。
4. 强化 M3 的矿物类型、DOM 选择性吸附和界面电子传递。
5. 增加 E6 稻田微生物 Fe–S 判别实验。
6. 明确仅凭 Fe/S 指标与金属同步变化不能确认微生物因果，优先标为 C 层。
7. 在证据表和输出框架中加入时间/氧化还原条件。

## 6. 剩余限制

- 本次验证基于论文摘要、公开结果和方法概要，没有复算原始数据、模型参数或谱图；
- 文献集偏向 Cu、Cd、Hg 和稻田体系，尚未覆盖 Pb、Zn、Ni 的独立直接结构案例；
- 尚未测试复杂匿名数据、缺失值、单位错误和负面/无效实验；
- 未进行独立专家盲评，也未量化不同模型执行同一案例的一致性；
- 该 skill 能约束机制推理，但不能替代原始数据审核、专家判断或风险评估。
