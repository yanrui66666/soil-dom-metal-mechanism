# 土壤 DOM–重金属机制判读

`soil-dom-metal-mechanism` 是一个面向土壤环境化学、土壤学、环境地球化学与污染修复研究的 Codex Skill。它把 DOM 表征结果、重金属或类金属实验现象、土壤条件和原始文献转化为可检验的机制假设，并明确区分证据强度、竞争解释、结论边界与下一步判别实验。

- GitHub 仓库：<https://github.com/liuwenjun6666/soil-dom-metal-mechanism>
- 项目主页：<https://liuwenjun6666.github.io/soil-dom-metal-mechanism/>
- 一键下载整仓：<https://github.com/liuwenjun6666/soil-dom-metal-mechanism/archive/refs/heads/main.zip>
- 查看主技能文件：[SKILL.md](https://github.com/liuwenjun6666/soil-dom-metal-mechanism/blob/main/SKILL.md)

## 核心原则

这个 Skill 不把“迹象”直接包装成“分子结构”，尤其禁止将下列观察直接写成具体配位结构或当前样品的因果机制：

- SUVA254 升高不等于已鉴定芳香结构，也不能单独说明芳香 DOM 是金属结合的主因；
- EEM 荧光淬灭不等于已区分内圈/外圈络合、静态/动态淬灭或具体结合位点；
- FTIR/Raman 峰位移不能单独指认为某个羧基/酚基–金属键；
- PARAFAC 组分是数据定义的荧光特征，不是单一化合物；
- FT-ICR-MS 分子式差异不能直接给出同分异构体、绝对丰度或反应路径；
- 尺寸分级只是操作性分组，不是纯分子身份；
- 其他 DOM 来源或实验体系中的文献结果，在通过可迁移性比较前不能视为当前样品的证据。

## 功能概览

| 功能 | 可以完成的工作 |
| --- | --- |
| 机制判读 | 根据土壤条件、DOM 来源、金属种类和实验现象，排序竞争机制并给出支持、反证、边界和置信度 |
| DOM 表征解释 | 解读 UV–Vis、SUVA254、EEM–PARAFAC、荧光淬灭、FTIR/Raman、NMR、热裂解 GC–MS、FT-ICR-MS 和尺寸分级 |
| 文献证据支撑 | 检索并核验原始研究、DOI 和关键条件，整理支持与反证，判断可迁移性并生成谨慎引用句 |
| 证据审查 | 区分直接结构约束、扰动实验、质量平衡、相关性与模型推测，识别过度推断 |
| 判别实验设计 | 设计 pH、离子强度、竞争配体、加入顺序、分级、灭菌和氧化还原对照，并给出预期模式与判定逻辑 |
| 论文与审稿辅助 | 改写结果与讨论、回应审稿意见、生成机制证据表和缺失证据清单 |

## Skill 结构

```text
soil-dom-metal-mechanism/
├── SKILL.md
├── README.md
├── index.html
├── agents/
│   └── openai.yaml
└── references/
    ├── evidence-audit.md
    ├── dom-characterization.md
    ├── literature-transferability.md
    └── discrimination-experiments.md
```

主入口只保留共享原则、工作流与路由；四份参考材料按任务需要加载：

- `evidence-audit.md`：证据功能、置信度分级、过度推断审查、竞争机制清单；
- `dom-characterization.md`：DOM 表征方法与金属侧证据的操作性解释和局限；
- `literature-transferability.md`：原始文献核验、条件可迁移性、谨慎引用与审稿回复；
- `discrimination-experiments.md`：从竞争预测出发设计对照、读出、质量平衡和判定规则。

## 安装到 Codex

直接把仓库克隆到 Codex 技能目录：

```bash
git clone https://github.com/liuwenjun6666/soil-dom-metal-mechanism.git ~/.codex/skills/soil-dom-metal-mechanism
```

Windows PowerShell：

```powershell
git clone https://github.com/liuwenjun6666/soil-dom-metal-mechanism.git "$env:USERPROFILE\.codex\skills\soil-dom-metal-mechanism"
```

也可以在仓库页面选择 **Code → Download ZIP**，解压后把完整文件夹放到 `~/.codex/skills/`。重新启动或刷新 Codex 技能列表后，通过 `$soil-dom-metal-mechanism` 调用。

## 调用示例

```text
使用 $soil-dom-metal-mechanism 审查下面的 EEM、FTIR、DOC/DOM 分级和 Cd 吸附数据：
1. 按证据强度排序竞争机制；
2. 指出哪些句子属于过度推断；
3. 给出每个机制的支持、反证、边界与置信度；
4. 设计成本最低、能够区分主要竞争解释的下一组实验。
```

预期输出会先给出当前证据能够支持的有限结论与最大未决替代解释，再提供机制排序表、过度推断审查表、可迁移性判断或实验判别表。建议的判别实验必须能够产生削弱首选假设的结果，而不只是重复证明现有叙事。

## 项目主页

项目主页位于 <https://liuwenjun6666.github.io/soil-dom-metal-mechanism/>，提供功能说明、调用示例、技能文件浏览和整仓下载入口。页面为不依赖外部框架的静态 HTML，可直接由 GitHub Pages 托管。

## License

本项目采用 [MIT License](LICENSE)。
