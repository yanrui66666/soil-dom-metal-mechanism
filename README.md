# Soil DOM–Heavy Metal Mechanism

**土壤 DOM–重金属机制判读 Codex Skill**  
*A Codex skill for mechanistic interpretation, DOM characterization, literature support, and discriminating experiment design.*

这个 skill 面向土壤环境化学、土壤学、环境地球化学和污染修复研究。它把“DOM 表征结果、重金属实验现象和原始文献”转化为可检验的机制假设，明确证据强度、竞争解释、结论边界和下一步判别实验。

它尤其强调：DOM 芳香性、荧光淬灭、FTIR 峰位移、分子式差异或文献类比，都不能被直接写成具体配位结构或当前样品的因果机制。

## 功能概览

| 功能 | 可以完成的工作 |
|---|---|
| 机制判读 | 根据土壤条件、DOM 来源、金属种类和实验现象，排序竞争机制并给出支持、反证和置信度 |
| DOM 分子表征解释 | 解读 UV-Vis、SUVA254、EEM-PARAFAC、荧光淬灭、FTIR/Raman、NMR、热裂解 GC-MS、FT-ICR-MS 和尺寸分级 |
| 文献证据支撑 | 检索原始研究、核验 DOI、整理支持与反证、判断当前问题的可迁移性，并生成谨慎引用句 |
| 证据审查 | 区分直接结构、扰动实验、质量平衡、相关性和模型推测，识别过度推断 |
| 判别实验设计 | 设计 pH、离子强度、竞争配体、加入顺序、分级、灭菌和氧化还原对照，给出预期结果与判定逻辑 |
| 论文与审稿辅助 | 改写结果讨论、回应审稿意见、生成机制证据表和缺失证据清单 |

## 覆盖机制

默认聚焦 Cu、Pb、Cd、Zn、Ni 等主要阳离子型重金属，并将 Fe、Mn、Al、Ca、Mg 作为竞争、水解或矿物过程组分。Cr、As、Hg 可按需分析，但会被明确标为特殊氧化还原体系。

当前包括九类机制卡：

- `M1` 溶液相 DOM–金属络合；
- `M2` 竞争吸附与解吸；
- `M3` 金属–DOM–矿物三元作用；
- `M4` DOM 或矿物胶体促进迁移；
- `M5` 静电、构象和聚集调控；
- `M6` 沉淀、溶解与相转化；
- `M7` Fe/Mn 氧化还原与矿物释放；
- `M8` 动力学、加入顺序和老化；
- `M9` 微生物介导的 Fe–S 循环与硫化物固定。

## DOM 分子表征模块

覆盖以下数据与方法：

- DOC、元素组成和酸度；
- UV-Vis、SUVA254、E2/E3 和光谱斜率；
- 荧光、EEM-PARAFAC、差分荧光和金属淬灭；
- FTIR、Raman、二维相关谱和异谱相关；
- NMR；
- 热裂解、热辅助水解和甲基化 GC-MS；
- FT-ICR-MS、Orbitrap 和高分辨质谱分子式；
- 分子量、尺寸、AF4、SEC、超滤和极性分级。

每个观测按“原始事实—操作定义—组成含义—候选机制—混杂因素—升级证据”处理。例如：

- 高 SUVA254 提示芳香/共轭程度较高，不代表高金属结合容量；
- 荧光淬灭需要检查内滤、散射、聚集、沉淀和淬灭类型；
- FTIR 峰位移支持官能团参与，但不提供唯一配位几何；
- FT-ICR-MS 分子式不能区分结构异构体；
- 热裂解标记物不等同于原始 DOM 完整分子。

详细规则见 [molecular-characterization.md](references/molecular-characterization.md)。

## 文献支撑模块

文献功能以具体主张为中心，不生成无边界的综述。它会：

1. 把宽泛问题拆成原子主张；
2. 检索支持证据、反证和条件反转；
3. 核验作者、年份、期刊、DOI 和来源状态；
4. 区分实际观测、作者解释和模型输出；
5. 分别报告研究证据层与当前问题的可迁移性；
6. 给出证据允许的引用句和结论边界。

### 证据层 `D/P/M/C/U`

| 层级 | 含义 |
|---|---|
| `D` | 直接结构或配位证据，例如 EXAFS/XAS |
| `P` | 有对照的扰动或因果实验 |
| `M` | 质量平衡或独立方法收敛 |
| `C` | 相关性 |
| `U` | 推测、无对照观察或背景信息 |

### 可迁移性 `T1–T4`

| 层级 | 与当前问题的匹配程度 |
|---|---|
| `T1` | 相同或相近土壤 DOM、目标金属和条件 |
| `T2` | 同金属，但样品、尺度或条件不同 |
| `T3` | 相近金属、模型配体或单矿物体系 |
| `T4` | 综述、模型假设或远缘类比 |

一个 `D` 层研究若来自不同 DOM 或条件，对当前问题仍可能只是 `T2` 或 `T3`。期刊声望、影响因子和引用量不会替代方法审查。

详细规则见 [literature-support.md](references/literature-support.md)。

## 使用示例

