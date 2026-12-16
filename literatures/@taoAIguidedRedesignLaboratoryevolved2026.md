---
title: AI-guided redesign of laboratory-evolved reverse transcriptases enhances prime
  editing
tags:
- Literature/GeneEditing
- AI蛋白质设计/逆转录酶工程
- 基因编辑/先导编辑
- 蛋白稳态化/ProteinMPNN
- 体内递送/LNP与eVLP
authors:
- Y. Allen Tao
- Holt A. Sakai
- Allen Y. Jiang
- Nicholas A. Krasnow
- Vasilii S. Vaganov
- Brian Shim
- Zachary Barsdale
- Smriti Pandey
- Nouraiz Ahmed
- Man Na
- Ting-Wei Liao
- Keyede Oye
- Ana Cristian
- Emily Zhang
- Joy A. Xu
- Mattijs Bulcaen
- David R. Liu
journal: Nature Biotechnology
year: 2026
published: '2026-05-21'
doi: 10.1038/s41587-026-03149-6
status: 精读完成
related: []
collections:
- 基因编辑/5. AI 与大模型驱动的分子计算与设计
citekey: taoAIguidedRedesignLaboratoryevolved2026
zotero-key: 54IYK5MS
zotero_uri: zotero://select/library/items/54IYK5MS
---

