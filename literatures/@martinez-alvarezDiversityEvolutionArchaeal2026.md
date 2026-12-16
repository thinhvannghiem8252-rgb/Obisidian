---
title: Diversity and evolution of archaeal immune strategies
tags:
- Literature/GeneEditing
- prokaryotic-immunity/archaeal-defense
- prokaryotic-immunity/defensome-benchmark
- evolution/three-domain-immunity
- evolution/horizontal-gene-transfer
- genomics/pdc-discovery
- literature/nar-2026
authors:
- Laura Martínez-Alvarez
- Xu Peng
journal: Nucleic Acids Research
year: 2026
published: '2026-02-24'
doi: 10.1093/nar/gkag225
status: 精读完成
related: []
collections:
- 基因编辑/4. 原核抗噬菌体免疫与反防御机制
citekey: martinez-alvarezDiversityEvolutionArchaeal2026
zotero-key: 2IFPUIBY
zotero_uri: zotero://select/library/items/2IFPUIBY
---

# Diversity and evolution of archaeal immune strategies

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/2IFPUIBY)
> - **PDF 附件**：[Martínez-Alvarez和Peng - 2026 - Diversity and evolution of archaeal immune strategies.pdf](file:///C:/Users/yang/Zotero/storage/CJH4SSNI/Mart%C3%ADnez-Alvarez%E5%92%8CPeng%20-%202026%20-%20Diversity%20and%20evolution%20of%20archaeal%20immune%20strategies.pdf)
> - **Citekey**：`@martinez-alvarezDiversityEvolutionArchaeal2026`

---

> [!abstract] 文献元数据与核心突破速览
> - **原文标题**：*Diversity and evolution of archaeal immune strategies*
> - **作者与单位**：Laura Martínez-Alvarez*、Xu Peng*（丹麦哥本哈根大学生物学系，University of Copenhagen）
> - **发表期刊**：*Nucleic Acids Research*, 2026, 54(5): gkag225（收稿 2025-09-29；修订 2026-02-16；接收 2026-02-21）
> - **DOI 与开源数据**：`10.1093/nar/gkag225` ｜分析脚本：[GitHub](https://github.com/laura-MtA/Martinez-Alvarez_et.al._2026) ｜归档数据：`10.5281/zenodo.18757827`（原始基因组来自 GTDB 2023-05-05 快照与 NCBI，RM 参考库来自 REBASE 2024-09 快照）
> - **核心科学问题**：迄今超过 300 种原核抗病毒防御系统主要在细菌（尤其是 RefSeq 培养株与 *E. coli* 模型）中被发现和验证，古菌仅占早期参考基因组的不足 2%。本研究构建了迄今规模最大、分类学覆盖最广的 **7,747 株古菌** 与 **40,000 株细菌** 跨界基因组数据集，系统重估了古菌防御组（Defensome）的真实流行率、工具检测偏倚、生态-温度驱动力、单基因候选系统（PDCs）的古菌富集特征以及跨三域免疫演化起源。
> - **四大颠覆性发现**：
>   1. **显著的跨界防御不对称**：古菌平均仅编码 **6.1 套防御系统（4.2 个家族）**，远低于细菌的 **14.4 套（5.6 个家族）**；剔除经典 RM 与 CRISPR-Cas 后，**31.63%** 的古菌基因组未检出任何已知防御系统（细菌仅 **2.16%**）。
>   2. **重估古菌 CRISPR-Cas 流行率**：早期基于培养株的估计高达 75–85%；经高质量宏基因组组装（HQ MAGs ≥90% 完整度）与逻辑回归校正至 100% 完整度后，古菌 CRISPR-Cas 真实流行率仅为 **50–55%**（模型推算 ~55%，95% CI: 53.1–56.7%；细菌为 ~43%）。
>   3. **单基因 PDC 异军突起与罕见古菌起源**：核心防御组前 10 位中有 6 个属于“嵌入关联”单基因候选系统（PDCs）；其中 **PDC-S70**（PIN 核酸酶，56% 命中在古菌）与 **PDC-M05**（核苷酸转移酶+HEPN，59% 命中在古菌）呈现深层古菌起源信号，代表罕见的古菌向原核免疫库反向输出。
>   4. **三域固有免疫的镶嵌演化**：系统发育证实真核固有免疫是由“细菌主导 HGT（如 CBASS/cGLR）+ 古菌深层祖先贡献（如 Long-A pAgo → 真核 eAgo、古菌/Asgard 姐妹群 → 真核 Viperin）”共同拼装的镶嵌体，而古菌仅为细菌 ~10% 的全球生物量可能是细菌→古菌单向 HGT 偏倚的重要生态根源。

![c4p11_martinez2026_ga](../attachments/Zotero/martinez-alvarezDiversityEvolutionArchaeal2026/c4p11_martinez2026_ga.png)

> [!info] Graphical Abstract 导读
> 原文图文摘要从左至右浓缩了全篇三维逻辑：（左）防御系统数量分布直方图显示古菌相对细菌高度左偏，提出核心悬念——“古菌防御确实更少，抑或仍有大量未知系统待发掘？”；（中上）已知防御系统在古菌中同时呈现更低多样性与更低丰度；（中下）真核细胞自主固有免疫由细菌（粗箭头，主体）与古菌（细箭头，关键基石）共同贡献；（右）原核核心防御组（RM、Cas、SoFic、AbiE、Viperin、PT、CBASS、pAgo）在古菌与细菌中的相对流行率气泡对照。

## 1. 研究背景与核心科学矛盾

原核生物与[[可移动遗传元件|Mobile Genetic Elements, MGEs]]（包括病毒、质粒与转座子）之间的持续军备竞赛，驱动了超过 300 种抗病毒防御系统的演化，这些系统常在基因组中聚集成[[防御岛|Defense Islands]]并借助[[水平基因转移|Horizontal Gene Transfer, HGT]]高频流动。然而，既往原核免疫学图谱存在严重的结构性盲区：

1. **数据库采样偏倚**：RefSeq 等传统参考库中古菌占比不足 **2%**，且高度偏向易于实验室培养的嗜热或嗜盐模式株，导致学界长期默认“古菌免疫格局与细菌高度相似，且 75–85% 古菌拥有 CRISPR-Cas”。
2. **检测工具的细菌中心化**：主流工具（DefenseFinder、PADLOC）的隐马尔可夫模型（HMM）与操纵子架构规则均基于海量细菌序列及 *E. coli* 异源抗噬菌体筛选构建，对序列高度发散的古菌同源物可能存在严重漏检。
3. **三域免疫演化的关键缺环**：近年研究揭示真核细胞自主固有免疫（如 cGAS-STING、Viperin、Argonaute、Gasdermin 等）深植于原核祖先，且[[阿斯加德古菌|Asgardarchaeota]]被确立为真核生物的姐妹群（真核起源的古菌祖先）。若缺乏覆盖古菌全域（尤其是未培养环境谱系）的系统图谱，便无法精准区分哪些真核免疫模块源自古菌垂直继承、哪些源自细菌 HGT。

## 2. 数据集构建与多工具基准评估（Benchmarking）

> [!tip] 机制直觉类比：为何不能直接拿“细菌安检仪”去扫古菌基因组？
> 传统的细菌防御系统注释工具（如 DefenseFinder）相当于一套**专门用常见金属刀具训练出来的机场 X 光识别算法**。当它扫描细菌（训练集主体）时检出率极高；但当扫描古菌（尤其是极端环境未培养谱系）时，古菌防御蛋白如同采用“陶瓷或复合材料”制造的新型器具——虽然核心催化功能相同，但序列特征（轮廓）高度发散，导致默认 HMM 阈值漏检过半（例如古菌 RM 漏检率 >50–60%）。与此同时，过度放宽敏感度的专用检测器（如 CRISPRCasTyper）又会把长得像刀具的“多用途工具”（OMEGA 转座子 IscB-HEARO）误报为 Type II-D CRISPR-Cas。因此，必须通过**多工具交叉基准 + 定制同源邻域规则**构建混合最优管线。

![c4p11_martinez2026_mech1](../attachments/Zotero/martinez-alvarezDiversityEvolutionArchaeal2026/c4p11_martinez2026_mech1.webp)

> [!tip] 原理插图导读（定制机制图 1）
> 本图完整解构了本研究的数据基座与四轨工具基准策略（对应正文 Methods 与 Fig. 1A–C）：左侧展示 7,747 株古菌与 40,000 株细菌的 GTDB 筛选标准与质量差异；中栏以韦恩图和柱状图量化了 PADLOC 相对 DefenseFinder 在古菌中高达 **4.7 倍** 的独有检出优势，以及自定义 REBASE 邻域管线如何将古菌 RM 检出率从 32.9%/26.5% 拯救至 **72.8%**；右栏揭示了 CRISPRCasTyper 29.7% 检出率背后隐藏的 OMEGA（IscB-HEARO）假阳性陷阱。

### 2.1 数据集与生物信息学工程参数汇总

| 工程环节 | 工具/数据库版本 | 核心参数与过滤阈值 | 关键产出与方法学备注 |
| :--- | :--- | :--- | :--- |
| **基因组数据集** | GTDB（2023-05-05）+ NCBI | 完整度 >50%、污染 <20%（实际 92.7% 细菌与 66.9% 古菌 >80% 完整且 <5% 污染；其余 ≥50% 且 <10%） | **7,747 株古菌**（全量纳入，新增覆盖 10 个 GTDB 门）vs **40,000 株细菌**（抽自 394,933 株） |
| **蛋白质组预测** | NCBI 注释 / Prodigal v2.6.3 | 默认原核 ORF 预测 | 缺失 NCBI 蛋白注释的 MAGs 由 Prodigal 补全 |
| **广谱防御注释** | PADLOC v2.0.0（选定主工具） | 默认参数；剔除 `DMS`（不完整 DNA 修饰蛋白）与 `VSPR`（非防御） | 跨两域共检出 **521,796** 套细菌与 **58,594** 套古菌防御系统（含 PDCs），总计 **1,049,452** 个基因 |
| **对照防御注释** | DefenseFinder v1.2.2 | 默认参数；基准对比时剔除 PADLOC 未发表 PDCs | DF 覆盖 150 类系统，PADLOC 覆盖 118 类；古菌双工具共有蛋白仅 **31.2%**（细菌 50.9%） |
| **古菌 RM 专用管线** | REBASE（2024-09）+ MMseqs2 (`release_15-6f452`) | `--min-seq-id 0.65`，`--cov_mod 0`，`-c 0.8`；剔除非 RM 命中后取 R 酶**上下游各 5 个基因** | 判定标准：Type I (R+M+S)、Type II (R+M)、Type III (R+M)、Type IV (单模块)、Type IIG (单模块)；检出率达 **72.8%** |
| **CRISPR-Cas 基准** | CRISPRCasTyper v1.8.0 | 默认参数 | 检出率 29.7% 高于 PADLOC（24.5%）与 DF（16.9%），但存在大量将 OMEGA/IscB-HEARO 误标为 Type II-D 的假阳性 |
| **统计建模框架** | R v4.3.3/4.4.0（`brglm2`, `emmeans`, `vegan`, `MASS`, `pscl`, `DHARMa`） | 偏倚缩减逻辑回归（FDR 校正 P < 0.05，仅纳入 n ≥10 的门）；负二项 GLM / 零截断跨栏模型；`varpart` 方差分解 | 解决稀有防御系统在部分古菌门中的数据分离与过离散（overdispersion）问题 |
| **生长温度预测** | Tome（蛋白组机器学习预测） | 分类阈值：中温 25–≤50 °C、嗜热 ≥50–<80 °C、超嗜热 ≥80 °C | 用于评估 OGT 对核心防御系统的连续回归斜率 |
| **系统发育重建** | CD-HIT v4.8.1 (65%) → MAFFT v7.505 → TrimAl v1.5 → FastTree/Treemmer → IQ-TREE v2.0.7 | IQ-TREE 参数：`-m MFP -bb 1000 -alrt 1000 -bnni`；最终模型 `LG+R6` 至 `LG+F+R10` | 外群定根：Viperin 用 MoaA、CBASS 用 OAS、PDC-S27 用 AAA-ATPase (`PF00004`)，其余中点定根 |

### 2.2 原文 Figure 1 逐 Panel 深度拆解

![c4p11_martinez2026_fig1](../attachments/Zotero/martinez-alvarezDiversityEvolutionArchaeal2026/c4p11_martinez2026_fig1.png)

- **Panel A（双工具蛋白检出韦恩图）**：在剔除未发表 PDCs 后，细菌中 PADLOC 与 DefenseFinder 共有 **234,037** 个蛋白（占 50.9%），PADLOC 独有 140,846 个（为 DF 独有 85,196 个的 **1.6 倍**）；而在古菌中，双工具共有蛋白骤降至 **18,385** 个（仅占 31.2%），PADLOC 独有 **33,361** 个（占全部古菌防御蛋白的 **56%**），为 DF 独有（7,100 个）的 **4.7 倍**。这直接量化了细菌中心 HMM 在古菌中的严重衰减。
- **Panel B（古菌 RM 检出基准）**：PADLOC（32.9%）与 DefenseFinder（26.5%）均严重漏检古菌[[限制-修饰系统|Restriction-Modification, RM]]系统，远低于 REBASE 参考库对 709 株古菌的 81% 估计；作者开发的 REBASE + MMseqs2 + ±5 基因邻域管线将检出率恢复至 **72.8%**，遂被确立为后续古菌 RM 分析金标准。
- **Panel C（古菌 CRISPR-Cas 检出基准）**：三款工具检出率依次为 CRISPRCasTyper（29.7%）> PADLOC（24.5%）> DefenseFinder（16.9%）。关键质控发现：CRISPRCasTyper 之所以更高，系因将大量 **OMEGA 系统**（如 IscB-HEARO，一种由 IS200/IS605 转座子编码的 RNA 引导核酸内切酶）误判为古菌中本应极稀有的 Type II-D CRISPR-Cas。
- **Panel D（两域单基因组防御系统数量分布）**：两域分布均显著偏离正态（Shapiro-Wilk $P < 2.2 \times 10^{-6}$），但古菌呈现强烈的低拷贝左偏。单株极端值对比：古菌最高编码 **71 套**（属 *Thermoplasmata* 纲），细菌最高编码 **167 套**（属 *Myxococcota* 门 Polyangiaceae 科）。
- **Panel E & F（古菌各门平均防御系统数与家族多样性）**：全古菌均值为 **6.1 套/基因组**、**4.2 个家族/基因组**（细菌分别为 14.4 套与 5.6 个家族）。*Halobacteriota*、*Methanobacteriota_B*、*Altiarchaeota* 与 *EX4484-52* 明显高于均值，而 *DPANN* 谱系（如 *Nanohaloarchaeota*、*Huberarchaeota*、*Undinarchaeota*）及 *Thermoproteota* 偏低。
- **Panel G（仅含 RM/CRISPR 或完全无防御系统的古菌比例）**：剔除 RM 与 CRISPR-Cas 后，**31.63%** 的古菌基因组未检测到任何其他已知防御系统（对比细菌仅 **2.16%**）；其中 *Huberarchaeota*、*Undinarchaeota* 与 *Thermoplasmatota* 的缺失比例尤为突出。

```mermaid
flowchart LR
    A["GTDB 基因组库 (7,747 古菌 / 40,000 细菌)"] --> B["Prodigal v2.6.3 蛋白组预测"]
    B --> C["PADLOC v2.0.0 (主工具: 剔除 DMS/VSPR)"]
    B --> D["REBASE + MMseqs2 (≥65% id / ≥80% cov)"]
    B --> E["DefenseFinder & CRISPRCasTyper (基准对照)"]
    D --> F["±5 基因邻域规则 (判定 I/II/III/IV/IIG 型 RM)"]
    C --> G["混合最优防御组矩阵 (58,594 古菌 / 521,796 细菌系统)"]
    F --> G
    E -.-> H["质控发现: DF 漏检率高; CCTyper 误判 OMEGA 为 II-D"]
```

## 3. 跨界核心防御组（Core Defensome）与完整度校正

> [!tip] 机制直觉类比：为何古菌“看起来”防御系统更少？——“拼图缺角效应”与“真实极简主义”的剥离
> 宏基因组组装基因组（MAGs）就像一幅缺了若干碎片的拼图：如果一套防御系统由 5–8 个串联基因组成（如多亚基 Type I/III CRISPR-Cas 操纵子），拼图只要在关键位置缺掉一小块（平均完整度 85.2%），整个系统就无法通过完整操纵子判定规则；而单基因防御系统（如 PDCs）只占 1 块碎片，受缺角影响极小。作者通过提取 **≥90% 完整度的高质量子集（HQ-MAGs）** 并拟合**逻辑回归外推至 100% 完整度**，成功将“测序碎片化假象”与“真实生物学差异”剥离开来。

![c4p11_martinez2026_mech2](../attachments/Zotero/martinez-alvarezDiversityEvolutionArchaeal2026/c4p11_martinez2026_mech2.jpg)

> [!tip] 原理插图导读（定制机制图 2）
> 本图浓缩了跨界防御不对称性的定量证据（对应 Fig. 1D–G 与 Fig. 2）：左上 Panel A 直观对比了古菌与细菌的宏观负载（6.1 vs 14.4 套）、非经典防御系统缺失率（31.6% vs 2.2%）及域专有系统数（细菌 75 类 vs 古菌仅 1 类 TPR-Viperin）；左下 Panel B 描绘了古菌 CRISPR-Cas 流行率从早期高估（75–85%）→全量（31.1%）→HQ（51.5%）→100% 完整度推算（~55%）的修正阶梯；右侧 Panel C 给出 28 类核心防御组在全量与 HQ 数据集下的精确横向对照表。

### 3.1 原文 Figure 2 逐层深度拆解

![c4p11_martinez2026_fig2](../attachments/Zotero/martinez-alvarezDiversityEvolutionArchaeal2026/c4p11_martinez2026_fig2.png)

将古菌与细菌各自排名前 20 位的防御系统合并，得到包含 **28 类系统** 的原核**核心防御组（Core Defensome）**。结合全量（左两列：7,747 古菌 vs 40,000 细菌）与高质量子集 HQ（右两列，≥90% 完整度：3,472 古菌 vs 34,273 细菌）的 95% Wilson 置信区间检验，揭示出四大核心规律：

1. **RM 系统在古菌中的“结构性压倒优势”**：RM 在两域中均居首位（全量：古菌 72.83% vs 细菌 75.49%；HQ：古菌 **85.58%** 显著高于细菌 80.49%）。引人注目的是，RM 蛋白占全部古菌防御蛋白的 **38.3%**（细菌仅 13.8%），但这并非因为古菌携带更多 RM 拷贝（实则更少，均拷贝数 **2.0 vs 2.9**），而是因为古菌中其他已知非 RM 防御系统严重匮乏，从而被动拉高了 RM 的相对权重。
2. **CRISPR-Cas 与 SoFic 对完整度最敏感，但古菌 CRISPR-Cas 真实流行率远低于历史认知**：
   - 当过滤至 HQ 基因组（≥90% 完整度）时，古菌 CRISPR-Cas 从 31.55%（正文文本报告 31.1%）跃升至 **51.45%**（高于 HQ 细菌的 41.98%），SoFic 从 25.08% 升至 **31.07%**（细菌为 43.08%）。
   - 逻辑回归外推至 **100% 完整度** 后，古菌 CRISPR-Cas 估计流行率为 **~55%（95% CI: 53.1–56.7%）**，细菌为 **~43%（95% CI: 42.7–43.8%）**。这与同期独立研究估计的 52% 高度吻合，彻底纠正了基于早期 RefSeq 培养株得出的 75–85% 历史高估。
3. **15 类经实验验证核心系统中，仅 Viperin 在全量即高于细菌**：在 15 类已实验确证的抗病毒系统中，**[[毒蛇蛋白|Viperin]]** 是唯一在全量数据集中就高于细菌的系统（4.63% vs 1.96%；HQ：5.38% vs 1.89%）。经完整度校正（HQ）后，**RM***（85.58% vs 80.49%）、**CRISPR-Cas**（51.45% vs 41.98%）、**[[DNA硫代磷酸化|DNA Phosphorothioation, PT]]**（7.51% vs 6.24%）与 **[[原核生物阿尔戈蛋白|Prokaryotic Argonaute, pAgo]]**（6.33% vs 3.94%）也呈现古菌显著富集；其余已验证系统（SoFic、AbiE、CBASS、PD-T4-6、dXTPase、Mokosh、Gabija、Wadjet、AbiD、Zorya 等）均由细菌主导。
4. **“细菌专有”与“古菌极简”的悬殊对照**：全数据集共检出细菌 269 类、古菌 197 类（占总数的 73.2%）。其中 **75 类系统仅见于细菌**（占细菌全部命中的 3.15%），例如 dXTPase（HQ 细菌 21.74% vs 古菌 0%）、Zorya（11.1% vs 0%）、AbiD（11.28% vs 0.06%）与 PDC-S12（25.13% vs 0%）在古菌中几乎绝迹；相反，**唯一古菌专有系统**仅为与四肽重复结构域（TPR）蛋白偶联的 **TPR-Viperin**。

### 3.2 古菌核心防御系统横向对比速查表（完整参数提取）

| 系统名称 | 分子机制与核心结构域 | 实验验证状态 | All 古菌 (%) | HQ 古菌 (%) | HQ 细菌 (%) | 系统发育起源与 HGT 特征 | 生态/谱系富集与 OGT 响应 |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- | :--- |
| **RM*** | 限制内切酶 (R) + 甲基转移酶 (M) ± 特异性亚基 (S)，识别并切割未修饰外源 DNA | 已验证（经典） | 72.83 | **85.58** | 80.49 | 高度动态水平转移（前人已详述） | 占古菌防御蛋白 38.3%；OGT 每升 10 °C 下降 **−13.2%**（$P<0.001$）；DPANN 匮乏 |
| **CRISPR-Cas** | RNA 引导适应性免疫；古菌以 **Type I (~72%)** 与 **Type III (~26%)** 为主，Type VI 缺失 | 已验证（经典） | 31.55 | **51.45** | 41.98 | 古老原核/古菌核心贡献 | OGT 每升 10 °C 上升 **+35.7%**（$P<0.001$）；超嗜热 *Methanobacteriota_B* >80% |
| **PDC-S01** | ATPase 域融合 **PD-(D/E)-X-K** 核酸内切酶超家族域（单基因） | 待验证（PDC） | 31.81 | **37.28** | 19.56 | 多次跨域 HGT + 域特异性分化；古菌占总命中 25%（9,986 拷贝） | 全原核第 4 大系统；*Thermoplasmatota* 与 *Halobacteriota* 富集 |
| **SoFic** | 单蛋白 Fic 结构域 AMP 化修饰效应因子 `[背景补充]` | 已验证 | 25.08 | 31.07 | **43.08** | **细菌起源**，多次细菌→古菌 HGT | OGT 每升 10 °C 骤降 **−42.2%**（$P<0.001$）；DPANN 富集、Asgard 匮乏 |
| **PDC-S27** | ATPase 域融合 **PD-(D/E)-X-K** 核酸酶域（AAA-ATPase 外群定根） | 待验证（PDC） | 16.54 | **26.68** | 5.43 | **细菌起源**后传入古菌大规模扩张；古菌占总命中 43%（3,503 拷贝） | HQ 古菌为细菌近 5 倍；*Thermoplasmatota* 富集 |
| **PDC-S70** | 编码 **PIN 核酸酶结构域**（单基因紧凑效应蛋白） | 待验证（PDC） | 13.21 | **18.99** | 4.96 | **深层古菌起源**，随后多次输出至细菌；古菌占总命中 **56%** | *Asgardarchaeota* 等谱系显著富集 |
| **PDC-S09** | 单基因嵌入候选系统（具体结构域原文未报告） | 待验证（PDC） | 12.87 | **19.13** | 8.88 | 细菌为主，经 HGT 进入古菌（分化有限） | *Asgardarchaeota* 富集 |
| **AbiE** | **IV 型毒素-抗毒素（TA）**系统（AbiEii 核苷酸转移酶毒素触发[[流产感染|Abortive Infection, Abi]]） | 已验证 | 11.50 | 11.07 | **27.32** | **细菌祖先**，但古菌支系独立聚簇（提示宿主靶标域特异性） | DPANN 与 *Thermoplasmatota* 富集；*Thermoproteota* 匮乏 |
| **PDC-M05** | **M05A 核苷酸转移酶 + HEPN 结构域蛋白**（类 HEPN-MNT TA 模块） | 待验证（PDC） | 5.92 | **4.25** | 1.65 | **疑似古菌起源**；古菌占全原核命中 **59%**（最高） | 罕见古菌起源候选系统，抗病毒功能待实验确证 |
| **Viperin** | Radical SAM 酶催化合成修饰核苷酸链终止子阻断病毒聚合酶 `[背景补充]`；含古菌专有 TPR-Viperin | 已验证 | **4.63** | **5.38** | 1.89 | **古菌深层祖先**；最大真核簇与含 Asgard 的古菌支互为姐妹群 + 细菌→真核 HGT | *Asgardarchaeota*（3.6% 基因组）贡献 **7.4%** 古菌 Viperin |
| **PT (Dnd)** | DndABCDE 在 DNA 骨架引入硫代磷酸修饰并偶联核酸酶切割未修饰外源 DNA `[背景补充]` | 已验证 | 4.62 | **7.51** | 6.24 | **细菌起源**，但 DndCD 树呈现罕见的**高度域间分离** | 与 OGT 呈极弱负相关（$R^2 < 1\%$） |
| **CBASS** | CD-NTase 环化酶合成环状寡核苷酸第二信使激活下游效应蛋白触发流产感染 `[背景补充]` | 已验证 | 4.04 | 6.16 | **15.13** | **细菌起源**（OAS 定根）；多次细菌→古菌 HGT；真核 cGLR 嵌套于细菌支 | *Asgardarchaeota* 与 *Thermoplasmatota* 富集；与 OGT 极弱负相关（$R^2 < 1\%$） |
| **Argonaute (pAgo)** | 核酸引导核酸切割（PIWI 域）；分为 Long-A、Long-B、Short 与 COG1431 亚型 | 已验证 | 3.76 | **6.33** | 3.94 | **古菌 Long-A 起源**，直接孕育真核 eAgo；伴随跨界 HGT | *Asgardarchaeota*（3.6% 基因组）贡献 **16%** 古菌 pAgo；与 OGT 弱正相关（$R^2 < 1\%$） |
| **Thoeris / BREX / Gabija / Mokosh / Wadjet / Zorya** | Thoeris（原文未进入 Top 28 核心组，未单独报告古菌流行率）；BREX（2.93%→HQ 5.72%）；Gabija（HQ 2.89%）；Mokosh（HQ 1.01%）；Wadjet（HQ 1.62%）；Zorya（HQ 0%） | 已验证 | 0.05–2.93（Thoeris 原文未报告） | 0–5.72 | 4.89–18.27 | 绝大多数显著偏向细菌域（BREX 在 HQ 古菌略高于细菌：5.72% vs 4.89%） | 除 BREX 外，在古菌中高度稀缺或近乎缺失 |

## 4. 古菌免疫策略的谱系分化与生态-温度驱动力

> [!tip] 机制直觉类比：为何极端嗜热古菌偏爱 CRISPR-Cas，而极简共生古菌（DPANN）却弃用它？
> 这好比不同作战环境下的**单兵装备负重权衡**：
> 1. **超嗜热热泉环境（OGT ≥80 °C）**中病毒丰度高但病毒种类多样性较低，就像面对“高频出现但型号固定的敌军无人机”——投入较高基因维护成本打造一套带“黑名单记忆库”的精确防空雷达（CRISPR-Cas）收益极高，因此 OGT 每升高 10 °C，CRISPR-Cas 丰度激增 **+35.7%**。相反，依赖细胞代谢或温敏酶活的 SoFic 则在高温下急剧萎缩（**−42.2%/10 °C**）。
> 2. **DPANN 共生/寄生古菌**基因组极度精简（类似只有轻型底盘的侦察艇），根本背不动动辄 6–10 kb 的多亚基 CRISPR-Cas 或大型 RM 操纵子，因此与宿主依赖细菌（如衣原体、*Patescibacteria*）发生**趋同演化**，转而装备轻量级、单基因的 AbiE、SoFic 与 PDCs。

![c4p11_martinez2026_mech3](../attachments/Zotero/martinez-alvarezDiversityEvolutionArchaeal2026/c4p11_martinez2026_mech3.webp)

> [!tip] 原理插图导读（定制机制图 3）
> 本图将古菌免疫的谱系异质性与宏观统计驱动力整合于同一视角（对应 Fig. 3、Fig. 4 及 Supplementary Figs. 4 & 8）：顶部五张卡片提炼了 DPANN、*Halobacteriota*、*Thermoproteota*、*Thermoplasmatota* 与 *Asgardarchaeota* 五大代表谱系的免疫配置画像；底部 Panel A 展示了负二项 GLM 测得的 OGT 反向驱动效应（CRISPR-Cas +35.7% vs RM −13.2% vs SoFic −42.2%）；Panel B 概括了古菌 CRISPR-Cas 的 I/III 型主导与 VI 型缺失特征；Panel C 揭示了跨界方差分解（基因组大小 20% + 生命域 2% + **未解释 78.3%**）与全因子模型解释度（古菌 38.5% vs 细菌 36.6%）。

### 4.1 原文 Figure 3 与 Figure 4 逐 Panel 深度拆解

![c4p11_martinez2026_fig3](../attachments/Zotero/martinez-alvarezDiversityEvolutionArchaeal2026/c4p11_martinez2026_fig3.png)

- **Figure 3（8 类已验证核心防御系统在 17 个古菌门中的偏倚缩减逻辑回归估计）**：
  - 整体呈现典型的**“斑块状（Patchy）”分布**，这是防御系统以高频 HGT 而非严格垂直遗传演化的标志。
  - **Halobacteriota（嗜盐/产甲烷古菌）**：名副其实的“全副武装”门类，在 RM、CRISPR-Cas、SoFic、Viperin、PT、CBASS、pAgo 与绝大多数 PDCs 上均显著高于或接近古菌均值，仅少数系统（如 Mokosh、PDC-S07）偏低。
  - **DPANN 超门**（含 *Nanoarchaeota*、*Micrarchaeota*、*Aenigmatarchaeota*、*Iainarchaeota*、*Nanohaloarchaeota*、*Huberarchaeota* 等）：RM 与 CRISPR-Cas 普遍显著低于均值，但反向富集 **AbiE**、**SoFic** 及多种单基因 PDCs。
  - **Thermoproteota**：非经典系统（SoFic、AbiE、CBASS）整体偏低，但保留高水平的 RM、CRISPR-Cas 与 pAgo。
  - **Thermoplasmatota**：CRISPR-Cas 显著匮乏，但通过 RM、AbiE、Viperin、CBASS 及 PDC-S01/S27/S04 实现替代防御补偿。
  - **Asgardarchaeota**：显著富集 **RM、Viperin、CBASS、pAgo** 及 PDC-S70/S09，而 SoFic 与其余多数 PDCs 显著偏低。

![c4p11_martinez2026_fig4](../attachments/Zotero/martinez-alvarezDiversityEvolutionArchaeal2026/c4p11_martinez2026_fig4.png)

- **Figure 4A（古菌门/纲水平 CRISPR-Cas 流行率）**：清晰展示了温度生态型与谱系的交互作用——超嗜热门 **Methanobacteriota_B** 流行率最高（>80%），*Thermoproteota* 与 *Halobacteriota* 内的嗜热纲（如 *Archaeoglobi*、*Thermoprotei*）均超过 **50%**，远高于各自同门的中温纲（分别仅 10–25% 与 0–37%）；中温古菌中的亮眼特例是 **Altiarchaeota**（~50%）。与之相反，所有带星号（`*`）的 DPANN 谱系在任何温度区间均极度匮乏 CRISPR-Cas。
- **Figure 4B（古菌 CRISPR-Cas 亚型组成，n=2,934 检出位点）**：与经典分类一致，**Type I** 与 **Type III** 占据绝对主导，**Type II** 与 **Type IV** 极为稀少，**Type V** 零星见于 *Nanoarchaeota*、*Micrarchaeota* 等门类，而靶向 RNA 的 **Type VI（Cas13）在全古菌中完全缺失**。值得注意的是，III-G 与 IV-C 虽在本数据集中仅见于古菌，但因缺乏抗病毒实验验证，作者审慎地未将其归类为“古菌专有防御系统”。

### 4.2 基因组大小与宏观因子的方差分解

- **基因组大小并非唯一解释**：古菌平均基因组长度仅为细菌的一半（**1.8 Mb vs 3.8 Mb**）。Spearman 秩相关显示，基因组大小与防御系统数量在细菌中呈中度相关（$\rho = 0.476, P < 2.2 \times 10^{-6}$），在古菌中呈弱相关（$\rho = 0.388, P = 1.169 \times 10^{-8}$）；线性回归仅解释 **21.8%** 的方差（$R^2 = 0.218, F_{(1,47745)} = 13,330, P < 0.001$）。
- **控制大小后细菌仍显著更高**：提取线性回归残差进行 Wilcoxon 检验（$W = 1.47, P < 0.001$）及按每 Mb 归一化密度比较后，细菌防御密度仍显著高于古菌。`vegan::varpart` 方差分解表明：基因组大小解释 **20%**，生命域解释 **2%**，高达 **78.3%** 的方差未被这两项解释。
- **全因子模型上限**：将对数基因组大小、门分类、完整度与 OGT（仅古菌）全部纳入负二项 GLM 后，总解释度（Nagelkerke 伪 $R^2$）在古菌中为 **38.5%**、细菌中为 **36.6%**。这证明 HGT 动态、MGE 互作、共生缩减、局域病毒压力以及方法学检测盲区才是塑造古菌免疫组的主导力量。

## 5. 三域免疫演化桥梁：古菌祖先贡献与细菌主导 HGT

> [!tip] 机制直觉类比：真核固有免疫是一台“跨界拼装的精密仪器”
> 如果把人类与真核生物的细胞自主固有免疫系统比作一台现代计算机：它的**主板底盘与核心 RNA 调控处理器（eAgo）以及关键抗病毒协处理器（主支 Viperin）**，直接继承自真核生物的古菌近亲（阿斯加德古菌所在的深层古菌祖先）；而它的**大量外设与警报信号总线（如 cGAS/cGLR 环状核苷酸通路、多支次生 Viperin 等）**，则是通过细菌域庞大的生态基因库经高频水平基因转移（HGT）“即插即用”装配进来的。古菌之所以在跨界输出中处于弱势，很大程度上因为古菌的全球生物量仅约为细菌的 **10%**——基因池规模与相遇频率的物理不对称，天然决定了“细菌 → 古菌/真核”的主导基因流向。

![c4p11_martinez2026_mech4](../attachments/Zotero/martinez-alvarezDiversityEvolutionArchaeal2026/c4p11_martinez2026_mech4.webp)

> [!tip] 原理插图导读（定制机制图 4）
> 本图基于 IQ-TREE 2 最大似然系统发育分析（对应 Fig. 5A–F 与 Discussion），绘制了细菌、古菌（含阿斯加德古菌枢纽）与真核固有免疫之间的基因流向全景图：左侧 Panel A 量化了全球生物量不对称（细菌 ~90% vs 古菌 ~10%）如何驱动细菌→古菌/真核主干 HGT，同时突出阿斯加德古菌以仅 **3.6%** 的基因组占比贡献了 **16%** 古菌 pAgo 与 **7.4%** 古菌 Viperin 的真核桥梁角色；右侧 Panel B 逐一总结了六大核心家族的演化树模型与拓扑特征。

### 5.1 原文 Figure 5 逐 Panel 深度拆解

![c4p11_martinez2026_fig5](../attachments/Zotero/martinez-alvarezDiversityEvolutionArchaeal2026/c4p11_martinez2026_fig5.png)

作者使用 CD-HIT（65% 阈值去冗余）+ MAFFT (`--localpair`) + TrimAl (`-gt 0.3`) + IQ-TREE 2（1,000 次 UFBoot 与 aLRT，节点圆点标示支持度 ≥70%）重建了除 RM 与 CRISPR-Cas 外的六大核心已验证系统演化树（蓝 = 细菌、红 = 真核、绿 = 古菌、粉 = 阿斯加德古菌）：

- **Panel A（SoFic，模型 `LG+F+R6`，中点定根）**：细菌分支呈辐射状占据绝对主导，古菌分支（绿色）零散嵌入细菌演化树多处，典型反映**细菌起源与多次独立的细菌 → 古菌 HGT**。
- **Panel B（Viperin，模型 `LG+R10`，以 MoaA 为外群定根）**：呈现深层古菌祖先根部，最大的真核 Viperin 单系簇（红色）与包含绝大多数阿斯加德古菌（粉色）在内的古菌支互为姐妹群，支持**真核主支 Viperin 起源于古菌**（尽管当前拓扑尚不足以锁定单一古菌门）。同时树上亦可见若干细菌 → 真核 HGT 事件（与 Culbertson & Levin 2023 一致）；但与 Shomar et al. (2024) 报道的“古菌与细菌严格分域”不同，本研究扩大采样后**未观察到严格的域间界线**。
- **Panel C（CBASS 环化酶，模型 `LG+F+R9`，以 OAS 为外群定根）**：细菌分支构成主干，真核 cGLR（红色）嵌套于细菌支系之内，古菌 CBASS 呈多点散在分布，支持**细菌起源与多次细菌 → 古菌/真核 HGT**。
- **Panel D（Argonaute PIWI 域，模型 `LG+F+R8`，中点定根）**：外圈色带标注了 DefenseFinder 亚型（Long-A、Long-B、Short、COG1431）。绝大多数阿斯加德古菌（粉色）落入 **Long-A 亚型**支系，且真核 eAgo（红色）直接源自该古菌 Long-A 分支，强有力地支持**真核 RNAi 核心酶 eAgo 的古菌起源**。
- **Panel E（AbiE，AbiEii 亚基，模型 `LG+R6`，中点定根）**：虽然宏观根源位于细菌域，但古菌 AbiE 分支并未完全打散在细菌中，而是**趋向独立聚簇**。由于 AbiE 属于通过作用于未知细胞靶标诱导流产感染的 IV 型 TA 系统，这种独特的“域内聚簇”提示古菌与细菌细胞内靶标存在**域特异性兼容壁垒**。
- **Panel F（DNA 硫代磷酸化 PT，串联 DndC+DndD，模型 `LG+R+R10`，中点定根）**：同样源于细菌，但古菌支系与细菌支系展现出罕见的**高度域间分离**，暗示跨界转移频率受限或转移后经历了强烈的宿主适应性分化。

```mermaid
flowchart TB
    B["细菌域 (Bacteria: ~90% 全球原核生物量)"]
    A["古菌域 (Archaea: ~10% 生物量)"]
    ASG["Asgardarchaeota (占古菌 3.6%: 贡献 16% pAgo / 7.4% Viperin)"]
    E["真核细胞自主固有免疫 (Mosaic Innate Immunity)"]

    A --> ASG
    B -->|"高频 HGT (SoFic / CBASS / AbiE / PT / PDC-S27)"| A
    A -.->|"罕见反向输出 (PDC-S70 / PDC-M05 / Viperin)"| B
    B ==>|"细菌主导贡献 (cGAS-cGLR / 次生 Viperin HGT)"| E
    ASG -->|"古菌祖先桥梁 (Long-A pAgo → eAgo / 主支 Viperin 姐妹群)"| E
```

## 6. “嵌入关联”单基因候选防御系统（PDCs）的古菌富集与起源

> [!tip] 机制直觉类比：超越“防御岛”——在免疫系统的“夹层”中寻找隐藏防线
> 传统挖掘新防御系统遵循“防御岛（Guilt-by-Association）”法则，即在已知大防御系统的隔壁找邻居；但古菌中大量精简系统根本不住在大型防御岛里。Payne et al. (2024) 提出的**嵌入关联（Guilt-by-Embedding）**策略如同在城墙砖缝（已知防御系统的内部插入热点，如 Hma 内部）中搜寻独立防御单元，一举发现了大批单基因[[嵌入关联候选防御系统|Putative Defense Candidates, PDCs]]。本研究首次在古菌全域中证明：这批单基因 PDCs 不仅是古菌核心防御组的半壁江山（前 10 占 6），更蕴藏着罕见的**古菌原生免疫创新**。

![c4p11_martinez2026_mech5](../attachments/Zotero/martinez-alvarezDiversityEvolutionArchaeal2026/c4p11_martinez2026_mech5.webp)

> [!tip] 原理插图导读（定制机制图 5）
> 本图解析了四大古菌高度富集 PDC 家族的分子结构域架构、跨界定量占比与 IQ-TREE 系统发育归属（对应 Results 与 Supplementary Fig. 10）：PDC-M05（59% 命中在古菌）与 PDC-S70（56% 命中在古菌）构成罕见的古菌起源候选题；PDC-S01（9,986 拷贝，全原核第 4 大系统）展现多次跨域转移与域特异性分化；而 PDC-S27（HQ 古菌 26.68% vs 细菌 5.43%）则揭示了“细菌起源 → 古菌剧烈扩张”的反向生态适应范例。

### 6.1 四大古菌富集 PDCs 的分子架构与演化机制拆解

1. **PDC-M05（古菌富集度之冠：占全原核命中 59%）**：
   - **分子架构**：由 **M05A 核苷酸转移酶（Nucleotidyltransferase）** 与 **HEPN 结构域蛋白** 组成双组分模块。该架构与经典原核 **HEPN-MNT 毒素-抗毒素（TA）系统** 高度相似——在已知 HEPN-MNT 体系中，MNT 转移酶通过寡聚 AMP 化修饰中和 HEPN 核糖核酸酶的细胞毒性，感染触发后释放 HEPN 切割 RNA 实施防御 `[背景补充]`。
   - **演化意义**：基于 M05A 亚基的 IQ-TREE 演化树（`LG+F+R7`）强力支持其**古菌起源**，是亟待实验确证的古菌原生免疫候选系统。
2. **PDC-S70（深层古菌起源并多次反向输出至细菌：占全原核命中 56%）**：
   - **分子架构**：编码单个紧凑的 **PIN 核酸酶结构域**（常见于毒素-抗毒素系统与 RNA 降解模块 `[背景补充]`）。
   - **演化意义**：HQ 古菌流行率高达 **18.99%**（细菌仅 4.96%），在 *Asgardarchaeota* 中亦显著富集；系统发育树（`LG+R9`）显示深层古菌起源信号，并伴随**多次由古菌向细菌的水平转移**。
3. **PDC-S01（全原核第 4 大防御系统：古菌检出 9,986 拷贝 vs 细菌 29,494 拷贝）**：
   - **分子架构**：**ATPase 结构域**融合 **PD-(D/E)-X-K 核酸内切酶超家族域**（经典限制酶与修复核酸酶催化折叠 `[背景补充]`），指向 ATP 驱动的核酸靶向切割机制。
   - **演化意义**：占全部命中的 25%，HQ 古菌流行率达 **37.28%**（远高于细菌 19.56%），经历多次跨域转移后在两域分别发生域特异性分化，讨论部分将其与 S70、M05 并列为可能具古老古菌起源的三大核心 PDC。
4. **PDC-S27（细菌起源但在古菌剧烈扩张：古菌检出 3,503 拷贝 vs 细菌 4,562 拷贝）**：
   - **分子架构**：同样为 **ATPase + PD-(D/E)-X-K** 融合架构，但以 AAA-ATPase（`PF00004`）为外群定根的演化树（`LG+F+R9`）清晰表明其**起源于细菌**，随后传入古菌并在 *Thermoplasmatota* 等谱系中实现近 5 倍于细菌的流行率扩张（HQ 26.68% vs 5.43%）。

> [!warning] 严谨性边界提示：单基因 PDCs 的待验证风险
> 原文特别强调：虽然部分 Hma 嵌入候选（如 **HEC-06**，HQ 古菌 10.14% vs 细菌 13.4%）已在实验中证实抗病毒活性，但核心防御组中的大多数 PDCs（包括 S01、S27、S70、M05）**目前尚缺乏直接的抗病毒实验验证**。此外，单基因系统因存在广泛的结构域共享（如 ATPase、PIN、HEPN 域亦参与非防御细胞过程），在同源注释中比多基因操纵子更容易出现非防御蛋白误分类风险。

## 7. 古菌免疫“暗物质”与病毒反防御（Anti-Defense）博弈前沿

![c4p11_martinez2026_mech6](../attachments/Zotero/martinez-alvarezDiversityEvolutionArchaeal2026/c4p11_martinez2026_mech6.webp)

> [!tip] 原理插图导读（定制机制图 6）
> 本图总结了 Discussion 中的核心洞见与未来研究路线图：左侧 Panel A 拆解了导致古菌防御“表观匮乏”（31.6% 缺失非 RM/CRISPR、78.3% 方差未解）的四重原因（数据库 2% 占比、细菌 HMM 偏倚、独特细胞包膜与信息处理机器、10% 全球生物量）；右侧 Panel B 勾勒了四大破局范式——三维结构引导检索、机器学习（DefensePredictor）+ 嵌入关联、MGE/质粒热点探索以及基于古菌病毒调控基序的[[抗CRISPR蛋白|Anti-CRISPR, Acr]]/反防御基因反向挖掘。

### 7.1 古菌病毒反防御（Anti-Defense）现状与“以矛寻盾”策略

- **研究滞后现状**：与细菌噬菌体中已鉴定的上百种抗防御蛋白相比，古菌病毒编码的防御抑制因子迄今发现极少（正文引用主要集中在靶向硫化叶菌 *Sulfolobus* Type I-A、I-D 与 Type III-B CRISPR-Cas 的少数 Acr 蛋白，如 Bhoobalan-Chitty et al. 2019、Lin et al. 2023）。
- **调控基序反向挖掘新范式**：Xu Peng 团队近期开发的**古菌病毒调控序列挖掘策略**（Bhoobalan-Chitty et al. 2024, *Nat Commun*）利用古菌病毒早期表达反防御基因特有的启动子/调控基序，无需序列同源性即可发现数百个新型候选反防御基因。未来将该策略与古菌宿主原生/近缘遗传验证体系结合，有望通过“病毒反防御之矛”反向锚定全新未知的“古菌专有免疫之盾”。
- **MGE 热点拓展**：超越传统染色体防御岛，深入挖掘古菌质粒（如携带 CRISPR-Cas 或与宿主发生剧烈互作的 *Sulfolobus* 接合质粒 pKEF9）与前病毒/病毒卫星中的免疫热点，是揭示古菌免疫暗物质的关键路径。

## 8. 综合评价与对基因组工程的启示

> [!info] 顶刊视角批判性评价（Strengths & Limitations）
> - **核心优势**：（1）迄今规模最大、分类学最均衡的古菌防御组普查（7,747 株，新增 10 个 GTDB 门），彻底打破了 RefSeq 培养株偏倚；（2）方法学极为严谨——不仅发现并修补了 PADLOC/DefenseFinder 对古菌 RM 的严重漏检，还识别出 CRISPRCasTyper 将 OMEGA 误判为 Type II-D 的陷阱，并用 HQ-MAGs 与逻辑回归外推精准剥离了测序完整度假象；（3）统计建模规范（偏倚缩减逻辑回归、负二项/零截断跨栏模型、方差分解、IQ-TREE 2 严格定根）。
> - **主要局限**：（1）仍高度依赖基于序列同源的 HMM（PADLOC），未能整合大规模 AlphaFold/Foldseek 三维结构检索，因此对序列极度发散的古菌专有免疫系统仍存盲区；（2）古菌富集的核心 PDCs（PDC-S01、S27、S70、M05）尚未开展古菌宿主内的实验抗病毒验证；（3）未对古菌病毒（Archaeal virome）的局域丰度与多样性进行直接配对量化，78.3% 的跨界方差仍属推论空间。
> - **对基因组编辑与工具挖掘的直接启示**：
>   1. **警惕 OMEGA/CRISPR 注释混淆**：在古菌宏基因组中筛选新型紧凑型 Type II（Cas9）编辑工具时，切勿直接轻信 CRISPRCasTyper 的 Type II-D 标注——其中大量实为 **IS200/IS605 家族 OMEGA（IscB-HEARO）系统**，需结合转座酶邻域与 ωRNA 结构进行严格区分。
>   2. **热稳定基因编辑与核酸酶富矿**：超嗜热古菌（如 *Methanobacteriota_B*、*Thermoproteota*）不仅高度富集热稳定 Type I/III CRISPR-Cas 与 pAgo（OGT 正相关），更蕴藏海量单基因 **ATPase-PD-(D/E)-X-K（PDC-S01/S27）**、**PIN（PDC-S70）** 与 **HEPN-NTase（PDC-M05）** 候选效应蛋白，为开发耐高温、极简尺寸的新型核酸操控元件提供了全新宝库。

## 9. 高阶自测题（科研深度检验）

> [!question] 自测题 1（方法学与假阳性陷阱）
> 在对 7,747 株古菌进行防御系统注释时，为何作者既没有直接采用 DefenseFinder 的默认结果，也没有采用检出率最高（29.7%）的 CRISPRCasTyper 结果来定量古菌 CRISPR-Cas 流行率？请分别说明背后的两类方法学偏倚及其工程修正方案。

> [!success]- 点击展开参考解析
> 1. **DefenseFinder 的严重假阴性偏倚（细菌中心 HMM）**：在剔除未发表 PDCs 后，PADLOC 在古菌中检出的独有防御蛋白数量是 DefenseFinder 的 **4.7 倍**（33,361 vs 7,100），且两者对古菌 RM 系统的检出率分别仅 32.9% 与 26.5%（远低于 REBASE 参考的 81%）。原因是现有工具的 HMM 谱主要基于细菌大数据集构建，对序列高度发散的古菌同源物灵敏度严重不足。**修正方案**：非 RM 系统采用覆盖度更高的 PADLOC v2.0.0（剔除 DMS 与 VSPR），古菌 RM 系统改用自定义 REBASE + MMseqs2（一致度 ≥65%、覆盖度 ≥80%）结合 R 酶上下游 ±5 基因邻域规则，将古菌 RM 检出率恢复至 **72.8%**。
> 2. **CRISPRCasTyper 的假阳性混淆陷阱（OMEGA 误判）**：CRISPRCasTyper 检出率（29.7%）高于 PADLOC（24.5%），但人工复核发现其多检出的条目主要为推定 **Type II-D**，实则大多是 **IS200/IS605 转座子家族的 OMEGA 系统（含 IscB-HEARO）**，而非真正的 CRISPR-Cas 免疫操纵子。因此作者选择假阳性更低且整体覆盖均衡的 PADLOC，并进一步通过 HQ-MAGs（≥90% 完整度，51.5%）与逻辑回归外推至 100% 完整度（**~55%**, 95% CI: 53.1–56.7%）校正 MAG 碎片化影响。

> [!question] 自测题 2（生态驱动与统计解构）
> 既然古菌平均基因组大小（1.8 Mb）仅为细菌（3.8 Mb）的一半，能否将“古菌防御系统更少（6.1 vs 14.4 套）”简单归因于基因组更小？最适生长温度（OGT）对古菌免疫组的影响又为何呈现“全组微弱、单项剧烈”的悖论？

> [!success]- 点击展开参考解析
> 1. **不能简单归因于基因组大小**：虽然基因组大小与防御数量存在正相关（古菌 Spearman $\rho = 0.388$，细菌 $\rho = 0.476$，线性 $R^2 = 0.218$），但：① 控制基因组大小后的残差比较（Wilcoxon $P < 0.001$）与每 Mb 归一化密度均显示细菌仍显著更高；② `vegan::varpart` 方差分解表明基因组大小仅解释 **20%**、生命域仅解释 **2%**，高达 **78.3%** 的跨界方差未被解释；③ 纳入大小、门、完整度与 OGT 的全因子 NB-GLM 也仅解释古菌 38.5% 与细菌 36.6% 的方差。这证明生态病毒压力、HGT 通量、共生缩减与检测盲区才是主因。
> 2. **OGT“全组微弱、单项剧烈”的机制本质**：不同防御系统对温度的响应方向截然相反，在全防御组加总时相互抵消！负二项 GLM 表明，OGT 每升高 10 °C，**CRISPR-Cas 拷贝数剧增 +35.7%**，而 **RM 下降 −13.2%**、**SoFic 骤降 −42.2%**（均为 $P < 0.001$，单项 Nagelkerke 伪 $R^2$ 达 13.4–15.4%）。正负效应相消导致 OGT 对总防御数量贡献微弱，却强烈重塑了古菌在不同温度生境中的免疫策略组合。

> [!question] 自测题 3（三域演化与 PDC 反向输出）
> 比较 Viperin、Argonaute、CBASS、AbiE 与 PDC-S70/M05/S27 在系统发育上的演化轨迹，解释为何真核固有免疫被定义为“跨界镶嵌体”，以及为何古菌向细菌的免疫基因输出如此稀少？

> [!success]- 点击展开参考解析
> 1. **真核固有免疫的“跨界镶嵌”证据**：
>    - **古菌祖先基石**：*Asgardarchaeota* 仅占古菌基因组的 3.6%，却贡献了 **16%** 的古菌 pAgo 与 **7.4%** 的古菌 Viperin。IQ-TREE 演化树支持真核 **eAgo** 直接源自古菌 **Long-A pAgo**（多数 Asgard 序列位于起源支），且最大真核 **Viperin** 簇与含多数 Asgard 的古菌支互为姐妹群。
>    - **细菌主导贡献**：**CBASS**（OAS 定根）明确源自细菌，真核 cGLR 嵌套于细菌支内，古菌 CBASS 系多次细菌→古菌 HGT 获得；同时 Viperin 亦存在多次独立的细菌→真核 HGT。
> 2. **两域内部适应壁垒与罕见古菌反向输出**：细菌起源的 **AbiE**（IV 型 TA）在古菌中独立聚簇（暗示细胞内靶标域特异性），**PT (DndCD)** 呈高度域间分离，**PDC-S27** 虽源于细菌却在古菌剧烈扩张；与之形成鲜明对比的是，**PDC-S70**（PIN 核酸酶，56% 命中在古菌）与 **PDC-M05**（M05A+HEPN，59% 命中在古菌）呈现出罕见的**古菌起源并向细菌输出**的信号。
> 3. **古菌输出稀少的宏观生态机制**：古菌的全球总生物量仅约为细菌的 **~10%**，庞大的生物量与基因组多样性不对称极大限制了古菌作为供体参与跨域相遇与 HGT 的概率，从而在宏观上造就了“细菌 → 古菌/真核”为主导的单向基因流偏倚。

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