安装并刷新 Codex 后，用 `$soil-dom-metal-mechanism` 调用：

```text
使用 $soil-dom-metal-mechanism 分析水提稻田土壤 DOM 加入 Cu2+ 后荧光淬灭和可过滤 Cu 增加的可能机制，并设计判别实验。
```

```text
使用 $soil-dom-metal-mechanism 判断 FT-ICR-MS 含氧分子式在 DOM–针铁矿接触后的变化能说明什么，列出混杂因素和升级证据。
```

```text
使用 $soil-dom-metal-mechanism 核验这句话：“FTIR 峰位移证明土壤 DOM 与 Cu 形成内圈络合”，整理支持、反证和建议表述。
```

```text
使用 $soil-dom-metal-mechanism 设计实验区分淹水水稻土中 DOM 引起的 Cd 早期释放、胶体携带和后期 Fe–S 固定。
```

## 安装

### 前置条件

- Codex，支持 Agent Skills；
- Git。

仓库根目录就是完整的 `soil-dom-metal-mechanism` skill，可以直接克隆到 Codex 的用户级 skills 目录。Codex 官方说明见 [Agent Skills](https://developers.openai.com/codex/skills)。

### Windows PowerShell

```powershell
$codexHome = if ($env:CODEX_HOME) { $env:CODEX_HOME } else { Join-Path $HOME '.codex' }
$skillDir = Join-Path $codexHome 'skills\soil-dom-metal-mechanism'

New-Item -ItemType Directory -Force (Split-Path $skillDir -Parent) | Out-Null
git clone https://github.com/yanrui66666/soil-dom-metal-mechanism.git $skillDir
```

如果目标文件夹已经存在，请不要再次克隆；更新现有安装即可。

### macOS / Linux

```bash
skill_dir="${CODEX_HOME:-$HOME/.codex}/skills/soil-dom-metal-mechanism"
mkdir -p "$(dirname "$skill_dir")"
git clone https://github.com/yanrui66666/soil-dom-metal-mechanism.git "$skill_dir"
```

安装后：

1. 重新加载 Codex skills，或重启应用；
2. 确认 skills 列表出现“土壤 DOM–重金属机制判读”；
3. 在对话中使用 `$soil-dom-metal-mechanism`。

## 更新

Windows：

```powershell
git -C $skillDir pull --ff-only
```

macOS / Linux：

```bash
git -C "$skill_dir" pull --ff-only
```

更新后重新加载 skills。

## 卸载

删除用户级 skills 目录中的 `soil-dom-metal-mechanism` 文件夹，然后重新加载 Codex。

## 仓库结构

```text
soil-dom-metal-mechanism/
|-- SKILL.md
|-- README.md
|-- LICENSE
|-- agents/
|   `-- openai.yaml
|-- references/
|   |-- soil-context.md
|   |-- molecular-characterization.md
|   |-- mechanism-cards.md
|   |-- evidence-grading.md
|   |-- experiment-design.md
|   `-- literature-support.md
`-- docs/
    `-- validation/
        |-- mechanism-validation.md
        |-- characterization-validation.md
        `-- literature-support-validation.md
```

入口文件是 [SKILL.md](SKILL.md)。详细规则采用渐进披露方式保存在 `references/`，只在相关任务中读取。

## 验证

仓库保留三类文献验证记录：

- [机制判读与实验设计验证](docs/validation/mechanism-validation.md)：6 篇原始研究，覆盖土壤溶液络合、直接配位结构、长期分配、内外圈共存、稻田 Fe–S 循环和矿物三元氧化还原；
- [DOM 分子表征模块验证](docs/validation/characterization-validation.md)：6 篇原始研究，覆盖二维光谱、差分光谱、PAGE/EEM-PARAFAC、热辅助水解甲基化 GC-MS、FT-ICR-MS 和 XAS/DFT；
- [文献支撑模块验证](docs/validation/literature-support-validation.md)：用 6 篇原始研究和 5 个原子主张检验支持、反证、条件反转、证据层与 T1–T4。

这些验证是定向行为测试，不是系统性综述，也没有替代原始数据复算、独立专家盲评或同行评审。

## 适用范围与限制

本 skill 适合：

- 土壤 DOM–重金属机制解释；
- DOM 表征结果的证据翻译；
- 机制假设排序和判别实验设计；
- 原始文献支撑、引用句核验和讨论改写；
- 稻田、旱地、根际、孔隙水和土壤提取 DOM 研究。

本 skill 不直接完成：

- EEM 内滤校正或 PARAFAC 拟合；
- FTIR 基线处理和峰反卷积；
- FT-ICR-MS 分子式分配或原始谱图定量；
- 法规裁定、场地污染责任认定或独立风险评估。

所有文献与实验结论都需要结合原始数据、方法质量控制、领域专家复核和适用条件判断。

## 贡献

欢迎通过 issue 提交：

- 新论文或反例；
- 被错误泛化的机制表述；
- 新的 DOM 表征方法；
- 更有效的判别实验；
- 文档修正和可复现验证。

提交新机制或文献规则时，请同时给出体系、条件、证据层、局限和参考文献 DOI。

## License

[MIT](LICENSE)