# AI-guided redesign of laboratory-evolved reverse transcriptases enhances prime editing

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/54IYK5MS)
> - **PDF 附件**：[Tao 等 - 2026 - AI-guided redesign of laboratory-evolved reverse transcriptases enhances prime editing.pdf](file:///C:/Users/yang/Zotero/storage/K6G9YA65/Tao%20%E7%AD%89%20-%202026%20-%20AI-guided%20redesign%20of%20laboratory-evolved%20reverse%20transcriptases%20enhances%20prime%20editing.pdf)
> - **Citekey**：`@taoAIguidedRedesignLaboratoryevolved2026`
> - **所属专题导读**：[[00_导读_基因编辑_05_AI与大模型驱动的分子计算与设计|5. AI 与大模型驱动的分子计算与设计]]

---

> [!abstract] 论文核心速览
> **科学瓶颈**：既往通过理性工程与[[噬菌体辅助连续进化|Phage-Assisted Continuous Evolution (PACE)]]开发的[[先导编辑|Prime Editing (PE)]]变体（PE6a/c/d、PEmax）虽将催化活性提升高达 22 倍，但累积的多处催化突变严重削弱了[[逆转录酶|Reverse Transcriptase (RT)]]结构域的折叠热力学稳定性与胞内可溶性表达水平（在肝细胞中较野生型下降 1.5–2.0 倍），成为瞬时递送场景下的限速短板。
> **核心突破**：David R. Liu 团队构建了 **AlphaFold3–ProteinMPNN–AlphaFold2 双重约束逆折叠计算管线**，在锁死催化核心（距底物 15–20 Å）与进化保守位点（UniRef50 MSA ≥25%/50%）的前提下，对 4 种不同系统发育背景的 RT 骨架进行全局外围重设计，一次性引入 **30–163 处氨基酸替换**（序列分歧度 7.4%–24.0%），且湿实验初筛功能保留率高达 **95%（165/174）**。
> **转化价值**：最终命名的 **PE8 家族（PE8a、PE8c、PE8d、PE8max）** 将胞内峰值蛋白浓度提升 1.2–2.3 倍、PE8c 热变性温度（$T_m$）暴增 **+8.0 °C**；在 700 个 ClinVar 致病变异筛查、原代人 HSPCs/T 细胞/成纤维细胞 mRNA 电转、eVLP RNP 递送及小鼠肝脏 LNP 体内编辑中均全面领先于 PE6、PEmax 及 PE7（PEmax–La），在小鼠肝脏中实现高达 **2.9 倍**（较亲本）与 **1.8 倍**（PE8c 44% vs PE7 25%）的体内编辑提升，且不牺牲产物纯度或 DNA 特异性。

## 1. 核心工程参数速查表

| 工程维度 | 关键参数 / 指标 | 原文实证数值与细节 |
| :--- | :--- | :--- |
| **文献元信息** | 期刊 / 接收时间 / DOI | *Nature Biotechnology*（2025-11-25 投稿，2026-04-27 接收），DOI: `10.1038/s41587-026-03149-6`；通讯作者：David R. Liu（Broad Institute / Harvard / HHMI） |
| **重设计起点** | 4 类进化/工程化 RT 骨架 | `PE6a`（Ec48 逆转录子，8 突变）、`PE6c`（Tf1 逆转座子，17 突变）、`PE6d`（M-MLV $\Delta$RNase H，7 突变）、`PEmax`（工程化 M-MLV，5 突变）；共享 SpCas9 切口酶骨架（R221K/N394K/H840A） |
| **AI 重设计架构** | 建模 / 逆折叠 / 质控模型 | **AlphaFold3**（预测 RT–底物复合物骨架）→ **ProteinMPNN**（采样温度 $T = 0.1, 0.3$）→ **AlphaFold2**（pLDDT 与 RMSD 过滤） |
| **双重掩码约束** | 空间距离 & 进化保守性 | 距 DNA 引物–RNA 模板复合物 **15 / 18 / 20 Å** 内残基锁定（PyMOL 计算，涵盖 Asp 催化三联体与 2×$\text{Mg}^{2+}$）；UniRef50 MSA 保守频率 **≥25% 或 ≥50%** 众数残基锁定；**全部 Cys 排除重设计**以防氧化 |
| **计算筛选漏斗** | 候选生成 → 合成 → 功能命中 | 6 约束组 × 16 条 = 96/RT（共 384 条）→ AF2 精选 48/RT（192 条）→ 合成成功 **174 条** → **95%（165/174）** 编辑效率 >5%，**30%（52/174）** 超越亲本 |
| **PE8 命名与突变谱** | 突变数量 / 分歧度 / 亲本突变保留 | **PE8a**（PE6a-D37）：30 突变 / 7.4% / 保留 7/8；**PE8c**（PE6c-D8）：117 突变 / 23.2% / 保留 15/17；**PE8d**（PE6d-D34）：81 突变 / 16.3% / 保留 7/7；**PE8max**（PEmax-D27）：163 突变 / 24.0% / 保留 5/5 |
| **生物物理稳态增益** | 胞内表达（ELISA） & 热稳（DSF $T_m$） | Hepa1-6 8 h 峰值浓度：PE8a **1.2×**、PE8c **2.3×**、PE8d **2.0×**、PE8max **2.1×**；小鼠肝脏 4 h 峰值：PE8c **1.7×**、PE8d **2.4×**、PE8max **1.8×**；$T_m$：PE8c 44.5→**52.5 °C (+8 °C)**、PE8max 41.5→**43.5 °C (+2 °C)**、PE8d 维持 41.5 °C 但恢复 57 °C 催化稳健性 |
| **ClinVar 700 筛查** | 16,800 次实验（*r* = 0.97） | 池化平均提升：PE8a **2.1×**、PE8c **1.4×**、PE8d **1.4×**、PE8max **1.2×**；8 位点阵列验证：PE8a **2.5×**、PE8c **2.3×**、PE8d **1.4×**、PE8max **1.3×**；对标 PE7（Huh-7）：PE8c **3.5×**（内源位点 **4.2×**）、PE8d **3.0×**、PE8max **1.3×** |
| **离体原代人细胞** | mRNA 电转（HSPCs / T 细胞 / 成纤维细胞） | 镰状细胞病 *HBB*（CD34⁺ HSPCs）：PE8c 较 PE6c **1.6×**，**1 µg 半剂量达 50%**（超越既往 2 µg PEmax 的 40%）；布卢姆综合征 *RECQL3*：PE8c **1.3×**；原代 T 细胞 *IL2RB*：PE8d **1.2×**（1 µg）/ **1.6×**（0.5 µg） |
| **eVLP 与体内 LNP** | RNP 递送 & 小鼠肝脏 *Pcsk9* +1 TTAC | v3b PE-eVLP（PE8c vs PE6c）：*Dnmt1* **78%** vs 50%（1.6×）、*Col12a1* **18%** vs 6.2%（**2.9×**）、*FANCF* **21%** vs 11%（1.8×）、*HEK3* **28%** vs 18%（1.6×）；小鼠肝脏 1 mg/kg LNP：PE8c **14%**（1.4×）、PE8d **10%**（**2.9×**）、PE8max **4.8%**（2.5×）；2 mg/kg LNP：PE8c **44%** vs PE7 25%（**1.8×**） |
| **纯度与脱靶安全性** | Edit:Indel 比 & CIRCLE-seq 脱靶 | 肝脏 *Pcsk9* 位点 Edit:Indel 比值维持百倍级（与 PE6/PEmax 无显著差异）；Top 14 CIRCLE-seq 候选脱靶位点均**未检出高于背景的 indel 或碱基替换** |
| **开源代码 / 数据 / 质粒** | 仓库与访问号 | 设计代码：[GitHub (Allentaoyz/Redesigned_prime_editor_RTs)](https://github.com/Allentaoyz/Redesigned_prime_editor_RTs)；HTS 分析：[CRISPResso2](https://github.com/pinellolab/CRISPResso2)；测序数据：NCBI SRA `PRJNA1369105`；PE8 氨基酸序列见 Supplementary Table 5（质粒将上传 Addgene，具体编号`原文未报告`） |

## 2. 问题背景与核心机制直觉

在深入解析分子机制与算法管线之前，先从热力学与控制论工程视角建立底层物理直觉。

> [!tip] 机制直觉类比：高功率涡轮增压发动机的“热力学机匣加固”
> 设想一台用于短时脉冲作业的精密航空涡轮引擎（对应约 2,000 个氨基酸的多结构域先导编辑器融合蛋白）。
> **第一阶段（PACE 定向进化）**相当于工程师在台架上不断削薄缸壁、加大进气道以追求极限燃烧速率（催化活性与持续合成能力提升高达 22 倍）。然而，这种单目标优化耗尽了结构材料原本仅有的微薄热力学安全裕度（天然球蛋白折叠自由能 $\Delta G_{\text{fold}}$ 通常仅 5–10 kcal/mol），导致引擎在 37 °C 实飞工况下极易热变形、卡死并被细胞质控系统快速拆解回收（胞内峰值蛋白浓度骤降 1.5–2.0 倍）。
> **第二阶段（ProteinMPNN 逆折叠重设计）**并非重新发明燃烧室，而是将高精度燃烧室与燃料喷嘴（距底物 <15–20 Å 的催化三联体及 ≥25% 保守变构铰链）严格锁死，同时运用结构力学拓扑优化算法，一次性重铸外围 7%–24% 的散热片与承力机匣（30–163 处正交外围突变）。结果在不损失任何燃烧效率的前提下，将机匣熔点（$T_m$）拉高至 52.5 °C，并使单次脉冲燃料注入（瞬时 mRNA-LNP 递送）所能维持的有效在轨引擎数量翻倍，最终在低剂量脉冲窗口期内实现输出功的倍增。

![c5p05_mech1](../attachments/Zotero/taoAIguidedRedesignLaboratoryevolved2026/c5p05_mech1.webp)

> [!tip] 原理插图导读
> 上图直观刻画了传统定向进化受困于“活性–稳定性帕累托前沿”的底层矛盾：PACE 虽然将 RT 催化效率推升高达 22 倍，却使约 2,000 aa 融合蛋白跌入稳定性崩塌区（表达量下降 1.5–2.0 倍）。ProteinMPNN 通过在三维空间上与 PACE 突变完全正交的外围骨架重塑，在不触碰催化核心的前提下将整体系统推向高活性、高热稳、高胞内浓度的“右上象限突破区”。

### 2.1 瓶颈实证：实验室进化 RT 是全长先导编辑器的表达短板

天然球蛋白的折叠自由能裕度极为脆弱（仅 5–10 kcal/mol），而在长达约 2,000 个氨基酸的多结构域先导编辑器中，新生肽链高度依赖共翻译折叠（co-translational folding）与分子伴侣协作，任何局部去稳定突变都会诱发核糖体停滞、错误折叠与聚集降解。

研究团队在小鼠肝癌细胞系 Hepa1-6 中转染 100 ng LNP-mRNA，并在转染后 2、8、24、48 h 通过抗 Cas9 ELISA 定量胞内全长蛋白浓度（见 Fig. 1a）：
- **峰值表达显著折损**：在 8 h 表达峰值点，携带进化/工程化 RT 的先导编辑器（PE6a、PE6c、PE6d、PEmax）胞内蛋白浓度较携带对应野生型 RT（WT-Ec48、WT-Tf1）或 Cas9 核酸酶的对照组**降低 1.5–2.0 倍**。
- **精准归因至 RT 结构域**：所有受测先导编辑器均共用相同的 PEmax SpCas9 骨架（仅含 R221K、N394K、H840A 3 处氨基酸替换），而 RT 结构域在既往 PACE 与理性工程中累积了高达 **17 处**氨基酸替换。因此，RT 结构域正是制约全长融合蛋白折叠稳态与胞内有效浓度的核心限速短板。

![c5p05_fig1](../attachments/Zotero/taoAIguidedRedesignLaboratoryevolved2026/c5p05_fig1.png)

## 3. AF3–ProteinMPNN–AF2 双重约束逆折叠管线

与主要追逐催化活性的定向进化或单点突变预测模型不同，[[逆折叠|Inverse Folding]]深度学习模型 **ProteinMPNN** 基于实验解析的 PDB 蛋白结构训练——这些晶体/冷冻电镜结构天然富集了高可溶性、易折叠且热力学稳定的蛋白序列。将其应用于构象高度动态的多底物酶（RT 需精密协调柔性手指亚域 fingers、催化手掌亚域 palm 以及模板、引物与 dNTP 底物），关键在于**设计严密的功能约束掩码**。

![c5p05_mech2](../attachments/Zotero/taoAIguidedRedesignLaboratoryevolved2026/c5p05_mech2.webp)

> [!tip] 原理插图导读
> 上图拆解了从 4 类系统发育背景 RT 到 174 株湿实验验证的 5 步计算–实验闭环管线。值得重点关注底部的两项工程洞见：一是跳过存在“过表达掩蔽效应”的质粒转染、直接以临床相关 OF-02 mRNA-LNP 开展初筛的底层逻辑；二是 AF2 质控阶段出现的“严格约束反而降低 pLDDT”的反直觉现象及其无序末端有序化解释。

### 3.1 计算管线架构与双重掩码设计

研究团队选取了覆盖细菌逆转录子（Ec48 → PE6a）、裂殖酵母逆转座子（Tf1 → PE6c）与逆转录病毒（M-MLV → PEmax 及 $\Delta$RNase H → PE6d）的 4 个亲本 RT 骨架，完整计算流程如下：

```mermaid
flowchart LR
    A["4 类进化/工程化 RT 骨架<br/>(PE6a / PE6c / PE6d / PEmax)"] --> B["AlphaFold3 复合物建模<br/>(RT + DNA引物/RNA模板)"]
    B --> C["双重掩码约束冻结<br/>(距离 15/18/20 Å &amp; UniRef50 ≥25%/50% &amp; 固定Cys)"]
    C --> D["ProteinMPNN 逆折叠采样<br/>(6约束组 × 16条 = 96/RT, T=0.1/0.3)"]
    D --> E["AlphaFold2 结构保真过滤<br/>(pLDDT &amp; RMSD 排序, 精选 48/RT)"]
    E --> F["基因合成与 IVT mRNA<br/>(174/192 条成功合成, N1-meΨ 修饰)"]
    F --> G["OF-02 mRNA-LNP 阵列初筛<br/>(Hepa1-6 Pcsk9 +1 TTAC, 95%功能保留)"]
```

1. **AlphaFold3 底物复合物骨架输入**：使用 AlphaFold3 预测每种 RT 与 DNA 引物–RNA 模板结合状态的三维复合物结构作为 ProteinMPNN 的主链输入。
2. **空间距离约束（PyMOL 计算）**：设定 **15 Å、18 Å、20 Å** 三个距离阈值，凡位于 DNA 引物–RNA 模板复合物阈值半径内的所有残基一律锁定不变。该阈值安全覆盖了手掌亚域中的**催化天冬氨酸三联体（Asp triad）**及活性位点内的两个 $\text{Mg}^{2+}$ 离子（兼顾预催化与后催化构象）。
3. **进化保守性约束（UniRef50 MSA）**：以亲本 RT 序列检索 UniRef50 数据库构建多序列比对（MSA），设定 **25%** 与 **50%** 两个保守频率阈值；凡保守频率达到或超过阈值且代表该位点众数氨基酸的残基均被锁定。
4. **防氧化化学约束与采样超参数**：所有**半胱氨酸（Cys）**均排除重设计以避免引入异常二硫键或氧化敏感位点；采样温度测试了 $T = 0.1$ 与 $T = 0.3$。3 种距离 × 2 种保守性形成 6 组约束配置，每组生成 16 条序列，即每个亲本产生 **96 条**、4 类共 **384 条**初始设计（重设计残基比例达 **22%–40%**，单序列最高替换达 **202 个氨基酸**）。
5. **AlphaFold2 结构保真度质控**：使用 AlphaFold2 重新预测 384 条候选序列的三维结构，并通过 **pLDDT** 与相对于亲本结构的 **RMSD** 评估折叠保真度。4 类亲本的 96 条候选序列中位 RMSD 分别为 1.48 Å（PE6a）、0.94 Å（PE6c）、1.94 Å（PE6d）与 1.71 Å（PEmax）；中位 pLDDT 分别为 93.9、85.4、88.7 与 88.1（Fig. 1d）。最终按双指标为每类精选 Top 48（共 192 条），其中 **174 条**顺利通过 Twist Bioscience 基因片段合成进入湿实验（Fig. 2a）。

> [!info] 反直觉计算现象：pLDDT 与 RMSD 的反向权衡
> 在 PE6c 候选序列的 *in silico* 分析中（Fig. 1e 与 Extended Data Fig. 1），约束最严苛的组别（20 Å + 25% 保守性）虽然取得了更低的 RMSD（骨架更贴合亲本），但其 **pLDDT 反而低于**约束最宽松的组别（15 Å + 50% 保守性）。作者指出，更宽松的外围重设计空间使 ProteinMPNN 能够将原本高度柔性或无序的蛋白末端与环区重塑为更有序的稳定二级结构，从而整体拉高了 AlphaFold2 的结构置信度。

### 3.2 临床相关 OF-02 mRNA-LNP 阵列初筛与设计法则消融

传统质粒转染虽操作便捷，但持续高水平过表达会掩盖翻译折叠与热稳定性的瓶颈差异。研究团队直接采用临床转化的[[脂质纳米颗粒|Lipid Nanoparticle (LNP)]]递送体系：将 174 条 RT 变体克隆至 pT7 载体，体外转录（IVT）制备全取代 $N^1$-甲基假尿苷（$N^1$-methylpseudouridine）修饰且 CleanCap AG 3' OMe 加帽的 mRNA，采用 **OF-02 可电离脂质配方**（OF-02 : DOPE : 胆固醇 : C14-PEG2000 = 35 : 16 : 46.5 : 2.5，脂质:RNA 质量比 10:1），与靶向小鼠 *Pcsk9* +1 TTAC 保护性插入的化学合成[[工程化先导编辑引导RNA|Engineered pegRNA (epegRNA)]]及切口引导 RNA（ngRNA）共配制，以 25 ng 总 RNA/孔转染 Hepa1-6 细胞并在 72 h 后进行高通量测序（HTS，Fig. 2b）。

![c5p05_fig2](../attachments/Zotero/taoAIguidedRedesignLaboratoryevolved2026/c5p05_fig2.png)

初筛结果展现出惊人的设计成功率：
- **极高的功能保真度**：在全部 174 株大幅突变的变体中，**95%（165/174）** 保持了 >5% 的无 indel 先导编辑活性（Fig. 2c）。
- **高频超越进化亲本**：高达 **30%（52/174）** 的设计直接超越了对应的进化/工程化亲本起点。在 *Pcsk9* 基线效率本已高达 19%–56% 的条件下，最优变体仍分别实现了 **2.3 倍（PEmax）**、**1.7 倍（PE6a）**、**1.4 倍（PE6d）** 与 **1.3 倍（PE6c）** 的效率跃升（Fig. 2d）。

![c5p05_edfig3](../attachments/Zotero/taoAIguidedRedesignLaboratoryevolved2026/c5p05_edfig3.png)

通过对 174 株变体的约束超参数进行回归消融分析（Extended Data Fig. 3a–b），团队提炼出两条极具普适性的复杂酶逆折叠设计法则：
1. **进化保守性阈值是性能主导因子**：**≥25% 保守性约束组的编辑效率显著高于 ≥50% 组**，说明在复杂动态酶中，许多远离活性口袋、但保守度在 25%–50% 区间的残基承担着远端变构耦合或结构域铰链功能，必须优先锁定。
2. **底物距离阈值具有较高宽容度**：15 Å、18 Å 与 20 Å 三组之间未观察到显著效率差异，表明最小 15 Å 半径已足以完整保护底物结合腔与催化核心。
3. **与 PACE 突变的天然空间正交性**：尽管管线并未显式硬编码保留 PACE 突变，但距离与保守性掩码**自动保留了绝大部分前期进化/工程突变**——PEmax（5/5）与 PE6d（7/7）为 100% 保留，PE6a 保留 7/8，PE6c 保留 15/17。这从实验上印证了“定向进化优化活性核，AI 逆折叠加固外围骨架”的正交协同范式。

![c5p05_mech3](../attachments/Zotero/taoAIguidedRedesignLaboratoryevolved2026/c5p05_mech3.webp)

> [!tip] 原理插图导读
> 上图以三层同心结构模型剖析了 PE8 高达 24% 序列分歧却不损活性的根本原因：内层催化核与中层 ≥25% 保守缓冲层形成“功能护城河”，自动锁死了 87.5%–100% 的 PACE 进化活性突变；外层骨架区则交给 ProteinMPNN 进行大规模正交重塑（30–163 处突变），二者互不干扰、各司其职。

## 4. 700 个 ClinVar 致病变异大规模验证与 PE8 家族确立

为排除单一位点偏倚，团队首先在人肝癌细胞 Huh-7 中于 3 个内源位点（*RUNX1* +5 G>T、*HEK3* +1 T>A、*DNMT1* 1–15 bp 缺失）验证了每类 Top 4 变体的排序一致性（Extended Data Fig. 3c），随后选取每类 Top 2 变体与 4 个亲本共同开展大规模**慢病毒自靶向文库池化筛查**（Fig. 3a–b）：
- **文库规模**：涵盖 **700 个 ClinVar 致病变异纠正位点**（覆盖全部单碱基替换与小片段插入类型）+ 50 个阴性对照（*S. aureus* 骨架或乱序 spacer），以低 MOI（≤0.3）与 ≥1,000× 覆盖度转导 Hepa1-6 细胞，经嘌呤霉素筛选 7 天至 >95% BFP⁺ 后，转染 LNP 递送的各编辑器 mRNA。
- **数据质量**：共计完成 **16,800 次独立先导编辑实验**（700 位点 × 4 类 RT × 3 变体 × 2 生物学重复），生物学重复间相关性极高（Pearson $r = 0.97$，双侧 $P < 10^{-15}$，Fig. 3c）。

![c5p05_fig3](../attachments/Zotero/taoAIguidedRedesignLaboratoryevolved2026/c5p05_fig3.png)

### 4.1 重度进化亲本获益最大：PE8 家族正式定名

池化筛查（Fig. 3d）与 8 个代表性遗传病位点（*MSH6* 林奇综合征、*KIF7* 肢端胼胝体综合征、*LDLR* 高胆固醇血症、*CYP4F22* 板层状鱼鳞病、*KCNJ2* Andersen–Tawil 综合征、*MOCS1* 钼辅因子缺乏症、*TRIOBP* 及 *MYH14* 非综合征性耳聋）的阵列验证（Pearson $r = 0.95$，Fig. 3e）揭示了清晰的系统规律：
- **PE8a（PE6a-D37，30 突变）**：池化平均提升 **2.1 倍**，阵列验证平均提升 **2.5 倍**。
- **PE8c（PE6c-D8，117 突变）**：池化平均提升 **1.4 倍**，阵列验证平均提升 **2.3 倍**。
- **PE8d（PE6d-D34，81 突变）**：池化平均提升 **1.4 倍**，阵列验证平均提升 **1.4 倍**。
- **PE8max（PEmax-D27，163 突变）**：池化平均提升 **1.2 倍**，阵列验证平均提升 **1.3 倍**。

作者深刻指出了增益幅度的分子起源差异：PE6a（8 突变）与 PE6c（17 突变，且源自最适生长温度仅 32 °C 的裂殖酵母 *S. pombe* Tf1）在 PACE 过程中承受了最剧烈的去稳定代价，因此通过 AI 稳态化获得的边际收益最大；而 M-MLV 衍生的 PEmax 与 PE6d 此前已引入了五点热稳定突变，故剩余可挖掘的稳定性空间相对温和。

### 4.2 全面超越 PE7（PEmax–La）及与 La 融合的机制冗余性

针对此前通过融合内源 RNA 结合蛋白 La 的 N 端结构域开发的前沿系统 **PE7（PEmax–La）**，团队在多套实验范式下进行了头对头基准评测（Fig. 3f 与 Extended Data Fig. 5b–f）：
- **标准推荐组合对比（PE8 + tevo2.0 epegRNA vs PE7 + 标准 pegRNA）**：在 Huh-7 细胞 7 个合成位点 LNP-mRNA 转染中，PE8c、PE8d、PE8max 分别超越 PE7 **3.5 倍、3.0 倍、1.3 倍**（Fig. 3f）；在 Huh-7 细胞 3 个内源位点中，PE8c 更是超越 PE7 高达 **4.2 倍**，PE8max 超越 1.5 倍；在 HEK293T 细胞 4 个内源位点质粒转染中，PE8c/PE8d/PE8max 分别领先 PE7 **1.7 倍、1.4 倍、1.4 倍**。
- **均采用 epegRNA 对比**：当 PE7 与 PE8 均配对 tevo2.0 epegRNA 时，PE8c、PE8d、PE8max 仍分别保持 **2.8 倍、2.5 倍、1.9 倍** 的显著优势。
- **PE8–La 无叠加收益**：将 La 结构域融合至 PE8（PE8–La）无论配对标准 pegRNA 还是 tevo2.0 epegRNA，均未能进一步提升编辑效率。作者推测，最新一代进化 RNA 稳定基序（tevo2.0 epegRNA）保护 3' 端延伸序列的作用机制与 La 蛋白高度重叠，因此 **PE8 + epegRNA** 即可在不增加编码载荷长度的前提下实现更优性能。

## 5. 生物物理机制解析：热力学 $T_m$ 与动力学稳健性的双路径增益

为验证 PE8 效率提升是否真正源于蛋白折叠稳态与可溶性表达的改善，团队在哺乳动物细胞、大肠杆菌、无细胞翻译系统及纯化酶水平开展了系统生物物理表征（Fig. 4 与 Extended Data Fig. 6）。

![c5p05_fig4](../attachments/Zotero/taoAIguidedRedesignLaboratoryevolved2026/c5p05_fig4.png)

1. **跨物种一致的可溶性蛋白产出跃升**：
   - **哺乳动物细胞（Hepa1-6 LNP-mRNA，8 h 峰值 ELISA，Fig. 4b）**：PE8a、PE8c、PE8d、PE8max 的胞内峰值浓度较各自亲本分别提高 **1.2 倍、2.3 倍、2.0 倍、2.1 倍**；且编辑动力学曲线与 ELISA 一致，在 48 h 时胞内蛋白基本降解耗竭（Extended Data Fig. 6b）。
   - **大肠杆菌独立 RT 结构域纯化（BL21 Star DE3，Ni-NTA，Fig. 4c）**：PE8c RT 与 PE8d RT 的可溶纯化产率分别较 PE6c 与 PE6d 恢复提升 **2.3 倍** 与 **1.1 倍**。同时作者观察到一个极具启发性的权衡：PEmax $\Delta$RNase H 在大肠杆菌中表达量高于进化版 PE6d，但 $\Delta$RNase H 截短削弱了持续合成能力，而 PE6d 以牺牲溶解度换回了持续合成能力。
   - **无细胞体外翻译（NEB PURExpress，37 °C，Extended Data Fig. 6c）**：全长 PE8d–meGFP 在 2、4、5 h 产率均稳定高出 PE6d **1.3 倍**，排除了宿主特异性密码子偏好干扰，直接证实了共翻译折叠动力学的内在改善。
2. **热力学熔点（DSF $T_m$）与高温功能稳健性（57 °C RT 活性）的双重机制**：
   - **热力学稳态跃升（[[差示扫描荧光法|Differential Scanning Fluorimetry (DSF)]] SYPRO Orange，Fig. 4d）**：PE8c RT 的 $T_m$ 从亲本 PE6c 的 44.5 °C（野生型 Tf1 为 43.5 °C）飙升至 **52.5 °C（+8.0 °C）**；PE8max RT 的 $T_m$ 从 41.5 °C 提升至 **43.5 °C（+2.0 °C）**。
   - **功能稳态恢复（以 PE8d 为例，Extended Data Fig. 6d）**：尽管 PE8d RT 的静态 $T_m$ 与 PE6d 持平（均为 41.5 °C），但在高温依赖的逆转录活性测定（混合长度 RNA 模板 + oligo(dT) 引物，碱性琼脂糖凝胶电泳）中，PE8d 在 **57 °C** 孵育 10 min 与 60 min 后均保持显著高于 PE6d 的 cDNA 合成活性，成功恢复了 PE6d 进化过程中丧失的高温功能稳健性。

![c5p05_mech4](../attachments/Zotero/taoAIguidedRedesignLaboratoryevolved2026/c5p05_mech4.webp)

> [!tip] 原理插图导读
> 上图揭示了 AI 重设计提升酶稳态的“两条互补通路”：对源自低温酵母的 Tf1（PE8c），ProteinMPNN 通过大幅抬高热力学熔点（$T_m$ +8.0 °C）直接消除 37 °C 体温下的去折叠失活；对 M-MLV 衍生的 PE8d，虽然静态 $T_m$ 未变，但共翻译折叠产出（PURExpress 1.3×、体内肝脏 2.4×）与 57 °C 催化耐受性均显著恢复，说明仅以单一静态 $T_m$ 指标评价 AI 稳态化设计容易低估动力学与功能稳健性收益。

## 6. 跨递送模态治疗转化与体内安全性评测

在临床前及临床基因治疗中，瞬时、低剂量递送（mRNA 电转、eVLP RNP、mRNA-LNP）对编辑器单分子效能的要求最为严苛。团队在三大治疗递送模态中全面评估了 PE8 家族的转化表现（Fig. 5）。

![c5p05_fig5](../attachments/Zotero/taoAIguidedRedesignLaboratoryevolved2026/c5p05_fig5.png)

### 6.1 离体原代人细胞 mRNA 电转（细胞治疗场景）

- **镰状细胞病（健康供体 CD34⁺ HSPCs，*HBB* +5 G>A PAM 破坏沉默编辑，Fig. 5b）**：PE8c 较 PE6c 提升 **1.6 倍**；尤为关键的是，既往高度优化的方案需使用 2 µg PEmax mRNA 才达到 40% 编辑率，而本研究仅用 **1 µg 半剂量 PE8c mRNA 即实现 50% 编辑率**，且不伴随 indel 升高，大幅降低了原代造血干细胞的电转毒性与制造成本。
- **布卢姆综合征（患者来源人成纤维细胞，*RECQL3* nt 2281 处 6-bp 缺失/7-bp 插入纠正，Fig. 5a）**：PE8c 与 PE8max 分别较 PE6c 和 PEmax 提升 **1.3 倍** 与 **1.1 倍**。
- **过继 T 细胞疗法（激活的原代人 T 细胞，*IL2RB* H135D/Y135F 正交化编辑，Fig. 5c）**：PE8d 在高剂量（1 µg mRNA）下较 PE6d 提升 **1.2 倍**，在低剂量（0.5 µg mRNA）下优势进一步放大至 **1.6 倍**（Extended Data Fig. 7d），印证了低剂量限速条件下稳定化 RT 的放大效应。此外，在 Crigler–Najjar 综合征与 Tay-Sachs 病患者成纤维细胞中，PE8 亦取得相当或更高的纠正效率（Extended Data Fig. 7a–b）。

### 6.2 工程化病毒样颗粒（eVLP）瞬时 RNP 递送

在 v3b [[工程化病毒样颗粒|Engineered Virus-Like Particle (eVLP)]] 包装与转导实验中（48 h 37 °C 产毒包装，Fig. 5d 与 Extended Data Fig. 8）：
- **全面碾压 PE6c-eVLP**：在最高剂量下，PE8c 在全部 4 个位点均大幅领先 PE6c——Neuro-2A 细胞 *Dnmt1*（**78%** vs 50%，**1.6×**）与 *Col12a1*（**18%** vs 6.2%，**2.9×**）；HEK293T 细胞 *FANCF*（**21%** vs 11%，**1.8×**）与 *HEK3*（**28%** vs 18%，**1.6×**）。这直接归功于 PE8c 克服了野生型 Tf1（32 °C 最适）在 37 °C 长达 48 h 颗粒包装期的热失活瓶颈。
- **刷新既往最优 PEmax-eVLP 纪录**：在 4 个位点中的 3 个超越了此前最高效的 PEmax-eVLP——*Dnmt1*（78% vs 58%，**1.4×**）、*Col12a1*（18% vs 8%，**2.3×**）与 *FANCF*（21% vs 15%，**1.4×**）。

### 6.3 小鼠肝脏 LNP 体内编辑、蛋白表达与全基因组脱靶安全性

研究团队采用 OF-02 LNP 分别包封 PE mRNA、epegRNA 与 ngRNA，注射前按 **1 : 1.8 : 0.2**（总 RNA 质量比）现场混匀，经眶后静脉单次注射至 6–8 周龄雌性 C57BL/6J 小鼠体内，7 天后取全肝组织行 HTS 分析（Fig. 5e–h）：
- **1 mg/kg 限速剂量体内对比（Fig. 5f）**：PE8c 全肝编辑率达 **14%**（vs PE6c 10%，**1.4×**），PE8d 达 **10%**（vs PE6d 3.5%，**2.9×**），PE8max 达 **4.8%**（vs PEmax 1.9%，**2.5×**）。
- **体内蛋白表达同步验证（0.33 mg/kg 纯 mRNA-LNP，4 h 峰值，Fig. 5g）**：PE8c、PE8d、PE8max 的小鼠肝脏峰值蛋白水平分别较亲本高出 **1.7 倍、2.4 倍、1.8 倍**，完整闭合了“AI 稳态化 → 体内蛋白浓度翻倍 → 体内编辑效率倍增”的因果链条。
- **2 mg/kg 头对头击败 PE7（Fig. 5h）**：在 2 mg/kg 总 RNA 剂量下，PE8c 实现 **44%** 平均全肝编辑效率，较 PE7（25%）提升 **1.8 倍**。
- **产物纯度与脱靶安全性零妥协（Extended Data Fig. 9）**：在小鼠肝脏 *Pcsk9* 靶点上，PE8 家族的 Edit:Indel 比值维持在百倍级，与 PE6/PEmax 相比无产物纯度退化；在 **Top 14 个 CIRCLE-seq 提名候选脱靶位点**上，深度测序未检出任何高于未处理对照背景的 indel 或碱基替换。

![c5p05_edfig9](../attachments/Zotero/taoAIguidedRedesignLaboratoryevolved2026/c5p05_edfig9.png)

### 6.4 PE8 家族工程选型决策矩阵

基于尺寸约束、递送模态与位点依赖性，作者给出了标准化的 PE8 选型操作指南（Fig. 5i）：

```mermaid
flowchart TD
    Root["先导编辑工程选型 (PE8 家族)"] --> C1["载体载荷尺寸极度受限<br/>(如双 AAV 包装)"]
    Root --> C2["体内瞬时递送<br/>(LNP / eVLP)"]
    Root --> C3["离体细胞治疗 / 常规研究<br/>(无严格尺寸限制)"]
    C1 --> R1["选用 PE8a<br/>(全长编码序列仅 5.6 kb)"]
    C2 --> D1{"递送载体类型?"}
    D1 -->|"mRNA-LNP"| R2["优先测试 PE8c 与 PE8d<br/>(单分子体内活性最高)"]
    D1 -->|"PE-eVLP (RNP)"| R3["首选 PE8c<br/>(37 °C 包装稳态最优)"]
    C3 --> R4["默认首选 PE8c + epegRNA<br/>(资源有限时的最佳单一起点)"]
    R4 --> R5["如需进一步压榨位点效率:<br/>并行补测 PE8d 与 PE8max"]
```

![c5p05_mech5](../attachments/Zotero/taoAIguidedRedesignLaboratoryevolved2026/c5p05_mech5.webp)

> [!tip] 原理插图导读
> 上图全景整合了 PE8 在四大转化场景（700 ClinVar 基准、原代人细胞电转、eVLP RNP、小鼠肝脏 LNP）的核心量化指标与右侧标准化选型决策树。工程实践中记住三条黄金法则即可：**默认起点选 PE8c**、**尺寸受限选 PE8a（5.6 kb）**、**复杂位点因 pegRNA–RT 互作差异补测 PE8d/PE8max**。

## 7. 局限性批判与前沿展望

> [!warning] 方法学局限与批判性审视
> 1. **单靶点初筛的潜在漏选偏差**：作者坦承，174 株设计的初筛仅基于 *Pcsk9* +1 TTAC 单一位点，可能过滤掉了在其他序列上下文或 pegRNA 二级结构下表现更优的变体。
> 2. **稳态化贡献的机制解耦尚未完全**：蛋白表达水平（产量）与构象功能稳定性（单分子活性寿命）各自对最终编辑效率提升的定量贡献比例，仍需后续单分子动力学或脉冲追踪降解实验进一步解耦。
> 3. **瞬时递送外推边界**：PE8 专为瞬时 mRNA-LNP 限速场景筛选优化；在稳态高表达体系（如质粒转染或整合型慢病毒表达）中，其相对优势可能收窄，需针对特定场景独立评估。
> 4. **位点依赖性依然存在**：在 700 个 ClinVar 位点及部分内源位点中，少数靶点未观察到 PE8 优于亲本的增益，反映出 pegRNA–RT 特异性互作仍是独立于蛋白稳态的关键限制维度。
> 5. **未涵盖全蛋白免疫原性体内实测**：尽管作者贡献中提及进行了 MHC 结合预测，但正文与扩展数据未展示 30–163 处人工突变对灵长类/人类体内免疫原性的长期实验评估（具体数据`原文未报告`），在重复给药临床转化中需重点监控。

从更宏观的[[AI蛋白质设计|AI Protein Design]]范式演进来看，这项工作确立了 **“实验室定向进化（探索活性峰）+ 结构逆折叠大模型（修复热力学谷）”的通用双引擎范式**。鉴于先导编辑器的高度模块化特征，PE8 稳态化 RT 骨架未来有望与 PAM 灵活型 Cas9 变体（如 PE6e–g、vPE）、进化 RNA 稳定基序（tevo2.0 / eSBRNV1）、外切酶融合（Exo-PE）以及 RT 催化核心增强突变（PEmax**）实现正交叠加，进一步拓宽体内基因修复的治疗窗。`[背景补充：该双引擎策略同样可直接迁移至碱基编辑器脱氨酶、大型丝氨酸整合酶及 CRISPR 相关转座酶等所有经历多轮 PACE 进化的复杂多结构域核酸酶系统。]`

## 8. 深度思考与工程实践自测题

**题目 1（约束设计原理）**：在本文的 ProteinMPNN 双重掩码消融实验中（Extended Data Fig. 3a），为什么收紧“UniRef50 进化保守性阈值（≥25% vs ≥50%）”对维持先导编辑活性的影响，远大于扩大“底物空间距离阈值（15 Å vs 20 Å）”？如果要将本管线迁移至一个构象高度动态的全新双结构域酶，你会如何设定掩码策略？

> [!success]- 参考解析
> 1. **空间距离的饱和效应**：15 Å 半径已足以完整覆盖活性中心的催化天冬氨酸三联体、双 $\text{Mg}^{2+}$ 离子及 RNA–DNA 杂合底物的一级/二级配位壳层，因此继续将锁死半径扩大到 18 Å 或 20 Å 并未保护更多直接催化残基，反而无谓压缩了外围骨架的稳态化优化空间。
> 2. **保守性掩码捕获“远端变构网络”**：RT 属于高度动态的多底物聚合酶，其 fingers–palm 亚域开合、模板易位与 dNTP 校验依赖远离活性中心（>15–20 Å）的变构铰链与长程协同残基；这些残基在同源进化中通常表现出中等偏高的保守性（25%–50%）。若将保守性门槛放宽至 50%，就会误伤这些远端功能位点，导致催化动力学受损。
> 3. **迁移策略**：对复杂动态酶进行逆折叠稳态化时，应优先采用**较紧凑的底物距离锁死（12–15 Å，涵盖前/后催化多构象并集）+ 严格的 MSA 保守性锁死（≥25%）+ 固定半胱氨酸与结构域界面关键残基**，并在采样后以 AF2/AF3 多态结构预测验证构象域间相对取向。

**题目 2（生物物理与递送工程联动）**：PE8d 的静态热变性温度（$T_m = 41.5\text{ }^\circ\text{C}$）与亲本 PE6d 完全一致，且大肠杆菌纯化增幅仅 1.1 倍，为何它在小鼠肝脏 mRNA-LNP 体内编辑中却实现了高达 2.9 倍的效率跃升（体内蛋白浓度提升 2.4 倍）？这一现象对 AI 蛋白稳态化管线的体外筛选指标选择有何警示？

> [!success]- 参考解析
> 1. **静态平衡热力学 $\neq$ 胞内动态折叠产出与功能寿命**：DSF 测得的 $T_m$ 仅反映纯化独立结构域在热平衡条件下的两态去折叠中点，无法捕捉长达 ~2,000 aa 全长融合蛋白在哺乳动物核糖体上的**共翻译折叠速率（kinetic folding）**、抗聚集能力以及结合底物后的**催化功能热稳健性**。
> 2. **正交证据闭环**：PE8d 在无细胞 PURExpress 系统（37 °C）中全长蛋白产率稳定提升 1.3 倍（排除密码子偏好），且在 57 °C 高温逆转录活性测试中恢复了 PE6d 丧失的 cDNA 合成稳健性。在小鼠肝脏 4 h 瞬时表达窗口内，更高的共翻译折叠成功率叠加更低的降解速率，直接将有效胞内蛋白浓度拉升 2.4 倍，进而在 1 mg/kg 限速剂量下转化为 2.9 倍的编辑效率增益。
> 3. **工程警示**：在设计高通量湿实验筛选时，切忌仅凭大肠杆菌独立结构域表达量或静态 DSF $T_m$ 作为唯一淘汰门槛，而应尽早引入贴近真实工况的**瞬时低剂量 mRNA-LNP 细胞功能筛查**。

**题目 3（临床前载体选型与方案设计）**：假设你正在设计两项临床前先导编辑项目——项目 A 为采用 **双 AAV 载体**靶向中枢神经系统进行单碱基纠正；项目 B 为采用 **v3b eVLP** 靶向视网膜色素上皮细胞进行瞬时 RNP 编辑。请结合本文数据为两个项目分别选择最优 PE8 变体与引导 RNA 配置，并说明是否应额外融合 La 结构域（PE8–La）。

> [!success]- 参考解析
> 1. **项目 A（双 AAV 靶向 CNS）**：AAV 单载体包装上限约 4.7 kb，即使采用内含肽（intein）拆分双 AAV，载荷长度依然极度敏感。应首选 **PE8a**（源自紧凑型 Ec48 逆转录子，全长编码序列仅 **5.6 kb**），其在 ClinVar 700 位点池化与阵列验证中分别实现 2.1× 与 2.5× 的显著增益，完美平衡体积与活性。
> 2. **项目 B（v3b eVLP 瞬时 RNP 递送）**：应首选 **PE8c**。原因在于 eVLP 需要在 37 °C 产毒细胞中持续包装 48 h，PE8c 通过 117 处外围突变将 Tf1 RT 的 $T_m$ 拉升 +8.0 °C 至 52.5 °C，彻底解决了裂殖酵母 RT 在 37 °C 易失活的短板，在 eVLP 递送中全面超越 PE6c（1.6–2.9×）与 PEmax（最高 2.3×）。
> 3. **引导 RNA 与 La 融合决策**：两个项目均应配对优化的 **epegRNA（如 tevo2.0 或 eSBRNV1 基序）**，且**不应额外融合 La 结构域**。Extended Data Fig. 5e–f 明确证实 PE8–La 与 PE8 + epegRNA 相比无任何叠加增益（机制冗余），强行融合 La 只会徒增编码序列长度与蛋白折叠负担。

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
