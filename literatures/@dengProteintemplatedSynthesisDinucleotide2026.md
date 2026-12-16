---
title: Protein-templated synthesis of dinucleotide repeat DNA by an antiphage reverse transcriptase
tags:
- Literature/GeneEditing
- prokaryotic-immunity/antiphage-rt
- prokaryotic-immunity/drt3
- prokaryotic-immunity/abortive-infection
- mechanism/protein-templated-dna
- mechanism/telomerase-like-rt
- structural-biology/cryo-em
- phage-host/st61-trigger
authors:
- Pujuan Deng
- Hyunbin Lee
- Carlo Armijo
- Haoqing Wang
- Alex Gao
journal: Science
year: 2026
published: '2026-06-18'
doi: 10.1126/science.aed1656
status: 精读完成
related: []
collections:
- 基因编辑/4. 原核抗噬菌体免疫与反防御机制
citekey: dengProteintemplatedSynthesisDinucleotide2026
zotero-key: W95JU4RW
zotero_uri: zotero://select/library/items/W95JU4RW
---

# Protein-templated synthesis of dinucleotide repeat DNA by an antiphage reverse transcriptase

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/W95JU4RW)
> - **PDF 附件**：[Deng 等 - 2026 - Protein-templated synthesis of dinucleotide repeat DNA by an antiphage reverse transcriptase.pdf](file:///C:/Users/yang/Zotero/storage/QJFS8U27/Deng%20%E7%AD%89%20-%202026%20-%20Protein-templated%20synthesis%20of%20dinucleotide%20repeat%20DNA%20by%20an%20antiphage%20reverse%20transcriptase.pdf)
> - **Citekey**：`@dengProteintemplatedSynthesisDinucleotide2026`

---

> [!abstract] 文献核心摘要
> **原题**：*Protein-templated synthesis of dinucleotide repeat DNA by an antiphage reverse transcriptase*
> **作者**：Pujuan Deng†, Hyunbin Lee†, Carlo Armijo†, Haoqing Wang, Alex Gao*（Stanford University，通讯作者：`algao@stanford.edu`）
> **期刊**：*Science*（First Release / Ahead of Print，2026 年 4 月 16 日在线发表；投稿 2025-11-21，接收 2026-04-08；DOI: `10.1126/science.aed1656`，注：First Release 正文第 7 页补充材料页脚处存在排印变体 `science.aeb1656`）
> **核心突破**：原核[[防御相关逆转录酶|Defense-Associated Reverse Transcriptase, DRT]] 系统 **DRT3** 在分子组成上独树一帜，由分属两个不同进化支的逆转录酶 **Drt3a**（Class 2 UG RT / UG3）、**Drt3b**（Class 1 UG RT / UG8）与一条 ~130 nt 的[[非编码 RNA|Noncoding RNA, ncRNA]] 共同构成。作者通过生化重建、高通量测序与 **2.6 Å** [[冷冻电子显微镜|Cryo-Electron Microscopy, Cryo-EM]] 结构解析（PDB `9Z6Y`、`9Z6Z`），发现 *E. coli* GF3-3 来源的 **EcDRT3** 组装为 $D_3$ 对称的 **6:6:6 核糖核蛋白（RNP）六聚体**，可在无噬菌体感染时即组成型合成长链交替双链 DNA——**poly(GT/AC) dsDNA**。其中，Drt3a 以类[[端粒酶|Telomerase]]模式读取 ncRNA 中保守的 `5'-ACACAC-3'` 模体，利用拇指域保守 $\beta$-发夹作为“拉链头”迭代合成游离的 **poly(GT) ssDNA**；而最颠覆中心法则传统认知的发现来自 **Drt3b**——其经典核酸模板通道被自身 C 端环（645–650）、内部延长环（112–169）及 N 端延伸（NTE）彻底封闭，在**完全缺乏核酸模板**的条件下，以 C 端 **Tyr650** 共价引发，并凭借活性中心保守氨基酸（以 **Glu26**、**Arg253** 及延伸至上游 6 个碱基的识别口袋为核心）直接充当“[[蛋白模板|Protein Template]]”，精准编码互补的 **poly(AC) ssDNA**。两条互补单链在六聚体外围退火形成 poly(GT/AC) dsDNA，并在噬菌体 T1 编码的 SH3 样折叠蛋白 **ST61** 触发下诱导宿主毒性反应，阻断噬菌体复制。

## 一、核心机制与工程参数速查表

| 参数维度 | EcDrt3a（Class 2 UG RT / UG3） | EcDrt3b（Class 1 UG RT / UG8） | EcDRT3 整体复合物与免疫表型 |
| :--- | :--- | :--- | :--- |
| **系统来源与同源分布** | *E. coli* GF3-3（EcDRT3）；*E. coli* ECOR12（Ec2DRT3，两系统氨基酸一致性 **32%**） | 与 Drt3a 高度共进化（独立系统发育树拓扑基本一致） | 跨 **$\ge 20$ 个细菌门**分布，代表性序列 $n = 1{,}232$；2 个次级分支（83 个代表，**7%**）额外偶联 **SLATT 结构域**膜蛋白 |
| **蛋白尺寸与表观分子量** | **420 aa**（SDS-PAGE 表观分子量约 **45–48 kDa**） | **650 aa**（SDS-PAGE 表观分子量约 **72–75 kDa**；体外加 dNTP 后因共价连接 DNA 弥散上移至 **>260 kDa**） | 伴侣 ncRNA 长度 **~130–131 nt**（TBE-Urea PAGE ~130 nt，二级结构图精确标注 1–131 nt），含 4 个茎环（SL1–SL4） |
| **结构域排布** | `1–29` NTE；`29–287` RT 催化域（fingers–palm）；`287–420` Thumb 拇指域（内含保守 **$\beta$-发夹 323–338**） | `1–48` NTE；`48–336` RT 催化域（内含特异性**延长环 112–169**）；`336–606` **$\alpha$Rep**（$\alpha$-螺旋重复域，取代经典 Thumb）；`645–650` **C-loop** | $D_3$ 对称 **6:6:6 六聚体**（双三聚体尾对尾二聚化）；静息态与延伸态核心 Drt3b 六聚体 RMSD = **~0.302 Å**；三聚体层间埋藏表面积 **~1,768 Å$^2$** |
| **催化活性中心与引发机制** | 经典 **YVDD** 模体（`D197/D198`；失活突变体 `3a YVAA` = `D197A/D198A`）；**无蛋白共价引发**，亦无 ncRNA-DNA 共价连接（具体从头引发机制原文未报告） | 经典 **YVDD** 模体（`D291/D292`；`3b YVAA` = `D291A/D292A`；Ec2DRT3b 为 `D278A/D279A`）；C 端 **Tyr650** 羟基作为亲核试剂介导**蛋白共价引发**（同源序列保守为 Tyr 或偶见 Ser） | 两者催化中心及 ncRNA 均为抗噬菌体防御所必需；任一失活均完全消除体内防御活性 |
| **模板来源与底物专一性** | **ncRNA 模板化**：以 ncRNA 保守 `5'-A108 C109 A110 C111 A112 C113-3'` 为模板（`A108–C109` 模板区，`A110–C113` 对齐区）；体外仅需 **dGTP + dTTP** | **纯蛋白模板化（无核酸模板）**：活性中心 6 碱基口袋（`dC13–dA18`），核心门控残基 **Glu26**、**Arg253**、**Gly248** 等；体外仅需 **dATP + dCTP** | 体外与体内均合成互补交替双链 **poly(GT/AC) dsDNA**；体内不依赖噬菌体感染即组成型积累（占测序 reads 约 1–2% [EcDRT3] 与 3–4% [Ec2DRT3]） |
| **产物长度与酶动力学特征** | 游离 **poly(GT) ssDNA**，琼脂糖凝胶呈约 **0.2 至 >5 kb** 弥散带（对 S1 核酸酶敏感，不依赖蛋白酶 K 释放） | 蛋白共价连接的 **poly(AC) ssDNA**，长度显著短于 poly(GT)（约 **0.1–0.5 kb**，需蛋白酶 K 消化方可在琼脂糖胶显带） | 延伸态 Drt3a 停滞于模板末端（解链为限速步）；Drt3b 始终停滞于 3' 端 `dA`（`dA` 掺入后的转位为限速步）；具体 $k_{\text{cat}}/K_m$ 常数**原文未报告** |
| **冷冻电镜结构与质控参数** | 静息态解析 5 nt cDNA（`TGTGT`）；延伸态解析完整 6 nt cDNA（`TGTGTG`）+ 进入位 `dT17` | 静息态与延伸态均捕获 3' 端 `dA18` 结合状态；尝试用 `ddATP + dCTP` 捕获 `dC` 添加态仍得相同构象 | **2.6 Å**（静息态 `9Z6Z` / `EMD-76002`，延伸态 `9Z6Y` / `EMD-76001`）；与嗜热脂肪地芽孢杆菌 II 型内含子 RT（PDB `6AR1`）核心对齐 RMSD = **0.935 Å** |
| **抗噬菌体谱与 EOP 保护倍数** | 单独保留 Drt3a 活性（`3b YVAA`）无法防御 T1 | 单独保留 Drt3b 活性（`3a YVAA`）无法防御 T1 | 异源表达于 *E. coli* K-12 强效防御噬菌体 **T1、T4、T5**；基于 Fig. 1B / 3J / 5B 梯度点斑实验，EcDRT3 与 Ec2DRT3 抗 T1 保护倍数约 **$10^4\text{–}10^5$ 倍**（T4、T5 精确 EOP 数值位于在线补充材料，正文**原文未报告**） |
| **关键突变与消融实验** | `3a YVAA`（D197A/D198A）；ncRNA 模板突变 `A108G`（`GCACAC`）与 `C109T`（`ATACAC`）均完全消除体外/体内合成与抗 T1 防御 | `3b YVAA`（D291A/D292A）；`Y650F` 消除共价迁移、体内 dsDNA 与防御；`E26A` 严重截短产物；`E26Q`/`E26A` 致 dA 位点 **dG 错配率升至 19–22%** 且彻底丧失防御 | 5 株 T1 逃逸株（`T1.e1`–`T1.e5`）全部命中未表征基因 **ST61**（预测 SH3 样折叠）失活突变；ST61 与 WT EcDRT3 共表达（0.002% 阿拉伯糖诱导）引发强烈宿主毒性（降 3–4 个数量级），下游直接效应分子**原文未报告** |

> [!note] 文献版本与补充数据边界说明
> 本精读笔记基于 *Science* First Release 主稿 PDF（共 13 页，包含全部正文、文献、数据保藏号及 Fig. 1–Fig. 5）。原文在线补充材料（Materials and Methods、Figs. S1–S14、Table S1、Data S1–S8）托管于出版商网站，未随主稿 PDF 一并封装；因此仅在补充材料中呈现的单项数值（如 T4/T5 的具体 EOP 柱状图定量、冷冻电镜颗粒数与 FSC 详表）均严格标注“原文未报告”，所有定量结论均严格锚定于主稿正文与 5 张高分辨率原图。

## 二、研究背景与核心科学问题

在所有生命域的遗传信息流动中，[[核酸聚合酶|Nucleic Acid Polymerase]]传统上被划分为两大阵营：一类是**模板依赖型聚合酶**（如 DNA 聚合酶、RNA 聚合酶、经典逆转录酶），严格依据既有核酸链的[[沃森-克里克碱基配对|Watson-Crick Base Pairing]]原则复制遗传信息；另一类是**模板非依赖型聚合酶**，其产物序列复杂度通常受到严格限制——要么生成低复杂度的均聚物（如 poly(A) 聚合酶、线粒体 TUTase）或近随机 3' 尾链（如[[末端脱氧核苷酸转移酶|Terminal Deoxynucleotidyl Transferase, TdT]]），要么仅能凭借有限的蛋白位点合成极短的固定模体（如 tRNA [[CCA 添加酶|CCA-Adding Enzyme]] 仅添加 3 nt 的 CCA，跨损伤 DNA 聚合酶 **Rev1** 仅以蛋白精氨酸为模板插入单个 dC，或 cGAS/CD-NTase 合成环状寡核苷酸）。自然界中极少见的例外是真核生物（如秀丽隐杆线虫）的核苷酸转移酶 **RDE-3**，它能在无模板条件下向 RNA 3' 端添加交替的 poly(UG) 尾链以介导 RNA 干扰。

近年来，细菌基因组中广泛存在但长期功能未知的“未知类群逆转录酶”（[[未知类群逆转录酶|Unknown Group Reverse Transcriptases, UG RTs]]）被证实构成庞大的原核抗噬菌体防御武器库（统称为 DRTs）。尽管它们共享逆转录酶折叠骨架，其催化机理却呈现出惊人的多样性：
- **AbiK**（Class 1 UG RT）：以酪氨酸蛋白共价引发，执行类 TdT 的随机序列 ssDNA 合成。
- **DRT9**（Class 2 UG RT）：以蛋白共价引发并依赖 ncRNA 模板，合成长链 poly(dA) 均聚物。
- **DRT2**（Class 2 UG RT）：利用自身 ncRNA 进行滚环逆转录，串联拼接出基因组原本并不编码的毒性“从头基因”（*neo*）。

在所有 UG RT 家族中，**DRT3** 的遗传架构显得格外反常：它同时编码**两个分属不同进化大类的逆转录酶**——Class 2 的 **Drt3a**（UG3）与 Class 1 的 **Drt3b**（UG8），外加一条紧邻的 **ncRNA**。这一独特组合抛出了三个层层递进的核心科学问题：
1. **双酶分工之谜**：为何单个抗噬菌体系统需要同时维持两套序列迥异的逆转录酶及其催化活性？它们各自合成何种核酸产物？
2. **无模板精准编码之谜**：若其中某一亚基缺乏核酸模板，蛋白质活性中心能否突破“短模体限制”，实现长达数百碱基的**序列特异性长链 DNA 蛋白模板化合成**？
3. **免疫激活逻辑之谜**：若产物在无噬菌体感染时即已组成型存在，细菌如何避免自我毒害，又如何识别入侵噬菌体并启动防御？

```mermaid
flowchart LR
    subgraph Complex["EcDRT3 6:6:6 核糖核蛋白六聚体 (D3 对称, 2.6 Å)"]
        direction TB
        A["EcDrt3a (420 aa, Class 2 UG RT)<br/>YVDD: D197/D198 + ncRNA (131 nt)"]
        B["EcDrt3b (650 aa, Class 1 UG RT)<br/>YVDD: D291/D292 + Tyr650 共价引发"]
    end

    A -->|"读取 ncRNA 5'-ACACAC-3'<br/>仅需 dGTP + dTTP"| P1["游离 poly(GT) ssDNA<br/>(~0.2 至 >5 kb)"]
    B -->|"无核酸模板: Glu26/Arg253 蛋白模板<br/>仅需 dATP + dCTP"| P2["Drt3b-Tyr650 共价 poly(AC) ssDNA<br/>(~0.1–0.5 kb)"]

    P1 --> DS["六聚体外围退火形成<br/>组成型 poly(GT/AC) dsDNA"]
    P2 --> DS

    Phage["入侵噬菌体 T1<br/>(Tunavirinae 亚科)"] -->|"表达触发蛋白"| ST61["ST61 蛋白<br/>(预测 SH3 样折叠)"]

    DS --> Trigger{"协同激活开关<br/>(下游直接效应子待解)"}
    ST61 --> Trigger
    Trigger -->|"阻断噬菌体复制 (抗 T1 保护 10^4-10^5 倍)"| Abi["宿主细胞毒性 / 生长停滞<br/>(流产感染样抗病毒防御)"]
```

![c4p03_deng2026_mech1](../attachments/Zotero/dengProteintemplatedSynthesisDinucleotide2026/c4p03_deng2026_mech1.webp)

> [!tip] 原理插图导读（机制图 1：EcDRT3 6:6:6 双三聚体全景与免疫路径）
> 本图从宏观结构到免疫结局串联了 EcDRT3 的全链路工作逻辑：**Panel A** 展示 2.6 Å 冷冻电镜解析的 $D_3$ 对称双三聚体组装（层内由 Drt3b `Glu389–Arg390` 环状盐桥锁固，层间埋藏 ~1,768 Å$^2$ 界面，外围沟槽容纳退火双链）；**Panel B** 阐明 EcDrt3a（ncRNA 模板化 poly(GT)）与 EcDrt3b（纯蛋白模板化、Tyr650 共价引发 poly(AC)）如何正交分工并在外围退火形成组成型 poly(GT/AC) dsDNA；**Panel C** 呈现噬菌体 T1 注入基因组并表达触发蛋白 ST61 后，与储备 dsDNA 共同引爆流产感染防御的完整路径。

## 三、逐图深度拆解与分子机制剖析

### 3.1 DRT3 形成 RNP 复合物并组成型合成交替 poly(GT/AC) dsDNA（Fig. 1）

> [!tip] 机制直觉类比：双主轴协同编织机
> 经典逆转录酶如同单轴纺纱机，需要外源 RNA 蓝图纺出单链 cDNA。EcDRT3 则如同一台配备双独立主轴的精密织布机：A 主轴（Drt3a）照着机身自带的 6 碱基打孔纸带（ncRNA 的 `ACACAC`）不断织出游离的 G-T 经线；B 主轴（Drt3b）完全不装纸带，而是用自身金属模具（蛋白活性中心）的机械凸轮直接压印出与自身铆接的 A-C 纬线。两条严格互补的线束一出机口便自动拧合成双股绳索，在平时即预先储备于车间（细菌胞质）内待命。

![c4p03_deng2026_fig1](../attachments/Zotero/dengProteintemplatedSynthesisDinucleotide2026/c4p03_deng2026_fig1.webp)

**Fig. 1 逐 Panel 深度解析**：
- **Panel A（系统发育与门类分布）**：基于 Drt3a 与 Drt3b 串联比对构建的 DRT3 系统发育树（$n = 1{,}232$ 个代表序列）显示，DRT3 呈散在分布横跨至少 **20 个细菌门**（以变形菌门 Pseudomonadota、拟杆菌门 Bacteroidota、厚壁菌门 Bacillota 与放线菌门 Actinomycetota 为主），且 Drt3a 与 Drt3b 各自独立进化树拓扑高度一致，证实两者在漫长进化中紧密共进化。值得注意的是，树上两个次级分支（共 83 个代表，占 **7%**）还伴随编码一个含 **SLATT 结构域**的跨膜蛋白，提示部分 DRT3 亚型可能直接偶联膜孔道效应子。
- **Panel B（遗传架构与抗 T1 噬菌体表型）**：作者克隆了分属不同进化支的两个同源系统——*E. coli* GF3-3 来源的 **EcDRT3** 与 *E. coli* ECOR12 来源的 **Ec2DRT3**（序列一致性仅 32%，后者上游多一个失活的整合酶基因）。在大肠杆菌 K-12 中异源表达时，两者均对噬菌体 **T1、T4、T5** 赋予强效防御；在 Panel B 的 T1 十倍梯度点斑实验中，野生型（WT）使噬菌斑滴度骤降约 **$10^4\text{–}10^5$ 倍**。一旦破坏 Drt3a 催化中心（`3a YVAA`：`D197A/D198A`）、破坏 Drt3b 催化中心（`3b YVAA`：EcDRT3 为 `D291A/D292A`，Ec2DRT3 为 `D278A/D279A`）或敲除 ncRNA（`ΔncRNA`），抗噬菌体活性即彻底丧失。
- **Panel C–E（体内非链特异性 dsDNA 测序揭示组成型产物）**：对表达 EcDRT3 或 Ec2DRT3 的细菌裂解液进行 Tn5 转座酶标记测序（tagmentation sequencing，专测双链 DNA），将无法比对回宿主/质粒参考基因组的未比对序列（unmapped reads）进行模体挖掘（Panel C–D），惊人地发现了极度显著的交替二核苷酸重复模体 `TGTGTGTGTGTGT`（EcDRT3：$N = 22{,}647$，$E = 8.6 \times 10^{-5102}$；Ec2DRT3：$N = 59{,}332$，$E = 3.9 \times 10^{-5987}$）。Panel E 的 4 次重复定量表明，无论有无 T1 噬菌体感染，野生型均**组成型**产生大量含 `(AC)6` 与 `(GT)6` 模体的 dsDNA（EcDRT3 约占总 reads 的 1–2%，Ec2DRT3 高达 3–4%），而 `3a YVAA`、`3b YVAA` 与 `ΔncRNA` 突变体中该信号完全归零。
- **Panel F–I（RNP 复合物纯化与 ncRNA 鉴定）**：在 EcDrt3a 内部插入不影响活性的 His$_6$ 标签进行亲和纯化与分子排阻色谱（SEC，Panel F），洗脱出高分子量单峰且 $A_{254} > A_{280}$，提示富含核酸。SDS-PAGE 结合考马斯亮蓝与 SYBR Gold 双染色（Panel G）显示复合物由等化学计量比的 **EcDrt3b**（~72–75 kDa）、**EcDrt3a**（~45–48 kDa）及一条核酸条带组成。TBE-Urea 变性胶显示该核酸长约 **130 nt** 且完全被 RNase 降解（Panel H），小 RNA 测序将其精准定位至 *drt3b* 下游的 **EcDRT3 ncRNA** 位点（Panel I）。
- **Panel J（体外 dNTP 反应揭示 Drt3b 蛋白共价引发）**：将纯化的 EcDRT3 RNP 与 dNTP 体外温育后跑 SDS-PAGE，发现 **EcDrt3b 条带显著向上弥散偏移**（从 ~75 kDa 拖尾至 >260 kDa），而 EcDrt3a 分子量丝毫未变。该迁移偏移在 `3b YVAA` 中完全消失，但在 `3a YVAA` 及单独纯化的 apo Drt3b 中依然保留——直接证明 **EcDrt3b 合成的 DNA 共价铆接在 Drt3b 蛋白自身**。
- **Panel K–N（双链产物核酸酶敏感性与互补退火重建）**：体外反应产物经琼脂糖电泳显示为长达数 kb 的弥散 DNA（Panel L）。WT 产物同时对 S1 核酸酶（降解 ssDNA）和双链 DNase（Duplex DNase）部分耐受，证实混合存在 ssDNA 与 dsDNA；经蛋白酶 K（`+ProK`）消化释放 Drt3b 共价连接的单链后，抗 S1 核酸酶的双链比例显著增加。更为精妙的是单酶失活对照（Panel L–M）：
  - `3a YVAA`（仅 Drt3b 有活性）：仅在 `+ProK` 后可见较短（~0.1–0.5 kb）、完全被 S1 降解的 ssDNA；
  - `3b YVAA`（仅 Drt3a 有活性）：无论是否加 ProK 均可见长链（~0.2–>5 kb）、完全被 S1 降解的 ssDNA；
  - **混合退火实验（Panel M）**：将 `3a YVAA` 与 `3b YVAA` 各自合成的 ssDNA 混合，凝胶条带荧光强度陡增且染色色调发生双链特征性偏移，随后对体外 WT 产物进行非链特异性 dsDNA 测序（Panel N），同时检出高丰度的 `(AC)6`（~52%）与 `(GT)6`（~40%）reads，铁证如山地确立了 **Drt3a 与 Drt3b 分工合成互补单链并退火形成 poly(GT/AC) dsDNA** 的核心模型。

### 3.2 2.6 Å 冷冻电镜解析 EcDRT3 的 $D_3$ 对称 6:6:6 六聚体架构（Fig. 2）

> [!tip] 机制直觉类比：双层三联涡轮反应釜
> EcDRT3 并非松散的 1:1 异源二聚体，而是一座高度刚性的双层建筑：三组 Drt3b 亚基像三片互锁的中心轴叶轮，靠正负电荷交替咬合的“环形卡箍”（E389–R390 盐桥环）锁死成一层三聚体；上下两层三聚体再背靠背通过 1,768 Å$^2$ 的高强度法兰盘紧固成六聚体核心。六个 Drt3a–ncRNA 催化单元环绕挂载在外周，整个骨架在反应前后几乎纹丝不动（RMSD 仅 0.302 Å），从而在外壁自然形成一条环绕通道，让相邻出口吐出的 poly(GT) 与 poly(AC) 单链就近相遇退火。

![c4p03_deng2026_fig2](../attachments/Zotero/dengProteintemplatedSynthesisDinucleotide2026/c4p03_deng2026_fig2.webp)

**Fig. 2 逐 Panel 深度解析**：
- **Panel A–B（全局电镜密度图与原子模型）**：作者分别解析了无 dNTP 静息态（PDB `9Z6Z`，2.6 Å）与加 dNTP 延伸态（PDB `9Z6Y`，2.6 Å）的 EcDRT3 复合物结构。两者均呈现高度规整的 **$D_3$ 对称 6:6:6 组装体**（6 拷贝 EcDrt3a + 6 拷贝 EcDrt3b + 6 拷贝 ncRNA）。基本结构单元（protomer，黄色轮廓标出）为 1:1:1 的 Drt3a–Drt3b–ncRNA 复合物；3 个 protomer 组装成三聚体层（A1–A2–A3），两层三聚体再以“尾对尾”（tail-to-tail）方式二聚化（A1 对接 B1）形成完整六聚体。静息态与延伸态的核心 Drt3b 六聚体骨架几乎无全局构象变化（RMSD ≈ **0.302 Å**）。这种“双三聚体”（dimer-of-trimers）拓扑与 AbiK 相似，而迥异于 DRT9 的“三二聚体”（trimer-of-dimers）构型。
- **Panel C–F（三聚体层内相互作用网络）**：
  - **Drt3a–Drt3b 异源界面（Panel C–D）**：包括 EcDrt3a `E139` 与 EcDrt3b `R517`/`S475`、EcDrt3a `R9` 与 EcDrt3b `S468` 的极性接触（Panel C），以及 EcDrt3a `E105`/`C106`/`K240`/`F277` 与 EcDrt3b `K210`/`L219`/`S223`/`L224` 之间的氢键与疏水堆积（Panel D）。
  - **Drt3b–Drt3b 同源核心界面（Panel E–F）**：位于三聚体 3 次对称轴中心，由三个 EcDrt3b 亚基的 **Glu389** 与 **Arg390** 依次首尾相连，编织成一个极具美感的**环状盐桥网络**（cyclical salt-bridge network，Panel E）；外侧辅以 A1 亚基 `Y394` 与 A2 亚基 `E182`、以及 A2 亚基 `R183` 与 A1 亚基 `E480` 形成的静电/氢键网络（Panel F）。
- **Panel G–H（三聚体层间高保守界面）**：上下两层三聚体（如 A1 与 B1）由相对的 EcDrt3b RT 结构域直接对接，埋藏高达 **~1,768 Å$^2$** 的界面面积。界面由至少 7 个高度保守的残基（**Y201、K212、K216、F239、E241、T242、H243**，在同源序列比对中 H243 亦常保守为 N243，见 Panel H 序列标志图）通过对称氢键与盐桥牢牢锁死。
- **Panel I（复合物外围的双链 DNA 产物退火位点）**：在延伸态复合电镜密度图中，清晰可见一条双链 DNA 密度环绕于六聚体外侧沟槽内，其两条链分别对应从 EcDrt3a 延伸出的 cDNA 与从 EcDrt3b 延伸出的 cDNA，在空间上直观印证了双酶产物在复合物外表面即时退火配对的几何可行性。

### 3.3 EcDrt3a 以端粒酶样机制读取 ncRNA `ACACAC` 合成 poly(GT) ssDNA（Fig. 3）

> [!tip] 机制直觉类比：带限位锚与“拉链头”的往复缝纫机
> EcDrt3a 如何只凭短短 6 个碱基的 `ACACAC` RNA 模板，就源源不断地织出长达数千碱基的 `poly(GT)`？秘密在于一套精密的“双锚定位 + 弹簧复位 + 拉链解离”机械装置：模板两端的两个 RNA 茎环（SL4 和 SL1）像两个铆钉被 Tyr419 和 Phe402 死死按在蛋白表面；下游柔性的 `U114–A115` 接头宛如微型弹簧，在 15.4 Å 与 10.3 Å 之间伸缩，推动 `A108`/`C109` 精准滑入催化窗口；每当新链延伸至模板尽头 `C113`，拇指域伸出的保守 $\beta$-发夹就像一根金属“拉链头”（zipper head）楔入 DNA-RNA 双链之间，强行剥离旧链、腾出模板，开启下一轮二核苷酸循环。

![c4p03_deng2026_fig3](../attachments/Zotero/dengProteintemplatedSynthesisDinucleotide2026/c4p03_deng2026_fig3.webp)

**Fig. 3 逐 Panel 深度解析**：
- **Panel A–B（dNTP 底物依赖与产物测序）**：在不加 ProK 的体外反应中，无论是 WT EcDRT3（Panel A）、`3b YVAA` 还是纯化的 Drt3a–ncRNA 亚复合物，均**仅在同时存在 dGTP 与 dTTP 时**合成 ssDNA，dATP 与 dCTP 完全可有可无。在全部 4 种 dNTP 存在下对 EcDrt3a 产物测序（Panel B），富集出纯度极高的 `TGTGTGTGTGTG` 重复模体（$N = 13{,}321$，$E = 5.9 \times 10^{-587}$），`(GT)6` reads 占比接近 70% 而 `(AC)6` 几乎为零。
- **Panel C（EcDrt3a–ncRNA 结构域与三级折叠）**：EcDrt3a（420 aa）采取经典右手型（fingers–palm–thumb）逆转录酶折叠，包含 `1–29` NTE、`29–287` RT 催化域与 `287–420` Thumb 拇指域（其内嵌有一段在 DRT3 同源体中高度保守的 **$\beta$-发夹 323–338**），结构上与 Class 2 UG RT（DRT2、DRT9）、II 型内含子 RT 及真核端粒酶高度同源。全长 131 nt 的 ncRNA 折叠成 4 个茎环（**SL1–SL4**），紧密缠绕于 Thumb 结构域，将位于 SL4 与 SL1 之间的单链模板区 **`5'-A108 C109 A110 C111 A112 C113-3'`** 精准递送入活性口袋。延伸态清晰解析出 6 nt 产物–模板双链及进入位 `dT17`，而静息态仅解析出 5 nt（`TGTGT`）；两种状态下新链均延伸至模板最末端，表明**产物–模板解链（strand separation）是整个催化循环的限速步骤**，与端粒酶如出一辙。
- **Panel D（活性中心 5 条非序列特异性骨架定位氢键）**：EcDrt3a 主要通过磷酸–核糖骨架而非碱基边缘固定产物–模板双链：cDNA 侧，**Tyr343** 锚定 `dT15`（$n-2$ 位）磷酸基团，YVDD 模体的 **Tyr195** 接触 `dT15` 碱基，**Lys289** 配位 `dG16`（$n-1$ 位）磷酸基团；模板侧，来自经典 RT-4 模体（`GxxxGxxxS`）的 **Gly164** 主链羰基与 `A108` 的 **2'-OH** 形成关键氢键，将 `A108` 锁死于模板配对几何位点。上述 4 个关键残基（G164、Y195、K289、Y343）在同源进化中高度保守（Panel D 左序列标志图）。
- **Panel E–H（双茎环 $\pi\text{–}\pi$ 锚定、柔性弹簧移位与 $\beta$-发夹“拉链头”）**：
  - **上游锚定（Panel E）**：**Tyr419** 与 SL4 末端的 `G98–C107` 碱基对发生 $\pi\text{–}\pi$ 堆积；
  - **下游锚定（Panel F）**：**Phe402** 与 SL1 的 `U19–A116` 碱基对发生 $\pi\text{–}\pi$ 堆积；
  - **$\beta$-发夹解链契子（Panel G）**：位于 Thumb 域保守 $\beta$-发夹（323–338）顶端的 **Arg335** 与模板 3' 末端碱基 `C113` 形成**阳离子–$\pi$ 相互作用**，该 $\beta$-发夹紧贴 `C113` 之后，功能上酷似端粒酶的拇指环（thumb loop, TH），充当剥离 DNA–RNA 双链的“拉链头”（而在 DRT2 中，解链功能由 ncRNA 自身引导 cDNA 回穿骨架完成）；
  - **动态构象移位（Panel C 右上插图与 Panel H）**：下游 `U114–A115` 呈现高度柔性（仅在延伸态可见清晰骨架密度），其构象变化使 `C113–A116` 磷酸间距由延伸态的 **15.4 Å** 剧烈收缩至静息态的 **10.3 Å**，从而将 `C109` 向前牵引 1 个核苷酸进入模板位。由此确立 **`A108–C109` 为模板区（Templating）、`A110–C113` 为对齐稳定区（Alignment）** 的分工模型（Panel H）。
- **Panel I–J（模板单碱基突变的遗传与生化验证）**：将模板区 `A108` 突变为 G（`GCACAC`）或将 `C109` 突变为 T（`ATACAC`），均**完全废除**体外（Panel I）及体内 DNA 合成，并彻底摧毁 EcDRT3 对 T1 噬菌体的免疫防御（Panel J）。

```mermaid
flowchart TD
    S1["1. 双茎环精准锚定<br/>SL4 (Tyr419 π-π) 与 SL1 (Phe402 π-π)<br/>定位 5'-A108 C109 [模板] + A110-C113 [对齐]-3'"]
    S2["2. 骨架配位与二核苷酸延伸<br/>Gly164 (RT-4) 锚定 A108 2'-OH; Y195/K289/Y343 定位 3' cDNA<br/>YVDD (D197/D198) 仅以 dGTP + dTTP 交替延伸"]
    S3["3. 延伸至末端停滞 (限速前态)<br/>形成完整 6 nt DNA-RNA 杂合双链<br/>(A108G 或 C109T 突变彻底阻断此步)"]
    S4["4. 柔性接头收缩与 β-发夹解链 (限速步)<br/>U114-A115 收缩 (C113-A116 间距 15.4 Å → 10.3 Å)<br/>Thumb β-发夹 (323-338, Arg335) 充当“拉链头”剥离双链"]
    S5["5. 模板复位与迭代释放<br/>游离 poly(GT) ssDNA 持续延长 (~0.2 至 >5 kb)<br/>模板回弹进入下一轮循环"]

    S1 --> S2 --> S3 --> S4 --> S5 --> S1
```

![c4p03_deng2026_mech2](../attachments/Zotero/dengProteintemplatedSynthesisDinucleotide2026/c4p03_deng2026_mech2.webp)

> [!tip] 原理插图导读（机制图 2：EcDrt3a 端粒酶样催化与“拉链头”解链循环）
> 顶部结构域条定位了 EcDrt3a（420 aa）的 NTE、RT 催化域（`G164`/`YVDD`）与 Thumb 拇指域内嵌的保守 $eta$-发夹（323–338，含 `R335`）。**Panel A** 拆解了 SL4（`Tyr419`）与 SL1（`Phe402`）对 `5'-ACACAC-3'` 单链模板的双锚定位及 5 条关键骨架氢键；**Panel B** 以顺时针四步循环勾勒出 `U114–A115` 柔性接头（15.4 Å $\leftrightarrow$ 10.3 Å）驱动模板移位，以及 Thumb $eta$-发夹充当机械“拉链头”执行动力学限速解链的全过程。

### 3.4 核心突破：EcDrt3b 无核酸模板的“蛋白模板化”合成 poly(AC) ssDNA（Fig. 4）

> [!tip] 机制直觉类比：立体化学钥匙孔与凸轮编码器
> 常规聚合酶读的是核酸碱基之间的氢键密码；而 EcDrt3b 干脆用三道钢板（C-loop、内部延长环与 NTE）把装核酸模板的槽位焊死，彻底告别了核酸模板。取而代之的是，它在活性口袋里用氨基酸侧链雕琢出一套长达 6 个碱基长度的“立体化学模具”：不仅把正在延伸的 cDNA 链硬生生折弯（kink），将 3 个碱基挤进原本只容 2 个碱基的空间，更把 **Glu26** 的羧基直接伸进模板碱基的位置，像一枚特制钥匙齿一样，靠两条精准氢键只放行 `dATP`，再配合 **Arg253** 的阳离子–$\pi$ 磁吸和 **Gly248** 的物理挡板将 `dGTP`/`dTTP`/`dCTP` 拒之门外；一旦 `dA` 向前推进一格，作者推测 **Arg253** 侧链顺势旋转变阵，切换成识别 `dCTP` 的次级模具——从而仅凭蛋白质自身的三维原子排布，实现了无限交替的 `A-C-A-C` 编码合成。

![c4p03_deng2026_fig4](../attachments/Zotero/dengProteintemplatedSynthesisDinucleotide2026/c4p03_deng2026_fig4.webp)

**Fig. 4 逐 Panel 深度解析**：
- **Panel A–B（纯 dATP/dCTP 依赖与 poly(AC) 序列确证）**：使用催化失活的 `3a YVAA` 复合物（+ProK 处理释放蛋白共价链）或单独纯化的 apo Drt3b 进行体外合成，仅在同时提供 **dATP 与 dCTP** 时产生 ssDNA（Panel A），dGTP 与 dTTP 完全不必需；全部 4 种 dNTP 反应产物的测序鉴定出极高纯度的交替 `CACACACACACA` 模体（$N = 101{,}487$，$E = 2.7 \times 10^{-550}$，`(AC)6` 占 ~75%，Panel B）。对比显示 Drt3b 产物（~0.1–0.5 kb）系统性短于 Drt3a 的 poly(GT) 产物。
- **Panel C–E（三重物理封堵模板通道 + 异常骨架扭折 Kink）**：
  - **结构对比（Panel C）**：尽管 EcDrt3b（650 aa）的 RT 催化核心与经典嗜热脂肪地芽孢杆菌 II 型内含子 RT（PDB `6AR1`）高度重叠（RMSD = **0.935 Å**），但原本用于容纳模板 RNA 进入的开放通道在 EcDrt3b 中被**完全堵塞（Blocked）**：C 端环 **C-loop（645–650）** 被一段 Drt3b 特异性的**内部延长环（112–169）**如三明治般夹持并横亘在通道口。
  - **模板位空间占据（Panel D）**：将 II 型内含子 RT 的模板 RNA 叠加至 EcDrt3b 活性中心，可见 EcDrt3b 的 **N 端延伸（NTE，`P24–Y25–E26–T27`）** 直接占据了经典模板碱基所处的三维空间，与外源核酸模板发生致命空间冲突（Clash）。
  - **压缩型骨架扭折（Panel E）**：在无模板双链约束的活性腔内，新生 poly(AC) cDNA 出现剧烈的**主链扭折（Kink）**，将 3 个碱基（`dC15–dA16–dC17`）强行压缩进经典聚合酶原本仅容纳 2 个碱基的空间（因此活性中心内同时容纳 4 个碱基 `dC15–dA18`，而 II 型内含子 RT 仅容纳 3 个碱基）。这一畸变几何正是后续密集蛋白–碱基直接氢键识别的结构前提。
- **Panel F–G（跨越 6 个 3' 末端碱基的原子级“蛋白模板”识别网络）**：与经典模板依赖型聚合酶（除 YxDD 酪氨酸外几乎不直接识别新生 cDNA 碱基）截然不同，EcDrt3b 对 3' 端连续 **6 个碱基（`dC13` 至 `dA18`）** 施加了极为严密的氨基酸侧链接触（含 3 处碱基特异性识别与 2 处嘌呤/嘧啶类特异性识别），且核心残基 `E26`、`G248`、`P249`、`R253` 在进化上接近 100% 保守：

| 新生 cDNA 碱基位点 | 识别性质 | 关键蛋白接触残基 | 分子机制与选择性排斥逻辑 |
| :--- | :--- | :--- | :--- |
| **`dA18`（3' 进入/末端位）** | **碱基特异性（极严格）** | **Glu26**、**Arg253**、**Gly248**、**Pro249**（水分子介导） | **Glu26** 侧链伸入结合袋模拟模板碱基，与 `dA18` 的 **N6 环外氨基**形成 **2 条氢键**（排斥无 N6 氨基的 dGTP/dTTP）；**Arg253** 与大环嘌呤形成**阳离子–$\pi$ 相互作用**（小环嘧啶 dCTP 既无法与 Glu26 形成有效氢键，又丧失阳离子–$\pi$ 稳定）；**Gly248** 与 dG 的 **N2 环外氨基**发生空间位阻冲突（提供额外的抗 dG 屏障） |
| **`dC17`（$n-1$ 前驱位）** | **碱基特异性** | **Arg253**（胍基）+ **Glu26** | 与 `dC17` 的沃森-克里克边缘形成 **3 条氢键**，精准区分 dC 与 dT；同时口袋体积对大体积嘌呤（dA、dG）产生空间排斥 |
| **`dA16`（扭折核心位）** | **嘌呤特异性** | **Thr335**、**Thr338** | 氢键稳定扭折处嘌呤碱基（作者推测在瞬态 dC 延伸态中 Thr335 口袋可能暂时空置以维持移位读框） |
| **`dC15`（扭折上游位）** | **嘧啶特异性** | **Arg168**、**Tyr289** | 协同固定扭折区嘧啶平面 |
| **`dA14`** | **非特异性堆积** | **Tyr170** | $\pi\text{–}\pi$ 芳香堆积稳定磷酸二酯骨架走向 |
| **`dC13`** | **碱基特异性** | **Arg408**（位于 $\alpha$Rep 域） | 碱基特异性氢键锚定上游链段，锁死读框寄存器 |

- **Panel H–J（Glu26 点突变的功能与保真度定量验证）**：为直接证明 **Glu26** 的“蛋白模板”身份，作者构建了削弱氢键的 **E26Q** 与消除氢键的 **E26A** 突变体（均在 `3a YVAA` 背景下）：
  - **合成效率（Panel H）**：`E26A` 导致 cDNA 产物严重截短，证实 Glu26 氢键对高效延伸不可或缺；当向 `dATP + dCTP` 反应中额外加入 `dGTP` 时，两突变体的合成效率均显著下降；
  - **碱基错配谱（Panel I–J）**：在全部 4 种 dNTP 存在下，WT 在 `dC` 之后的碱基掺入几乎 100% 为 `dA`；而 **E26Q 与 E26A 在 `dA` 位点均出现高达 19–22% 的 `dG` 错配掺入**（而 `dC` 位点保真度依然完好无损，且加入 `dTTP` 不改变此趋势）。两突变体仍保留约 ~80% 的 `dA` 偏好，正源于 **Gly248** 对 dG N2 氨基的残余空间位阻。然而，这 ~20% 的序列保真度滑坡已足以彻底摧毁体内 poly(GT/AC) dsDNA 合成与抗噬菌体防御。
- **Tyr650 共价引发与 dC 添加态假说（正文 + Fig. S12–S13）**：在 C 端 **Tyr650** 羟基附近观察到微弱的额外磷酸密度，提示其作为引发亲核试剂形成共价蛋白–DNA 加合物；**Y650F** 突变彻底消除了 SDS-PAGE 分子量上移、体内 dsDNA 积累及抗噬菌体防御（与 AbiK、Abi-P2、AbiA、DRT9 的酪氨酸引发机制一脉相承）。另一方面，即便使用 `ddATP + dCTP` 进行链终止捕获，电镜解析结果依然与 `dA` 末端态完全相同，表明 **`dC` 掺入态极其短暂，而 `dA` 添加后的产物转位（translocation）才是限速步骤**。作者据此提出极具洞察力的**动态交替模板假说**：`dA` 向前转位后，诱导 **Arg253** 侧链发生旋转位移，解除其对嘌呤的阳离子–$\pi$ 偏好并转而与进入的 `dCTP` 形成特异氢键，充当 `dC` 掺入周期的“次级蛋白模板”，同时 cDNA 暂时舒展为无扭折（kink-less）构象并腾空 Thr335 口袋，完成一次完美的二核苷酸交替循环。这也意味着，由于 3' 端连续 6 个碱基均被蛋白侧链深度编码，**EcDrt3b 极难通过简单点突变被重编程为其他任意序列的特异性合成酶而不丧失催化效率**。

```mermaid
flowchart LR
    subgraph Block["模板通道三重物理封堵"]
        B1["延长环 112-169 + C-loop 645-650<br/>夹心封闭 RNA 入口"]
        B2["NTE (P24-Y25-E26-T27)<br/>占据经典模板碱基位点"]
        B3["C端 Tyr650 羟基<br/>共价引发首条 poly(AC) 链"]
    end

    subgraph Cycle["EcDrt3b 蛋白模板化交替合成循环"]
        C1["dA 掺入态 (Cryo-EM 捕获态)<br/>cDNA 扭折 (Kink): 3 碱基压缩入 2 碱基空间<br/>Glu26 双氢键 + Arg253 阳离子-π + Gly248 排斥 dG → 精准选 dATP"]
        C2["限速步: dA 掺入后转位<br/>(ddATP+dCTP 亦停滞于此态)"]
        C3["瞬态 dC 掺入态 (结构假说)<br/>Arg253 侧链旋转切换为 dCTP 氢键模板<br/>cDNA 舒展为无扭折态 + Thr335 口袋空置 → 精准选 dCTP"]
    end

    Block --> C1
    C1 -->|"YVDD (D291/D292) 催化"| C2
    C2 --> C3
    C3 -->|"转位复位 + 6 碱基口袋锁框<br/>(R408/Y170/R168/Y289/T335/T338)"| C1
```

![c4p03_deng2026_mech3](../attachments/Zotero/dengProteintemplatedSynthesisDinucleotide2026/c4p03_deng2026_mech3.webp)

> [!tip] 原理插图导读（机制图 3：EcDrt3b 蛋白模板化从头合成的通道封堵与六碱基编码口袋）
> **Panel A** 对比经典 II 型内含子 RT（PDB `6AR1`，RMSD 0.935 Å），直观揭示 EcDrt3b 如何通过内部延长环（112–169）、C-loop（645–650，含共价引发残基 `Tyr650`）与 NTE（`Glu26`）三重封死核酸模板通道，并迫使新生链发生骨架扭折（Kink，3 碱基压缩入 2 碱基空间）；**Panel B** 精确绘制了跨越 `dC13–dA18` 的六碱基氨基酸识别网络（以 `Glu26` 双氢键、`Arg253` 阳离子–$\pi$/三氢键及 `Gly248` 空间排斥为核心），并在底部概括了限速转位后 `Arg253` 侧链旋转切换为瞬态 dCTP 模板的交替循环假说。

### 3.5 噬菌体 T1 蛋白 ST61 是激活 EcDRT3 免疫防御的必需触发因子（Fig. 5）

> [!tip] 机制直觉类比：预装弹药的二元引信电路
> 既然 EcDRT3 在没有噬菌体时就已经在细菌里源源不断地合成 poly(GT/AC) dsDNA，细菌为什么没有直接自杀？答案在于“二元引信”（binary-trigger）设计：poly(GT/AC) dsDNA 就像平时静置在弹药库里的惰性火药，本身不具致死性；直到入侵的 T1 噬菌体注入基因并表达出小蛋白 **ST61**（引信），两者在胞内汇合才会瞬间引爆细胞毒性程序，以牺牲受感染单细胞的代价阻止噬菌体扩散。噬菌体若想逃生，只能主动删掉或弄坏自己的 ST61 基因。

![c4p03_deng2026_fig5](../attachments/Zotero/dengProteintemplatedSynthesisDinucleotide2026/c4p03_deng2026_fig5.webp)

**Fig. 5 逐 Panel 深度解析**：
- **Panel A（噬菌体 T1 适应性进化逃逸筛选流程）**：将 T1 噬菌体文库在无 EcDRT3 宿主中扩增多样化（Diversify）与在表达 EcDRT3 的宿主中富集筛选（Enrich）交替循环，随后挑取逃逸噬菌斑并进行全基因组测序。
- **Panel B（5 株独立 T1 逃逸株全部命中 ST61 失活突变）**：
  - **左（梯度点斑验证）**：5 株独立逃逸株（`T1.e1`–`T1.e5`）在表达 EcDRT3 的宿主上成斑效率完全恢复至空载（EV）水平（对 Ec2DRT3 亦呈现部分逃逸）。
  - **中与右（全基因组覆盖度与密码子精确定位）**：全部 5 株逃逸突变无一例外均定位于同一未表征开放阅读框——**ST61**，且全部为典型的**功能丧失（loss-of-function）突变**：
    - `T1.e1`：第 9 位苯丙氨酸密码子 `F9` 发生 1 bp 缺失（`TTC` → `T-C`，移码）；
    - `T1.e2`：第 36 位 `F36` 发生 1 bp 缺失（`TTC` → `T-C`，移码）；
    - `T1.e3`：第 42 位 `S42` 发生 1 bp 缺失（`AGC` → `-GC`，移码）；
    - `T1.e4`：第 4 位 `S4` 发生无义点突变（`TTA` → `TAA`，提前终止密码子）；
    - `T1.e5`：第 21 位 `V21` 发生 1 bp 插入（`G-TT` → `GGTT`，移码）。
  - **进化背景**：ST61 预测折叠为 **SH3 结构域样折叠**（SH3 domain-like fold），定位于一个在 *Tunavirinae* 亚科噬菌体中高度保守的四基因邻域内。感染逃逸噬菌体时，宿主内的 poly(GT) 与 poly(AC) reads 较野生型 T1 感染仅出现轻度下降，说明 ST61 并非单纯开关 DNA 合成，而是作为触发或放大防御效应的关键环节。
- **Panel C（ST61 与 EcDRT3 共表达的组成型细胞毒性实验）**：在含有 2% 葡萄糖（抑制 ST61 表达）的平板上，共携带 EcDRT3 与 ST61 的大肠杆菌生长完全正常；一旦切换至 **0.002% 阿拉伯糖**诱导 ST61 表达，仅携带空载（EV）或 ST61 单独表达的菌株均无毒性，而 **WT EcDRT3 + ST61 共表达即刻引发剧烈的组成型细胞毒性**（菌落形成单位骤降 3–4 个数量级）。一旦破坏 EcDRT3 的任意核心组分（`3a YVAA`、`3b YVAA` 或 `ΔncRNA`），这种毒性即被**彻底消除**——无可辩驳地证明 **ST61 与完整合成的 poly(GT/AC) dsDNA 产物共同构成触发流产感染样防御的充要条件**。
- **Panel D（EcDRT3 抗噬菌体防御工作模型与待解悬念）**：整合全篇证据，DRT3 六聚体通过 Drt3a（ncRNA 模板化）与 Drt3b（Tyr650 引发 + E26/R253 蛋白模板化）协同生成交替 poly(GT/AC) dsDNA；在 T1 噬菌体感染并表达 ST61 后，二者协同触发尚未完全阐明的下游效应步骤（图中以 `?` 标出），引发宿主生长停滞或死亡以抑制噬菌体扩增。作者在讨论中提出两种富有启发性的分子假说：其一，共价连于六聚体蛋白上的长链重复 poly(GT/AC) dsDNA 可通过多链间错位退火（inter-strand annealing）交联成高阶**超分子核蛋白网状结构**；其二，交替嘌呤–嘧啶重复序列极易形成[[滑链 DNA|Slipped-Strand DNA]] 等非 B 型构象（Z-DNA 可能性较低），进而作为“**分子海绵**”（molecular sponges）吸附并劫持噬菌体必需的 DNA 结合蛋白（类似 DRT9 假说）或激活下游毒性通路。

![c4p03_deng2026_mech5](../attachments/Zotero/dengProteintemplatedSynthesisDinucleotide2026/c4p03_deng2026_mech5.webp)

> [!tip] 原理插图导读（机制图 5：ST61 触发因子与 poly(GT/AC) dsDNA 协同流产感染的充要逻辑）
> **Panel A** 将 5 株独立 T1 逃逸株（`T1.e1`–`T1.e5`）的全部失活突变（1 处无义突变 `S4` + 4 处单碱基缺失/插入移码 `F9`/`V21`/`F36`/`S42`）精确定位于 *Tunavirinae* 保守四基因邻域中的 **ST61**；**Panel B** 以逻辑与门（AND Gate）与共表达真值表证明“组成型 poly(GT/AC) dsDNA”与“ST61”缺一不可，实现平时零自身免疫、感染即刻引爆 3–4 log 细胞毒性的进化权衡；**Panel C** 汇总了超分子交联网络/分子海绵下游假说及 DRT 家族防御范式的演进脉络。

## 四、横向全景对比：DRT3 在核酸聚合酶与原核逆转录酶家族中的革命性定位

![c4p03_deng2026_mech4](../attachments/Zotero/dengProteintemplatedSynthesisDinucleotide2026/c4p03_deng2026_mech4.webp)

> [!tip] 原理插图导读（机制图 4：Drt3a vs. Drt3b 正交催化对照与关键突变体表型定量）
> **Panel A** 从结构域、引发方式、模板逻辑、底物需求与限速步五个维度正交对比了 EcDrt3a 与 EcDrt3b；**Panel B** 基于 Fig. 4J 定量数据还原了 `3b WT`、`E26Q` 与 `E26A` 在全 dNTP 下的 `dC` 下游碱基掺入谱，直观展示 `Glu26` 失活后 `dG` 错配飙升至 19–22% 而 `Gly248` 维持 ~80% 残余 `dA` 偏好的三层筛网效应；**Panel C** 汇总全套消融突变体（`3a/3b YVAA`、`ΔncRNA`、`A108G/C109T`、`Y650F`、`E26Q/E26A`）的体外合成与体内抗 T1 表型矩阵，确证高保真双链重复产物对免疫防御的绝对必要性。

| 酶 / 防御系统 | 进化归属与骨架折叠 | 引发机制 | 模板来源 | 核酸产物类型与序列特征 | 生理/免疫功能机制 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **经典逆转录酶 / II 型内含子 RT** | 经典右手型 RT（如 PDB `6AR1`） | RNA/DNA 引物 3'-OH | 外源或自身 RNA/DNA（沃森-克里克配对） | 与模板精确互补的任意序列 cDNA | 逆转录转座、逆转录病毒复制 `[背景补充]` |
| **真核端粒酶（Telomerase）** | 特化右手型 RT（含 Thumb loop TH） | 染色体末端 3'-OH | 内置端粒酶 RNA（TER）短重复模板 | 串联重复端粒 DNA（如人类 `TTAGGG`） | 维持线性染色体末端长度（Drt3a 高度酷似其“拉链头”解链机制） |
| **DRT2**（Wilkinson / Tang, *Science* 2024） | Class 2 UG RT（UG2）+ ncRNA | 模板内部引发 | 自身 ncRNA 滚环逆转录 | 长链串联重复 cDNA，双链化后转录翻译出新基因 *neo* | 噬菌体触发下**从头合成毒性蛋白**阻断感染 |
| **DRT9**（Song / Tang / Han, 2025） | Class 2 UG RT（三二聚体六聚体）+ ncRNA | 蛋白酪氨酸共价引发 | ncRNA 内部 poly(U) 模体 | 蛋白共价连接的 **poly(dA)** 均聚物 ssDNA | 推测作为“分子海绵”劫持噬菌体 DNA 结合蛋白 |
| **AbiK / Abi-P2 / AbiA** | Class 1 UG RT（AbiK 为双三聚体六聚体） | 蛋白酪氨酸共价引发 | **无核酸模板**（缺乏 E26/R253 识别残基） | 蛋白共价连接的**随机序列 ssDNA**（类 TdT） | 流产感染抗噬菌体防御 |
| **Rev1 / CCA 添加酶** | Y 家族 DNA 聚合酶 / 核苷酸转移酶 | 既有 DNA/tRNA 3'-OH | **有限蛋白模板**（单个精氨酸 / 局域口袋） | **极短定长产物**（仅单个 dC 或 3 nt `CCA`） | 跨损伤 DNA 修复 / tRNA 3' 端成熟 |
| **真核 RDE-3**（*C. elegans*） | 非 RT 折叠核苷酸转移酶 | 既有 RNA 3'-OH | **无核酸模板**（AlphaFold 3 预测缺乏 Drt3b 式 6 碱基延伸识别网） | 交替 **poly(UG) RNA** 尾链 | 标记靶标 RNA 介导 RNAi 与跨代遗传 |
| **DRT3（本研究，Deng et al., 2026）** | **Class 2（Drt3a）+ Class 1（Drt3b）双 RT 6:6:6 六聚体** | **3a 无共价引发；3b 为 C 端 Tyr650 共价引发** | **3a 用 ncRNA `ACACAC` 模板；3b 完全无核酸模板，以 6 碱基蛋白口袋（Glu26/Arg253 等）为模板** | **互补交替长链 poly(GT/AC) dsDNA** | 组成型储备重复 dsDNA，遇噬菌体 **ST61** 触发强效宿主毒性/流产感染 |

## 五、方法学亮点、局限性与基因组工程启示

> [!info] 核心技术与研究亮点
> 1. **从“未比对序列”中掘金**：作者没有局限于传统靶向扩增，而是利用非链特异性 Tn5 dsDNA 测序专门提取“unmapped reads”进行无偏模体发现，直接捕获了组成型存在的 poly(GT/AC) dsDNA（$E < 10^{-5000}$）。
> 2. **单酶正交失活拆解双 RT 机制**：利用 `3a YVAA` 与 `3b YVAA` 精准解耦两套逆转录酶，再通过体外单链混合退火（Fig. 1M）与差异底物筛选（仅 dG+dT vs 仅 dA+dC）实现了教科书级的因果闭环。
> 3. **2.6 Å 双态冷冻电镜揭示动力学限速步**：不仅解析了 6:6:6 巨型复合物的原子级界面，更通过对比静息态与延伸态（以及 `ddATP + dCTP` 链终止尝试），反推出 Drt3a 的解链限速与 Drt3b 的 `dA` 后转位限速。

> [!warning] 现存局限性与待解科学问题
> 1. **下游毒性效应的“黑箱”（`?`）**：虽然证实 ST61 + poly(GT/AC) dsDNA 是触发大肠杆菌毒性的充要条件，但 ST61 是否直接结合 poly(GT/AC) dsDNA、是否与 Drt3a/Drt3b 蛋白互作、以及为何 7% 的 DRT3 亚型偶联 SLATT 膜蛋白，仍有待后续生化和结构实验揭示。
> 2. **瞬态 dC 掺入构象尚未直接捕获**：由于 `dA` 后的转位是强限速步，即便使用 `ddATP + dCTP` 亦未能捕获 `dC` 结合态，Arg253 侧链旋转切换模板的假说尚需时间分辨冷冻电镜（time-resolved cryo-EM）或单分子 FRET 进一步实证。
> 3. **工程化重编程的固有物理约束**：由于 EcDrt3b 对 3' 端连续 6 个碱基（`dC13–dA18`）同时施加了密集的立体化学与氢键锁定，**试图通过定向进化将 Drt3b 改造成可编程无模板 DNA 合成酶（如用于酶法 DNA 从头合成）将面临极高的适应度壁垒**——任何试图更改单一位点偏好的突变都极易破坏 6 碱基协同扭折构象并导致活性崩溃（如 E26A 所示）。相比之下，EcDrt3a 的 `ACACAC` 模体虽然理论上更具模板可编程潜力，但其严格的双茎环锚定距离与 $\beta$-发夹解链节律同样限制了重复单元长度的随意修改。

## 六、高阶自测题（科研思维检验）

**问题 1**：在 EcDRT3 体外反应中，如果仅破坏 Drt3a 的催化活性（`3a YVAA`），为什么不经过蛋白酶 K（`−ProK`）处理就几乎无法在琼脂糖凝胶上看到 DNA 条带，而 `3b YVAA` 却无论是否加 ProK 都能清晰显带？这一现象揭示了两个亚基在催化起始机制上的何种本质差异？

> [!success]- 点击展开参考解析
> **核心答案**：这直接反映了 **EcDrt3b 采取蛋白共价引发（protein priming）机制，而 EcDrt3a 不与产物 DNA 共价连接**。
> 1. EcDrt3b 利用其 C 端 **Tyr650** 的酚羟基作为亲核试剂直接进攻第一个 dNTP，使整条新生的 **poly(AC) ssDNA** 共价铆接在 72–75 kDa 的 Drt3b 蛋白（乃至整个 6:6:6 巨型六聚体）上；未经 ProK 消化时，该蛋白–DNA 复合物在随后的柱纯化步骤中被截留或滞留于加样孔/蛋白相中（同时在 SDS-PAGE 上表现为 Drt3b 条带向上拖尾至 >260 kDa）。
> 2. 相反，EcDrt3a 合成的 **poly(GT) ssDNA** 既不共价连接于 Drt3a 蛋白，也不共价连接于 ncRNA（RNase 处理不影响其长度且存在短于 ncRNA 的产物），因此无需 ProK 消化即可自由迁移进琼脂糖凝胶。Y650F 突变彻底消除 Drt3b 的 SDS-PAGE 分子量偏移，从原子层面验证了这一差异。

**问题 2**：在 EcDrt3b 的 Glu26 突变实验（Fig. 4H–J）中，当向 `E26Q` 或 `E26A` 体系中加入全部 4 种 dNTP 时，为何 `dA` 位点出现了 ~19–22% 的 `dG` 错配，却几乎没有出现 `dT` 或 `dC` 错配？且为何即便彻底敲除 Glu26 侧链（`E26A`），该位点仍保留了约 ~80% 对 `dA` 的偏好？

> [!success]- 点击展开参考解析
> **核心答案**：EcDrt3b 在 `dA18` 进入位点并非依赖单一残基，而是构建了**三层正交的立体化学筛网**：
> 1. **第一层（嘌呤 vs 嘧啶筛网）**：保守的 **Arg253** 与大环嘌呤碱基（dA、dG）形成强烈的**阳离子–$\pi$ 相互作用**，而小环嘧啶（dC、dT）无法获得同等稳定化能量，因此即便失去 Glu26，该位点依然严格排斥 dC 和 dT。
> 2. **第二层（氢键特异性门控）**：**Glu26** 羧基与 `dA` 的 N6 氨基形成 2 条氢键，专一排斥缺乏 N6 氨基的 `dG`；当 Glu26 被突变为 E26Q 或 E26A 时，这一氢键鉴别力瓦解，导致同样属于嘌呤的 `dG` 趁虚而入（错配率升至 19–22%）。
> 3. **第三层（残余空间位阻筛网）**：保守的 **Gly248** 紧邻嘌呤环，与 `dG` 特有的 **N2 环外氨基**产生直接空间位阻冲突（而 `dA` 无 N2 氨基）；正是 Gly248 的物理阻挡，使 E26Q/E26A 突变体在缺乏 Glu26 时依然维持了约 ~80% 的 `dA` 相对偏好。

**问题 3**：为什么说 EcDRT3 的进化策略在“能量消耗”与“进化抗逃逸”之间呈现独特的权衡？结合 ST61 逃逸实验（Fig. 5），分析该系统为何在无感染时持续消耗 dNTP 组成型合成 poly(GT/AC) dsDNA，却又必须依赖噬菌体蛋白 ST61 才能触发细胞毒性？

> [!success]- 点击展开参考解析
> **核心答案**：这体现了原核先天免疫中典型的**“预装弹药 + 门控触发”权衡架构**：
> 1. **防御响应速度优先（组成型储备）**：合成长达数 kb 的双链重复 DNA 需经历多轮限速的解链（Drt3a）与转位（Drt3b），耗时较长；若等噬菌体注入基因组后再从零开始合成，极可能赶不上 T1 等烈性噬菌体极快的裂解周期。因此细菌宁可付出一定基础代谢代价，预先储备 poly(GT/AC) dsDNA“弹药”。
> 2. **零自身免疫安全阀（ST61 门控）**：若组成型合成的 poly(GT/AC) dsDNA 本身直接有毒，宿主细胞将无法存活。引入必须由入侵噬菌体提供的 **ST61**（保守于 *Tunavirinae* 亚科四基因邻域）作为触发开关，确保仅在真实感染发生时才引爆流产感染（Fig. 5C 共表达毒性实验完美证实了这一点）。
> 3. **反防御博弈代价**：噬菌体 T1 可通过单碱基缺失/插入/无义突变轻易失活非必需基因 ST61 而逃逸（`T1.e1`–`T1.e5`）；但 ST61 位于噬菌体保守基因邻域内，暗示其在自然生态位中可能承担某种尚未阐明的适应度优势，迫使噬菌体在“逃避 DRT3 防御”与“维持自身野生型功能”之间做出进化妥协。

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
