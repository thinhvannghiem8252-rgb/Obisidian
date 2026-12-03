---
title: "Cas12m nuclease activation governed by intact RuvC active site and bipartite ssDNA kink"
aliases:
  - Cas12m 核酸酶激活机制深度笔记
  - UnCas12m4a & UnCas12m3 文献精读
  - Bipartite ssDNA Kink in Cas12m
tags:
  - Literature/CRISPR
  - CRISPR/Cas12m
  - StructuralBiology/Cryo-EM
  - ProteinEngineering/ModularDesign
  - GeneEditing
  - NatureChemicalBiology
authors:
  - Hayato Morinaga
  - Satoshi N. Omura
  - Lauren E. Alfonse
  - Eugene V. Koonin
  - Zachary Maben
  - Osamu Nureki
journal: Nature Chemical Biology
year: 2026
published: 2026-11-26
doi: 10.1038/s41589-026-02377-w
pdb_ids:
  - 23VV (UnCas12m4a NTS-cleaving)
  - 23VU (UnCas12m4a TS-cleaving)
  - 23VW (TfCas12m3)
emdb_ids:
  - EMD-69298
  - EMD-69297
  - EMD-69299
status: 精读完成
related: []
collections:
  - 基因编辑/cas12m--课题相关
citekey: morinaga2026Cas12m
zotero-key: K7MPY6J3
zotero_uri: zotero://select/library/items/K7MPY6J3
---

