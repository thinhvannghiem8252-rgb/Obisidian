---
title: Metabolic Competition in the Tumor Microenvironment Is a Driver of Cancer Progression
tags:
- Literature/TumorMetabolism
- tumor-metabolism/immunometabolism
- tumor-metabolism/tme-competition
- tumor-metabolism/aerobic-glycolysis
- immunotherapy/checkpoint-blockade
- cell-signaling/mtor-akt
- literature/cell-2015
authors:
- Chih-Hao Chang
- Jing Qiu
- David O'Sullivan
- Michael D Buck
- Takuro Noguchi
- Jonathan D Curtis
- Qiongyu Chen
- Mariel Gindin
- Matthew M Gubin
- Gerritje J W van der Windt
- Elena Tonc
- Robert D Schreiber
- Edward J Pearce
- Erika L Pearce
journal: Cell
year: 2015
doi: 10.1016/j.cell.2015.08.016
status: 精读完成
related: []
collections:
- 肿瘤代谢/4. 肿瘤微环境（TME）与肿瘤免疫代谢
citekey: chang2015Metabolic
zotero-key: 42SFD4KD
zotero_uri: zotero://select/library/items/42SFD4KD
published: '2015-09-10'
---

# Metabolic Competition in the Tumor Microenvironment Is a Driver of Cancer Progression

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/42SFD4KD)
> - **PDF 附件**：[Chang et al. - 2015 - Metabolic Competition in the Tumor Microenvironment Is a Driver of Cancer Progression.pdf](zotero://open-pdf/library/items/QG44YXAH)
> - **Citekey**：`@chang2015Metabolic`

---

> [!abstract] 一句话核心定位与范式突破
> 本文首次在活体肿瘤模型中确立了**[[营养竞争|Nutrient Competition]]作为独立于抗原缺失与经典免疫抑制之外的癌症进展驱动力**：高糖酵解肿瘤通过掠夺[[肿瘤微环境|Tumor Microenvironment, TME]]中的间质葡萄糖，直接抑制[[肿瘤浸润淋巴细胞|Tumor-Infiltrating Lymphocytes, TILs]]的 [[mTOR|Mechanistic Target of Rapamycin]] 活性、有氧糖酵解能力及 [[干扰素-γ|Interferon-gamma, IFN-γ]] 的翻译；更出人意料地揭示了 ==PD-L1 具有不依赖 T 细胞 PD-1 的肿瘤内在功能==——通过维持 Akt/mTOR 信号在翻译水平上调糖酵解酶以驱动肿瘤耗糖，而临床免疫检查点阻断抗体（αCTLA-4、αPD-1、αPD-L1）可重塑 TME 葡萄糖稳态并恢复 TIL 代谢适应度。

## 1. 文献元数据与科学背景

### 1.1 基本信息与研究团队
- **论文标题**：*Metabolic Competition in the Tumor Microenvironment Is a Driver of Cancer Progression*
- **期刊与卷期**：*Cell*, Vol. 162, Issue 6, pp. 1229–1241（2015 年 8 月 27 日在线发表，2015 年 9 月 10 日正式刊出；DOI: `10.1016/j.cell.2015.08.016`）
- **通讯作者与单位**：Erika L. Pearce（华盛顿大学圣路易斯分校病理与免疫学系 / 德国弗莱堡马克斯·普朗克免疫生物学与表观遗传学研究所），与免疫编辑（Immunoediting）先驱 Robert D. Schreiber 及免疫代谢学者 Edward J. Pearce 合作完成。
- **研究定位**：在 2013 年 *Cell*（Chang et al., 2013）发现[[有氧糖酵解|Aerobic Glycolysis]]通过双功能酶 [[GAPDH|Glyceraldehyde-3-Phosphate Dehydrogenase]] 在转录后水平控制 T 细胞 IFN-γ 翻译的基础上，本研究将这一机制从体外推进至活体实体瘤微环境，回答了“为何抗原性充分且已有激活态 T 细胞浸润的肿瘤仍能实现免疫逃逸”这一肿瘤免疫学核心难题。

### 1.2 科学问题与物理/生理直觉
经典肿瘤免疫学将 T 细胞抗肿瘤失败归因于三类机制：弱免疫原性/抗原缺失、慢性 [[T 细胞受体|T Cell Receptor, TCR]] 刺激诱导的[[T 细胞耗竭|T Cell Exhaustion]]与无能（Anergy），以及调节性 T 细胞（Treg）或髓系抑制细胞（MDSC）的主动抑制。此前已有研究提示肿瘤表达 [[吲哚胺 2,3-双加氧酶|Indoleamine 2,3-Dioxygenase, IDO]] 消耗色氨酸抑制 T 细胞增殖，或分泌乳酸阻断 T 细胞乳酸外排。

然而，多数实体瘤展现出极高的[[瓦博格效应|Warburg Effect]]（有氧糖酵解），而效应性 $\text{CD8}^+$ T 细胞在淋巴器官（营养充沛）完成启动后，必须迁移至血管灌注受限的肿瘤局部执行杀伤功能。⭐ **生理直觉类比**：可将实体瘤间质视为一条**上游供水恒定、下游多户共用的窄口径毛细管网**——高糖酵解肿瘤细胞如同在管网入口处全功率运转的大口径抽水泵，即便下游效应 T 细胞拥有完整的“指令程序”（T-bet 与 *Ifng* mRNA 转录正常），一旦局部间质葡萄糖浓度被抽干至临界阈值以下，T 细胞的糖酵解通量与 mTOR 营养感应器便同步停摆，效应蛋白翻译被迫锁死。

```mermaid
flowchart LR
    A["科学假说: TME 葡萄糖竞争是否独立驱动肿瘤进展?"] --> B["Fig 1: 相关性建立<br/>P 瘤高 ECAR 耗糖 vs R 瘤低 ECAR"]
    B --> C["Fig 2: 剥离抗原差异<br/>EL4-Ova 细胞负荷与体内补糖挽救"]
    C --> D["Fig 3: 遗传因果确立<br/>R 瘤高糖酵解改造 (R-1%/cMyc/PDK1/Glut1/HK2)"]
    D --> E["Fig 4: 治疗机制重释<br/>αCTLA-4 / αPD-1 / αPD-L1 恢复 TME 葡萄糖与 TIL 能量谱"]
    E --> F["Fig 5: 意外机制突破<br/>PD-L1 内在激活 Akt/mTOR 驱动肿瘤糖酵解酶翻译"]
```

---

## 2. 实验模型与核心技术参数（零幻觉精确提取）

为严格剥离“肿瘤抗原性差异”与“肿瘤内源性增殖速率差异”两大混杂变量，作者构建了层层递进的体内外实验体系：

1. **甲基胆蒽（MCA）诱导小鼠肉瘤克隆对（`d42m1` 体系）**：
   - **退行性肉瘤（R 瘤，`d42m1-T2`）**：表达主要排斥性新抗原——突变型 [[血影蛋白-β2|Mutant Spectrin-β2]]；皮下移植至免疫健全 `129S6` 小鼠（Taconic Farms）后约第 12 天起发生依赖 TIL 分泌 IFN-γ 的免疫排斥，至第 20–21 天完全消退。
   - **进行性肉瘤（P 瘤，`d42m1-T3`）**：缺乏突变型 `spectrin-β2` 排斥抗原，在 `129S6` 小鼠体内持续进行性生长。
   - **接种与取材规范**：常规皮下（s.c.）右侧腹接种 $1\text{–}2 \times 10^6$ 个肿瘤细胞（Fig. 1A、3B、3D 为 $1 \times 10^6$；Fig. 3F、5K 为 $2 \times 10^6$）；约第 12 天（d10–d13）剥离肿瘤，切碎后于 $37^\circ\text{C}$ 用 IA 型胶原酶（type IA collagenase）和 DNase I 消化获取 TILs。
2. **抗原特异性 T 细胞与腹腔负荷模型**：
   - **C3 T 细胞**：特异性识别突变型 `spectrin-β2` 的克隆 T 细胞，用于体外 1:5（T 细胞 : 肿瘤细胞）共培养 24 h，随后以 PMA/ionomycin 刺激 5 h（± 20 mM 额外葡萄糖）。
   - **EL4-Ova / OT-I 体系**：于 `C57BL/6` 小鼠（The Jackson Laboratory）腹腔（i.p.）注射 $1 \times 10^6$（低负荷）或 $40 \times 10^6$（高负荷）表达卵清蛋白（Ova）的 `EL4-Ova` 淋巴瘤细胞，同时尾静脉（i.v.）过继转移 $2 \times 10^4$ 个初始 `OT-I Thy1.1+ CD8+` T 细胞，第 7 天收取腹腔渗出细胞（PECs）检测；体内原位捕集 IFN-γ 时，于收获前 5 h 及 2.5 h 腹腔注射布雷菲德菌素 A（BFA）联合葡萄糖或 PBS。
3. **免疫缺陷对照小鼠**：`129S6 RAG-/-` 小鼠（缺乏 B 细胞与 T 细胞），用于检验代谢改造或 αPD-L1 干预是否改变肿瘤固有增殖速率，并验证 αPD-L1 提升 TME 葡萄糖是否独立于适应性免疫。
4. **细胞能量代谢与葡萄糖定量技术**：
   - **Seahorse XF96 细胞外通量分析仪**：细胞接种于含 `25 mM` 葡萄糖的非缓冲 RPMI 1640 培养基中，测定基础[[细胞外酸化率|Extracellular Acidification Rate, ECAR]]（有氧糖酵解指标）与[[耗氧率|Oxygen Consumption Rate, OCR]]（[[氧化磷酸化|Oxidative Phosphorylation, OXPHOS]] 指标）；加入 `1 μM` 寡霉素（oligomycin）阻断线粒体 ATP 合酶后测定最大糖酵解能力（maximum glycolytic capacity）。
   - **间质葡萄糖测定**：使用 Eton Bioscience 葡萄糖检测试剂盒；离体肿瘤称重后于固定体积 PBS 中剪碎提取上清，按肿瘤重量与上清体积校正为 $\mu\text{M/g}$，并以 R 瘤组均值归一化。
   - **活体单细胞葡萄糖摄取示踪**：尾静脉注射荧光葡萄糖类似物 [[2-NBDG|2-(N-(7-Nitrobenz-2-oxa-1,3-diazol-4-yl)Amino)-2-Deoxyglucose]]，15 min 后收获肿瘤流式检测 TIL 与肿瘤细胞的平均荧光强度（MFI）。
5. **体内免疫检查点阻断与病毒转导参数**：
   - **抗体给药**：荷瘤 `129S6` 小鼠于移植后第 3、6、9 天腹腔注射 `200 μg` `αCTLA-4`（克隆 `9H10`）、`αPD-1`（克隆 `RMP1-14`）、`αPD-L1`（克隆 `10F.9G2`）或同型对照抗体；`RAG-/-` 小鼠（接种 $2 \times 10^6$ R-PD-L1 肿瘤）于第 2、5、8、11 天给予 `αPD-L1`，第 12 天取材。
   - **逆转录病毒转导**：含 `8 μg/ml Polybrene` 与 `20 mM HEPES` 培养基转导 5 h 后过夜二次转导，按 GFP 报告基因流式分选。`shRNA` 靶向 `Cd274`（`PD-L1 hp`），对照为靶向荧光素酶的 `Ctrl hp`。

> [!info] 原文主文未报告参数清单（严格边界声明）
> 实验小鼠具体周龄与性别、2-NBDG 静脉注射精确剂量、EL4-Ova 体内补糖及 BFA 腹腔注射精确剂量、以及体外 Western blot/共聚焦实验中 `αPD-L1` 与 IFN-γ 预处理的精确工作浓度与时长，在正文及主文 *Experimental Procedures* 中**原文未报告**（部分细则索引至在线 *Supplemental Experimental Procedures*），本笔记不作任何臆测填充。

---

## 3. 核心机制拆解与逐图深度精讲

### 3.1 肿瘤介导的葡萄糖限制重塑 TIL 代谢与效应功能（Figure 1）

![chang2015_fig1](../attachments/Zotero/chang2015Metabolic/chang2015_fig1.webp)

**逐 Panel 深度解析**：
- **Panel A（生长动力学）**：$1 \times 10^6$ R 瘤与 P 瘤皮下移植后前 10 天生长曲线高度重合（直径约 6 mm），第 12 天成为免疫排斥的分水岭——R 瘤逐步消退至近 0 mm，P 瘤则持续扩增至 > 10 mm。
- **Panel B–C（体外共培养与外源补糖挽救）**：直觉上，携带 `spectrin-β2` 抗原的 R 瘤应刺激 C3 T 细胞产生更多 IFN-γ；但实验结果恰恰相反——单独培养的 C3 T 细胞 IFN-γ 产量最高（31%，MFI = 1505），与 R 瘤（1:5）共培养降至 10%（MFI = 605），与 P 瘤（1:5）共培养暴跌至 3%（MFI = 361）。关键在于共培养上清残余葡萄糖浓度（Panel C）呈严格正相关：单独 T 细胞组约 $9500\ \mu\text{M}$，CD8:R 组降至约 $4200\ \mu\text{M}$（$p = 0.0087$），CD8:P 组仅剩约 $1700\ \mu\text{M}$（$p = 0.0011$）。在再刺激阶段额外补充 `20 mM` 葡萄糖后，三组 IFN-γ 均大幅跃升（CD8:P 从 3% 恢复至 44%，MFI 从 361 升至 1296），证实葡萄糖匮乏直接扼杀效应细胞因子产生。
- **Panel D（糖酵解与增殖解耦联）**：⭐ P 瘤基础 ECAR 显著高于 R 瘤（约 41 vs 30 mpH/min，$p = 0.001$），但 CellTrace Violet（CTV）稀释实验显示二者第 3 天体外增殖速率完全一致。这打破了“高糖酵解必然等价于更快增殖”的惯性认知，暗示高耗糖表型在体内具有独立于细胞周期的生态位竞争价值。
- **Panel E–F（活体 TIL 表型与 mTOR 营养感应）**：第 12 天分离的 R-TIL 与 P-TIL 均呈高度激活表型（$\text{CD44}^{\text{hi}}\text{CD62L}^{\text{lo}}$）且高表达关键转录因子 [[T-bet|T-box Transcription Factor TBX21]]，说明 ==P-TIL 在转录层面完全具备合成 IFN-γ 的潜能==；但 P-TIL 高表达 PD-1（$\text{PD-1}^{\text{hi}}$），且其营养感应中枢 mTORC1 下游磷酸化水平（`p4E-BP1`、`pS6K`）显著低于 R-TIL，直接反映出活体营养剥夺状态。
- **Panel G–H（肿瘤—TIL 代谢镜像倒置）**：离体 Seahorse 检测揭示了极具冲击力的**代谢镜像关系**——P 瘤细胞 ECAR 显著高于 R 瘤（约 14 vs 8.5 mpH/min，$p = 0.001$），OCR/ECAR 比值更低（约 23 vs 39）；而浸润其中的 P-TIL 却呈现完全相反的趋势，ECAR 大幅低于 R-TIL（约 5.5 vs 13.5 mpH/min，$p = 0.001$），OCR/ECAR 比值升高（约 2.7 vs 2.1，$p = 0.003$），且在 `1 μM` 寡霉素阻断线粒体呼吸后丧失代偿性糖酵解储备（Panel H，最大糖酵解能力约 1.8 vs 4.0 mpH/min）。
- **Panel I–K（体内间质缺糖、2-NBDG 摄取受限与功能缺陷）**：P-TIL 离体再刺激后 IFN-γ 阳性率（25% vs 41%）与 MFI（3600 vs 5000）均显著下降（Panel I）；P 瘤胞外间质葡萄糖浓度显著低于 R 瘤（约 $210$ vs $330\ \mu\text{M/g}$，$p = 0.0005$，Panel J）；静脉注射 `2-NBDG` 后，P-TIL 活体摄取的荧光葡萄糖显著少于 R-TIL（MFI 约 730 vs 960，$p = 0.0147$，Panel K）。

![chang2015_illust1_glucose_competition](../attachments/Zotero/chang2015Metabolic/chang2015_illust1_glucose_competition.webp)

> [!tip] 原理插图导读：R 瘤 vs P 瘤微环境葡萄糖竞争全景
> 本图将 Figure 1 的离体与活体证据整合为空间竞争模型。左侧 R 瘤处于低糖酵解状态，间质保留较高葡萄糖池（$\sim 330\ \mu\text{M/g}$），支持 $\text{CD8}^+$ TIL 通过 GLUT1 充分摄糖、激活 mTORC1（pS6K/p4E-BP1）并高效分泌 IFN-γ 实现肿瘤清除；右侧 P 瘤高表达 GLUT1/HK2/PD-L1，以高 ECAR 掠夺葡萄糖（$\sim 210\ \mu\text{M/g}$），使高表达 PD-1 的 TIL 陷入“葡萄糖饥饿—mTOR 受抑—糖酵解失能—IFN-γ 翻译受阻”的级联低反应状态。

#### 关键生化计量与动力学框架

在实体瘤缺氧或常氧高糖酵解微环境中，肿瘤细胞与效应 T 细胞共同依赖同一条有氧糖酵解产能与生物合成通道：

$$\text{Glucose} + 2\,\text{ADP} + 2\,\text{P}_i \longrightarrow 2\,\text{Lactate}^- + 2\,\text{H}^+ + 2\,\text{ATP} + 2\,\text{H}_2\text{O}$$

其中，每个葡萄糖分子经糖酵解净产 2 分子 $\text{ATP}$ 并向胞外释放 2 分子 $\text{H}^+$（正是 Seahorse ECAR 测定的酸度来源）。从酶动力学与转运竞争角度看，若肿瘤细胞与 TIL 共享局部间质葡萄糖浓度 $[G]_{\text{TME}}$，TIL 的跨膜葡萄糖摄取速率 $v_{\text{TIL}}$ 服从米氏动力学 `[背景补充]`：

$$v_{\text{TIL}} = \frac{V_{\max,\text{TIL}} \cdot [G]_{\text{TME}}}{K_{m,\text{GLUT1}} + [G]_{\text{TME}}}$$

当高糖酵解肿瘤通过上调转运体（GLUT1）与限速酶（HK2）制造巨大的“代谢汇（Metabolic Sink）”，将 $[G]_{\text{TME}}$ 压低至接近甚至低于 GLUT1 的半饱和常数 $K_m$（约 $1\text{–}2\ \text{mM}$ `[背景补充]`）时，$v_{\text{TIL}}$ 急剧跌入线性敏感区，导致胞内糖酵解中间产物——尤其是 3-磷酸甘油醛（G3P）——供给不足。

在效应 T 细胞内，GAPDH 催化糖酵解第六步可逆反应：

$$\text{G3P} + \text{NAD}^+ + \text{P}_i \xrightleftharpoons{\text{GAPDH}} 1,3\text{-BPG} + \text{NADH} + \text{H}^+$$

当糖酵解高速运转时，GAPDH 被牢牢锚定在催化底物 G3P 的代谢岗位上；一旦葡萄糖匮乏导致 G3P 通量中断，游离的 GAPDH 便发挥其非经典 RNA 结合蛋白功能，直接结合 *Ifng* mRNA 的 3'-UTR 区域（富含 AU 元件 `[背景补充]`），阻断核糖体对 *Ifng* mRNA 的翻译（Chang et al., 2013）。这完美解释了为何 P-TIL 虽然高表达 T-bet 且转录机器完好，却无法分泌足量 IFN-γ。

![chang2015_illust2_gapdh_ifng_switch](../attachments/Zotero/chang2015Metabolic/chang2015_illust2_gapdh_ifng_switch.webp)

> [!tip] 原理插图导读：GAPDH 双功能分子开关与时间窗口效应
> 本图精细拆解了 $\text{CD8}^+$ TIL 胞内“代谢通量—细胞因子翻译”的直接偶联。左侧葡萄糖充沛时，GAPDH 专注于催化 $\text{G3P} \rightarrow 1,3\text{-BPG}$，同时 mTORC1 磷酸化 4E-BP1/S6K 启动翻译，*Ifng* mRNA 高效表达；右侧葡萄糖枯竭时，尽管细胞核内 T-bet 驱动的 *Ifng* 转录完好，但下游 mTORC1 受抑且游离 GAPDH 结合 *Ifng* mRNA 3'-UTR 锁死翻译。底部特别标注了原文 *Discussion* 强调的**时间窗口效应**：短期缺糖可通过补糖迅速逆转，但长期营养剥夺将引发 TIL 不可逆的持久性功能障碍。

---

### 3.2 高抗原性背景下的活体葡萄糖竞争验证（Figure 2）

![chang2015_fig2](../attachments/Zotero/chang2015Metabolic/chang2015_fig2.webp)

由于 R 瘤与 P 瘤存在 `spectrin-β2` 抗原性差异，Figure 2 采用单一明确抗原体系（`EL4-Ova` + `OT-I`）控制抗原变量，仅通过扩大肿瘤细胞数量（$1 \times 10^6$ vs $40 \times 10^6$）制造高强度活体营养竞争：
- **Panel A（实验设计）**：向 `C57BL/6` 小鼠腹腔接种 $1 \times 10^6$ 或 $40 \times 10^6$ `EL4-Ova` 细胞，同时尾静脉过继 $2 \times 10^4$ 初始 `OT-I Thy1.1+` T 细胞，第 7 天收取腹腔渗出细胞分析。
- **Panel B（mTOR 信号受抑）**：高负荷组（$40 \times 10^6$）中，尽管肿瘤抗原总量高出 40 倍，浸润的供体 OT-I T 细胞 `p4E-BP1`（$p = 0.001$）、`pS6K`（$p = 0.0085$）与 `pS6`（$p = 0.001$）磷酸化水平却均显著下降至低负荷组的约 35%–55%。
- **Panel C（抗原特异性与宿主 T 细胞功能同步受损）**：高负荷组不仅供体 OT-I T 细胞 IFN-γ MFI 下降（12386 vs 15675），连同浸润腹腔的宿主内源性 $\text{CD8}^+$ T 细胞（20%, MFI = 4012 vs 32%, MFI = 11153）与 $\text{CD4}^+$ T 细胞（4%, MFI = 3459 vs 19%, MFI = 10729）的 IFN-γ 产量均遭受严重压制。这与经典免疫学中“游离抗原浓度越高、T 细胞 IFN-γ 产出越强”的规律形成鲜明对照。
- **Panel D（体内瞬时补糖直接挽救原位 IFN-γ）**：在高负荷组第 7 天收获前 5 h 与 2.5 h 腹腔注射葡萄糖联合 BFA 阻断分泌，结果活体原位 OT-I T 细胞的 IFN-γ 阳性率（2.6% vs 0.3%）与相对 MFI（1169 vs 812，总体提升约 1.35 倍，$p = 0.0142$）均获显著挽救。这在活体层面直接证明：**即便抗原过剩，葡萄糖浓度仍是限制效应 T 细胞功能的直接瓶颈**。

---

### 3.3 增强强抗原性肿瘤糖酵解足以逆转免疫排斥（Figure 3）

![chang2015_fig3](../attachments/Zotero/chang2015Metabolic/chang2015_fig3.webp)

为在**完全相同的细胞数与完全相同的强排斥抗原（`spectrin-β2`）**条件下确立“高糖酵解 $\rightarrow$ 免疫逃逸”的充分因果关系，作者采取了代谢适应筛选与精准单基因过表达双路径策略：
- **Panel A–D（高糖低血清筛选 `R-1%` 亚群）**：将 R 瘤置于 `50 mM` 葡萄糖 / `1% FCS` 培养基驯化 > 3 周获得 `R-1%`，放回常规培养基（`11 mM` 葡萄糖 / `10% FCS`）后，其 ECAR（约 22 vs 12 mpH/min）与 `2-NBDG` 摄取显著高于原始 R 瘤（Panel A）。移植至 `129S6` 小鼠后，第 20 天 13/13 只原始 R 瘤全部消退，而 `R-1%` 组 14 只小鼠中多达 10 只出现完全进展或消退延迟，仅 4/14 消退（Panel B）。RT-PCR/凝胶电泳证实进展的离体 `R-1%` 肿瘤完整保留了突变型 `spectrin-β2`（Panel C）；且在缺乏 T/B 细胞的 `RAG-/-` 小鼠体内（Panel D）及体外培养（Fig. S2C）中，`R-1%` 与原始 R 瘤生长速率完全一致，彻底排除了“抗原丢失”或“肿瘤固有增殖加快”的假说。
- **Panel E–H（单基因强制提升糖酵解的因果闭环）**：作者利用逆转录病毒分别在 R 瘤中过表达糖酵解转录因子 `c-Myc`、丙酮酸脱氢酶激酶 1（`PDK1`，抑制丙酮酸进入线粒体 TCA 循环而强迫转向糖酵解）、葡萄糖转运体 `Glut1` 及糖酵解第一步限速酶己糖激酶 2（`HK2`）。所有过表达株 ECAR 均显著高于空载对照 `R-EV Ctrl`（Panel E；注：`R-EV Ctrl` 本身因病毒转导 ECAR 略高于未转导 R 瘤，故第 21 天偶有 12% 逃逸）。移植 $2 \times 10^6$ 细胞后第 21 天直径 $\ge 5\text{ mm}$ 的肿瘤进展比例发生戏剧性跃升（Panel F）：`R-EV Ctrl` 仅 5/41（12%），而 `R-cMyc` 达 22/30（73%）、`R-HK2` 达 10/15（67%）、`R-PDK1` 达 16/25（64%）、`R-Glut1` 达 6/15（40%）。所有改造株均完整保留突变型 `spectrin-β2`（Panel G），在体外营养充沛时可被 C3 T 细胞高效杀伤（Fig. S2E–F），且在 `RAG-/-` 小鼠中生长速率相近（Fig. S2H）。最关键的体内机制验证见 Panel H：注射 `2-NBDG` 后，高糖酵解改造瘤中 **TIL 与肿瘤细胞的葡萄糖摄取比值（TILs-to-tumor 2-NBDG MFI Ratio）** 显著低于 `R-EV Ctrl`（`R-cMyc` $p = 0.009$，`R-Glut1` $p = 0.0065$，`R-HK2` $p = 0.0066$），证明单基因驱动肿瘤耗糖即可在活体中“饿死”浸润的抗原特异性 TIL。

| 实验操纵组 | 操纵策略与靶点机制 | 体外 ECAR（较对照） | 突变型 `spectrin-β2` | `RAG-/-` 体内生长 | 免疫健全小鼠 d21 进展率（$\ge 5\text{ mm}$） | 活体 TIL/肿瘤 `2-NBDG` 比值 |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **R（未转导）** | 原始退行性肉瘤基线 | 低（基线） | 保留（+） | 正常进行性生长 | 0/13（0%，d20 全消退） | 高（基线） |
| **R-1%** | 50 mM Glc / 1% FCS 驯化 > 3 周 | 显著升高（介于 R 与 P 间） | 保留（+） | 与 R 瘤无差异 | 10/14 进展或延迟消退（d20） | 原文未单独报告比值 |
| **R-EV Ctrl** | 空载逆转录病毒转导对照 | 略高于未转导 R 瘤 | 保留（+） | 基线对照 | 5/41（12%） | 1.0（归一化基准） |
| **R-cMyc** | 过表达 `c-Myc`（广谱糖酵解转录程序） | 显著升高（$p=0.0012$） | 保留（+） | 与对照相近 | **22/30（73%）** | 显著下降（$p=0.009$） |
| **R-HK2** | 过表达 `HK2`（糖酵解第一步磷酸化捕获） | 显著升高（$p=0.0196$） | 保留（+） | 与对照相近 | **10/15（67%）** | 显著下降（$p=0.0066$） |
| **R-PDK1** | 过表达 `PDK1`（阻断 PDH 分流至乳酸） | 显著升高（$p=0.0091$） | 保留（+） | 与对照相近 | **16/25（64%）** | 呈下降趋势（离散度大） |
| **R-Glut1** | 过表达 `Glut1`（跨膜葡萄糖转运体） | 显著升高（$p=0.0026$） | 保留（+） | 与对照相近 | **6/15（40%）** | 显著下降（$p=0.0065$） |

---

### 3.4 免疫检查点阻断重塑 TME 葡萄糖浓度与 TIL 能量谱（Figure 4）

![chang2015_fig4](../attachments/Zotero/chang2015Metabolic/chang2015_fig4.webp)

临床常用的 [[免疫检查点阻断|Immune Checkpoint Blockade, ICB]] 抗体（αCTLA-4、αPD-1、αPD-L1）能诱导 P 瘤完全消退。作者检验了其是否通过改变 TME 代谢平衡起效：
- **Panel A–B（体内给药方案与肿瘤消退）**：移植后第 3、6、9 天腹腔注射 `200 μg` `αCTLA-4`、`αPD-1` 或 `αPD-L1`，三者均成功诱导 P 瘤完全消退（曲线与 R-Iso 重合），而同型对照 `P-Iso` 持续进展。
- **Panel C（TME 间质葡萄糖全面回升）**：第 12 天检测显示，三种抗体处理均使 P 瘤胞外葡萄糖浓度由约 $170\ \mu\text{M/g}$（P-Iso）显著跃升至接近甚至超越 R-Iso（$\sim 300\ \mu\text{M/g}$）的水平，其中 `αPD-L1` 组提升最为显著（约 $470\ \mu\text{M/g}$，$p = 0.001$），`αCTLA-4`（$p = 0.0208$）与 `αPD-1`（$p = 0.0024$）亦均显著升高。
- **Panel D–F（TIL 糖酵解、mTOR 信号与 IFN-γ 同步复苏）**：与间质葡萄糖恢复严格平行，三种抗体处理组的 P-TIL 离体 ECAR 均大幅跃升（$p < 0.001$，Panel D），mTORC1 下游 `p4E-BP1`、`pS6K` 与 `pS6` 磷酸化水平显著恢复（Panel E），再刺激后 IFN-γ 产量全面逆转（Panel F：P-Iso 25%/MFI 3601 $\rightarrow$ `αCTLA-4` 45%/MFI 5403、`αPD-1` 34%/MFI 4184、`αPD-L1` 40%/MFI 4734）。
- **Panel G（OCR vs ECAR 能量谱的差异化特征）**：⭐ 这是极易被忽略的精细发现！将 TIL 的 OCR 与 ECAR 绘制于二维代谢适应度平面可见：`P-Iso` 滞留于双低代谢枯竭象限（ECAR $\sim 3.7$，OCR $\sim 10$）；`αCTLA-4` 与 `αPD-1` 同步大幅拉升了 TIL 的 ECAR 与 OCR，将其推升至比肩甚至超越 `R-Iso` 的高代谢适应度区（`P-αPD-1` OCR 达 $\sim 36$，ECAR 达 $\sim 13$）；而 `αPD-L1` 则呈现出独特轨迹——**主要促进 TIL 的有氧糖酵解（ECAR 显著右移），对 OCR 提升幅度较小**。此外，`αPD-L1` 还上调了 P-TIL 中的[[谷氨酸脱氢酶 1|Glutamate Dehydrogenase 1, Glud1]]（Fig. S3A），提示检查点阻断亦增强了 TIL 对谷氨酰胺/氨基酸等非糖底物的竞争与回补能力。

| 治疗方案（克隆号与剂量） | TME 胞外葡萄糖恢复 | P-TIL ECAR（糖酵解） | P-TIL OCR（氧化磷酸化） | P-TIL IFN-γ 阳性率 / MFI | 核心代谢重塑机制 |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **P-Iso（同型对照）** | 低（$\sim 170\ \mu\text{M/g}$） | 低（$\sim 4\ \text{mpH/min}$） | 低（$\sim 10\ \text{pmoles/min}$） | 25% / 3601 | 肿瘤高耗糖 + 检查点抑制，TIL 双低枯竭 |
| **P-αCTLA-4（9H10, 200 μg）** | 显著回升（$p=0.0208$） | 显著提升（$\sim 8.5$） | 显著提升（$\sim 22$） | **45% / 5403** | 释放 CD28 共刺激信号促进 T 细胞摄糖 + 清除肿瘤内 Treg（*Discussion* 引述 Simpson et al., 2013） |
| **P-αPD-1（RMP1-14, 200 μg）** | 显著回升（$p=0.0024$） | **最高提升（$\sim 13$）** | **最高提升（$\sim 36$）** | 34% / 4184 | 解除 PD-1 对 T 细胞糖酵解与线粒体代谢的直接抑制，综合代谢适应度跃居首位 |
| **P-αPD-L1（10F.9G2, 200 μg）** | **最高回升（$p=0.001$）** | 显著提升（$\sim 9$） | 轻度提升（$\sim 15$） | 40% / 4734 | 阻断 PD-1/PD-L1 + **直接内化肿瘤 PD-L1 抑制肿瘤糖酵解** + 上调 TIL Glud1 |

![chang2015_illust4_icb_metabolic_remodeling](../attachments/Zotero/chang2015Metabolic/chang2015_illust4_icb_metabolic_remodeling.webp)

> [!tip] 原理插图导读：免疫检查点阻断重塑 TME 代谢生态位与 TIL 能量谱
> 本图对照了三种临床主流检查点抗体的差异化代谢重塑路径与 Figure 4G 的二维能量谱轨迹。需特别辨析细节：图中 `αCTLA-4` 清除肿瘤内 Treg 主要解除免疫抑制（原文 *Discussion* 指出 Treg 与 M2 巨噬细胞偏好脂肪酸氧化 FAO 而非有氧糖酵解，因此可在低糖 TME 中存活），而 `αPD-1` 赋予 TIL 最强的双维代谢跃升（ECAR 与 OCR 同步最大化），`αPD-L1` 则因直接压低肿瘤耗糖而使 TME 间质葡萄糖增幅最显著。

---

### 3.5 颠覆性发现：PD-L1 直接通过 Akt/mTOR 驱动肿瘤糖酵解（Figure 5）

![chang2015_fig5](../attachments/Zotero/chang2015Metabolic/chang2015_fig5.webp)

此前普遍认为抗检查点抗体提升 TME 葡萄糖仅仅是“T 细胞杀伤肿瘤 $\rightarrow$ 肿瘤细胞变少 $\rightarrow$ 总耗糖下降”的间接结果。然而作者敏锐地提出反问：**在完全没有 T 细胞和 PD-1 的环境中，肿瘤表面的 PD-L1 本身是否直接调控肿瘤代谢？** Figure 5 给出了令人震撼的肯定回答：
- **Panel A–B（体外无 T 细胞体系直接降糖酵解）**：在不含任何 T 细胞的体外纯培养体系中，用 `αPD-L1` 处理 IFN-γ 预处理的 P 瘤细胞，其 ECAR 暴跌至与 R 瘤相当甚至更低（$p = 0.0001$，Panel A），`2-NBDG` 摄取亦呈下降趋势（Panel B）；而抗 MHC-I 抗体作为膜表面蛋白结合对照则毫无影响（Fig. S4A）。该效应在 `B16` 黑色素瘤、`MC38` 结肠癌、`L cells` 及其他 `d42m1` 进行性克隆中呈现不同程度的普适性（Fig. S4B）。
- **Panel C–D（Akt/mTOR 信号下调与糖酵解酶翻译水平抑制）**：`αPD-L1` 处理显著降低 P 瘤细胞的 `pS6K`、`pS6`、`p4E-BP1`（Panel C）以及上游 `pAkt` 水平，并同步下调 `PGK1`（磷酸甘油酸激酶 1）、`LDHa`（乳酸脱氢酶 A）与 `TPI`（磷酸丙糖异构酶）的**蛋白表达**（Panel D）。⭐ 决定性证据在于 Fig. S4E：**这些糖酵解基因的 mRNA 转录本水平在处理前后毫无变化**，证明 PD-L1 经由 Akt/mTORC1 轴在**翻译水平**（而非转录水平）维持糖酵解酶蛋白丰度。
- **Panel E（抗 PD-L1 抗体诱导受体快速内化）**：共聚焦显微镜配合酸洗（acid wash，剥离膜表面抗体）实验证明：`αPD-L1` 在冰上结合于膜表面（0 min，红/黄荧光位于膜缘，酸洗后消失）；移至 $37^\circ\text{C}$ 孵育仅 `30 min`，`αPD-L1`/PD-L1 复合物便大量内化至胞内（酸洗后透膜染色呈清晰胞内黄色点状信号）。膜表面 PD-L1 的移除直接中止了其维持 Akt/mTOR 激活的信号能力。
- **Panel F–J（遗传敲低与过表达双向验证）**：用靶向 `Cd274` 的 shRNA（`PD-L1 hp`）敲低 P 瘤 PD-L1 后，完美复现了抗体的全部表型——ECAR 显著下降（$p < 0.0001$，Panel F）、pS6K/pS6/p4E-BP1 与 pAkt 减弱、PGK1/LDHa/TPI 蛋白减少（Panel G–H）；同时，天然 P 瘤表面 PD-L1 表达显著高于 R 瘤（Panel I）。值得注意的是，敲低 PD-L1 既不改变体外增殖（Fig. S4H），也不影响 `RAG-/-` 体内生长（Fig. S4I），再次印证糖酵解与细胞增殖可解耦联。反向验证中，利用逆转录病毒在 R 瘤中构建 PD-L1 高表达株（`PD-L1 Hi`）与低表达株（`PD-L1 Lo`），前者 ECAR 高出近 3 倍（约 33 vs 11 mpH/min，Panel J）。
- **Panel K（`RAG-/-` 无 T 细胞小鼠活体验证）**：向缺乏 T/B 细胞的 `RAG-/-` 小鼠移植 $2 \times 10^6$ R-PD-L1 肿瘤并给予 `αPD-L1`（d2、5、8、11），第 12 天肿瘤胞外间质葡萄糖浓度仍显著升高（约 $670$ vs $410\ \mu\text{M/g}$，$p = 0.0319$），而肿瘤体积仅轻微减小。这一“一锤定音”的实验彻底证明：**抗 PD-L1 抗体可完全不依赖 T 细胞杀伤，直接通过阻断肿瘤内在 PD-L1/Akt/mTOR 轴减少肿瘤耗糖，从而主动为微环境“蓄水增糖”**。

![chang2015_illust3_pdl1_intrinsic_glycolysis](../attachments/Zotero/chang2015Metabolic/chang2015_illust3_pdl1_intrinsic_glycolysis.webp)

> [!tip] 原理插图导读：PD-L1 的双向免疫抑制与抗体诱导内化解耦联
> 本图直观揭示了 Chang et al. (2015) 对 PD-L1 生物学功能的范式重写。左侧展示 PD-L1 在肿瘤细胞膜上同时扮演“外在免疫刹车”（结合 TIL PD-1）与“内在糖酵解引擎”（依托保守 30 aa 胞内尾或膜微区复合体维持 pAkt/mTORC1，在翻译水平上调 PGK1/LDHa/TPI）的双重角色；右侧展示 `αPD-L1` 结合后在 $37^\circ\text{C}$ 30 min 内诱导受体快速内化，直接切断 Akt/mTOR 信号并减少肿瘤耗糖，进而在无 T 细胞的 `RAG-/-` 小鼠中独立抬升 TME 间质葡萄糖。

```mermaid
flowchart TD
    S1["肿瘤膜表面 PD-L1 (含保守 30 aa 胞内尾)"] --> P1["外在途径: 结合 TIL 表面 PD-1"]
    S1 --> P2["内在途径: 维持肿瘤 pAkt / mTORC1 活性"]
    P1 --> E1["抑制 TCR/CD28 信号与 T 细胞糖酵解"]
    P2 --> E2["翻译水平上调 PGK1 / LDHa / TPI (mRNA 不变)"]
    E2 --> E3["驱动肿瘤高有氧糖酵解 (ECAR↑) 与耗糖"]
    E3 --> E4["TME 间质葡萄糖枯竭"]
    E4 --> E5["TIL mTORC1 受抑 + 游离 GAPDH 结合 Ifng 3'-UTR"]
    E1 --> E6["CD8+ TIL IFN-γ 锐减与低反应性"]
    E5 --> E6
    AB["αPD-L1 抗体干预"] -->|"37°C, 30 min 快速内化"| S1
    AB -->|"双重解耦联: 阻断 PD-1 + 降低肿瘤耗糖"| R1["TME 间质葡萄糖恢复 (RAG-/- 独立验证)"]
    R1 --> R2["TIL ECAR 与 IFN-γ 翻译复苏 → 肿瘤消退"]
```

---

## 4. 深入讨论：免疫生态位筛选、可逆窗口与临床转化意义

### 4.1 代谢生态位如何筛选 TME 免疫细胞谱系
作者在 *Discussion* 中提出了一个极具统一性的生态学解释：为何进行性肿瘤（P 瘤）中富含 [[调节性 T 细胞|Regulatory T Cells, Tregs]] 与 [[M2 型巨噬细胞|M2 Macrophages]]，而退行性肿瘤（R 瘤）中富含效应 T 细胞与 [[M1 型巨噬细胞|M1 Macrophages]]（Fig. S1D–F）？
- **代谢分工决定存活优势**：效应 $\text{CD8}^+$ T 细胞与促炎 M1 巨噬细胞高度依赖有氧糖酵解执行杀伤与炎症功能，因此在高糖酵解 P 瘤制造的“葡萄糖荒漠”中功能瘫痪；相反，免疫抑制性的 Treg 与 M2 巨噬细胞不依赖有氧糖酵解，而是主要依赖[[脂肪酸氧化|Fatty Acid Oxidation, FAO]]维持能量稳态，从而在低糖 TME 中获得显著的生态位竞争优势。

### 4.2 营养剥夺的时间窗口与临床联合策略启示

```mermaid
flowchart LR
    T0["淋巴器官启动的效应 CD8+ TIL<br/>(营养充沛, GLUT1↑, 代谢完好)"] --> T1["浸润高糖酵解 P 瘤 TME<br/>(面临间质葡萄糖枯竭)"]
    T1 --> W1["早期/短期葡萄糖剥夺<br/>(GAPDH 结合 Ifng 3'-UTR, mTOR↓)"]
    W1 -->|"及时干预: ICB 或补糖"| REV["可逆复苏: GAPDH 回归糖酵解<br/>IFN-γ 翻译迅速恢复"]
    W1 -->|"持续长期营养剥夺"| W2["晚期/长期耗竭态<br/>(GLUT1 维持丧失, 代谢重编程固化)"]
    W2 -->|"单纯补糖无效"| IRR["相对不可逆功能障碍<br/>(肿瘤仍优先掠夺外源葡萄糖)"]
```

> [!warning] 临床转化的两大关键警示（直击原文 Discussion 精髓）
> 1. **单纯外源补糖不可行**：若未预先打破肿瘤的代谢掠夺优势，直接提高肿瘤局部葡萄糖供给只会被高表达 GLUT1/HK2 的肿瘤细胞优先截流，且长期饥饿的 TIL 可能已丧失表面 GLUT1 维持能力而无法响应。
> 2. **肿瘤糖酵解速率可作为 ICB 疗效预测标志物**：本文机制预示，**高糖酵解肿瘤**（严重消耗微环境葡萄糖者）从检查点阻断（尤其是抗 PD-L1）的代谢重塑中获益最显著；而高度依赖 OXPHOS 且底物多样化的低糖酵解肿瘤，因原本未造成局部葡萄糖枯竭，可能对单一检查点阻断响应不佳。未来最优策略在于**联合压制肿瘤糖酵解代谢与增强新浸润 TIL 的营养竞争能力**（例如 αCTLA-4 清除 Treg 联合 αPD-1 重振 TIL 代谢适应度）。

### 4.3 机制悬念与后续学术演进 `[背景补充]`
- **PD-L1 如何向下游偶联 Akt/mTOR？**：作者指出 PD-L1 高度保守的 `30 aa` 胞内尾虽缺乏经典激酶结构域，但可能通过翻译后修饰招募接头蛋白，或作为膜微区（membrane microdomain）支架稳定邻近信号复合体；一旦内化脱离质膜，该信号平台即瓦解。
- **领域后续反思与范式对话**：`[背景补充]` 2021 年 Reinfeld et al. (*Nature*) 利用 $^{18}\text{F}$-FDG PET 与磁珠分选发现，在多种实体瘤微环境中，髓系细胞（尤其是肿瘤相关巨噬细胞 TAM）的单细胞葡萄糖摄取能力甚至高于肿瘤细胞，且 TME 间质葡萄糖并非在所有瘤种中均绝对耗竭，而是受细胞固有 mTORC1 代谢程序分配；这与 Chang et al. (2015) 共同构成了“外在资源竞争 vs 内在营养分配”的双维免疫代谢图景。

---

## 5. 高阶学术自测题（检验深度理解）

### 问题 1：如何从实验设计上严格排除“高糖酵解肿瘤只是因为长得更快或丢失了抗原才逃逸”？

> [!success]- 答案与深度解析
> 作者在 Figure 1 与 Figure 3 中构建了四重严密对照，彻底切断了这两个混杂假说：
> 1. **增殖解耦联验证**：体外 CTV 稀释实验（Fig. 1D、S2C、S2G）及缺乏 T/B 细胞的 `RAG-/-` 免疫缺陷小鼠体内移植实验（Fig. 3D、S2H、S4I）均证明，P 瘤与 R 瘤、`R-1%` 与 R 瘤、各糖酵解基因过表达株（`R-cMyc`/`PDK1`/`Glut1`/`HK2`）与 `R-EV Ctrl`、以及 `PD-L1 hp` 与 `Ctrl hp` 的固有增殖速率均无实质差异。
> 2. **排斥抗原完整性验证**：凝胶电泳证实逃逸的离体 `R-1%` 肿瘤及所有糖酵解基因过表达株均完整保留突变型 `spectrin-β2`（Fig. 3C、3G）。
> 3. **体外杀伤敏感性验证**：在营养充沛的体外条件下，抗原特异性 C3 T 细胞对 `R-1%` 及各糖酵解改造株的杀伤效率与原始 R 瘤完全一致（Fig. S2E–F），证明其免疫原性未受损。
> 4. **活体葡萄糖分配直接示踪**：`2-NBDG` 体内示踪证实改造株显著压低了 TIL 与肿瘤细胞的葡萄糖摄取比值（Fig. 3H）。

### 问题 2：为何 P-TIL 高表达 T-bet（具备完整转录能力），却在离体再刺激时 IFN-γ 产出大幅下降？这一机制与 mTORC1、GAPDH 如何协同？

> [!success]- 答案与深度解析
> 这体现了效应 T 细胞调控的**转录—翻译解耦联**：
> - `T-bet` 保证 *Ifng* 基因在细胞核内正常转录为 mRNA；但 IFN-γ 蛋白的实际合成高度依赖翻译后/翻译期代谢许可。
> - 在葡萄糖匮乏的 P 瘤微环境中，双路抑制同时发生：① 营养感应器 **mTORC1** 活性下降（`p4E-BP1`、`pS6K` 降低），直接削弱 5'-Cap 依赖性翻译起始与核糖体生物合成；② 糖酵解通量骤降使底物 G3P 枯竭，双功能酶 **GAPDH** 脱离糖酵解催化岗位，转而结合 *Ifng* mRNA 的 **3'-UTR**，直接阻断核糖体翻译延伸。因此，即便转录完好，IFN-γ 蛋白产出仍被锁死。

### 问题 3：如何证明抗 PD-L1 抗体（`αPD-L1`）是通过“翻译水平”而非“转录水平”抑制肿瘤糖酵解，且该作用不依赖于 T 细胞？

> [!success]- 答案与深度解析
> 证据链由体外无 T 细胞体系与 `RAG-/-` 活体体系共同闭环：
> 1. **排除 T 细胞依赖**：体外纯培养肿瘤细胞（完全无 T 细胞与 PD-1）经 `αPD-L1` 处理或 `Cd274` shRNA 敲低后，ECAR、pAkt 与 mTORC1 靶点均显著下降（Fig. 5A–H）；活体层面，在缺乏 T/B 细胞的 `RAG-/-` 小鼠中给予 `αPD-L1` 仍显著提升肿瘤间质葡萄糖浓度（Fig. 5K，$p = 0.0319$）。
> 2. **确立翻译水平调控**：Western blot 显示 `PGK1`、`LDHa`、`TPI` 等关键糖酵解酶蛋白显著减少（Fig. 5D、5H），但对应基因的 mRNA 转录本水平在 `αPD-L1` 处理后无任何差异（Fig. S4E），这与 mTORC1 经典调控 mRNA 翻译而非转录的功能高度吻合。
> 3. **分子触发机制**：共聚焦酸洗实验证明 `αPD-L1` 在 $37^\circ\text{C}$ 30 min 内诱导膜表面 PD-L1 内化（Fig. 5E），破坏其在质膜维持 Akt/mTOR 信号的空间定位。

### 问题 4：比较 `αCTLA-4`、`αPD-1` 与 `αPD-L1` 在重塑 CD8+ TIL 能量谱（OCR vs ECAR）上的核心异同，并解释其机制根源。

> [!success]- 答案与深度解析
> - **共同点**：三者均能显著提升 P 瘤间质葡萄糖浓度（Fig. 4C）、恢复 TIL 的 mTORC1 磷酸化（Fig. 4E）与基础 ECAR（Fig. 4D），最终重振 IFN-γ 分泌并实现 P 瘤消退（Fig. 4B、4F）。
> - **核心差异（Fig. 4G）**：`αCTLA-4` 与 `αPD-1` 同步大幅拉升 TIL 的 **ECAR 与 OCR**，使 TIL 综合代谢适应度达到甚至超过退行性 `R-Iso` 基线（以 `αPD-1` 最强）；而 `αPD-L1` 主要将 TIL 沿 **ECAR 轴向右推移**（优先恢复有氧糖酵解），对 OCR 提升相对有限。
> - **机制根源**：`αCTLA-4` 与 `αPD-1` 直接作用于 T 细胞表面抑制性受体，全面解除对 T 细胞共刺激（CD28）及线粒体/糖酵解代谢程序的压制；而 `αPD-L1` 除阻断 PD-1 结合外，还通过直接内化肿瘤 PD-L1 大幅削减肿瘤耗糖、最强烈地拉升 TME 间质葡萄糖池（Fig. 4C），从而优先以“底物供给驱动”的方式恢复 TIL 的有氧糖酵解并上调谷氨酸脱氢酶 `Glud1`。

### 问题 5：为何单纯向荷瘤小鼠外源输注葡萄糖（或口服高糖）无法作为实体瘤的临床免疫治疗手段？

> [!success]- 答案与深度解析
> 结合 Figure 2D 与 *Discussion* 逻辑，至少存在三重障碍：
> 1. **竞争劣势未逆转**：若未预先用代谢抑制剂或抗 PD-L1 压制肿瘤的高糖酵解引擎，外源补充的葡萄糖只会被数量占优、转运体/限速酶（GLUT1/HK2）高表达的肿瘤细胞优先截获，反而可能助长肿瘤代谢优势。
> 2. **长期饥饿的不可逆损伤**：Figure 2D 的补糖挽救发生在短期腹腔模型（第 7 天）；作者在 *Discussion* 明确警示，长期处于营养剥夺中的老旧 TIL 可能丧失表面 GLUT1 表达并进入相对不可逆的耗竭态，即便重新暴露于葡萄糖也无法恢复 IFN-γ 分泌。
> 3. **全身代谢稳态限制**：哺乳动物血糖受胰岛素等激素严密调控，难以在不诱发全身高血糖毒性的前提下持续维持实体瘤局部高间质糖浓度。因此，临床有效路径应是“降低肿瘤耗糖 + 武装新浸润 TIL 营养竞争能力”的联合策略。

---

## PDF 高亮批注同步区

```zotquery
views:
  - type: annotations
    name: Annotations
    from: annotations
    filters: item == this.item
    sort:
      - property: attachment.dateAdded
        direction: ASC
      - property: sortIndex
        direction: ASC
```
