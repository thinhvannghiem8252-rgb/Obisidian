---
title: Exapted CRISPR–Cas12f homologues drive RNA-guided transcription
tags:
- Literature/GeneEditing
- gene-editing/cas12f
- gene-editing/rna-guided-transcription
- gene-editing/crispra
- gene-editing/evolutionary-exaptation
- molecular-biology/sigma-factor
authors:
- Florian T. Hoffmann
- Tanner Wiegand
- Adriana I. Palmieri
- Juniper Glass-Klaiber
- Renjian Xiao
- Stephen Tang
- Hoang C. Le
- Chance Meers
- George D. Lampe
- Leifu Chang
- Samuel H. Sternberg
journal: Nature
year: 2026
published: '2026-05-07'
doi: 10.1038/s41586-026-10166-7
status: 精读完成
related: []
collections:
- 基因编辑/3. CRISPR 编辑拓展与先导编辑
citekey: hoffmannExaptedCRISPRCas12f2026
zotero-key: NZQBFFJT
zotero_uri: zotero://select/library/items/NZQBFFJT
---

# Exapted CRISPR–Cas12f homologues drive RNA-guided transcription

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/NZQBFFJT)
> - **PDF 附件**：[Hoffmann 等 - 2026 - Exapted CRISPR–Cas12f homologues drive RNA-guided transcription.pdf](file:///C:/Users/yang/Zotero/storage/AVAAAX4J/Hoffmann%20%E7%AD%89%20-%202026%20-%20Exapted%20CRISPR%E2%80%93Cas12f%20homologues%20drive%20RNA-guided%20transcription.pdf)
> - **Citekey**：`@hoffmannExaptedCRISPRCas12f2026`

---

> [!abstract] 核心科学突破一页通览
> 细菌转录起始长期被视为由蛋白质因子主导的范式：特定 [[σ 因子|sigma (σ) factor]] 识别固定启动子 DNA 基序（如 `-10` / `-35` 盒）并募集 [[RNA 聚合酶|RNA polymerase (RNAP)]] 全酶。哥伦比亚大学 Samuel H. Sternberg 团队联合普渡大学 Leifu Chang 团队在 *Nature*（2026）报道了一种自然界中全新的 **RNA 引导转录激活机制**：拟杆菌门（Bacteroidetes）中广泛存在一类丧失核酸酶活性的 [[驯化|exapted]] [[失活 Cas12f|nuclease-dead Cas12f (dCas12f)]] 同源体，它们脱离 CRISPR 适应性免疫阵列，与携带独特 [[C 端结构域|C-terminal domain (CTD)]] 的 [[胞外功能 σ 因子|extracytoplasmic function σ factor (ECF σE)]] 基因紧密共演化（$R^2 = 0.78$）。以 *Flagellimonas taeanensis*（*Fta*）系统为代表，dCas12f 结合由其下游直接编码的 85–105 nt 嵌合单链 [[引导 RNA|guide RNA (gRNA)]]，仅需极简的 **`5′-G` [[靶点邻近基序|target-adjacent motif (TAM)]]** 与 14 nt 互补配对即可形成 [[R-环|R-loop]]，随后通过蛋白–蛋白互作直接募集 $\sigma^\mathrm{E}$ 及同源 RNAP 全酶，在**完全无需内源启动子基序**的条件下，于 TAM 下游精确 **45–48 bp（峰值 46 bp）** 处从头（*de novo*）启动转录，实现约 **140 倍** 内源沉默位点激活及正反义双向可编程转录。该发现填补了自然界“类 [[CRISPR 激活|CRISPR activation (CRISPRa)]]”系统的空白，与该团队此前发现的“类 [[CRISPR 干扰|CRISPR interference (CRISPRi)]]”抑制因子 [[TnpB 样失活抑制因子|TnpB-like nuclease-dead repressor (TldR)]] 共同确立了细菌 RNA 引导转录调控的双极范式。

> [!info] 文献元数据与关联资源
> - **英文原标题**：*Exapted CRISPR–Cas12f homologues drive RNA-guided transcription*
> - **作者与单位**：Florian T. Hoffmann, Tanner Wiegand, Adriana I. Palmieri, Juniper Glass-Klaiber, Renjian Xiao, Stephen Tang, Hoang C. Le, Chance Meers, George D. Lampe, Leifu Chang & **Samuel H. Sternberg**（通讯作者，Columbia University / HHMI；结构合作团队为 Purdue University Leifu Chang 实验室）
> - **期刊与日期**：*Nature*（2026），收稿 2025-05-27，接收 2026-01-20，DOI: `10.1038/s41586-026-10166-7`
> - **伴随结构论文**：Xiao, R. et al. *Structural basis of RNA-guided transcription by a dCas12f–$\sigma^\mathrm{E}$–RNAP complex*. *Nature* (`10.1038/s41586-026-10178-3`, 2026)
> - **测序数据与开源代码**：NCBI BioProject `PRJNA1247282`、GEO `GSE293889`；生信脚本托管于 `github.com/sternberglab/Hoffmann_et_al_2026`

## 一、核心工程参数与实验定量速查表

> [!info] 参数提取说明
> 下表严格依据正文、Methods 及 Extended Data Figs. 1–10 提取真实实验数据；原文未明确披露的分子参数（如具体氨基酸残基全长或亲和力 $K_\mathrm{d}$）均标注为“原文未报告”，必要的领域背景标注为 `[背景补充]`。

| 工程维度 | 参数项 | 实测值 / 架构细节（以核心模式系统 *Fta* dCas12f–$\sigma^\mathrm{E}$ 为主） | 数据来源 |
| :--- | :--- | :--- | :--- |
| **系统架构与蛋白元件** | 核心效应蛋白 | 失活 dCas12f（保留 Cas12f 折叠与同源二聚体架构；C 端截短并发生 RuvC 催化位点自然突变，*Fta* 为 S228 / M323，*Cgl* 为 S227 / K322，*Pme* 为 E227 / T322）；精确氨基酸全长**原文未报告**（`[背景补充]` 典型 Cas12f 单体约 400–550 aa，为超微型 V-F 型效应蛋白） | Fig. 1c, Discussion |
| **系统架构与蛋白元件** | 偶联 $\sigma$ 因子 | 非典型 ECF $\sigma^\mathrm{E}$（由 *rpoE* 编码，含同源 $\sigma_2$ 与 $\sigma_4$ 结构域，与 *Fta* $\sigma^{70}$ 同源性 24.4%，并独有额外 C 端结构域 CTD 用于桥接 dCas12f）；精确分子量**原文未报告** | Fig. 1f–g |
| **系统架构与蛋白元件** | 必需转录核心酶 | 同源 *Fta* RNAP 四亚基（`rpoA` / $\alpha$、`rpoB` / $\beta$、`rpoC` / $\beta'$、`rpoZ` / $\omega$）；*Fta* $\sigma^\mathrm{E}$ 与宿主 *E. coli* 内源 RNAP（*Eco*RNAP）不兼容 | Fig. 5a–b, Methods |
| **系统架构与蛋白元件** | 邻近伴随元件 | 螺旋-转角-螺旋蛋白 [[HTH 蛋白|helix-turn-helix (HTH)]]（*hth*）及 `hth` 相关非编码 RNA（`ncRNA`）；两者对 dCas12f 靶点结合与转录激活均**完全非必需** | Fig. 4c–f, Fig. 5b |
| **靶向与识别约束** | TAM 序列要求 | 极简单碱基 **`5′-G` TAM**（*Fta*）；突变至 A/T/C 或单碱基移位均导致转录激活活性彻底丧失 | Fig. 2g–h, Ext. Data Fig. 8d, 9e |
| **靶向与识别约束** | gRNA 架构与长度 | 嵌合单链 gRNA（无 tracrRNA），全长 **85–105 nt**（*Fta* 为 88 nt，*Lby* 为 85 nt，*Lpa* 串联两拷贝为 86 nt 与 89 nt），含 3 个保守茎环支架 + 3′ 端引导区 | Fig. 2c, i, Ext. Data Fig. 3a–c |
| **靶向与识别约束** | 引导区与种子区长度 | 天然引导区 **14–16 nt**；截短实验表明 >10 nt 即可强激活，**14 nt** 达荧光激活峰值；TAM 邻近 **6 nt 种子区**（seed）对靶向识别最为关键 | Fig. 2h, Ext. Data Fig. 8j–k, Methods |
| **靶向与识别约束** | 内源启动子依赖性 | **完全启动子无关（promoter-agnostic）**：156 个天然靶点比对仅见 TAM 下游弱 T 富集区；将靶点下游序列整体打乱（Mut8）后 RFP 激活强度基本不变 | Ext. Data Fig. 8f–h |
| **转录动力学与精度** | TSS 定位窗口 | 严格锁定在 TAM 下游 **45–48 bp** 窄窗口内，多靶点聚合峰值精确位于 **46 bp**；亲和力 $K_\mathrm{d}$ 与起始速率常数 $k_\mathrm{init}$ **原文未报告** | Fig. 5c, e, i |
| **转录动力学与精度** | 链方向可编程性 | 支持**正义与反义双向转录**，转录极性完全由 gRNA 互补链方向决定，甚至可在编码基因体内部（如 *dgoR*、*yidX* 内部）直接从头启动 | Fig. 5g–h |
| **在靶活性与特异性** | 质粒报告基因激活 | 三质粒体系激活 pTarget 的 mRFP1，单细胞流式细胞术检测平均荧光强度提升 **9.5 倍**（靶向 vs. 非靶向对照），与微孔板线性混合标准曲线高度一致（$R^2 = 0.9998$） | Fig. 5b, Ext. Data Fig. 8c, e |
| **在靶活性与特异性** | 染色体沉默位点激活 | 靶向 *E. coli* 沉默基因间区 *yidX* 上游（Target E），RT–qPCR（双引物对，$R^2 = 0.9969$ / $0.9982$）证实转录本上调约 **140 倍**；平铺 7 个 gRNA 中 6/7 成功激活（Target 3 受内源调控因子占位阻断） | Fig. 5e–g, Ext. Data Fig. 9a, d |
| **脱靶与全转录组分析** | ChIP–seq 靶向富集 | 5 个重编程 gRNA（Target A–E）均在 *E. coli* 基因组呈现单一主导富集峰，ChIP–qPCR 富集倍数约 **3,000–6,000 倍**；共表达 *Fta*RNAP 使 Flag-$\sigma^\mathrm{E}$ 富集显著放大并沿下游转录区延伸 | Fig. 4a–c, Ext. Data Fig. 8i |
| **脱靶与全转录组分析** | 全转录组脱靶谱 | Target E RNA–seq（$n = 4$ 生物学重复，DESeq2）全基因组仅检出 **1 处显著脱靶位点**（位于 *tyrS–pdxY* 操纵子上游，具 `5′-G` TAM 及 **11 bp** 引导区匹配），同样在 TAM 下游 ~46 bp 处启动 | Fig. 5f, Ext. Data Fig. 9b |
| **递送体系与验证模型** | 异源重建与原生验证 | 异源模型：*E. coli* K-12 MG1655（RIP/ChIP–seq）与 BL21(DE3)（三质粒：pCDFDuet-1 组成型 J23105/J23119 表达 pEffector + pACYCDuet T7 启动子 0.01 mM IPTG 诱导 pFtaRNAP + pTarget，28 °C 培养 16–24 h）；原生验证：5 株 *F. taeanensis* 与 1 株 *M. rigui* 全基因组测序及总 RNA–seq | Methods, Ext. Data Fig. 4 |
| **关键突变与消融实验** | 组分缺失与位点突变 | $\Delta\text{FtaRNAP}$、$\Delta\text{gRNA}$、$\Delta\text{dCas12f}$、$\Delta\sigma^\mathrm{E}$ 均致激活完全归零；$\Delta\text{HTH}$、$\Delta\text{ncRNA}$、双终止子绝缘子插入（Insulator #1/#2）及下游 50–150 bp 缺失均保留强激活 | Fig. 5b, Ext. Data Fig. 8b |

## 二、演化溯源：从自私转座子到自然界“类 CRISPRa”的二次驯化

> [!tip] 机制直觉类比：拆掉钻头的数控定位机床
> 理解 `TnpB` → `Cas12f` → `dCas12f–σE` 的二次驯化，可将其类比为一台**高精度数控定位钻床**的跨界改造：最初它属于移动转座子（TnpB），依靠“图纸”（$\omega$RNA）定位并钻穿 DNA（RuvC 切割）以维持自身拷贝；随后宿主细菌将其征用为安防系统（CRISPR–Cas12f），通过更换可编程图纸（CRISPR 阵列）专门钻毁入侵噬菌体 DNA；而在拟杆菌门中，演化再次拆掉了它的“钻头”（RuvC 催化位点突变失活与 C 端截短），并在机臂上焊接了一个专属的“机械卡扣”（$\sigma^\mathrm{E}$ 的 CTD 结构域），使其变身为一台**指哪打哪的基因启动点火器**——只要在图纸上指定坐标，就能直接把 RNA 聚合酶精准架设到目标基因上游启动转录。

### 2.1 二次驯化轨迹与结构域重构拆解

![c3p03_hoffmann2026_mech1](../attachments/Zotero/hoffmannExaptedCRISPRCas12f2026/c3p03_hoffmann2026_mech1.webp)

> [!tip] 原理插图导读（图 mech1）
> 该图从左至右串联了 `TnpB` 祖先向 `dCas12f–σE` 演化的三级跳：第一阶段为转座子编码的 `TnpB–ωRNA`（并展示其独立平行驯化出转录抑制因子 `TldR` 的分支）；第二阶段为一次驯化形成的 Type V-F `CRISPR–Cas12f` 免疫系统（单链 $\omega$RNA 分裂为双 RNA `crRNA + tracrRNA`）；第三阶段为二次驯化产物 `dCas12f–σE` 操纵子，重点突出三大分子创新——（1）dCas12f 的 RuvC 失活突变，（2）从 CRISPR repeat-spacer 坍缩回归的 85–105 nt 单链 gRNA，以及（3）$\sigma^\mathrm{E}$ 因子脱离 `FecR` 抗 $\sigma$ 抑制并获得独特 `CTD` 桥接结构域。

作者首先通过迭代 BLASTp 检索 NCBI 非冗余蛋白库，最终构建了包含 **707 个非冗余 dCas12f 同源体**（及 1,487 个含活性 Cas12f 在内的扩展演化树）的系统发育图谱，并同步检索构建了 **823 个单系群 $\sigma^\mathrm{E}$ 同源体**的系统发育树。分析揭示了令人惊叹的演化图景：

1. **RuvC 渐进失活与免疫阵列脱离**：与具完整 RuvC 催化三联体（如 *Un*Cas12f 的 D326 / E422 / D510 与 *Cn*Cas12f 的 D292 / E390 / D467）的活性核酸酶不同，该分支的 dCas12f 普遍发生 C 端截短与活性位点取代（如 *Fta* dCas12f 突变为 S228 / M323），且绝大多数脱离了 CRISPR 阵列。值得注意的是，在另一小分支中，部分仍邻近 CRISPR 阵列的 dCas12f 其预测 gRNA 靶向 RND 外排泵启动子区，暗示存在类似 CRISPRi 的转录抑制功能（Extended Data Fig. 1a–b）。
2. **dCas12f 与 $\sigma^\mathrm{E}$ 的紧密共演化（而非 HTH）**：系统发育树镜像比对（tanglegram）与序列一致性相关性分析证明，`dcas12f` 与 `rpoE`（编码 $\sigma^\mathrm{E}$）呈现高度一致的共演化关系（$R^2 = 0.78$），而邻近的 `hth` 基因仅呈弱连锁（$R^2 = 0.19$），提示 HTH 在进化中经历了频繁的重排与多样化。
3. **$\sigma^\mathrm{E}$ 的“去 FecR 化”与 CTD 获得**：经典拟杆菌门 ECF $\sigma^\mathrm{E}$ 通常与内膜 [[抗 σ 因子|anti-σ factor]]（如 `FecR`）及 `susCD` 跨膜转运基因紧邻，受胞外代谢物刺激触发 FecR 蛋白水解后释放 $\sigma^\mathrm{E}$。然而，一旦 $\sigma^\mathrm{E}$ 在演化上获得独特的 **C 端结构域（CTD）**，便同步丢失了 `fecR` 与邻近 `susCD` 连锁，转而与 `dcas12f` 形成紧密操纵子。更有趣的是，作者在另一罕见分支中发现同样携带 CTD 的 $\sigma^\mathrm{E}$ 与**失活的限制性内切酶样（RE-like）蛋白**紧邻（Extended Data Fig. 1d），说明细菌转录起始系统曾独立多次“征用”来自适应性免疫（Cas12f）与固有免疫（限制性内切酶）的失活核酸酶作为 DNA 定位模块。

![c3p03_hoffmann2026_fig1](../attachments/Zotero/hoffmannExaptedCRISPRCas12f2026/c3p03_hoffmann2026_fig1.webp)

> [!example]- 原文 Fig. 1 逐 Panel 深度拆解（点击展开）
> - **Panel a**：展示转座子 `tnpB–ωRNA` 经由多次驯化衍生出 `CAST`（`Cas12k`）、转录抑制因子 `TldR`、适应性免疫核酸酶 `Cas12a`/`Cas12f`，以及本研究提出的新假说——`rpoE–dcas12f` 驱动 RNA 引导转录激活。
> - **Panel b**：1,487 个 Cas12f/dCas12f 同源体的系统发育树。内环（棕色→红色）清晰标示 RuvC 催化位点从完整到破坏的演进，外环显示 CRISPR 关联（深灰）的丧失与 $\sigma^\mathrm{E}$（蓝色）、HTH（黄色）关联的同步获得；红圆点标出本研究筛选测试的 16 个代表性系统（含核心模型 *Fta*、*Lpa*、*Cgl*、*Lby*）。
> - **Panel c**：AlphaFold 3 结构预测放大对比。上方 *Un*Cas12f（PDB: 7L49）与 *Cn*Cas12f 呈现完整酸性催化三联体；下方 *Fta*（S228/M323）、*Cgl*（S227/K322）、*Pme*（E227/T322）dCas12f 保留核心折叠但催化口袋已完全破坏。
> - **Panel d**：4 个代表性 `dCas12f` 基因座（*Fta*、*Lpa*、*Cgl*、*Lby*）的保守 `hth–rpoE–dcas12f` 操纵子排列（部分如 *Lby* 紧邻 `susC`）。
> - **Panel e**：`dCas12f` 分别与 $\sigma^\mathrm{E}$（左）和 `HTH`（右）的系统发育树连线对比，直观印证 `dCas12f–σE` 的强平行共演化与 `HTH` 的高频水平交换。
> - **Panel f**：823 个 $\sigma^\mathrm{E}$ 同源体的系统发育树。黄色高亮扇区精准对应独特 **CTD 结构域的获得**，该扇区外环几乎完全由 `dCas12f` 关联（红色）占据，而外部经典分支（1–4）则保留 `FecR` 与 `SusCD` 连锁。
> - **Panel g**：*Fta* 三种 $\sigma$ 因子的 AlphaFold 3 结构与结构域对比。$\sigma^{70}$ 具完整 $\sigma_1$–$\sigma_4$，非偶联 $\sigma^\mathrm{E}$ 仅含 $\sigma_2$ 与 $\sigma_4$，而 `dCas12f` 偶联 $\sigma^\mathrm{E}$ 在 $\sigma_4$ 下游独增一个折叠良好的黄色 **CTD** 模块。

## 三、实验发现：嵌合单链 gRNA、极简 5′-G TAM 与天然调控网络

### 3.1 RIP–seq 与 ChIP–seq 联用解码 RNA/DNA 底物

作者从系统发育树中挑选了 **16 个多样性 dCas12f–$\sigma^\mathrm{E}$ 系统**，将其 `rpoE`、`dcas12f`、`hth` 及上下游非编码区克隆至 `pCDFDuet-1` 表达载体（`pEffector`），在 *E. coli* K-12 MG1655 中利用 3×Flag 标签开展高通量 **[[RNA 免疫共沉淀测序|RIP–seq]]** 与 **[[染色质免疫共沉淀测序|ChIP–seq]]**，并结合原生菌株 *F. taeanensis*（MCCC 1K06699 / sSL4759）的全基因组测序与总 RNA–seq 进行交叉验证：

- **单链嵌合 gRNA 的明确边界**：RIP–seq 在 `dcas12f` 编码区紧邻下游富集到边界极为清晰的 RNA 分子，长度集中在 **85–105 nt**（*Fta* 88 nt，*Lby* 85 nt），部分同源体（*Lpa*、*Pum*）甚至串联编码 2–3 个高度相似的 gRNA。结构折叠与保守性分析表明，该 gRNA 不需要 `tracrRNA`，由 5′ 端 **3 个保守茎环支架（Stem-loop 1–3）** 与 3′ 端 **14–16 nt 引导区**组成，形态上更接近 `TnpB` 的单链 $\omega$RNA。
- **CRISPR 阵列向单链 gRNA 坍缩的活化石**：在 *Sphingobacterium* sp. DR205 的 `rpoE–dcas12f` 基因座中，作者同时发现了完整单链 gRNA 与不连续的退化 CRISPR 阵列，且 CRISPR 重复序列与 gRNA 支架区高度同源（Extended Data Fig. 3d, 6f），强有力地支持了“$\omega$RNA（单链）→ crRNA + tracrRNA（双链）→ 嵌合单链 gRNA（再次坍缩）”的精妙演化闭环。
- **极简 `5′-G` TAM 的精准解码**：异源 ChIP–seq 在 *E. coli* 基因组上捕获到数百个由天然 gRNA 错配结合产生的脱靶峰（如 *Fta* $n = 238$，*Lby* $n = 302$，*Lpa* $n = 193$）。通过 MEME-ChIP 模体富集与 RIP–seq 引导序列比对，作者高置信度确定了 7 个系统的 TAM 与种子区；其中 *Fta* dCas12f 的 TAM 竟仅需**单个 `5′-G` 核苷酸**，极大拓宽了基因组可靶向空间。
- **原生菌株中的高丰度 `ncRNA`**：在 *Fta* 菌株 sSL4759（含两套 `rpoE–dcas12f` 基因座）的总 RNA–seq 中，两套 `gRNA` 均呈高表达，而 `rpoE` 和 `dcas12f` 本身处于低本底表达（提示受特定环境信号诱导）；同时在 `hth` 与 `rpoE` 基因间区检出一个超高丰度的保守非编码 RNA（`ncRNA`）。

![c3p03_hoffmann2026_fig2](../attachments/Zotero/hoffmannExaptedCRISPRCas12f2026/c3p03_hoffmann2026_fig2.png)

> [!example]- 原文 Fig. 2 逐 Panel 深度拆解（点击展开）
> - **Panel a**：异源筛选实验设计。将 16 套系统的编码基因与非编码区克隆入 `pEffector`，通过 3×Flag–dCas12f 并行开展 RIP–seq（解码结合 RNA）与 ChIP–seq（解码结合 DNA 与 TAM）。
> - **Panel b–c**：*Fta*、*Lby* 与 *Lpa* 的 RIP–seq 散点图与覆盖度图。gRNA 区在 IP 组分中呈数量级富集，*Fta*（~88 nt）和 *Lby*（~85 nt）为单拷贝，*Lpa* 则串联富集两个 gRNA（~86 nt 与 ~89 nt）。
> - **Panel d–e**：原生菌株 *F. taeanensis* MCCC 1K06699 总 RNA–seq 的表达排名与覆盖度。`ncRNA` 与 `ncRNA-target` 位列全转录组最顶端，`gRNA1`/`gRNA2` 高表达且边界（88 nt / 85 nt）与异源 RIP–seq 精确吻合，而 `dcas12f` 与 `rpoE` 表达较低。
> - **Panel f–h**：*Fta*、*Lby*、*Lpa* 的全基因组 ChIP–seq 峰图与 MEME-ChIP 模体（$E$ 值低至 $4.0 \times 10^{-301}$）。Panel h 演示如何将 RIP–seq 引导区与 ChIP–seq 模体对齐，锁定 *Fta* 的单碱基 `5′-G` TAM 及 R-loop 互补配对模型。
> - **Panel i**：*Fta* gRNA 的碱基序列、二级结构（Stem-loop 1/2/3 + 3′ 引导区）及基于 9 个实验验证 gRNA 的逐位保守度曲线（支架茎环高度保守，引导区高度可变）。

### 3.2 跨基因组靶点挖掘：营养转运网络与四类生理程序

基于实验验证的 gRNA 支架与 `ncRNA` 序列，作者利用 LocARNA 与 Infernal 构建了 [[协变模型|covariance model (CM)]]，对 **106 个完整基因组**中的 `rpoE–dcas12f` 系统进行全局天然靶点扫描（过滤条件：6 nt TAM 邻近种子区零错配、位于基因间区、下游基因同向编码），最终锁定 **626 个候选靶向位点**，归纳为四大生理功能类别（Extended Data Fig. 6d）：

1. **类别 I — 跨膜营养转运体调控（128 靶点 / 57 基因组）**：最核心的天然靶标为 [[TonB 依赖型转运体|TonB-dependent transporter]] 相关的 `susCD` 操纵子及伴随肽酶/水解酶（即拟杆菌门特有的 [[多糖利用基因座|polysaccharide utilization loci (PULs)]]）。例如 *Fta* 两套 dCas12f 系统的 gRNA 均精准靶向同一 `susCD–Peptidase` 操纵子上游大基因间区（分别具 13 bp 和 14 bp 互补及 `5′-G` TAM）。
2. **类别 II — 双组分信号系统调控（69 靶点 / 44 基因组）**：靶向 [[双组分系统|two-component system (TCS)]] 调控基因上游，参与胞外环境信号感知与 PULs 级联调控。
3. **类别 III — 顺式正反馈自调控（17 靶点 / 15 基因组）**：gRNA 直接靶向自身 `rpoE–dcas12f` 操纵子上游，类似经典 ECF $\sigma$ 因子的正反馈信号放大回路。
4. **类别 IV — 反式跨位点协同网络（9 靶点 / 6 基因组）**：单个 gRNA 可同时靶向基因组中多达 **7 个**分属不同功能类别的基因座（如 *Chryseobacterium gleum*，Extended Data Fig. 6e），证明 `dCas12f–σE` 具备统筹全基因组多路表达程序的能力。

尤为耐人寻味的是，在全部四大类别中，gRNA 靶点几乎总是与前述 `hth` 相关 `ncRNA` 的 5′ 端**精确重叠且同链编码**（排除正义–反义 RNA 干扰）。作者推测该 `ncRNA` 可能扮演类似经典“抗 $\sigma$ 因子”的负调控开关角色，在特定条件下抑制同一靶基因表达。

![c3p03_hoffmann2026_fig3](../attachments/Zotero/hoffmannExaptedCRISPRCas12f2026/c3p03_hoffmann2026_fig3.png)

> [!example]- 原文 Fig. 3 逐 Panel 深度拆解（点击展开）
> - **Panel a–b**：*Fta* 基因组两套 `dcas12f` 基因座的 gRNA.1 与 gRNA.2 均靶向 110 kb 外的 `susC–susD–Peptidase` 操纵子上游基因间区（Target 1 与 Target 2 间距 233 bp，距 `susC` 起始密码子 261 bp）；Target 1 的引导序列与 `hth` 相关 `ncRNA` 的 5′ 端精准重叠。
> - **Panel c**：`hth` 相关 `ncRNA`（左）与 gRNA 支架（右上）的协变模型（CM），以及全基因组 dCas12f 引导区 WebLogo（右下）。紫色阴影揭示引导区 5′ 种子序列与 `ncRNA` 的 5′ 端存在高度序列相似性。
> - **Panel d**：四大天然靶点功能类别的基因组构型汇总（I. 跨膜转运体，II. TCS 调控子，III. 顺式自调控，IV. 反式跨位点调控），紫色三角（dCas12f 靶点）与洋红矩形（`ncRNA`）呈现高度空间重合。
> - **Panel e**：拟杆菌门经典 `SusC/SusD–TonB–FecR–σE` 跨膜信号传导与转录激活模型，为理解 `dCas12f–σE` 如何接管该生理通路提供对照基准。

## 四、分子机制：无启动子 RNA 引导从头转录与单碱基精准定距

> [!tip] 机制直觉类比：自带刚性标尺的分子塔吊
> 传统细菌转录起始如同“按门牌号找房子”：$\sigma$ 因子必须在 DNA 上逐一扫描 `-35` 和 `-10` 两个固定门牌号才能停靠并招募 RNAP；传统细菌 CRISPRa 也只是把 RNAP 往现有门牌号旁边“推一把”。而 `dCas12f–gRNA–σE–RNAP` 复合体则像一台**自带 46 bp 刚性悬臂标尺的分子塔吊**：`dCas12f–gRNA` 只需在任意 DNA 路段找到一个单碱基 `5′-G` 锚点并打下 R-loop 地基，随后通过 $\sigma^\mathrm{E}$ 的 CTD 悬臂直接将同源 RNAP 吊装到位。由于复合体内部几何构象高度刚性，RNAP 活性中心必然精准落在 `5′-G` 锚点下游 **46 bp** 处强行撬开 DNA 双链形成转录泡——无论脚下的 DNA 序列有没有门牌号（启动子基序），都能就地开工合成 mRNA。

### 4.1 分子组装与转录起始机制全景

![c3p03_hoffmann2026_mech2](../attachments/Zotero/hoffmannExaptedCRISPRCas12f2026/c3p03_hoffmann2026_mech2.webp)

> [!tip] 原理插图导读（图 mech2）
> 该图完整呈现 `dCas12f–gRNA–σE–RNAP` 驱动无启动子转录起始的三步级联过程：（1）`dCas12f` 同源二聚体结合 88 nt 三茎环单链 gRNA，识别单碱基 `5′-G TAM` 并依靠 6 nt 核心种子区（最优总长 14 nt）打开 R-loop；（2）`dCas12f` 直接通过蛋白–蛋白互作招募携带独特 `CTD` 的 $\sigma^\mathrm{E}$ 因子（无需 `HTH` 或 `ncRNA`）；（3）$\sigma^\mathrm{E}$ 募集同源 *Fta* RNAP 四亚基核心酶（不兼容 *Eco*RNAP），在完全不依赖 `-10/-35` 启动子基序的情况下，于 TAM 下游 **45–48 bp（峰值 46 bp）** 处精确打开转录泡并合成新生 mRNA。

```mermaid
flowchart LR
    A["1. R-loop 锚定<br/>dCas12f 二聚体 + 88 nt gRNA<br/>识别 5'-G TAM (6 nt 种子区)"] --> B["2. 招募 σE 因子<br/>dCas12f 蛋白互作桥接 σE-CTD<br/>(HTH 与 ncRNA 非必需)"]
    B --> C["3. 装配同源全酶<br/>σE 招募 cognate FtaRNAP<br/>(α, β, β', ω; 不兼容 EcoRNAP)"]
    C --> D["4. 无启动子从头转录<br/>TAM 下游 45-48 bp (峰值 46 bp)<br/>开启转录泡并精确定义 TSS (+1)"]
    D --> E["双向可编程输出<br/>正义/反义链随 gRNA 方向切换<br/>(内源 yidX 激活 ~140 倍)"]
```

### 4.2 靶向招募验证：dCas12f 专一招募 $\sigma^\mathrm{E}$，而 HTH 独立执行自抑制

作者针对 *E. coli* 基因组平铺设计了 5 个仅满足 `5′-G` TAM 的重编程 gRNA（Target A–E），并分别对 3×Flag–dCas12f、Flag–$\sigma^\mathrm{E}$ 和 HTH–Flag 进行 ChIP–seq 与 ChIP–qPCR 消融分析：

- **可编程靶向与直接招募 $\sigma^\mathrm{E}$**：5 个重编程 gRNA 全部在预期位点产生尖锐的 dCas12f 结合峰，且 Flag–$\sigma^\mathrm{E}$ 严格共定位于相同的 5 个靶点。消融实验证明，`dCas12f` 与靶向 `gRNA` 是 DNA 结合的充分必要条件，而缺失 $\sigma^\mathrm{E}$、`HTH` 或 `ncRNA` 均不影响 dCas12f 的高倍富集（约 3,000–6,000 倍）。
- **HTH 的真实生理角色**：HTH–Flag ChIP–seq 未在 dCas12f 靶点富集，反而在 *E. coli* 基因组呈现广泛非特异结合，并在 `pEffector` 质粒的 `hth` 起始密码子上游 **27 bp** 处出现压倒性高峰（达 55k CPM）。MEME 模体分析精准锁定了一对完美回文反向重复序列（`TGAGAGCG ... CGCTCTCA`）。跨基因组扫描进一步证实，在 349 个基因间区中绝大多数 `hth` 基因上游 50 bp 内均存在类似反向重复（Extended Data Fig. 7b），表明 HTH 并不参与转录激活复合物，而是负责**结合自身上游操纵区实施转录自抑制**。

![c3p03_hoffmann2026_fig4](../attachments/Zotero/hoffmannExaptedCRISPRCas12f2026/c3p03_hoffmann2026_fig4.png)

> [!example]- 原文 Fig. 4 逐 Panel 深度拆解（点击展开）
> - **Panel a**：5 个重编程 gRNA（Target A–E）引导 Flag–dCas12f 在 *E. coli* 基因组上的全基因组 ChIP–seq 图谱，证实单碱基 `5′-G` TAM 即可实现高特异性可编程结合。
> - **Panel b**：相同 5 个靶点的 Flag–$\sigma^\mathrm{E}$ ChIP–seq 局部放大图（3 kb 窗口），证明 dCas12f–gRNA 直接将 $\sigma^\mathrm{E}$ 招募至基因组靶点。
> - **Panel c**：ChIP–qPCR 组分消融实验（$n = 3$）。缺失 `gRNA` 或使用非靶向（NT）gRNA 时富集归零；缺失 `ncRNA`、$\sigma^\mathrm{E}$ 或 `HTH` 均维持数千倍富集。
> - **Panel d–f**：HTH–Flag 的全基因组 ChIP–seq（左，呈散在分布）与 MEME 模体（右，$E = 3.5 \times 10^{-65}$），以及质粒级 ChIP–seq 峰图（Panel e–f），清晰定位出距 `hth` 起始密码子 27 bp 处的完美反向重复结合位点。

### 4.3 异源重建 RNA 引导转录与“启动子无关”机制铁证

将天然 *Fta* 靶点克隆至 `mRFP1` 报告基因上游（`pTarget`）后，仅表达 `pEffector` 并未检测到荧光信号。作者敏锐意识到拟杆菌门 *Fta* $\sigma^\mathrm{E}$ 可能无法有效识别大肠杆菌 *Eco*RNAP，遂引入编码 *Fta* RNAP 四亚基（$\alpha, \beta, \beta', \omega$）的辅助质粒 `pRNAP`。这一关键突破立即点亮了强劲的 RFP 表达，并引发了一系列决定性机制验证：

1. **四组分充分必要**：缺失 *Fta*RNAP、gRNA、dCas12f 或 $\sigma^\mathrm{E}$ 任一元件均使 RFP 荧光降至本底；缺失 HTH 或 ncRNA 毫无影响。单细胞流式细胞术确认平均荧光强度提升 **9.5 倍**，插入双转录终止子（Insulator #1/#2）排除上游通读干扰，TAM 突变（G>A/T/C）完全摧毁激活活性（Extended Data Fig. 8b–e）。
2. **彻底的启动子无关性（Promoter-Agnostic）**：拟杆菌门传统启动子特征为 `-7` 与 `-33` 盒（后者恰好落入 dCas12f 足迹区内）。但对 156 个天然靶点的比对未发现任何保守 `-7/-33` 或 `-10/-35` 启动子基序（仅见靶点旁弱 T 富集区可能辅助 DNA 弯曲）。作者系统突变了靶点与 TSS 之间的全部区域——甚至在 **Mut8** 中将靶点下游序列整体随机打乱——RFP 激活强度依然稳健如初（Extended Data Fig. 8f–h）。伴随冷冻电镜研究（Xiao et al., 2026）证实，dCas12f 偶联的 $\sigma^\mathrm{E}$ 以非经典构象接触 DNA，大幅降低了对序列特异性启动子基序的依赖。
3. **同源 RNAP 的协同稳定与延伸**：加入 *Fta*RNAP 后，Flag–$\sigma^\mathrm{E}$ 在靶点的 ChIP–seq 信号大幅增强且覆盖度向基因下游长距离延伸（Extended Data Fig. 8i），反映出 $\sigma^\mathrm{E}$ 与 *Fta*RNAP 在转录起始复合物中的高亲和组装及早期延伸阶段的共迁移现象。
4. **单碱基精度 TSS 与内源染色体 140 倍激活**：在 *E. coli* 沉默基因间区 `dgoR–yidX` 上游靶向（Target E），RNA–seq 与 RT–qPCR 证实内源 `yidX` 表达上调约 **140 倍**，且全转录组仅出现 1 处可解释的脱靶位点（`tyrS–pdxY` 上游，具 `5′-G` TAM 和 11 bp 匹配）。更震撼的是，在 `dgoR–yidX` 区域平铺 7 个 gRNA（包括直接靶向 `dgoR` 和 `yidX` **基因编码体内部**）以及反向靶向互补链（Rvs target 8），除 Target 3 被宿主内源因子占位外，其余全部精准驱动**正义或反义转录**；统计 10 个独立靶点的 5′ 端测序读段，TSS 惊人地锁定在 TAM 下游 **45–48 bp（聚合峰值精确为 46 bp）**。
5. **最优引导区长度**：以 2 bp 步长梯度截短引导区（20 nt → 2 nt），>10 nt 即可触发强转录，**14 nt** 达到最高荧光表达水平（Extended Data Fig. 8j–k），与 RIP–seq 测得的天然引导长度高度一致。

![c3p03_hoffmann2026_fig5](../attachments/Zotero/hoffmannExaptedCRISPRCas12f2026/c3p03_hoffmann2026_fig5.png)

> [!example]- 原文 Fig. 5 逐 Panel 深度拆解（点击展开）
> - **Panel a–c**：三质粒报告体系（`pEffector` + `pRNAP` + `pTarget`）示意图、各组分消融后的 OD 归一化 RFP 荧光柱状图（$n = 3$），以及 `pTarget` 上 5′ 端 RNA–seq 读段分布（清晰显示单一尖锐 TSS 位于 `5′-G` TAM 下游精确 **46 bp**）。
> - **Panel d–f**：*E. coli* 染色体沉默位点（`dgoR–yidX` 间区）激活实验。Panel e 展示 4 个生物学重复在 Target E 下游 46 bp 处爆发的 `yidX` 转录信号；Panel f 火山图（DESeq2）证明 `yidX` 为最显著上调基因，唯二显著脱靶基因 `tyrS` 与 `pdxY` 源自其上游一处具 11 bp 互补的脱靶位点。
> - **Panel g–h**：平铺 7 个 gRNA（Target 1–7）驱动 TSS 沿染色体同步平移（含基因体内部起转），以及在 `yidX` 基因体内靶向相反 DNA 链实现正向（Fwd target 2）与反向（Rvs target 8）双向转录的 RNA–seq 覆盖图。
> - **Panel i**：10 个独立测试 gRNA 的 TAM–TSS 距离热图与聚合直方图，以压倒性统计显著性确立 **45–48 bp（峰值 46 bp）** 的刚性几何定距法则。
> - **Panel j**：*Fta* `dCas12f–σE` 在原生菌株中的完整生理调控闭环模型：胞外营养底物经 SusCD/TonB 导入并可能通过反馈信号诱导 `rpoE–dcas12f` 表达，继而通过自激活与反式靶向协同上调 `susCD–Peptidase` 操纵子，同时受 HTH 自抑制精细微调。

## 五、生理意义、技术范式对比与工程转化前瞻

![c3p03_hoffmann2026_mech3](../attachments/Zotero/hoffmannExaptedCRISPRCas12f2026/c3p03_hoffmann2026_mech3.webp)

> [!tip] 原理插图导读（图 mech3）
> 左侧 **Panel A** 还原了拟杆菌门原生细胞中 `dCas12f–σE` 的生理调控回路：通过摆脱经典启动子依赖，细胞为高能耗的 `SusCD` 跨膜营养转运体与 `TCS` 信号网络构建了一套“私有化”的 $\sigma^\mathrm{E}$ 通道，彻底杜绝与其他数十个内源 ECF $\sigma$ 因子的启动子串扰；右侧 **Panel B** 系统对比了传统细菌 CRISPRa 与 `dCas12f–σE` 从头转录系统在 TAM 约束、启动子依赖、TSS 分辨率与宿主 RNAP 兼容性上的核心差异。

### 5.1 为什么细菌演化出“私有化”RNA 引导 $\sigma$ 因子？

拟杆菌门基因组常编码数十个 ECF $\sigma$ 因子与海量多糖利用基因座（PULs）。如果全部依赖传统蛋白–DNA 启动子识别，不同 $\sigma$ 因子间极易发生启动子串扰（cross-recognition），导致高能耗跨膜通道蛋白的误表达。`dCas12f–σE` 的启动子无关特性赋予了细菌三大演化红利：
1. **绝对正交的“私有化”通道**：只有与特定 gRNA 碱基配对的靶点才会被 $\sigma^\mathrm{E}$–RNAP 激活，避免其他 $\sigma$ 因子误触；
2. **极速演化与多路复用**：相比突变蛋白质 DNA 结合域以改变启动子特异性，仅需突变 14 nt 的 gRNA 引导区（或串联多个 gRNA）即可迅速重塑调控网络、同步统筹多达 7 个跨基因组位点；
3. **从头基因诞生（*De novo* gene birth）的催化剂**：由于可在任意非编码区直接从头启动转录，该机制可能显著加速细菌基因组中沉默区域的新基因演化。

### 5.2 合成生物学应用潜力与当前工程瓶颈

> [!warning] 客观局限性与工程化改造路线图
> 尽管 `dCas12f–σE` 突破了传统细菌 CRISPRa 对内源 `-35/-10` 启动子架构与狭窄螺旋相位窗口的死穴，但在走向普适合成生物学工具前仍面临四大明确挑战：
> 1. **同源 RNAP 依赖瓶颈**：*Fta* $\sigma^\mathrm{E}$ 无法直接兼容 *E. coli* 内源 RNAP，目前必须共表达约 10 kb 以上的四亚基 *Fta*RNAP（$\alpha/\beta/\beta'/\omega$），带来显著的质粒载荷与代谢负担。未来可通过理性工程化改造 $\sigma^\mathrm{E}$ 的 $\sigma_2/\sigma_4$ 界面，或利用伴随电镜结构（Xiao et al., 2026）将 **CTD 移植到宿主内源 $\sigma$ 因子（如 *Eco* $\sigma^{70}$ 或 $\sigma^\mathrm{E}$）** 上，实现脱离外源 RNAP 的“单模块即插即用”。
> 2. **短种子区导致的脱靶风险**：极简 `5′-G` TAM 与 14 nt 引导区（尤其是 6 nt 核心种子区）在大基因组中较易遇到 10–11 bp 局部匹配位点（如本研究中的 `tyrS–pdxY` 脱靶），工程应用中需结合全基因组脱靶评分筛选高特异性引导序列，或通过调节 R-loop 错配敏感度进一步收紧特异性。
> 3. **靶点上游微弱转录渗漏与染色质占位效应**：RNA–seq 在所有靶点上游均检测到轻微的正义链读段累积（作者推测源于 *Fta*RNAP 经 3D 空间偶然加载至上游邻近 DNA 直至与 dCas12f 碰撞终止）；此外 Target 3 的激活失败提示细菌内源 DNA 结合蛋白（如类核相关蛋白或局部抑制子）仍可物理阻断 dCas12f 结合。
> 4. **未解原生机制**：原生菌株中究竟是何种特定胞外代谢物打破 `rpoE–dcas12f` 的静默状态，以及与 gRNA 靶点精确重叠的 `hth` 相关 `ncRNA` 如何执行假定的负调控，尚待后续原生遗传敲除实验揭晓。

## 六、高阶自测题（含解析）

**问题 1（机制辨析与实验设计）**：在 *E. coli* 异源重建 `Fta dCas12f–σE` 系统时，为何仅共表达 `dCas12f`、`gRNA` 和 `σE` 已能在 ChIP–seq 中检测到 `σE` 在目标位点的高效富集（Fig. 4b），却在 `pTarget` 报告实验中完全无法激活 `mRFP1` 表达（Fig. 5b）？这一现象揭示了哪些分子互作层级？若希望将该系统改造为不依赖外源 RNAP 的大肠杆菌通用 CRISPRa 工具，最合理的蛋白质工程切入点是什么？

> [!success]- 点击查看深度解析
> 1. **分子互作层级解耦**：`Flag–σE` 在缺乏 *Fta*RNAP 时仍能被精准招募至靶点，证明 **dCas12f–gRNA 对 $\sigma^\mathrm{E}$ 的招募（步骤 2）独立于 RNAP 的存在**，完全由 dCas12f 与 $\sigma^\mathrm{E}$ 之间的直接蛋白–蛋白互作（通过 $\sigma^\mathrm{E}$ 独特的 CTD 结构域）驱动。然而，转录起始需要 $\sigma^\mathrm{E}$ 进一步有效结合并变构激活核心 RNAP（步骤 3）；由于拟杆菌门（*F. taeanensis*）与变形菌门（*E. coli*）演化距离遥远，*Fta* $\sigma^\mathrm{E}$ 无法与内源 *Eco*RNAP 形成有生产力的全酶复合物，因此必须共表达同源四亚基 *Fta*RNAP 才能开启转录（且共表达后 $\sigma^\mathrm{E}$ 的 ChIP 信号进一步放大并向下游延伸）。
> 2. **工程改造切入点**：借助伴随电镜结构（Xiao et al., 2026）解析的 `dCas12f–CTD` 结合界面，可将 *Fta* $\sigma^\mathrm{E}$ 的 **CTD 结构域融合/移植至 *E. coli* 内源 ECF $\sigma$ 因子（或经去启动子亲和力弱化的 $\sigma^{70}$ 变体）的 C 端**，构建嵌合 $\sigma$ 因子，从而一端对接 dCas12f，另一端兼容宿主内源 *Eco*RNAP，彻底免除外源 RNAP 质粒负担。

**问题 2（定量判据与脱靶分析）**：本研究发现 `dCas12f–σE` 驱动的转录起始位点（TSS）高度收敛于 `5′-G` TAM 下游 45–48 bp（峰值 46 bp），且在靶向沉默位点 `yidX` 时实现 ~140 倍激活，但同时也意外激活了远端非靶标基因 `tyrS` 与 `pdxY`（Fig. 5f）。请结合原文定量证据解释：（1）为何 `tyrS` 与 `pdxY` 会被同步上调？（2）这一现象对设计高特异性 `dCas12f–σE` gRNA 提出了哪些具体工程规范？

> [!success]- 点击查看深度解析
> 1. **脱靶机制**：Extended Data Fig. 9b 证实，`tyrS` 编码区上游存在一处脱靶位点，该位点不仅具备必需的 **`5′-G` TAM**，而且与 Target E 的 gRNA 引导区形成了长达 **11 bp 的连续/高度互补配对**（仅在远端 3′ 末梢存在错配，而 6 nt 核心种子区完全匹配），因此足以稳定结合 dCas12f–$\sigma^\mathrm{E}$–RNAP 并在其下游 ~46 bp 处启动转录；而 `pdxY` 紧邻编码于 `tyrS` 下游同一操纵子内，因而随之发生共转录上调。
> 2. **gRNA 设计工程规范**：（a）引导区长度应优选 **14 nt**（活性峰值，Extended Data Fig. 8k）；（b）全基因组脱靶筛选必须重点排查所有携带 `5′-G` TAM 且与引导区前 **6 nt 种子区完全匹配、总匹配长度 ≥ 10–11 bp** 的潜在位点（因为截短实验已证明 >10 nt 互补即可驱动强转录）；（c）评估脱靶后果时需考量下游整个操纵子（而非单个基因）的共转录风险。

**问题 3（演化与调控逻辑）**：为什么作者通过全基因组分析与实验排除了 `HTH` 蛋白作为 `dCas12f–σE` 转录激活复合物核心亚基的可能性？同时，`hth` 基因与高丰度 `ncRNA` 为何仍频繁保守地出现在 `rpoE–dcas12f` 操纵子及靶标位点附近？

> [!success]- 点击查看深度解析
> 1. **排除 HTH 为激活复合物亚基的四重证据**：（a）**演化证据**：系统发育树相关性分析表明 `dCas12f` 与 $\sigma^\mathrm{E}$ 紧密共演化（$R^2 = 0.78$），而与 `HTH` 连锁极弱（$R^2 = 0.19$）；（b）**结合谱证据**：HTH–Flag ChIP–seq 未在 dCas12f 基因组靶点富集，反而强烈结合于自身 `hth` 起始密码子上游 27 bp 的完美反向重复回文序列（Fig. 4d–f）；（c）**功能消融证据**：在 ChIP–qPCR（Fig. 4c）与 RFP 报告激活实验（Fig. 5b）中，敲除 `hth`（$\Delta\text{HTH}$）均不影响靶点结合或转录激活强度。
> 2. **保守共存的生理假说**：`HTH` 普遍通过结合自身上游反向重复序列执行转录自抑制，可能用于动态门控整个操纵子的表达水平；而 `hth` 相关 `ncRNA` 不仅高丰度表达，且在四大类靶标基因座中均与 `dCas12f` gRNA 靶点的 5′ 端精确同链重叠（Fig. 3c–d），提示其可能作为独立于反义干扰之外的**负调控分子开关**（功能类比经典 `FecR` 抗 $\sigma$ 因子），与 `dCas12f–σE` 正向激活通路共同构成精密的营养感知双向调控回路。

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