# Cas12m nuclease activation governed by intact RuvC active site and bipartite ssDNA kink

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/K7MPY6J3)
> - **PDF 附件**：[Morinaga et al. - 2026 - Cas12m nuclease activation governed by intact RuvC active site and bipartite ssDNA kink.pdf](file:///C:/Users/yang/Zotero/storage/6C28YASM/Morinaga%20et%20al.%20-%202026%20-%20Cas12m%20nuclease%20activation%20governed%20by%20intact%20RuvC%20active%20site%20and%20bipartite%20ssDNA%20kink.pdf)
> - **Citekey**：`@morinaga2026Cas12m`

# 1. 文献元数据与核心速览

## 1.1 论文基本信息与公共数据索引

> [!note] 文献身份档案
> - **标题**：*Cas12m nuclease activation governed by intact RuvC active site and bipartite ssDNA kink*
> - **期刊**：*Nature Chemical Biology*（收稿：2026-04-14；接收：2026-10-12；在线发表：2026-11-26）
> - **DOI**：`https://doi.org/10.1038/s41589-026-02377-w`
> - **通讯作者**：**Satoshi N. Omura**（东京大学）、**Osamu Nureki**（濡木理，东京大学 / 东京科学大学）
> - **主要合作单位**：东京大学（结构解析与生化）、Arbor Biotechnologies（细菌负筛选与人类细胞编辑）、NIH/NLM Eugene V. Koonin 课题组（系统发育与进化分析）
> - **结构与模拟数据**：
>   - `UnCas12m4a` NTS 切割态：**PDB `23VV`** / **EMD-69298**（2.84 Å）
>   - `UnCas12m4a` TS 切割态：**PDB `23VU`** / **EMD-69297**（2.69 Å）
>   - `TfCas12m3` 三元复合物：**PDB `23VW`** / **EMD-69299**（2.39 Å）
>   - 分子动力学（MD）轨迹数据：Zenodo `https://doi.org/10.5281/zenodo.22108854`

## 1.2 一句话核心突破与研究逻辑全景图

> [!abstract] 核心速览（TL;DR）
> 既往研究认为紧凑型 **Type V-M CRISPR–Cas12m** 家族天生缺乏 DNA 切割活性，仅能通过强结合实现转录沉默。本研究通过**大肠杆菌负筛选**首次发现两个天然具有 DNA 切割活性的成员（**UnCas12m3** 与 **UnCas12m4a**），并利用高分辨冷冻电镜揭示：==Cas12m 的核酸酶激活不仅需要完整的经典 DED RuvC 催化三联体，更关键的是需要由 lid loop 中两个大体积疏水核心（HC-I 与 HC-II）共同诱导的“双位点 ssDNA 弯折（bipartite ssDNA kink）”==，该弯折在裂解磷酸基团两侧施加物理张力以降低过渡态能垒。基于这一机制，作者成功将活性酶的催化模块移植到失活酶（TfCas12m3、MmCas12m2）中恢复其切割活性，同时保留了原宿主支架的 PAM 特异性，确立了**催化模块与 PAM 识别模块可独立互换的“分子盒（exchangeable molecular cassettes）”工程范式**，并首次证明 **UnCas12m3 可在人类 HEK293T 细胞中实现高效基因编辑（VEGFA 位点达 ~20%）**。

```mermaid
flowchart LR
    A["科学谜题: Cas12m 普遍无切割活性<br/>(即使 Clade 3/4 拥有完整 DED)"] --> B["E. coli 负筛选挖掘<br/>发现 UnCas12m3 & UnCas12m4a"]
    B --> C["UnCas12m4a 冷冻电镜<br/>NTS 态 2.84 Å & TS 态 2.69 Å"]
    B --> D["TfCas12m3 冷冻电镜<br/>失活态 2.39 Å (含双 Mg2+ 与亲核水)"]
    C --> E["机制核心: 完整 DED +<br/>HC-I/HC-II 双位点 ssDNA 弯折<br/>+ REC2-Lid loop 变构稳定"]
    D --> E
    E --> F["结构导向模块移植<br/>Tf3Lid4a (YCN PAM)<br/>Mm2NUC4a (TTN PAM)"]
    B --> G["人类细胞基因编辑<br/>UnCas12m3 在 HEK293T<br/>5 个位点均产生 Indels (~20%)"]
```

---

# 2. 研究背景与核心科学问题

## 2.1 CRISPR-Cas12m 家族的特殊地位与进化分支

CRISPR–Cas 系统分为 **Class 1**（多蛋白效应复合物：Type I, III, IV, VII）和 **Class 2**（单蛋白多结构域效应子：Type II Cas9, Type V Cas12, Type VI Cas13）。在 Type V（Cas12）家族中，大多数成员利用单一的 **RuvC 核酸酶结构域**（内含保守的 **Asp-Glu-Asp, DED 催化三联体**，配位两个 $\text{Mg}^{2+}$ 离子）在 PAM 邻近处切割双链 DNA（dsDNA）。

**Type V-M Cas12m** 是一类极具吸引力的超紧凑效应蛋白，具有以下显著特征：
- **体积极小**：通常仅 **500–600 aa**（基因长度 ~1.8–1.9 kb），且以**单体 RNP** 形式工作，仅需单一短 **crRNA**（无需 tracrRNA），克服了 Cas12f 二聚化与超长向导 RNA 的编程难题，极适合受载量限制的 **AAV 递送** 与 **LNP-RNP 递送**。
- **四个系统发育分支（Clades 1–4）**：基于 RuvC 活性位点基序的不同划分为 4 个分支（本研究将 Clade 4 进一步细分为 **Clade 4a** 与 **Clade 4b**）：

| 进化分支 | 代表酶 | RuvC 活性位点基序 | 既往认知（2022–2024） | 本研究新发现 |
| :--- | :--- | :--- | :--- | :--- |
| **Clade 1** | — | **HEK**（非经典） | 无切割活性，转录沉默 | — |
| **Clade 2** | `MmCas12m2`, `GoCas12m2` | **HDD**（非经典） | 仅配位 1 个 $\text{Mg}^{2+}$，将 RuvC 改造为 DNA 结合口袋；无切割活性 | 替换整个 NUC 叶（`Mm2NUC4a`）可恢复 **TTN PAM** 切割活性 |
| **Clade 3** | `TfCas12m3`, **`UnCas12m3`** | **DED**（经典） | 虽具 DED 却无切割活性，原因不明 | **`UnCas12m3` 具天然活性**（保藏 HC-I & HC-II）；`TfCas12m3` 缺 HC-II 导致失活 |
| **Clade 4a** | **`UnCas12m4a`** | **DED**（经典） | 未系统表征 | **HC-I 与 HC-II 高度保守**，推测该亚支普遍具天然核酸酶活性 |
| **Clade 4b** | — | **DED**（经典） | 缺乏切割活性 | 普遍缺失 HC-I 或 HC-II 中的至少一个元件 |

## 2.2 领域内悬而未决的两大核心谜题

> [!important] 本研究直击的两大科学问题
> 1. **功能谜题**：自然界中是否真的存在保留天然 DNA 切割活性的 Cas12m 直系同源物？（此前所有被表征的 Cas12m 均表现为核酸酶失活型转录沉默子。）
> 2. **机制谜题**：对于 Clade 2 的 `MmCas12m2`，即便通过点突变将其 HDD 强行恢复为经典 DED，仍无法恢复切割活性；而 Clade 3/4（如 `TfCas12m3`）天生就带有完整的 DED 三联体，为何依然无法切割 DNA？**在 DED 催化三联体之外，究竟是什么隐藏的结构元件控制着 Cas12m 的核酸酶开关？**

---

# 3. 活性 Cas12m 核酸酶的发现与生化特征

## 3.1 大肠杆菌负筛选（Negative Selection）挖掘天然活性 Cas12m

为了从宏基因组来源的候选 Cas12m 蛋白中特异性筛选出具备**真正 DNA 切割活性（bona fide DNA cleavage）**的酶，作者采用了基于微流控液滴的 *E. coli* 负筛选策略（**Fig. 1b**）：
- **筛选原理**：构建包含 **8,900 条 spacer** 的双向 CRISPR array 文库，靶向大肠杆菌必需基因和携带抗性标记的 `pACYC184` 质粒。**单纯的 DNA 结合（转录沉默）不足以在抗生素筛选压力下导致质粒丢失或强烈菌群耗竭（depletion）**，只有真正切割靶标 DNA 的活性核酸酶才会引起显著的细菌死亡与丰度下降。
- **筛选结果（Fig. 1a, c–f）**：成功鉴定出两个强耗竭候选蛋白：
  - **Candidate 1 → `UnCas12m3`**（未知物种，ORF 长度 **654 aa**，归属 **Clade 3**）：依赖 **`5'-YTN-3'`** PAM（Y = T/C，N = 任意碱基）。
  - **Candidate 2 → `UnCas12m4a`**（未知物种，ORF 长度 **604 aa**，归属 **Clade 4a**）：依赖 **`5'-CCN-3'`** PAM。
- **tracrRNA 非依赖性**：移除天然 CRISPR 位点邻近的非编码区序列（`NC(-)`）后，两者的细菌干扰活性完全保留（**Fig. 1c, d**）；小 RNA 测序（small RNA-seq）证实细胞内仅积累成熟的 **crRNA**（**Fig. 1e, f**），证明二者均==独立于 tracrRNA 工作==。

![图1：UnCas12m3 与 UnCas12m4a 的发现、进化定位与基础表征](../Attachments/Zotero/morinaga2026Cas12m/Fig1_Characterization_UnCas12m3_UnCas12m4a.png)

## 3.2 UnCas12m4a 的体外生化特性与顺序切割模式

在重组蛋白纯化中，`UnCas12m3` 在多种条件下均表现出较差的可溶性，未能获得足够量用于体外生化和结构研究；因此体外生化与冷冻电镜解析聚焦于 **`UnCas12m4a`**（**Fig. 1g** 与 **Extended Data Fig. 1**）：

- **PAM 依赖性**：在体外高效切割携带 `CCA / CCT / CCG / CCC`（即 `5'-CCN-3'`）PAM 的线性化质粒，且严格依赖 crRNA 存在（**Fig. 1g**）。
- **温度与盐浓度窗口**：在 **37–65 °C** 宽温域内保持高活性，**最适温度 55 °C**（75 °C 失活，25 °C 几乎无活性）；最适 KCl 浓度为 **50–150 mM**（50 mM 最高，200 mM 显著下降）（**Extended Data Fig. 1a, b**）。
- **最小 Spacer 长度**：高效切割 dsDNA 要求 crRNA spacer 长度 **≥ 14 nt**（12 nt 无活性，16–24 nt 均保持 ~80% 以上高切割率）（**Extended Data Fig. 1c**）。
- **交错切割产生 5' 粘性末端**：Sanger 测序（run-off sequencing）显示，UnCas12m4a 在 PAM 下游 **22 nt** 处切割靶标链（TS），在 PAM 下游 **15–17 nt** 处切割非靶标链（NTS），产生 **5–7 nt 的 5' 突出端（overhangs）**（**Extended Data Fig. 1d**）。
- **顺序切割动力学**：使用 Cy5 标记 NTS、Cy3 标记 TS 的荧光双链底物进行时间梯度追踪（5 s – 3600 s），证实 UnCas12m4a 遵循典型 Cas12 的单 RuvC 顺序切割机制：**==先切割 NTS（5 s 即出现产物），再切割 TS（30–60 s 后逐渐出现）==**（**Extended Data Fig. 1e**）。

![附图1：UnCas12m4a 的温度/盐浓度/spacer长度优化、切割位点测序与荧光顺序切割验证](../Attachments/Zotero/morinaga2026Cas12m/ExtFig1_Biochem_UnCas12m4a.png)

---

# 4. UnCas12m4a 催化机制的结构解析（NTS 与 TS 切割态）

## 4.1 整体双叶架构、crRNA 折叠与 PAM/NTS 识别

为捕获处于切割前态（precleavage state）的复合物，作者在靶 DNA 裂解位点磷酸骨架上引入了**磷硫代修饰（phosphorothioate, S-modification）**以抑制水解，并在 NTS 的 spacer 区使用 poly(T) 促进解链，解析了 **UnCas12m4a–crRNA–target DNA** 的冷冻电镜结构（**2.84 Å**，**Fig. 2a–e**）：

- **双叶结构（Bilobed architecture）**：与先前报道的 `MmCas12m2` 整体高度保守（**Fig. 2e**, **Extended Data Fig. 3**）：
  - **识别叶（REC lobe）**：包含 **WED**（1–27, 193–307）、**REC1**（28–63, 138–192）和 **REC2**（64–137）结构域。
  - **核酸酶叶（NUC lobe）**：包含 **RuvC**（318–546, 580–604）和 **TNB**（锌指结构域，547–579，结合 1 个 $\text{Zn}^{2+}$）。
  - **Lid loop（盖环，residues 493–510）**：插入在 RuvC RNaseH 折叠的 **$\beta4$ 链与 $\alpha2$ 螺旋之间**，与 REC2 结构域相互作用以稳定整体构象。
- **crRNA 识别**：54-nt crRNA 由 **20-nt guide（spacer）** 和 **34-nt scaffold** 组成。Guide 与 TS 形成 **20-bp RNA–DNA 异源双链**，容纳于两叶之间的正电中央通道；scaffold 折叠为由环连接的**假结（pseudoknot, PK）+ 茎环（stem）**，锚定于 WED 与 RuvC 之间的凹槽。
- **CCN PAM 的特异性识别（Fig. 2f）**：WED 结构域中的 **R199** 和 **R201** 从小沟侧与 PAM 双链 TS 链上的第 2 位和第 3 位鸟嘌呤（`dG22` 和 `dG23`，互补于 NTS 的 `dC(-2*)` 与 `dC(-3*)`）形成**双齿氢键（bidentate hydrogen bonds）**，精确解释了对 `5'-CCN-3'` PAM 的严格偏好。
- **解链 NTS 的“屋顶”捕获（Fig. 2g）**：REC1 与 REC2 之间形成一个屋顶状结构（包含 **F55, R59, R129, Y122, F179**），通过静电与疏水相互作用稳定被排开的 NTS 单链。

![图2：UnCas12m4a–crRNA–靶DNA 复合物在 NTS 切割态与 TS 切割态的冷冻电镜结构](../Attachments/Zotero/morinaga2026Cas12m/Fig2_CryoEM_UnCas12m4a.png)

## 4.2 NTS 切割态：经典 DED 双镁离子中心与独特“双位点 ssDNA 弯折”

尽管整体结构与失活的 `MmCas12m2` 几乎一致，但局部 RuvC 活性中心呈现出决定性的功能分化（**Fig. 2h**, **Extended Data Fig. 3e vs 3h**）：

1. **完整 DED 与双镁离子配位**：`MmCas12m2` 为非经典 HDD（H317, D485, D579），仅配位 1 个 $\text{Mg}_\text{A}^{2+}$；而 `UnCas12m4a` 拥有经典的 **DED 催化三联体（D323, E492, D580）**，清晰观察到**两个镁离子（$\text{Mg}_\text{A}^{2+}$ 和 $\text{Mg}_\text{B}^{2+}$）**共同配位 NTS 的裂解磷酸基团（scissile phosphate）。
2. **==独特发现：双位点 ssDNA 弯折（Bipartite ssDNA Kink）==**：
   - 在 lid loop 中形成了**两个大体积疏水核心（bulky hydrophobic cores）**，像钳子一样从两侧夹住携带裂解磷酸的核苷酸（记为 **+0 位**）：
     - **疏水核心 I（HC-I）**：由 **F494** 和 **I499** 组成，插入在 **-1 位与 +0 位**核苷酸碱基之间，诱导第一处剧烈弯折（Kink 1）。
     - **疏水核心 II（HC-II）**：由 **L509** 组成，插入在 **+0 位与 +1 位**核苷酸碱基之间，诱导第二处剧烈弯折（Kink 2）。
   - **与其他 Cas12 家族的本质区别（Extended Data Fig. 4）**：经典的 Cas12a（F999）、Cas12b（Y853）、Cas12i2（F392）、Cas12j（F613）、Cas12n（F533）通常仅在裂解磷酸的**单侧**（-1/+0 或 +0/+1）诱导一处弯折，另一侧保持碱基堆积（stacking）；而 **UnCas12m4a 是唯一需要双侧同时弯折的机制**，以此在裂解磷酸键上制造足够的物理张力（physical tension）来推动催化。
   - **突变功能验证（Fig. 2i）**：将 HC-I 或 HC-II 突变为丙氨酸（`F494A`, `I499A`, `L509A`）均导致切割活性大幅下降；双突变（`F494A/I499A`）和三突变（`F494A/I499A/L509A`）则**几乎完全丧失切割活性**。

![附图3：UnCas12m4a 与失活型 MmCas12m2（PDB: 8HHL）的 PAM、NTS 与 RuvC 活性中心对比](../Attachments/Zotero/morinaga2026Cas12m/ExtFig3_Comparison_UnCas12m4a_MmCas12m2.png)

![附图4：UnCas12m4a 双位点弯折与 Cas12a/b/i2/j/n 单弯折机制的跨家族结构对比](../Attachments/Zotero/morinaga2026Cas12m/ExtFig4_RuvC_ssDNA_Kink_Comparison_Cas12.png)

## 4.3 TS 切割态：双链解旋后同一 RuvC 活性中心的顺序催化

为了阐明 NTS 切完后 TS 如何进入同一个 RuvC 活性中心，作者仅在 TS 的裂解位点引入磷硫代修饰（允许 NTS 先被切割并解离），解析了 **2.69 Å（2.7 Å）的 TS 切割态结构**（**Fig. 2j, k**, **Extended Data Fig. 5 & 6**）：

- **异源双链缩短与 TS 急剧弯折**：与 NTS 态的 20-bp 异源双链相比，TS 态中 PAM 远端的 `dG1` 和 `dT2` 与 crRNA 解开配对，形成 **18-bp 异源双链**；下游 TS 单链（`dT(-5)` 至 `dT(-1)`）发生急剧弯折（sharply bent），穿过通道直插 RuvC 活性中心。
- **TS 弯折的稳定与招募驱动力**：`N510` 和 `N511` 分别与 `dG1` 和 `dA4` 的磷酸骨架形成氢键（**Fig. 2k**）；但 `N510A`、`N511A` 及双突变均**不影响 TS 切割活性**（**Extended Data Fig. 6d**），说明这两个残基仅起辅助稳定作用，真正主导 TS 初始弯折与招募的应是 **lid loop 与 REC2 结构域的构象重排**。
- **完全一致的催化机制**：进入 RuvC 活性位点的 TS 链（裂解磷酸位于 `dG(-3)`）同样由 **D323/E492/D580 配位双 $\text{Mg}^{2+}$**，并由 **HC-I（F494/I499）与 HC-II（L509）诱导完全相同的双位点 ssDNA 弯折**（**Extended Data Fig. 6c**），证实单一 RuvC 活性中心以完全相同的化学与力学机制依次切割 NTS 与 TS。

![附图6：UnCas12m4a 在 TS 切割态的密度图、RuvC 活性中心识别及 N510A/N511A 突变体活性验证](../Attachments/Zotero/morinaga2026Cas12m/ExtFig6_UnCas12m4a_TS_Cleaving_State.png)

---

# 5. 失活型 TfCas12m3 结构解析与 Cas12m 变构激活机制

## 5.1 TfCas12m3 的“伪催化胜任态”悖论

为了解开“**为何拥有经典 DED 的 Cas12m3 依然无法切割 DNA**”的终极谜题，作者选取 Clade 3 代表酶 **`TfCas12m3`**（来源于 *Thermoanaerosceptrum fracticalcis*，567 aa，识别 `5'-YCN-3'` PAM，体外完全无切割活性，**Extended Data Fig. 7a**），解析了其与 57-nt crRNA 及 39-bp 靶 DNA 复合物的高分辨结构（**2.39 Å**, **Fig. 3**）：

- **YCN PAM 识别机制（Fig. 3d）**：`E155` 识别 NTS 的 `dC(-1*)`，`R189` 识别 TS 的 `dG22`；关键在于 **`Q191`**，其侧链可与 TS 的 `dG23`（O6 原子）形成氢键，而当 `dG23` 换为 `dA` 时，`Q191` 可通过**旋转异构体翻转（flipped rotamer）**与 `dA` 的 N6 原子形成氢键，从而完美兼容 `C` 或 `T`（YCN PAM）。
- **==令人震惊的“伪催化胜任态”观察（Fig. 3f）==**：
  - 在 2.39 Å 的超高分辨率密度图中，`TfCas12m3` 的 RuvC 活性中心不仅拥有完整的经典 **DED 三联体（D306, E459, D550）**，
  - 还清晰结合了**两个镁离子（$\text{Mg}_\text{A}^{2+}$ 与 $\text{Mg}_\text{B}^{2+}$，间距 3.97 Å）**、底物 NTS 单链，
  - **甚至连由 $\text{Mg}_\text{A}^{2+}$ 配位、与裂解磷酸及离去氧原子呈直线排布的“亲核攻击水分子（nucleophile water）”都已就位！**
  - 然而，底物 NTS 的磷酸二酯键电子密度却是**完全连续、未被切断的**！

![图3：失活型 TfCas12m3–crRNA–靶DNA 复合物的 2.39 Å 冷冻电镜结构](../Attachments/Zotero/morinaga2026Cas12m/Fig3_CryoEM_TfCas12m3.png)

## 5.2 核心机理解密：HC-II 缺失导致双弯折瓦解与过渡态能垒升高

将活性 `UnCas12m4a` 与失活 `TfCas12m3` 的结构进行精细叠合（**Fig. 4a–f**），真相水落石出：

- **HC-I 存在，但 HC-II 彻底缺失**：
  - 在 `TfCas12m3` 中，**F461 与 T466** 构成了类似 HC-I 的结构，成功在 **-1 与 +0 位**之间诱导出第一处弯折；
  - 但是，对应于 `UnCas12m4a` 中 HC-II 核心残基 **L509** 的位置，在 `TfCas12m3` 中被极小的甘氨酸 **`G478`** 取代，且相邻的 lid loop 片段（**residues 475–477**）完全处于**结构无序（disordered）**状态（**Fig. 4e**）！
- **空间位阻与能量壁垒模型（Fig. 4f）**：
  - 在 `UnCas12m4a` 中，如果不发生 +0/+1 弯折，+1 位碱基会与大体积的 `L509` 发生严重的**空间冲突（steric clash）**，因此 `L509` 强迫 ssDNA 发生第二处弯折。
  - 在 `TfCas12m3` 中，由于缺少 HC-II，**+0 与 +1 位核苷酸保持碱基堆积（base stacking）而非弯折**。这种更舒展、更稳定的底物结合构象缺乏施加在裂解磷酸上的物理张力，**显著抬高了到达催化过渡态的活化能垒**——因此即便双 $\text{Mg}^{2+}$ 和亲核水分子全部精准就位，反应依然无法跨越能垒！

> [!important] Cas12m 核酸酶激活的“双把锁”模型
> 只有同时满足以下两个条件，Cas12m 才能激活 DNA 切割：
> 1. **化学催化锁**：RuvC 活性中心具备经典 **DED 催化三联体**，能够正确配位双 $\text{Mg}^{2+}$ 与亲核水分子；
> 2. **力学张力锁**：Lid loop 同时具备有序的 **HC-I 与 HC-II 两个大体积疏水核心**，在裂解磷酸两侧（-1/+0 与 +0/+1）诱导**双位点 ssDNA 弯折**，通过基态去稳定化（ground-state destabilization）施加张力以降低过渡态能垒。

![图4：UnCas12m4a 与 TfCas12m3 的结构对比——双位点弯折差异与 REC2–Lid loop 变构调控](../Attachments/Zotero/morinaga2026Cas12m/Fig4_Comparison_UnCas12m4a_vs_TfCas12m3.png)

## 5.3 REC2–Lid loop 变构互作网络与分子动力学（MD）验证

为何 `TfCas12m3` 的 lid loop 会如此无序？作者在 **REC2 结构域** 发现了上游的**远程变构调控机制（Fig. 4g–i）**：

- **UnCas12m4a（闭合锁定态）**：REC2 中连接两条卷曲螺旋的 **REC2 loop** 上的 **`R97`** 与异源双链 PAM 远端（`dA4`/`dA5`）结合，将 REC2 锁定在**闭合构象（closed conformation）**；在此构象下，REC2 的正电残基（**K87, R88, R91, N108**）与 lid loop（**D504, E505, S502**）形成密集的**静电/氢键互作网络**，从而牢牢稳定住 lid loop 及其中的 HC-I/HC-II。
- **TfCas12m3（松散柔性态）**：对应的 REC2 loop 本身处于**无序状态**，无法与异源双链结合，导致 REC2 高度柔性，这种柔性直接传递到 lid loop，使其无法形成稳定的 HC-II。
- **MD 模拟与突变验证**：
  - 3 × 100 ns 全原子分子动力学模拟（GROMACS, AMBER FF19SB）的逐残基均方根涨落（**RMSF**, **Extended Data Fig. 8**）定量证实，`TfCas12m3` 的 REC2 loop 与 lid loop 的构象波动幅度均显著高于 `UnCas12m4a`。
  - 在 `UnCas12m4a` 中逐步破坏 REC2–lid loop 静电互作（`K87A`, `R88A`, `R91A` 单突、双突至三突 `K87A/R88A/R91A`），切割活性呈现阶梯式下降，**三突变体活性几乎归零（< 10%）**（**Fig. 4i**）。

![附图8：分子动力学模拟（MD）的逐残基 RMSF 分析证实 TfCas12m3 的 REC2 loop 与 Lid loop 高度柔性](../Attachments/Zotero/morinaga2026Cas12m/ExtFig8_MD_Simulation_RMSF.png)

---

# 6. 结构导向的理性蛋白工程与人类细胞基因编辑

## 6.1 从点突变失败到模块化移植：Tf3Lid4a 与 Mm2NUC4a 嵌合体

基于“DED + 双疏水核心”的机制认知，作者尝试将失活的 Cas12m 逆转改造为活性核酸酶，展示了一套极其精彩的**递进式蛋白工程策略（Fig. 5a–e）**：

| 工程改造体 | 亲本支架 | 改造策略 | 体外切割活性 | PAM 偏好 | 失败/成功原因解析 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`TfCas12m3 G478L`** | `TfCas12m3`（Clade 3, DED） | 仅引入单点突变试图重建 HC-II | **无活性** | — | `TfCas12m3` 原生 lid loop 柔性过高，单点突变无法稳定构象 |
| **`Tf3Lid4a`** | `TfCas12m3`（1–461） | 移植 `UnCas12m4a` 的 **Lid loop + 下游区域（495–604）** | **显著恢复活性** | **`YCN`**（保留原支架！） | 保留 D306/E459/F461，引入 I499/L509/D580；重建双疏水核心，且切割位点（TS 22 nt / NTS 15–17 nt）与 WT 一致（**Extended Data Fig. 9**） |
| **`Mm2Lid4a-DED`** | `MmCas12m2`（Clade 2, HDD） | 恢复 DED 突变 + 移植 Lid loop 及下游（495–604） | **无活性** | — | Clade 2 与 Clade 4a 亲缘较远，RuvC 内部嵌合破坏了二级结构界面稳定性 |
| **`Mm2NUC4a`** | `MmCas12m2`（REC 叶 1–301） | **整体移植 `UnCas12m4a` 的整个 NUC 叶（307–604）** | **成功恢复活性** | **`TTN`**（保留原支架！） | NUC 叶仅通过柔性 linker 与 REC 叶相连，整叶移植既完整引入了 DED + HC-I/HC-II，又避免了 RuvC 内部折叠破坏 |

> [!tip] 蛋白工程的核心范式启示：可互换的“分子盒（Exchangeable Molecular Cassettes）”
> 无论 `Tf3Lid4a`（YCN PAM）还是 `Mm2NUC4a`（TTN PAM），其 PAM 识别均严格由**原始 REC 叶（WED + REC1）**决定，而催化活性由**移植的 Lid loop/NUC 叶**赋予。这意味着在 Cas12m 家族中，**==催化激活模块与 PAM 识别模块在结构和功能上是高度解耦且可模块化的==**。未来可通过将活性催化盒移植到不同天然 PAM 偏好的失活 Cas12m 支架中，快速构建定制 PAM 的紧凑型基因编辑工具箱！

![图5：结构导向的嵌合体 Cas12m 核酸酶设计、体外切割验证及 UnCas12m3 人类细胞基因编辑](../Attachments/Zotero/morinaga2026Cas12m/Fig5_Engineering_Chimeras_and_Human_Editing.png)

![附图9：嵌合体 Tf3Lid4a 的 Sanger 测序切割位点验证（与野生型 UnCas12m4a 一致）](../Attachments/Zotero/morinaga2026Cas12m/ExtFig9_Tf3Lid4a_Cleavage_Sites.png)

## 6.2 人类 HEK293T 细胞中的基因编辑验证与紧凑型递送优势

作者将活性 Cas12m（人源密码子优化，CMV 启动子驱动蛋白、U6 启动子驱动 crRNA）转染至 **HEK293T 细胞**，72 h 后通过靶向深度测序（CRISPresso2）评估 Indel 效率（**Fig. 5f**）：
- **`UnCas12m4a`（基因长 1.8 kb）**：在当前测试条件下未检测到明显 Indels，作者推测可能源于该蛋白或其 crRNA 在哺乳动物细胞中表达量低或稳定性差（结合体外数据，UnCas12m4a 在 37 °C 下体外活性仅 ~10%，最适温度为 55 °C，热嗜性特征也可能是重要原因）。
- **`UnCas12m3`（基因长 1.9 kb）**：尽管体外纯化溶解度差，但在哺乳动物细胞内表现出色——**在全部 5 个测试的内源基因位点（`AAVS1`, `EMX1`, `VEGFA-1`, `VEGFA-2`, `VEGFA-3`，均为 `YTN` PAM）均成功诱导 Indels，其中 `VEGFA-2` 位点编辑效率达到 ~20%**（`VEGFA-1` ~10%，`VEGFA-3` ~6%，`AAVS1` ~4%，`EMX1` ~3%）！
- **里程碑意义**：这是**全球首次在人类细胞中证实 Cas12m 介导的基因组编辑**，证明其作为超紧凑单体基因编辑器的转化潜力。

## 6.3 进化保守性分析与 Cas12m 家族功能图谱重绘

通过对 Cas12m4a、Cas12m4b 和 Cas12m3 直系同源物的多序列比对（**Extended Data Fig. 10**），作者揭示了整个家族的进化图景：
- **Clade 4a**：对应于 **HC-I 与 HC-II 的大体积疏水残基高度保守**，强烈提示 **Clade 4a 成员普遍具备天然 DNA 切割活性**。
- **Clade 4b 与大多数 Clade 3**：普遍缺失 HC-I 或 HC-II 中的至少一个元件，解释了为何此前随机挑选表征的成员（如 `TfCas12m3`）均无活性。
- **`UnCas12m3` 的“例外保守性”**：虽然隶属 Clade 3，但 `UnCas12m3` 恰好同时保留了 **HC-I（F509, V514）** 和 **HC-II（Y527）**，从而以与 `UnCas12m4a` 类似的机制保留了活性。
- **进化结论**：推翻了“Cas12m 天生是失活转录沉默子”的旧认知，表明 **Cas12m 的共同祖先是一种有活性的 RNA 引导核酸酶**，后续在多个分支中通过丧失 DED 或破坏双疏水核心，多次独立演化为 DNA 结合型转录沉默子。

![附图10：Cas12m4a、Cas12m4b 与 Cas12m3 直系同源物的多序列比对（标注 RuvC、HC-I 与 HC-II 保守性）](../Attachments/Zotero/morinaga2026Cas12m/ExtFig10_MSA_Cas12m_Orthologues.png)

---

# 7. 关键实验方法与技术细节精要

## 7.1 冷冻电镜（Cryo-EM）样品制备与磷硫代修饰策略

| 实验参数 | UnCas12m4a (NTS 切割态) | UnCas12m4a (TS 切割态) | TfCas12m3 (失活态) |
| :--- | :--- | :--- | :--- |
| **复合物组装摩尔比** | 蛋白 : crRNA : TS : NTS = `1 : 1.2 : 1.25 : 1.25` | 同左 | 同左（59-nt crRNA） |
| **底物稳定化关键设计** | **TS 与 NTS 裂解位点均引入磷硫代修饰**；NTS spacer 用 poly(T) 促解链 | **仅在 TS 裂解位点引入磷硫代修饰**（放行 NTS 切割以捕获 TS 态） | 无需磷硫代修饰（酶本身失活） |
| **制样防取向偏好** | 加入 **0.25% CHAPSO**，Au 300-mesh R1.2/1.3 载网，4 °C 制样 | 同左 | 同左 |
| **电镜与数据处理** | 300 kV Titan Krios G3i + K3；cryoSPARC v4.4.0 | 同左 | 同左 |
| **有效照片 / 最终颗粒数** | 6,405 张 / 286,808 颗粒 | 6,919 张 / 108,567 颗粒（RuvC+NTS 聚焦掩模） | 8,152 张 / 449,315 颗粒（RuvC+TNB 聚焦掩模） |
| **最终分辨率 (FSC=0.143)** | **2.84 Å**（Sphericity 0.990） | **2.69 Å**（Sphericity 0.990） | **2.39 Å**（Sphericity 0.990） |
| **建模与精修工具** | AlphaFold2 初模 → Coot 手工搭建 → Servalcat 精修 → MolProbity 验证 | 同左 | 同左 |

## 7.2 分子动力学模拟、大肠杆菌筛选与哺乳动物编辑流程

- **分子动力学（MD）模拟**：以 **AlphaFold3** 预测结构为初始模型，CHARMM-GUI 构建 150 mM NaCl + OPC 水盒子，使用 **GROMACS 2020.3** 与 **AMBER FF19SB** 力场，NVT 平衡 125 ps 后进行 **3 次独立 100 ns 无约束 NPT 生产模拟**（277.15 K, 1 bar），MDAnalysis 分析 RMSF。
- **体外切割体系**：250 nM Cas12m–crRNA 复合物 + 4.7 nM 线性化 pUC119 质粒（或 700 nM 荧光双标 dsDNA），反应缓冲液含 `20 mM HEPES-KOH (pH 7.6), 50 mM KCl, 10 mM MgCl₂, 10 μM ZnCl₂, 1 mM DTT, 2.5% glycerol`，55 °C 孵育 5–60 min，EDTA + 蛋白酶 K 终止，MultiNA 微流控芯片电泳定量。
- **哺乳动物细胞编辑**：HEK293T 96 孔板（25,000 细胞/孔），126 ng 效应蛋白表达质粒（pcDNA3.1+, CMV）+ 74 ng crRNA 质粒（pUC19, U6），Lipofectamine 2000 转染 72 h 后提取基因组 DNA，两轮 PCR 建库，NovaSeq 6000（2 × 150 bp）测序，CRISPresso2 定量 Indels。

---

# 8. 深度批判性分析与未来研究展望

## 8.1 范式突破与蛋白工程启示（模块化“分子盒”设计）

1. **酶学催化理论的深化**：传统结构生物学在分析失活核酸酶时，常止步于检查催化残基（DED）和金属离子配位。`TfCas12m3` 的 2.39 Å 结构给出了教科书级别的反例——**即便催化三联体、双金属离子和亲核水分子的几何构型全部“完美”，若缺乏底物力学畸变（bipartite ssDNA kink）提供的基态张力，催化依然被动力学锁死**。这对重新审视其他“带完整活性中心却无活性”的核酸酶/转座酶家族（如 TnpB、Cas12 亚型、IS110 等）具有重要指导意义。
2. **紧凑型基因编辑工具的工程路径**：本文证明了 `REC 叶（PAM 识别）` 与 `NUC 叶/Lid loop（催化激活）` 的模块化可插拔性。结合高通量序列挖掘（在宏基因组中按 `DED + HC-I + HC-II` 特征精准筛选 Clade 4a 与 Clade 3 活性成员），可以迅速扩充超紧凑、单 crRNA 驱动的编辑器库。

## 8.2 现有局限性与后续优化方向

> [!warning] 批判性审视：论文尚未解决的关键瓶颈
> 1. **温度适应性与哺乳动物活性落差**：`UnCas12m4a` 在体外最适温度高达 55 °C，在 37 °C 下活性极低（~10%），这大概率是其在 HEK293T 中“零编辑”的核心原因之一（除表达稳定性外）。需要通过定向进化或计算蛋白设计降低其低温活化能垒，使之适应 37 °C 生理温度。
> 2. **嵌合体活性的进一步提升**：`Tf3Lid4a` 活性低于野生型 `UnCas12m4a`，作者归因于 `TfCas12m3` 支架中 REC2 的固有柔性削弱了 REC2–lid loop 互作。**直接的工程改进思路**：同步优化或协同移植 **REC2 loop 及其与 lid loop 的静电互作界面（K87/R88/R91 对应位点）**，有望将嵌合体活性推向野生型甚至更高水平！
> 3. **未报道人类细胞中的脱靶效应与旁切活性（trans-cleavage）**：文中未检测 `UnCas12m4a`/`UnCas12m3` 是否具备 Cas12 家族常见的非特异性单链 DNA 旁切活性（collateral cleavage），也未在全基因组层面评估 `UnCas12m3` 在 HEK293T 中的脱靶谱（如 GUIDE-seq），这是其走向临床/治疗应用前必须补齐的短板。
> 4. **UnCas12m3 的体外纯化难题**：`UnCas12m3` 虽然在人类细胞中活性最佳（~20%），但因体外不溶而缺乏自身的高分辨结构与体外动力学参数，未来可通过表面亲水突变（supercharging / solubility engineering）实现 RNP 制备，以支持 LNP 递送与结构导向的活性增强。

---

# 9. 配套深度例题与自测题库（答案已折叠隐藏）

> [!tip] 使用说明
> 以下例题涵盖**概念辨析、冷冻电镜与生化数据解读、理性蛋白设计与实验排错**三大板块。每道题下方的绿色折叠栏默认收起，**在 Obsidian 中点击标题即可展开查看完整答案与深度解析**。

## 9.1 概念辨析与机制判断（选择题）

> [!question] 例题 1：Cas12m 核酸酶激活的决定性结构特征
> 以下关于 Type V-M CRISPR–Cas12m 家族催化机制的说法，**错误**的是（  ）
> - **A.** `UnCas12m3` 和 `UnCas12m4a` 均不依赖 tracrRNA，仅需单一 crRNA 即可介导靶标 dsDNA 切割。
> - **B.** `TfCas12m3` 在体外无法切割靶标 DNA，是因为其 RuvC 活性中心虽然具有经典 DED 三联体，但无法结合两个 $\text{Mg}^{2+}$ 离子和亲核水分子。
> - **C.** `UnCas12m4a` 利用单一 RuvC 结构域依次切割 NTS（PAM 下游 15–17 nt）和 TS（PAM 下游 22 nt），产生 5–7 nt 的 5' 粘性末端。
> - **D.** 与经典 Cas12a/Cas12b 通常只在裂解磷酸单侧诱导一处 ssDNA 弯折不同，`UnCas12m4a` 需要 HC-I（F494/I499）和 HC-II（L509）在裂解磷酸两侧同时诱导双位点弯折。

> [!success]- 点击展开参考答案与深度解析（例题 1）
> **正确答案：B**
>
> **深度解析**：
> - **B 项错误（核心考点！）**：根据 2.39 Å 的冷冻电镜结构（Fig. 3f），失活型 `TfCas12m3` 的 RuvC 活性中心**不仅具有经典 DED 三联体（D306/E459/D550），而且已经正确配位了两个镁离子（$\text{Mg}_\text{A}^{2+}$ 和 $\text{Mg}_\text{B}^{2+}$，间距 3.97 Å）以及与裂解磷酸呈直线排布的亲核攻击水分子**！它失活的真正原因是缺少 **HC-II**（L509 被 G478 取代且 lid loop 475–477 无序），导致无法在 +0 与 +1 核苷酸之间形成第二处 ssDNA 弯折，底物缺乏足够张力，无法跨越过渡态能垒。
> - **A 项正确**：Fig. 1c–f 显示移除非编码区（`NC(-)`）后活性不变，且 small RNA-seq 仅检测到成熟 crRNA。
> - **C 项正确**：Extended Data Fig. 1d–e 证实先切 NTS（15–17 nt），后切 TS（22 nt），产生 5–7 nt 的 5' overhang。
> - **D 项正确**：Extended Data Fig. 4 对比了 UnCas12m4a 与 Cas12a/b/i2/j/n，证实双位点弯折是 UnCas12m4a 独有的机制特征。

> [!question] 例题 2：大肠杆菌负筛选（Negative Selection）的原理
> 本研究为什么能够通过 *E. coli* 负筛选系统特异性地从众多 Cas12m 同源物中筛选出**核酸酶活性型**成员，而不会把既往已知的**强结合型转录沉默子（如 MmCas12m2）**误筛为强阳性？
> - **A.** 转录沉默子无法在大肠杆菌中表达或折叠。
> - **B.** 负筛选文库中的 spacer 全部靶向非编码区，转录沉默子无法结合。
> - **C.** 单纯的 DNA 结合不足以在抗生素筛选压力下导致抗性质粒丢失或强烈菌群耗竭，只有真正的 DNA 切割才能引发显著的细菌死亡与丰度下降。
> - **D.** 负筛选系统在 55 °C 下进行，抑制了常温转录沉默子的 DNA 结合能力。

> [!success]- 点击展开参考答案与深度解析（例题 2）
> **正确答案：C**
>
> **深度解析**：
> - 在 *E. coli* 负筛选中（Fig. 1b），文库包含 8,900 条靶向大肠杆菌必需基因和抗性质粒 `pACYC184` 的 spacer，并在 **37 °C** 抗生素筛选条件下培养 16 h。
> - 单纯的 RNA 引导 DNA 结合虽然可以一定程度上抑制单个基因转录，但**不足以驱动质粒清除（plasmid loss）**，因此难以在整个文库层面引起大规模、跨多个 spacer 的强烈菌群耗竭（strong depletion）；而具备真实 dsDNA 切割活性的核酸酶会直接切断质粒或染色体，导致强烈的菌群耗竭，从而实现高信噪比的活性核酸酶富集。

> [!question] 例题 3：REC2–Lid loop 变构调控与突变表型
> 在 `UnCas12m4a` 中，下列哪组突变**不会**显著削弱其体外 DNA 切割活性？
> - **A.** `F494A / I499A`（破坏 HC-I）
> - **B.** `L509A`（破坏 HC-II）
> - **C.** `K87A / R88A / R91A`（破坏 REC2 与 lid loop 的静电互作）
> - **D.** `N510A / N511A`（破坏与急剧弯折的 TS 磷酸骨架形成的氢键）

> [!success]- 点击展开参考答案与深度解析（例题 3）
> **正确答案：D**
>
> **深度解析**：
> - **D 项正确（反直觉但非常重要的实验细节！）**：在 TS 切割态结构中（Fig. 2k），N510 和 N511 确实分别与 `dG1` 和 `dA4` 的磷酸骨架形成氢键以稳定急剧弯折的 TS；然而体外荧光双链切割实验（Extended Data Fig. 6d）证明，`N510A`、`N511A` 及双突变体 `N510A/N511A` 的 NTS 和 TS 切割动力学与野生型**无明显差异**。这说明 N510/N511 仅起辅助稳定作用，主导 TS 初始弯折与进入 RuvC 活性中心的关键驱动力是 **lid loop 与 REC2 结构域的构象变化**。
> - **A、B 项**会直接破坏双位点 ssDNA 弯折，活性大幅下降或归零（Fig. 2i）。
> - **C 项**破坏了 REC2 闭合态对 lid loop 的静电锁定，导致 HC-I/HC-II 失稳，三突变体活性几乎完全丧失（Fig. 4i）。

---

## 9.2 结构生物学与实验数据解读（材料分析题）

> [!question] 例题 4：Cryo-EM 底物设计与双状态捕获逻辑
> 为了分别解析 `UnCas12m4a` 的 **NTS 切割态（2.84 Å）** 和 **TS 切割态（2.69 Å）**，作者在底物 DNA 的化学修饰上做了极其巧妙的差异化设计。请回答：
> 1. 在解析 **NTS 切割态** 时，作者为何同时在 NTS 和 TS 两条链上引入磷硫代修饰（phosphorothioate），并在 NTS spacer 区使用 poly(T) 序列？
> 2. 在解析 **TS 切割态** 时，作者为何**撤掉了 NTS 上的磷硫代修饰，仅保留 TS 上的磷硫代修饰**？
> 3. 在 TS 切割态中，RNA–DNA 异源双链从 20 bp 缩短为 18 bp（`dG1` 和 `dT2` 解配对），这在结构上有什么功能必要性？

> [!success]- 点击展开参考答案与深度解析（例题 4）
> **参考答案**：
> 1. **NTS 切割态设计逻辑**：
>    - **双链磷硫代修饰**：将磷酸二酯键中的非桥接氧替换为硫原子，显著抑制 RuvC 依赖 $\text{Mg}^{2+}$ 的水解反应，从而将高活性的野生型酶稳定捕获在“底物已进入活性中心但尚未切断”的**催化前态（precleavage state）**（相比使用催化失活突变体 dCas，这种设计能保留真实的双 $\text{Mg}^{2+}$ 配位几何构型！）。
>    - **NTS spacer 区 poly(T)**：由于 poly(T) 无法与 TS 互补配对（人为制造 R-loop 气泡），大幅降低了双链解旋能垒，促进三元复合物均一形成，并使 NTS 单链顺利进入 RuvC 活性中心。
> 2. **TS 切割态设计逻辑**：
>    - Cas12m 遵循严格的**顺序切割机制（先切 NTS，后切 TS）**。只有当 NTS 被实际切断并从 RuvC 活性口袋中释放出来后，空间障碍消除，TS 才能弯折进入同一个 RuvC 活性位点。
>    - 因此，撤掉 NTS 的磷硫代修饰允许酶先完成 NTS 切割，而保留 TS 的磷硫代修饰则精准地把复合物“定格”在 **TS 进入活性中心后的切割前态**。
> 3. **18-bp 异源双链的功能必要性**：
>    - TS 链必须从 PAM 远端折返（sharply bent）才能跨越空间距离够到 RuvC 活性中心。PAM 远端 `dG1` 和 `dT2`（对应 crRNA 的 19–20 位）发生解配对（melting），为 TS 提供了必要的**单链柔性臂（flexible tether）**，使其能够以 3'→5' 极性正确折入 RuvC 口袋并使 `dG(-3)` 的磷酸基团精准对准 DED 双镁离子中心。

> [!question] 例题 5：PAM 识别的结构化学推理
> 对比 `UnCas12m4a`（识别 **`5'-CCN-3'`** PAM）与 `TfCas12m3`（识别 **`5'-YCN-3'`** PAM，Y = C/T）的 PAM 识别口袋结构（Fig. 2f 与 Fig. 3d），请从氢键供体/受体几何的角度解释：**为何 `TfCas12m3` 的第 -3* 位可以同时兼容 C 和 T，而 `UnCas12m4a` 却严格要求 C？**

> [!success]- 点击展开参考答案与深度解析（例题 5）
> **参考答案**：
> 1. **`UnCas12m4a` 严格识别 `5'-CCN-3'` 的原因（Fig. 2f）**：
>    - WED 结构域中的两个精氨酸残基 **`R199`** 和 **`R201`**，从 DNA 双链的小沟侧伸入，分别与 TS 链上第 2 位和第 3 位的鸟嘌呤（`dG22` 和 `dG23`，分别互补于 NTS PAM 的 `-2*` 位 C 和 `-3*` 位 C）形成**双齿氢键（bidentate hydrogen bonds）**。精氨酸胍基对鸟嘌呤碱基的几何与氢键识别具有高度专一性，替换为腺嘌呤（互补于 T）后无法形成同等强度的双齿氢键，因此严格偏好 `CCN`。
> 2. **`TfCas12m3` 兼容 `5'-YCN-3'` 的原因（Fig. 3d）**：
>    - 对于 `-2*` 位的 C，由 **`R189`**（识别 TS 链 `dG22`）和 **`E155`**（识别 NTS 链 `dC(-1*)` 等）锁定；
>    - 而对于 `-3*` 位（互补于 TS 链第 23 位），`TfCas12m3` 使用的是谷氨酰胺 **`Q191`**。谷氨酰胺的酰胺侧链**同时具有氢键供体（$-\text{NH}_2$）和氢键受体（$\text{C=O}$）**！
>    - 当 PAM `-3*` 为 **C**（TS 为 `dG23`）时，`Q191` 以 $-\text{NH}_2$ 与 `dG23` 的 **O6（受体）**形成氢键；当 PAM `-3*` 变为 **T**（TS 为 `dA23`）时，`Q191` 只需发生**侧链旋转异构体翻转（flipped rotamer）**，即可用 $\text{C=O}$ 与 `dA23` 的 **N6（供体）**形成氢键，从而在结构上优雅地实现 `C/T`（即 `Y`）的双重兼容！

---

## 9.3 理性蛋白设计与实验排错（综合设计题）

> [!question] 例题 6：为什么 `TfCas12m3 G478L` 与 `Mm2Lid4a-DED` 均改造失败，而 `Tf3Lid4a` 与 `Mm2NUC4a` 成功了？
> 请从**蛋白折叠热力学、构象柔性、进化距离与结构域拓扑**四个维度，系统分析作者在恢复失活 Cas12m 活性过程中经历的两次“失败 → 成功”的迭代逻辑（Fig. 5a–e），并总结一套普适性的嵌合核酸酶设计原则。

> [!success]- 点击展开参考答案与深度解析（例题 6）
> **参考答案**：
> 1. **第一轮迭代：`TfCas12m3 G478L`（失败） → `Tf3Lid4a`（成功）**
>    - **失败原因**：虽然 `G478L` 在序列位置上补回了 HC-II 的亮氨酸侧链，但 `TfCas12m3` 的整个 lid loop（尤其是 475–477 区段）本身处于高度无序状态（MD 模拟 RMSF 极高）。单点突变无法凭空让无序环折叠成稳定构象，因此 `L478` 无法精准定位到 +0/+1 碱基之间施加空间位阻。
>    - **成功原因**：`Tf3Lid4a` 直接将 `UnCas12m4a` 的整个 **Lid loop 及其下游 C 端片段（495–604）**移植到同属亲缘较近的 Clade 3 支架 `TfCas12m3`（1–461）上，完整保留了 lid loop 自身的局部折叠稳定性与 HC-I/HC-II 协同几何（F461 + I499 + L509），同时与原支架的 D306/E459 完美拼合出完整 RuvC 活性中心。
> 2. **第二轮迭代：`Mm2Lid4a-DED`（失败） → `Mm2NUC4a`（成功）**
>    - **失败原因**：`MmCas12m2` 属于进化距离更远的 **Clade 2**。在 RuvC 核心折叠内部进行局部片段拼接（lid swap），会导致来自两个远缘蛋白的**二级结构元件界面（secondary-structure interfaces）发生空间错配与去稳定化**，破坏 RuvC 催化口袋的完整性。
>    - **成功原因**：在 Cas12m 的双叶拓扑中，**NUC 叶与 REC 叶之间仅由一条柔性连接肽（flexible linker）相连**，二者在折叠上相对独立。`Mm2NUC4a` 放弃了破坏 RuvC 内部的“微创拼接”，改为**整叶移植（将整个 NUC 叶 307–604 替换到 MmCas12m2 的 REC 叶 1–301 上）**，从而在完全不破坏 RuvC 二级结构的前提下，一次性引入了完整的 DED + HC-I + HC-II 催化体系，同时完好保留了 `MmCas12m2` REC 叶的 **`TTN` PAM 识别功能**。
> 3. **普适性工程设计原则**：
>    - **亲缘近（同分支/邻近分支）** → 可采用**功能亚模块（如 Lid loop + 下游）替换**；
>    - **亲缘远（跨分支）** → 优先在**结构域间的柔性 linker 处进行完整结构域/功能叶（whole-lobe）互换**，避免切开紧密堆积的疏水核心；
>    - **功能解耦利用**：利用 REC 叶（PAM）与 NUC 叶（催化）的模块化特性，实现 PAM 偏好与催化活性的自由组合。

> [!question] 例题 7：如何进一步提升 `Tf3Lid4a` 的活性，并拯救 `UnCas12m4a` 在人类细胞中的零编辑困境？
> 实验数据显示：（1）嵌合体 `Tf3Lid4a` 的体外切割活性仍低于野生型 `UnCas12m4a`；（2）野生型 `UnCas12m4a` 在体外活性极高（55 °C 达 ~85%），但在 HEK293T 细胞中却未检测到 Indels。请结合本文的结构与生化数据，为这两个问题分别提出**有明确结构依据的蛋白/实验优化方案**。

> [!success]- 点击展开参考答案与深度解析（例题 7）
> **参考答案**：
> 1. **提升 `Tf3Lid4a` 活性的结构导向方案**：
>    - **瓶颈定位**：文章指出 `Tf3Lid4a` 活性偏低是因为 `TfCas12m3` 支架的 **REC2 结构域固有柔性高**，其 REC2 loop 无法像 `UnCas12m4a` 那样通过 `R97` 锚定异源双链并锁定闭合构象，导致 REC2 与移植进来的 `UnCas12m4a` lid loop 之间的静电稳定互作较弱。
>    - **优化设计**：
>      1. **REC2 loop 协同移植/界面重建**：将 `UnCas12m4a` 的 REC2 loop（含锚定残基 `R97`）及静电互作位点（`K87, R88, R91, N108`）同步移植或点突变引入 `Tf3Lid4a` 的 REC2 结构域，重建跨结构域的变构锁定网络；
>      2. **电荷增强（Arginine scanning）**：在 REC2–lid loop 界面或 DNA 结合通道附近引入带正电的精氨酸突变，增强与异源双链及 lid loop 酸性残基（D504/E505）的结合力。
> 2. **拯救 `UnCas12m4a` 在人类细胞（37 °C）中活性的方案**：
>    - **瓶颈定位**：① 结合 Extended Data Fig. 1a，`UnCas12m4a` 具有明显的**嗜热特征**（55–65 °C 活性 ~85%，**37 °C 活性仅 ~10%**）；② 论文推测其在哺乳动物细胞中存在**蛋白/crRNA 表达量低或稳定性差**的问题。
>    - **优化设计**：
>      1. **低温适应性进化（37 °C 活性提升）**：以 37 °C 为筛选温度，对 `UnCas12m4a` 的 R-loop 解旋区（WED/REC1/REC2）及 lid loop 周边进行饱和突变或定向进化（利用 *E. coli* 37 °C 负筛选体系），降低常温下的构象重排能垒；
>      2. **核定位与表达系统优化**：优化核定位信号（如双侧 bipartite NLS）、筛选更强的哺乳动物启动子（如 EF1α/CAG），并通过 Western blot 和 Northern blot/RT-qPCR 分别排查是蛋白降解还是 crRNA 折叠/稳定性缺陷；
>      3. **crRNA 支架工程**：对 crRNA 的 3' 端或假结（PK）/茎环区引入化学修饰或稳定化茎环（如 U-rich 3' 端优化、发夹保护），防止在哺乳动物细胞内被核酸外切酶降解；也可尝试直接以 **预组装 RNP 形式电转**，绕过细胞内转录/折叠瓶颈。

> [!question] 例题 8：宏基因组新酶挖掘的生物信息学特征过滤器设计
> 假设你正在基于 NCBI 或宏基因组数据库，开发一套自动化生物信息学流程，专门用于**精准挖掘自然界中具有高切割活性的新型 Cas12m 核酸酶**（类似 `UnCas12m3` 和 `UnCas12m4a`）。结合本文 **Extended Data Fig. 10** 与机制结论，你会设计哪些**多级过滤条件（Sequence & Structure Filters）**来极大提高湿实验验证的命中率？

> [!success]- 点击展开参考答案与深度解析（例题 8）
> **参考答案**：
> 可设计一套 **“进化定位 + 催化三联体 + 双疏水核心 + 变构界面 + 结构动力学”五级漏斗筛选流程**：
> 1. **第一级（同源检索与尺寸过滤）**：基于已知 Cas12m HMM profile / PSI-BLAST 检索，筛选 ORF 长度在 **500–700 aa** 的紧凑候选蛋白，并结合邻近 CRISPR array 识别确认独立于 tracrRNA 的典型 Type V-M 位点。
> 2. **第二级（经典 RuvC 活性中心过滤）**：严格保留 RuvC 结构域包含完整 **DED 催化三联体** 的序列（直接淘汰 Clade 1 HEK 和 Clade 2 HDD，重点富集 **Clade 4a** 与部分 **Clade 3**）。
> 3. **第三级（双疏水核心 HC-I & HC-II 基序过滤——核心加速器！）**：利用多序列比对定位 $\beta4$ 链至 $\alpha2$ 螺旋之间的 **lid loop** 区域：
>    - 检查 **HC-I 对应位点**（对应 `UnCas12m4a` F494/I499 或 `UnCas12m3` F509/V514）是否同时为大体积疏水/芳香族残基（F, Y, W, I, L, V）；
>    - 检查 **HC-II 对应位点**（对应 `UnCas12m4a` L509 或 `UnCas12m3` Y527）是否为大体积疏水/芳香族残基（**直接剔除该位点为 G/A/S 等小侧链残基的序列**，如 `TfCas12m3` 的 G478）。
> 4. **第四级（三维结构预测与变构界面打分）**：用 **AlphaFold3** 预测 `蛋白–crRNA–靶DNA` 复合物结构，检查：① lid loop 与 REC2 loop 的 **pLDDT 置信度**（高 pLDDT 暗示构象有序而非无序柔性）；② REC2 loop 是否存在可接触异源双链 PAM 远端的正电残基（类似 `R97`），以及 REC2–lid loop 界面是否存在稳定的静电盐桥网络。
> 5. **第五级（宿主嗜温性预判）**：结合宏基因组采样环境元信息（中温环境 vs 嗜热环境），优先挑选来源于**中温菌（mesophiles, ~37 °C）**的候选酶，避免像 `UnCas12m4a` 那样出现“体外 55 °C 极强、哺乳动物 37 °C 失活”的转化瓶颈。

---

# PDF 高亮批注同步区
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
