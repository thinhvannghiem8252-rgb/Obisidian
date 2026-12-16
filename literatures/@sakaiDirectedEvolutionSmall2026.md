---
title: Directed evolution of small RNA-stabilizing motifs that improve prime-editing efficiency
tags:
- Literature/GeneEditing
- gene-editing/prime-editing
- rna-engineering/directed-evolution
- rna-engineering/pseudoknot
- delivery/in-vivo
- literature/nature-biotechnology
authors:
- Holt A. Sakai
- Sarah E. Pierce
- Allen Y. Jiang
- Ana Cristian
- Meirui An
- Chae Rin Kim
- Nouraiz Ahmed
- Colin F. Hemez
- Y. Allen Tao
- Emily Zhang
- Sophia J. Wu
- David R. Liu
journal: Nature Biotechnology
year: 2026
published: '2026-05-20'
doi: 10.1038/s41587-026-03123-2
status: 精读完成
related: []
collections:
- 基因编辑/3. CRISPR 编辑拓展与先导编辑
citekey: sakaiDirectedEvolutionSmall2026
zotero-key: VUD5JZQG
zotero_uri: zotero://select/library/items/VUD5JZQG
---

# Directed evolution of small RNA-stabilizing motifs that improve prime-editing efficiency

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/VUD5JZQG)
> - **PDF 附件**：[Sakai 等 - 2026 - Directed evolution of small RNA-stabilizing motifs that improve prime-editing efficiency.pdf](file:///C:/Users/yang/Zotero/storage/GI8KXF2K/Sakai%20%E7%AD%89%20-%202026%20-%20Directed%20evolution%20of%20small%20RNA-stabilizing%20motifs%20that%20improve%20prime-editing%20efficiency.pdf)
> - **Citekey**：`@sakaiDirectedEvolutionSmall2026`

---

> [!abstract] 文献元数据与核心要旨
> - **原文标题**：Directed evolution of small RNA-stabilizing motifs that improve prime-editing efficiency
> - **作者团队**：Holt A. Sakai\*、Sarah E. Pierce\*、Allen Y. Jiang、Ana Cristian、Meirui An、Chae Rin Kim、Nouraiz Ahmed、Colin F. Hemez、Y. Allen Tao、Emily Zhang、Sophia J. Wu、**David R. Liu**（通讯作者；Broad Institute of MIT and Harvard / Harvard University / HHMI；\*共同第一作者）
> - **发表信息**：*Nature Biotechnology*（2026；收稿 2025-10-11，接收 2026-04-07）｜DOI: `10.1038/s41587-026-03123-2`
> - **核心科学问题**：自 2021 年提出以 `tevopreQ1`（37 nt）为核心的 [[工程化先导编辑引导 RNA|engineered pegRNA, epegRNA]] 以来，[[先导编辑|prime editing, PE]] 领域的蛋白组分（PEmax、PE6a–g、PE7）与修复调控机制均经历了系统性定向进化，唯有位于 pegRNA 3′ 端的结构化稳定基序长期停留在不足 35 个序列的有限探索阶段。
> - **关键突破**：本研究建立人类细胞内自靶向慢病毒池化筛选平台 **PE-PRISM**，跨越四轮迭代文库系统评估 **2,858 个**天然及合成 RNA 结构基序，结合结构导向定点诱变与有益突变组合，进化出 `tevo2.0`、`eHAV`、`eSBRMV1-A`（27 nt）等第二代高效 3′ 假结基序。在 847 个 ClinVar 致病突变校正大屏中，顶级基序在 **>90%** 的位点上超越 `tevopreQ1`；在人原代造血干细胞、RNP 脂质体及小鼠脑部 [[工程化病毒样颗粒|engineered virus-like particles, eVLPs]]（2.6 倍）和肝脏 [[脂质纳米颗粒|lipid nanoparticles, LNPs]]（2.1–4.6 倍）瞬时体内递送中实现显著效率跃升，且未引入任何可检测的脱靶升高。

## 一、研究背景与核心工程痛点

[[先导编辑|prime editing, PE]] 通过将可编程切口酶（如 SpCas9 H840A nickase）与工程化逆转录酶（RT）融合，在 [[先导编辑引导 RNA|prime editing guide RNA, pegRNA]] 的引导下完成靶位点切口、[[引物结合位点|primer-binding site, PBS]] 退火及 [[逆转录模板|reverse transcription template, RTT]] 逆转录，无需 DNA 双链断裂（DSB）或外源供体模板即可精准写入所有 12 种碱基替换及小片段插入/缺失。

尽管先导编辑器蛋白与内源修复通路调控已取得长足进展（如 PEmax、噬菌体辅助进化获得的紧凑型 PE6a–g、抑制 [[错配修复|mismatch repair, MMR]] 的 PE4/PE5，以及融合内源小 RNA 结合蛋白 La N 端结构域的 PE7），**3′ 端暴露的 PBS/RTT 延伸区极易遭胞内 3′→5′ 核糖核酸外切酶降解**仍是制约编辑效率的底层瓶颈。现有主流保护策略存在四重结构性局限：

1. **序列空间探索极度不足**：自 Nelson et al. (2022) 引入源自前喹啉核糖开关适配体的 `tevopreQ1`（37 nt）以来，全领域功能性验证的 3′ 结构基序不足 35 种，远未触及天然与合成 RNA 序列空间的潜能。
2. **编辑位点依赖的二级结构冲突**：3′ 基序可能与特定 pegRNA 的 PBS、RTT 或间隔区（spacer）发生非生产性碱基配对（adventitious unproductive folding），单一基序无法在所有靶点均保持最优活性。
3. **化学合成长度与纯度瓶颈**：用于 RNA 电转、[[核糖核蛋白|ribonucleoprotein, RNP]] 及 LNP 递送的化学合成 epegRNA 随核苷酸长度增加而合成收率与纯度急剧下降，亟需长度更紧凑（<30 nt）的高活性替代基序。
4. **多重编辑重组风险与 PE7 载体载荷冲突**：[[双先导编辑|twin prime editing, twinPE]] 或多重编辑中重复使用同一 `tevopreQ1` 序列易在慢病毒或腺相关病毒（AAV）载体中引发同源重组与模板切换；而 PE7 虽通过 La 蛋白结合 RNA 聚合酶 III 转录产生的 3′ poly(U) 尾稳定无基序 pegRNA，但额外引入的 **600 bp** 编码序列使其超出当前双 AAV 包装容量上限。

## 二、核心工程参数速查表

> [!info] 工程参数提取口径说明
> 下表所有定量参数均严格核自原文正文、Methods、Figure Legends 及 Extended Data；原文未直接披露的指标明确标注“原文未报告”，必要机制背景标注 `[背景补充]`。

| 工程维度 | 参数名称 / 测试条件 | 原文实测结果与关键数据 | 对应图表 / 章节 |
| :--- | :--- | :--- | :--- |
| **定向进化平台与文库规模** | PE-PRISM 筛选架构 | 自靶向慢病毒池化报告体系（epegRNA + 邻近合成靶位点 + 拆分条形码），低 MOI（≤0.3）、≥1,000× 覆盖度，HEK293T 细胞 | Fig. 1d; Methods |
| | 累计评估基序数 | **2,858 个**（跨越 v1–v4 四轮迭代文库；另设 v5 丰度定量文库） | Abstract; Results |
| | v1 初筛文库 | 460 基序（189 假结、67 [[G-四链体|G-quadruplex]]、39 RT 招募元件、143 `tevopreQ1` 单点突变、22 对照）× 9 靶点 × 9 编辑器 = **37,260** 编辑（过滤后留 457 基序） | Fig. 1e; Ext. Data Fig. 1 |
| | v2 结构导向诱变库 | 2,044 变体（基于 13 个 <40 nt 优胜假结 + `tevopreQ1`：61 截短、457 环区变体、1,373 茎区配对变体等）× 5 靶点 × 3 编辑器 = **30,660** 编辑 | Fig. 2a; Methods |
| | v3 组合突变文库 | 453 基序（88 单变体对照 + 359 成对/三联组合 + 6 阴性对照）× 13 靶点 × 3 编辑器 = **17,667** 编辑（5,889 种 pegRNA） | Fig. 2f; Methods |
| | v4 临床大屏文库 | 19 基序（9 进化 + 6 野生型 + 4 对照）× 1,000 ClinVar 致病突变 × 3 编辑器 = **57,000** 编辑（过滤后 **847 个**有效致病位点） | Fig. 4a–c; Methods |
| | v5 胞内丰度定量库 | 10 基序 × 60 pegRNA × 10 个 10-nt 支架四环条形码 = **6,000** 条形码 pegRNA（过滤后 3,860 条形码，以 RNA/DNA 比值定量） | Fig. 4h–i; Methods |
| **新型小 RNA 基序理化特征** | 长度对比 | `tevopreQ1`：**37 nt**；v2 候选母本均 **<40 nt**（v1 上限 50 nt）；紧凑型合成优选基序 **`eSBRMV1-A`：27 nt**；`tevo2.0` / `eHAV` 具体精确 nt 数正文未逐一列出（见 Supplementary Table 8，且正文明确指出总体不增加 epegRNA 长度） | Page 2, 3, 9 |
| | 二级结构与刚性 | H-型[[假结|pseudoknot]]；**SHAPE-MaP**（1M7 乙酰化探测）证实 `eHAV`、`eSBRMV1-A` 与 `tevopreQ1` 在 *Dnmt1* / *Pcsk9* epegRNA 中均呈低反应性构象刚性锁，而 Dead 对照呈高柔性 | Page 8–9; Methods; Supp. Fig. 3 |
| | 热力学稳定性建模 | 采用 ViennaRNA 2.7.2（MFE、$\Delta G_{\text{avg}}$、$\text{pairingprob}_{\text{PBS}}$）与 RNAstructure 6.5（ProbKnot、Shannon 熵）计算；正文结论为**无单一序列或热力学特征与编辑性能呈一致相关**（各基序具体 $\Delta G$ 数值原文正文未报告，列于 Supplementary Table 5） | Page 7; Methods; Supp. Figs. 1–2 |
| **在靶编辑效率提升（vs. `tevopreQ1`）** | 对照说明 | 本文以 `tevopreQ1`（及 Dead/Scramble/None）为核心基准；`tmpknot` 表现**原文未报告** | Results |
| | v2 / v3 筛选与阵列 | v2 池化最高 **2.4 倍**（10/14 家族超越 `tevopreQ1`）；v2 阵列最高 **1.5 倍**；v3 阵列均值最高 **1.2 倍**（`tevo2.0` 稳居第一频次最高：质粒 18/63、慢病毒 20/72 vs. `tevopreQ1` 4/63、9/72） | Fig. 2b,i,j; Ext. Data Fig. 3–4 |
| | v4 847 个 ClinVar 位点 | 顶级基序在 **>90%** 的编辑中超越 `tevopreQ1`；PEmax 下 `HAV`（z=0.64，336 次进前三）、`tevo2.0`（z=0.49，288 次）、`eHAV`（z=0.49，284 次）全面压制 `tevopreQ1`（z=−0.20，79 次）；8 个致病突变阵列验证提升 **1.2–1.6 倍** | Abstract; Fig. 4c–f; Ext. Data Fig. 7f |
| | 跨细胞系普适性 | HEK293T、HeLa、K562、U2OS、N2a 中 `tevo2.0`（均值 z=0.72 vs. `tevopreQ1` 0.12）进前三比例达 71–100%（`tevopreQ1` 仅 33–46%） | Fig. 3a–b; Ext. Data Fig. 5 |
| | 体外 eVLP / 低剂量质粒 | v3b PE-eVLP 最低剂量（约 $1.3 \times 10^8$ eVLPs/μl）：*Dnmt1* **2.8 倍**（`tevo2.0` 33% vs. 12%）、*Col12a1* **1.4 倍**（`eFMDVO-4` 3.1% vs. 2.2%）、*HEK3* **1.4 倍**（`tevo2.0` 9.4% vs. 6.9%）；1/25 低剂量质粒平均提升 **1.2 倍** | Fig. 3c–d; Ext. Data Fig. 6a–b |
| | 原代细胞与临床靶点 | 人 CD34⁺ HSPCs *HBB*（RNA 电转）：**1.9 倍**（`eSBRMV1-A` 23% vs. 12%，$P=2.3\times 10^{-6}$）；16HBEge *CFTR* F508del（RNA 电转）：67% vs. 61%；HEK293T *CFTR*（RNP 脂质体）：**2.7 倍**（`eSBRMV1-A` 15.3% vs. 5.7%，$P=2.1\times 10^{-10}$）；Twin-PE *AAVS1* attP：91% vs. 84%；小鼠原代成纤维细胞 *Atp1a3* E815K：86% vs. 82%（`HAV`） | Fig. 3e–f; Ext. Data Fig. 6d–f |
| | 体内递送（小鼠脑与肝） | **脑皮层 PE-eVLP**（P0 ICV，$5\times 10^{10}$）：全皮层核 *Dnmt1* **2.6 倍**（`tevo2.0` 2.28% vs. 0.89%，$P=2.2\times 10^{-3}$；GFP⁺ 高转导核 43% vs. 37%）；**肝脏 PE-LNP**（OF-02，1.7 mg kg⁻¹ RO）：*Pcsk9* **2.1 倍**（`eSBRMV1-A`，PE6c，$P=3.5\times 10^{-7}$）、*Dnmt1* **4.6 倍**（`eHAV`，PEmax，$P=2.1\times 10^{-4}$）；**双 AAV9**（$1.1\times 10^{11}$ vg）：与 `tevopreQ1` 无显著差异 | Fig. 5b–c; Ext. Data Fig. 8 |
| **副产物、脱靶与安全性** | Indel 副产物比例 | 低剂量质粒与体内脑部 eVLP 柱状图显示 Indel 比例极低（接近基线水平），未见因新基序引发的 Indel 升高；全局汇总均值**原文未报告** | Fig. 3d; Fig. 5b |
| | 脱靶效应（Off-target） | 针对 *Pcsk9* 靶向间隔区，对 CIRCLE-seq 预测的 **Top 14 脱靶位点**在 PE-LNP 体内肝脏组织中进行深度扩增子测序，**Indel 与碱基替换均无任何升高**（维持在 q30 0.1% 基线误差内） | Page 8; Ext. Data Fig. 8j–k |
| | 细胞毒性 / 免疫原性 | **原文未报告**（正文与扩展数据未开展专门的细胞活力或先天免疫因子检测） | — |
| **关键突变与消融实验** | 结构破坏消融（Dead） | `tevopreQ1` 单点破坏假结折叠变体导致效率崩溃（v4 平均 z=−1.40）、SHAPE 反应性升高、v5 胞内丰度垫底 | Fig. 1f, 4c, 4j; Supp. Fig. 3 |
| | 关键增益突变拆解 | `FMDVA-2`：修剪 3′ 未配对尾端不损活性（z=0.18/0.32 vs. WT 0.07），5:11 位点配对双插入（偏好 U:G 摆动配对 z=1.00 > A:U 0.91）；`tevo2.0`：双替换 `hp10 UA>CG`（z=0.17）+ 双插入 `hp2 UA`（z=0.50）呈加性协同（z=0.67）；`eHAV`：茎区双缺失 `hp del` + 双替换 `hp mut UA>GC` | Fig. 2d, 4e; Ext. Data Fig. 4b |

## 三、核心分子机制深度拆解

### 3.1 3′ 端外切酶降解保护机制与构象刚性锁

> [!tip] 机制直觉类比：线缆末端的“钛合金防脱套管”
> 裸露的 pegRNA 3′ 端（PBS 区域）宛如一条未做封口处理的编织铜缆末端——胞内无处不在的 3′→5′ 核糖核酸外切酶与[[外切体|exosome]]就像高速旋转的剥线钳，一旦咬住松散的游离单链尾端，便会沿着 RNA 骨架向内迅速“剥皮”，直接啃噬掉负责与切口 DNA 退火的 PBS 序列。进化型 3′ 假结（如 `tevo2.0`、`eHAV`、`eSBRMV1-A`）并非单纯“加长线缆”，而是像在末端精准压接了一枚**自锁式钛合金防脱套管**：它将 3′ 最末端的核苷酸通过共轴堆叠的假结双螺旋牢牢锁入刚性三级折叠核心，既让“剥线钳”无从下口，又因其极致紧凑（仅 27–39 nt）而不妨碍前端插头（PBS/RTT）精准接入 DNA 靶标。

为了直接验证进化型 3′ 基序提升编辑效率的底层分子机制，作者从**胞内稳态丰度**、**单核苷酸级构象刚性**以及**与内源 La 蛋白的相互作用**三个维度构建了完整证据链：

1. **v5 支架条形码定量证实胞内 epegRNA 丰度提升**：作者在 pegRNA 支架四环（tetraloop）内嵌入 10 个冗余且唯一的 10-nt 条形码，构建 6,000 个条形码 epegRNA 文库，通过高通量测序计算小 RNA 水平与整合基因组 DNA 水平的比值（$\text{Normalized abundance} = \text{RNA} / \text{DNA}$）。结果显示，在 PEmax 体系中 5/6 的顶级基序（`eFMDVA-2.2`、`eFMDVO-4`、`tevo2.0`、`HAV`、`eHAV`）、在 PE7 体系中 6/6 的顶级基序均展现出高于 `tevopreQ1` 的中位胞内丰度，而 `Dead` 与 `Scrambled` 对照丰度垫底。
2. **SHAPE-MaP 化学探测揭示“构象刚性锁”**：利用 1M7（1-methyl-7-nitroisatoic anhydride）对 *Dnmt1* 和 *Pcsk9* 靶向 epegRNA 进行 [[选择性 2′-羟基酰化引物延伸突变谱分析|SHAPE-MaP]] 检测发现，`tevopreQ1`、`eHAV` 与 `eSBRMV1-A` 在 3′ 基序区域均呈现极低的 2′-OH 化学反应性（高度构象刚性），而单点破坏折叠的 `Dead` 对照在该区域保持高度柔性。同时，所有构型均在 PBS–Spacer 区域呈现预期的低反应性（源于已知的 PBS–间隔区自抑制配对）。
3. **热力学预测的局限与复杂性**：作者基于 ViennaRNA 2.7.2 与 RNAstructure 6.5 对全长 epegRNA 及模拟 Cas9 结合态的 3′ 延伸区进行了最小自由能（MFE）、长度归一化自由能（$\Delta G_{\text{avg}}$）、PBS 碱基配对概率（$\text{pairingprob}_{\text{PBS}}$）及 Shannon 熵建模，但未发现任何单一静态二级结构参数与 847 个位点的编辑效率呈普适性线性相关。这表明 3′ 假结在活细胞内的保护效能受**三级共轴堆叠、动力学共转录折叠路径及动态蛋白相互作用**的共同调控，远超常规二级结构自由能模型的预测边界。
4. **与 PE7（La 蛋白保护）的空间位阻拮抗与互补关系**：在小规模验证中（Fig. 1h、Ext. Data Fig. 2f），结构化 3′ 基序在 PE7 体系中相较 `Dead` 对照的额外增益较小，符合既往认知——刚性 3′ 假结会在空间上阻断 La N 端结构域对 Pol III 3′ poly(U) 尾 2′-OH 的识别结合。然而，在 v4 847 个 ClinVar 位点的大规模筛查中（Fig. 4g），进化基序在 PE7 下仍显著优于 `Dead` 与 `tevopreQ1`，说明小样本测试可能低估了假结在复杂序列背景下的净收益；同时，进化假结不增加编辑器蛋白体积（省去 PE7 的 600 bp 额外载荷），是双 AAV 与化学合成 RNA/RNP/LNP 递送场景下的唯一兼容路径。

![c3p08_sakai2026_mech1](../attachments/Zotero/sakaiDirectedEvolutionSmall2026/c3p08_sakai2026_mech1.webp)

> [!tip] 原理插图导读（机制图 1）
> 本图系统对比了无保护/失活基序（左）、进化型紧凑假结（中）以及 PE7 La 融合系统（右）在 3′ 端保护机制与工程适用性上的核心差异。重点关注中栏 SHAPE-MaP 验证的刚性三级折叠如何从物理空间上阻断 3′→5′ 外切酶解旋，并直接转化为 v5 测定的胞内 epegRNA 稳态丰度优势。

### 3.2 PE-PRISM 并行定向进化与假结突变适应度景观

> [!tip] 机制直觉类比：在“悬崖地形”上做结构约束的并行登山
> RNA 假结的序列-功能空间并非平缓山丘，而是布满断崖的崎岖峡谷——哪怕是维持理论配对的突变，绝大多数也会因破坏微弱的三级氢键网络或诱导错折叠而坠崖。传统的单点随机突变好比蒙眼盲走，而 Sakai 等人设计的 PE-PRISM 定向进化则相当于**先用拓扑地图（二级结构注释）锁定允许踩踏的石阶（修剪悬垂末端、环区单突变、茎区协同双突变），再派出数千名登山者（v1–v3 池化文库）在多条山脉（9–13 个不同编辑位点）上并行试探**，最终将不同山脊上的有效步法组合起来（v3 上位组合），并用 847 座真实临床山峰（v4 ClinVar）剔除只适应局部地形的“过拟合”方案。

```mermaid
flowchart LR
    V1["v1 广谱初筛<br/>(460 基序 × 9 靶点 × 9 编辑器)"] -->|"筛选 <40 nt 优胜假结<br/>(G4 与 RT 元件淘汰)"| V2["v2 保结构定点诱变<br/>(2,044 变体: 截短/环单/茎双)"]
    V2 -->|"10/14 家族超越 tevopreQ1<br/>(最高 2.4x)"| V3["v3 有益突变上位组合<br/>(453 变体 × 13 靶点)"]
    V3 -->|"tevo2.0 等组合显著胜出<br/>(P = 0.0098)"| V4["v4 ClinVar 临床大考<br/>(19 基序 × 847 致病突变)"]
    V4 -->|"HAV/tevo2.0/eHAV 三联互补<br/>(>90% 超越 tevopreQ1)"| V5["v5 支架条形码丰度定量<br/>(6,000 条形码 RNA/DNA)"]
    V4 -->|"转化验证"| INVIVO["原代细胞 / PE-eVLP 脑部 / PE-LNP 肝脏<br/>(最高提升 4.6x, 零脱靶升高)"]
```

通过跨越 v1–v4 四轮文库的系统性定量分析，作者首次描绘了 epegRNA 3′ 假结在人类细胞内的**全局突变适应度景观（Mutational Fitness Landscape）**，提炼出四条可直接指导 RNA 工程的设计规律：

1. **假结拓扑结构具有不可替代性**：v1 初筛明确表明，[[G-四链体|G-quadruplex]]（67 种）、逆转录酶招募/起始元件（39 种，分别取自 Ec48 retron、M-MLV tRNA$^{\text{Pro}}$ 与 Tf1 逆转录转座子）以及 `tevopreQ1` 全单点突变体（143 种）均未能超越天然假结家族，印证了紧密闭合的假结三级拓扑对抗胞内 3′→5′ 外切酶的独特优势。
2. **末端悬垂修剪无惩罚，GC 增益是热力学最安全路径**：v2 全局碱基组成变化惩罚矩阵（Fig. 2e）揭示，绝大多数保结构突变仍会削弱野生型活性（即便 A+U 与 G+C 净变化均为 0，平均惩罚仍达 $\Delta z = -0.14$；净丢失 2 个 G/C 时惩罚飙升至 $\Delta z = -0.37$）。**唯有两类突变几乎零惩罚**：① 净插入单个 G 或 C（$\Delta z = -0.01$）；② 将一对 A:U 碱基对双替换为 G:C 碱基对（$\Delta z = -0.06$）。此外，切除 5′/3′ 未配对悬垂碱基不损害活性，为压缩合成长度提供了理论依据。
3. **有益突变的加性组合与上位效应**：在 v3 组合筛选中，成对/三联有益突变组合（平均 $z = 0.45$）显著超越单个突变体（平均 $z = 0.36$，配对单尾 $t$ 检验 $P = 9.8 \times 10^{-3}$）。以明星变体 `tevo2.0` 为例，其将茎区双替换 `hp10 UA>CG`（单突变 $z = 0.17$）与茎区双插入 `hp2 UA`（单突变 $z = 0.50$）整合后，获得了近似完美的加性协同增益（组合 $z = 0.67$）。
4. **警惕小样本过拟合，拥抱“三联正交组合”**：极具方法论警示意义的是，野生型 `HAV`（源自甲型肝炎病毒 5′ UTR）在早期仅含 5–13 个靶点的筛选中并未排名第一，但在涵盖 847 个 ClinVar 致病突变的 v4 大屏中一举夺冠（平均 $z = 0.64$，336 次进入前三）。更令人惊讶的是，`HAV` 与其进化变体 `eHAV`（仅引入 `hp del` 与 `hp mut UA>GC` 共 4 nt 差异）在 847 个位点中表现出极强的**位点互斥互补性**（分别独享 226 与 169 个前三名位点）。由于没有任何单一基序在所有靶点上通吃，作者推荐在常规 PE 优化流程的最后阶段并行测试 **`eHAV`、`tevo2.0`、`HAV`** 三联组合（联合覆盖 706/847 即 83.4% 位点的 Top 3），极致需求时可扩展至六基序集合（增加 `eSBRMV1-A`、`FMDVA-2`、`tevopreQ1`）。

![c3p08_sakai2026_mech2](../attachments/Zotero/sakaiDirectedEvolutionSmall2026/c3p08_sakai2026_mech2.webp)

> [!tip] 原理插图导读（机制图 2）
> 上栏展示了 PE-PRISM 从 v1 广谱初筛到 v5 丰度定量的五轮完整闭环；左下热图直观呈现 v2 文库中碱基组成变化对活性的全局惩罚分布（星标标注了唯二近零惩罚的 GC 增益路径）；右下则拆解了 `tevo2.0` 与 `eHAV` 的关键突变及其在 847 个 ClinVar 致病位点中的互补优势。

### 3.3 瞬时体内递送动力学瓶颈与时空放大效应

> [!tip] 机制直觉类比：“蓄水池直供”与“一次性便携水囊”的漏损差距
> 先导编辑相比碱基编辑或 Cas9 切割需要完成更多成键与断键步骤（切口 → 退火 → 逆转录 → 瓣膜平衡 → 修复），对胞内活性 epegRNA 的停留时间要求极为严苛。双 AAV 持续转录如同连接市政自来水管网的蓄水池——即便水池有轻微渗漏，源源不断的进水也能维持高水位，因此不同防漏涂层的差别不大；而 **PE-eVLP（RNP 递送）** 与 **PE-LNP（mRNA + 化学合成 RNA 递送）** 则是没有后续补给的“一次性便携水囊”，水囊在细胞内的每一秒漏损都会直接决定能否熬到完成编辑，因此进化型 3′ 假结带来的抗降解优势在瞬时体内递送中被剧烈放大（从体外 1.1–2.0 倍放大至体内 2.1–4.6 倍）。

本研究在多种递送模态与体内器官模型中的对比数据，为这一**动力学限速假说（Kinetic Bottleneck Hypothesis）**提供了严密的定量闭环：

1. **递送瞬时性决定增益幅度**：在持续高表达的双 AAV9 小鼠皮层递送中（总剂量 $1.1 \times 10^{11}$ vg/鼠），`eHAV`、`eSBRMV1-A` 与 `tevopreQ1` 效率无统计学差异；在 PE-eVLP 脑室注射中，高转导 GFP⁺ 细胞核（epegRNA 相对充裕）差距较小（43% vs. 37%），而全皮层细胞核（多数处于低拷贝限速态）中 `tevo2.0` 展现出 **2.6 倍** 显著跃升（2.28% vs. 0.89%）。在暴露窗口最瞬时的 OF-02 PE-LNP 成年鼠肝脏递送中（1.7 mg kg⁻¹），体外 Hepa1-6 细胞中 1.1 倍（*Pcsk9*）与 2.0 倍（*Dnmt1*）的优势在体内被分别放大至 **2.1 倍**与 **4.6 倍**。
2. **化学合成与跨模态筛选解耦法则**：在需要化学合成 epegRNA（含 5′/3′ 端各 3 个 2′-O-甲基化与硫代磷酸酯修饰）的 RNA 电转（CD34⁺ HSPCs、16HBEge）、RNP 脂质体及肝脏 PE-LNP 体系中，长度仅 **27 nt** 的紧凑假结 **`eSBRMV1-A`** 屡次夺冠，凸显了“短链高合成纯度 + 稳定二级折叠”的双重工程红利。值得注意的是，LNP 体外（Hepa1-6）与体内肝脏表现高度正相关（Pearson $r = 0.79, P < 0.0001$），但 LNP 与质粒转染之间**无显著相关**（$r = 0.15, P = 0.61$），这意味着针对 LNP 临床管线的 3′ 基序筛选必须在合成 RNA/LNP 体系中独立进行，切忌直接套用质粒筛选排序。

![c3p08_sakai2026_mech3](../attachments/Zotero/sakaiDirectedEvolutionSmall2026/c3p08_sakai2026_mech3.webp)

> [!tip] 原理插图导读（机制图 3）
> 顶部连续谱揭示了从双 AAV 到 PE-LNP 递送瞬时性递增与胞内 epegRNA 限速效应增强的对应关系；下方三栏汇总了新生鼠脑部 eVLP、成年鼠肝脏 LNP 及人类原代细胞中的核心定量对比数据，直观展现瞬时递送场景下进化型 3′ 假结（特别是 `tevo2.0`、`eHAV` 与 27 nt `eSBRMV1-A`）的显著放大效应与安全性。

## 四、正文核心图表逐 Panel 深度拆解

### 4.1 Figure 1：PE-PRISM 自靶向池化报告平台构建与 v1 广谱初筛

![c3p08_sakai2026_fig1](../attachments/Zotero/sakaiDirectedEvolutionSmall2026/c3p08_sakai2026_fig1.png)

- **Panel a–b（研究动机与范式升级）**：阐明先导编辑器蛋白（SpCas9 切口酶 + 逆转录酶）已被充分改造，但 epegRNA 3′ 结构化基序既往测试不足 35 种；本研究将搜索范围扩展至 >2,500 个基序与 >850 个编辑位点，横跨天然多样性挖掘与定向进化。
- **Panel c（假结系统发育多样性）**：展示取自 PseudoBase 的天然假结在生命树中的广谱来源，覆盖病毒界（Riboviria、Duplodnaviria、Ribozyviria、Varidnaviria）、细菌、真核生物及合成序列。
- **Panel d（PE-PRISM 工作流）**：每个慢病毒转移质粒编码一个含候选 3′ 基序的 epegRNA 及其紧邻的合成靶位点（两侧配拆分条形码）；以低 MOI（≤0.3）转导 HEK293T 细胞池，再转染先导编辑器质粒，通过高通量测序（HTS）一次性读取基序序列与对应靶位点编辑结果，构建“基序 × 编辑结果”矩阵。
- **Panel e（v1 文库构成）**：460 个候选基序（189 假结、67 G-四链体、39 RT 招募元件、143 `tevopreQ1` 单点变体、22 对照）× 9 个靶位点 × 9 种编辑器（PEmax、PE6a–g、PE7）= 37,260 个总编辑条件。
- **Panel f–g（v1 筛选性能分布）**：以跨条件平均 $z$ 值（横轴）与过滤后文库代表度（纵轴）评估 457 个保留基序。阴性对照（None、Dead、Random）聚集于负值区，而一批天然假结展现出与 `tevopreQ1`（$z = 0.85$）比肩甚至更高的活性，包括人信号识别颗粒 `HSRP`（$z = 0.94$）、野生黄瓜花叶病毒 `WCMV`（$z = 0.86$）、人副肠孤病毒 `HPeV1`（$z = 0.75$）、土传黑麦花叶病毒 `SBRMV1`（$z = 0.67$）及甲型肝炎病毒 `HAV`（$z = 0.60$）。
- **Panel h（内源位点阵列验证）**：在 HEK293T 细胞中以质粒共转染（PEmax）验证顶级天然命中 `HSRP` 于 6 个内源基因座（*PAH*、*EMX1*、*ADA*、*SCN1A*、*FBN1*、*GLB1*）的编辑效率，其表现全面媲美 `tevopreQ1` 并远超 `Dead` 对照，证实池化筛选结果可有效迁移至内源基因组。

### 4.2 Figure 2：基于结构导向诱变（v2）与有益突变组合（v3）的并行定向进化

![c3p08_sakai2026_fig2](../attachments/Zotero/sakaiDirectedEvolutionSmall2026/c3p08_sakai2026_fig2.png)

- **Panel a（v2 结构导向定点诱变设计）**：针对 v1 筛选出的 13 个 <40 nt 优胜假结及 `tevopreQ1`，在保留预测二级结构前提下切除未配对末端，并对非配对环区引入全部单碱基插入/缺失/替换、对配对茎区引入协同双突变（含 Watson–Crick 及 G•U 摆动配对），生成 2,044 个变体（× 5 编辑 × 3 编辑器 = 30,660 编辑）。
- **Panel b–c（v2 筛选排名与母本对比）**：在 2,043 个有效变体中，阴性对照排名 ≥1,507（$z < -0.28$），`tevopreQ1` 排名第 228（$z = 0.48$）；**14 个假结家族中有 10 个的最优单变体超越 `tevopreQ1`**（$z = 0.67\text{–}1.20$），PEmax 下最优变体均值（$z = 0.90$）较天然母本（$z = 0.45$）提升 2.0 倍（$P = 3.6 \times 10^{-4}$），在 PE6c（$P = 1.1 \times 10^{-3}$）与 PE7（$P = 1.5 \times 10^{-2}$）中同样显著。
- **Panel d（FMDVA-2 顶配变体回复分析）**：拆解 `FMDVA-2` 最优变体表明，切除 1–2 nt 3′ 悬垂尾端不降低活性（$z = 0.18, 0.32$ vs. WT $0.07$），而核心增益来自 5:11 茎区配对双插入，且轻微偏好 U:G 摆动配对（$z = 1.00$）胜过 A:U（$z = 0.91$）。
- **Panel e（全局突变适应度惩罚矩阵）**：按 $\Delta(\text{A+U})$ 与 $\Delta(\text{G+C})$ 统计全部 v2 变体的平均性能降幅，揭示只有单 G/C 插入（降幅 0.01）和 AU→GC 双替换（降幅 0.06）几乎无性能惩罚，绝大多数突变均带来显著负效应。
- **Panel f–h（v3 组合文库设计与加性收益）**：将 v2 优胜单突变在家族内两两/三联组合（453 基序 × 13 编辑 × 3 编辑器 = 17,667 编辑），组合突变整体表现（$z = 0.45$）显著超越单突变（$z = 0.36$，配对单尾 $t$ 检验 $P = 9.8 \times 10^{-3}$）。
- **Panel i–j（v3 顶级基序双模态阵列验证）**：在 7–8 个靶位点 × 3 种编辑器 × 3 生物学重复中统计各基序排名分布。无论是质粒转染内源位点（Panel i）还是慢病毒自靶向转导（Panel j），`tevo2.0` 均以绝对优势稳居第一频次榜首（分别为 18/63 与 20/72），远超传统金标准 `tevopreQ1`（4/63 与 9/72）。

### 4.3 Figure 3：跨细胞系普适性、瞬时 eVLP/RNP 递送与原代细胞临床靶点验证

![c3p08_sakai2026_fig3](../attachments/Zotero/sakaiDirectedEvolutionSmall2026/c3p08_sakai2026_fig3.png)

- **Panel a–b（五种细胞系横向评估）**：在 HEK293T、HeLa、K562、U2OS 及小鼠 N2a 细胞（涵盖不同内源 RNase/外切体表达谱）中测试 12 个基序 × 8 个靶位点。不同细胞系间相关性高（$r = 0.63\text{–}0.84$），`tevo2.0` 整体平均 $z = 0.72$（`tevopreQ1` 仅 $0.12$），进入前三比例达 71–100%（`tevopreQ1` 仅 33–46%）。
- **Panel c（v3b PE-eVLP 剂量梯度瞬时 RNP 递送）**：在 HEK293T（*HEK3*、*FANCF*）与 N2a（*Dnmt1*、*Col12a1*）中，进化基序在最低剂量及递增剂量下均显著提升 eVLP 效力，其中 *Dnmt1* 在最低剂量下 `tevo2.0` 达 33% vs. `tevopreQ1` 12%（**2.8 倍**）。
- **Panel d（1/25 低剂量质粒转染对照与 Indel 评估）**：在同等 4 个靶点进行低剂量质粒转染，最优基序平均提升 1.2 倍（$P = 3.4 \times 10^{-3}$ 至 $2.7 \times 10^{-12}$），且所有条件下的 **Indel 副产物（深灰柱）均维持在极低水平**；值得注意的是，eVLP 与质粒在同一靶点上的最优基序并不完全一致（可能受 eVLP 中 COM 适配体包装与胞内运输影响）。
- **Panel e（人原代 CD34⁺ HSPCs 镰状细胞病 *HBB* 位点）**：以 PEmax mRNA + 化学合成 epegRNA/ngRNA 电转健康供体造血干/祖细胞，`eSBRMV1-A` 将编辑效率从 `tevopreQ1` 的 12% 翻倍提升至 **23%**（约 **1.9 倍**，$P = 2.3 \times 10^{-6}$）。
- **Panel f（囊性纤维化 *CFTR* F508del 3-bp CTT 插入校正）**：在 16HBEge 支气管上皮细胞 RNA 电转中 `eSBRMV1-A` 将原本已高度优化的 61% 进一步推高至 **67%**；而在更严苛的 PE-RNP 脂质体递送（HEK293T）中，`eSBRMV1-A` 实现从 5.7% 到 **15.3%** 的 **2.7 倍**跨越（$P = 2.1 \times 10^{-10}$）。

### 4.4 Figure 4：847 个 ClinVar 致病突变大规模校正（v4）与胞内丰度机制定量（v5）

![c3p08_sakai2026_fig4](../attachments/Zotero/sakaiDirectedEvolutionSmall2026/c3p08_sakai2026_fig4.png)

- **Panel a–b（v4 临床大屏设计）**：19 个候选与对照基序 × 1,000 个 ClinVar 致病突变（涵盖全部 12 种碱基替换及小片段插入/缺失）× 3 种编辑器 = 57,000 编辑事件，过滤后保留 **847 个**高质量位点。
- **Panel c–d（编辑性能山脊图与 Top-3 排名频次）**：PEmax 下 `Dead`（−1.40）、`Scramble`（−1.33）、`None`（−1.12）全面垫底；`tevopreQ1` 平均 $z = -0.20$（仅 79 次进前三）；而 **`HAV`（$z = 0.64$，336 次）、`tevo2.0`（$z = 0.49$，288 次）与 `eHAV`（$z = 0.49$，284 次）** 断层领先，顶级基序在 **>90%** 的致病位点上超越 `tevopreQ1`。
- **Panel e（核心变体二级结构突变位点图）**：精确标示 `tevo2.0`（源于 preQ1 核糖开关，含茎区双插入 `hp ins UA` + 双替换 `hp mut UA>CG`）与 `eHAV`（源于甲肝病毒 5′ UTR，含茎区双缺失 `hp del` + 双替换 `hp mut UA>GC`）的分子改造位点。
- **Panel f–g（三联互补韦恩图与跨编辑器一致性）**：`eHAV`、`HAV`、`tevo2.0` 三者联合覆盖 **706/847（83.4%）** 位点的前三名，其中 `HAV` 与 `eHAV` 仅差 4 nt 却分别独享 226 与 169 个位点；且三者在 PEmax、PE6c、PE7 三种编辑器下均保持一致的领先优势。
- **Panel h–k（v5 支架条形码丰度定量体系与结果）**：将 10 个 10-nt 冗余条形码嵌入引导支架四环（6,000 种 pegRNA），以 $\text{RNA}/\text{DNA}$ 测序比值直接测量胞内 epegRNA 稳态丰度。在 PEmax（5/6 顶级基序）与 PE7（6/6 顶级基序）下，进化基序均表现出高于 `tevopreQ1` 的中位胞内丰度，直接锁定“提升胞内 RNA 稳态水平”为核心作用机制。

### 4.5 Figure 5：小鼠脑部 PE-eVLP 与肝脏 PE-LNP 体内瞬时递送放大验证

![c3p08_sakai2026_fig5](../attachments/Zotero/sakaiDirectedEvolutionSmall2026/c3p08_sakai2026_fig5.webp)

- **Panel a（瞬时体内递送概念图）**：对比 PE-LNP（RNA 载荷）与 PE-eVLP（RNP 载荷）的递送瞬时性与 epegRNA 表达瓶颈。
- **Panel b（新生鼠脑部 v3b PEmax-eVLP 体内编辑）**：P0 阶段 C57BL/6J 小鼠脑室注射（ICV）$5 \times 10^{10}$ 个 eVLPs，3 周后分离全皮层细胞核测序 *Dnmt1* +2 GCTG>CAAC：`tevo2.0` 将全皮层编辑效率从 `tevopreQ1` 的 0.89% 提升至 **2.28%**（**2.6 倍**，$P = 2.2 \times 10^{-3}$），且 Indel 副产物几乎为零。
- **Panel c（成年鼠肝脏 OF-02 PE-LNP 体内编辑）**：6–7 周龄雌性 C57BL/6J 小鼠单次眶后静脉注射（RO）1.7 mg kg⁻¹ 总 RNA（mRNA:epegRNA:ngRNA = 1.0:0.9:0.1），1 周后检测全肝编辑效率：在 *Dnmt1* +2 G>C（PEmax）中 `eHAV` 较 `tevopreQ1` 提升 **4.6 倍**（$P = 2.1 \times 10^{-4}$）；在 *Pcsk9* +1 TTAC 插入（PE6c）中紧凑型 `eSBRMV1-A`（27 nt）将效率翻倍提升至约 18%（**2.1 倍**，$P = 3.5 \times 10^{-7}$）。

## 五、方法学亮点、局限性与领域影响批判性评估

> [!warning] 批判性审视：局限性与工程落地注意事项
> 1. **靶点序列依赖性尚未被算法攻克**：即便在 847 个 ClinVar 位点的海量数据上结合 ViennaRNA 与 RNAstructure 进行了系统热力学建模，仍无单一计算特征能可靠预测最优基序。当前工程实践仍需采用“3 基序（`eHAV`/`tevo2.0`/`HAV`）或 6 基序实验并筛”策略。
> 2. **跨递送模态不可盲目外推**：质粒转染与 PE-LNP 的基序效率相关性近乎为零（$r = 0.15$），反映出化学修饰（2′-O-Me/PS）、合成纯度、体外预折叠动力学及内体逃逸过程会重塑最优基序排序。
> 3. **演化深度仍处于局域邻域**：本研究最终胜出的变体相较母本仅含 ≤4 个突变，说明当前仅探索了天然假结周围极浅的局域适应度景观，后续结合多轮迭代与深度生成模型仍有可观提升空间。
> 4. **细胞毒性与先天免疫原性缺位**：虽然 14 个 CIRCLE-seq 脱靶位点验证了极佳的 DNA 特异性，但新型病毒源 RNA 假结（如源自甲肝病毒或植物病毒）在原代细胞或体内高剂量 LNP 递送中是否触发 RIG-I/MDA5/TLR 先天免疫传感，原文未报告相关评估数据，临床转化前需专项补齐。

> [!example]- 实操指南：科研与药物开发中的 3′ 基序选型决策树
> 1. **常规质粒 / 慢病毒 / 筛选应用**：优先并行测试 **3 基序核心组合**（`eHAV`、`tevo2.0`、`HAV`），在 >83% 的位点中即可锁定 Top-3 最优解；若追求极限效率，扩展至 6 基序（追加 `eSBRMV1-A`、`FMDVA-2`、`tevopreQ1`）。
> 2. **化学合成 epegRNA（LNP / RNP / RNA 电转）**：务必在体外合成 RNA/LNP 体系中独立筛选，重点纳入长度仅 **27 nt** 的 **`eSBRMV1-A`** 以兼顾合成纯度与体内放大红利。
> 3. **双 AAV 体内递送**：进化假结（0 bp 蛋白增重）显著优于 PE7（+600 bp）；在高剂量饱和区间与 `tevopreQ1` 相当，但在临床低剂量安全窗口内有望释放更强保护优势。
> 4. **Twin-PE / 多重先导编辑**：在同一病毒载体中为不同 epegRNA 分配**序列正交**的假结（如一端用 `tevo2.0`，另一端用 `eHAV` 或 `eSBRMV1-A`），可有效降低慢病毒/AAV 包装时的同源重组与模板切换风险。

## 六、高阶自测题（含折叠解析）

### 问题 1：机制辨析与实验证据链
在 v1 和小规模阵列实验中，进化型 3′ 假结在 PE7 体系中相较 `Dead` 对照几乎没有增益，但在 v4（847 个 ClinVar 位点）和 v5 丰度实验中却在 PE7 体系下展现出明显的编辑效率与胞内 RNA 丰度提升。请结合 La 蛋白的结合机制解释这一看似矛盾的现象，并说明其对高通量筛选方法学的启示。

> [!success]- 参考解析
> 1. **分子机制层面**：PE7 通过将内源 La 蛋白的 N 端结构域融合至先导编辑器，特异性识别并结合 RNA 聚合酶 III 转录终止产生的 3′ 端 poly(U) 尾的 2′-羟基，从而保护缺乏 3′ 结构基序的 pegRNA 免遭外切酶降解。当 3′ 端连接刚性假结时，假结在空间上会**位阻拮抗（steric occlusion）** La 蛋白与 poly(U) 尾的结合，因此在少数测试位点上表现出“假结与 La 无法叠加、增益有限”的表象。
> 2. **大规模统计层面**：然而，La 结合并不能完全消除所有序列背景下 3′ 延伸区的降解与错折叠；当样本量从几个位点扩大至 847 个多样化 ClinVar 致病突变（v4）以及 60 个 pegRNA 的直接丰度测量（v5）时，高刚性进化假结自身更强的外切酶阻断能力所带来的净收益在统计学上重新凸显（v5 中 6/6 顶级基序在 PE7 下中位丰度均高于 `tevopreQ1`）。
> 3. **方法学启示**：小规模（1–10 个靶点）报告基因测试极易受位点特异性方差干扰，既可能引发“过拟合”（高估局部最优变体），也可能低估在广泛基因组背景下的真实效应量；PE-PRISM 这类跨数百个真实致病位点的并行筛选是避免此类偏差的关键。

### 问题 2：RNA 定向进化热力学规律
在 v2 文库的全局碱基组成惩罚矩阵（Fig. 2e）中，为什么“不改变 A+U 与 G+C 净组成的保结构突变”仍会产生显著负惩罚（$\Delta z = -0.14$），而唯独“单 G/C 插入（$-0.01$）”与“AU→GC 双替换（$-0.06$）”几乎无惩罚？这一现象如何解释为何静态 MFE 计算无法准确预测 3′ 基序活性？

> [!success]- 参考解析
> 1. **突变适应度惩罚的物理本质**：天然病毒与核糖开关假结经过长期自然选择，其茎区碱基堆叠（base stacking）、环-茎非经典三级氢键（如 A-minor 相互作用）以及共转录折叠动力学已处于高度优化的局部极值。即便保持总碱基组成与理论 Watson–Crick 配对不变（例如交换 G:C 与 C:G 的方向，或替换环区碱基），仍可能破坏局部螺旋扭角、三级氢键或引入替代错折叠路径，因此平均表现为净损害（$\Delta z = -0.14$）。
> 2. **GC 增益的缓冲机制**：净插入单个 G/C 或将一对 A:U 替换为三个氢键的 G:C 对，直接增强了假结茎区的局部热力学稳定性与共轴堆叠刚性，足以抵消多数伴随的结构微扰，从而成为突变景观中容错率最高的安全路径；相反，净丢失 2 个 G/C（$\Delta z = -0.37$）会直接削弱茎区抗解旋能力，导致外切酶趁虚而入。
> 3. **静态 MFE 预测失灵的原因**：常规二级结构热力学模型（如 ViennaRNA MFE）无法精确刻画假结的非嵌套三级接触、共转录折叠动力学陷阱以及胞内 Mg²⁺/外切体/Cas9 复合物微环境对构象系综的动态重塑，因此必须依赖活细胞内 PE-PRISM 功能筛选而非纯从头自由能计算。

### 问题 3：体内递送工程与转化策略设计
某基因治疗团队计划开发基于 LNP 递送的肝脏先导编辑药物以校正特定单基因代谢病突变。如果他们先在 HEK293T 细胞中通过质粒转染筛选出了最优的 3′ 基序，直接将其用于化学合成 epegRNA 并装入 LNP 进行小鼠肝脏给药，该研发流程存在哪两个致命隐患？应如何重构筛选与验证路径？

> [!success]- 参考解析
> 1. **隐患一：质粒转染与 LNP 递送之间缺乏相关性**。Sakai et al. (2026) 在 Hepa1-6 细胞中证实，质粒转染与 LNP 递送的基序效率无显著相关性（Pearson $r = 0.15, P = 0.61$）。质粒由 Pol III 持续转录生成天然无修饰 RNA，而 LNP 递送的是带有 2′-O-Me/硫代磷酸酯化学修饰的体外合成 epegRNA，其化学合成纯度（受长度强烈影响）、脂质包裹释放与瞬时降解动力学均与质粒体系截然不同。
> 2. **隐患二：忽略合成长度红利与瞬时体内放大效应**。若仅凭质粒数据淘汰了较短的 `eSBRMV1-A`（27 nt），将错失其在化学合成收率/纯度以及 LNP 肝脏递送中的巨大优势（如 *Pcsk9* 体内提升 2.1 倍）。
> 3. **重构方案**：① 先完成 spacer/PBS/RTT 的常规优化，将 3′ 基序选型置于优化流程的最终阶段；② 直接化学合成包含推荐 3–6 个核心基序（必含 **`eHAV`、`tevo2.0`、`HAV`、`eSBRMV1-A`**）的修饰 epegRNA；③ 在目标肝细胞系（如 Hepa1-6 或原代肝细胞）中**直接采用目标 LNP 配方进行体外筛选**——因体外与体内 LNP 效率高度正相关（$r = 0.79, P < 0.0001$），可精准锁定体内最优候选并放大临床前疗效；④ 最终对体内组织进行 CIRCLE-seq 提名位点的脱靶深度测序及先天免疫原性评估。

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
