---
title: Structure-guided discovery and engineering of miniature CRISPR–Cas12m for epigenome
  editing
tags:
- Literature/GeneEditing
- 基因编辑/Cas12m
- 蛋白质工程/结构引导改造
- 结构生物学/冷冻电镜
- 表观基因组编辑/CRISPRoff
- 基因治疗/HBV单AAV递送
authors:
- Tao Yu
- Meng Ji
- Donglin Yu
- Zhao Guan
- Rongyi Zhu
- Yunpeng Jiang
- Zhiyi Yang
- Lizhen Qiu
- Ziyi Zhang
- Jiawei Mu
- Fengbiao Mao
- Kuanhui Xiang
- Lin Bai
- Kailong Li
journal: Nature Structural & Molecular Biology
year: 2026
published: '2026-09-16'
doi: 10.1038/s41594-026-01890-9
status: 精读完成
related: []
collections:
- 基因编辑/cas12m--课题相关
citekey: yuStructureguidedDiscoveryEngineering2026
zotero-key: M5C5G5VT
zotero_uri: zotero://select/library/items/M5C5G5VT
---

# Structure-guided discovery and engineering of miniature CRISPR–Cas12m for epigenome editing

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/M5C5G5VT)
> - **PDF 附件**：[Yu 等 - 2026 - Structure-guided discovery and engineering of miniature CRISPR–Cas12m for epigenome editing.pdf](file:///C:/Users/yang/Zotero/storage/S7MTC9YI/Yu%20%E7%AD%89%20-%202026%20-%20Structure-guided%20discovery%20and%20engineering%20of%20miniature%20CRISPR%E2%80%93Cas12m%20for%20epigenome%20editing.pdf)
> - **Citekey**：`@yuStructureguidedDiscoveryEngineering2026`
> - **所属专题导读**：[[00_导读_基因编辑_07_Cas12m课题相关|cas12m--课题相关]]

---

> [!abstract] 文献核心摘要
> 北京大学医学部李开龙、白林与向宽辉团队在 *Nature Structural & Molecular Biology* 发表研究，构建了一套融合序列迭代检索、分域隐马尔可夫模型与 [[AlphaFold 3|AlphaFold 3]] 三维结构比对的自动化挖掘管线，从 5,663 个细菌基因组中鉴定出源自 *Pelomicrobium methylotrophicum* 的天然核酸酶失活型微型 V-M 亚型效应蛋白 **PmCas12m**（601 aa）。该蛋白识别广谱的 `5′-YTN-3′` [[前间隔序列邻近基序|Protospacer Adjacent Motif (PAM)]]，在缺乏 DNA 切割活性的同时具备极强的双链 DNA 结合能力。团队解析了 3.21 Å 分辨率的 PmCas12m–crRNA–靶标 DNA 三元复合物 [[冷冻电镜|Cryo-electron Microscopy (Cryo-EM)]] 结构（PDB: `9WZR`），阐明了其 17-bp 异源双链锚定与非经典 RuvC 单 $\text{Mg}^{2+}$ 催化失活机制。基于结构信息，研究进一步通过 137 界面残基 [[深度突变扫描|Deep Mutational Scanning (DMS)]] 与柔性末端理性截短，工程化构建了仅 581 aa 的超紧凑高活性变体 **xCas12m**（`A143R/A146C/E147H` + `Δ2–13` / `Δ594–601`）。在人源细胞及小鼠活体中，xCas12m 介导的 CRISPRa/CRISPRi 效率全面超越野生型及其他 7 种微型编辑器；将其与 [[CRISPRoff|CRISPRoff]] 融合构建的 **xCas12m–CRISPRoff**（1,305 aa）成功装入单一 [[腺相关病毒|Adeno-associated Virus (AAV)]] 载体，单次给药即在慢性 [[乙型肝炎病毒|Hepatitis B Virus (HBV)]] 小鼠模型中实现了长达 266 天的持久表观沉默。

## 1. 核心工程参数速查表

下表系统汇总了本文全部经过原文正文、Methods 与 Reporting Summary 交叉核验的定量工程参数、结构编号及开源资源索引，便于课题实验设计与横向对标检索。

| 参数维度 | 核验数值 / 工程规格 | 关键备注与来源定位 |
| :--- | :--- | :--- |
| **论文元信息** | Yu et al., *Nat. Struct. Mol. Biol.* (2026) | DOI: `10.1038/s41594-026-01890-9`；接收 2026-08-24 |
| **通讯作者与单位** | Kailong Li（李开龙）、Lin Bai（白林）、Kuanhui Xiang（向宽辉） | 北京大学基础医学院（生化/生物物理/微生物系） |
| **先导天然同源体** | **PmCas12m**（`WP_147798139.1`，601 aa） | 另检出 MkCas12m（`WP_096876841.1`，`5′-YTTS-3′`）与 PpCas12m（`WP_011733919.1`，`5′-TTV-3′`） |
| **检索种子蛋白** | MmCas12m（`WP_061006603.1`） | 扫描 21 细菌科 5,663 基因组 → 30 非 DED 候选 → AF3/DALI 优选 Top 15 |
| **工程化最终变体** | **xCas12m**（即 `PmCas12m-RCH-V1`，**581 aa**） | 约 SpCas9 尺寸的 40%；含 `A143R/A146C/E147H` 三突变 + `Δ2–13` & `Δ594–601` 截短 |
| **PAM 识别谱** | **5′-YTN-3′**（Y = C/T；首选 `TTA` / `TTC`） | 体内 10 µM 与 1,000 µM IPTG 诱导下 PAM 偏好恒定；xCas12m 在全部 8 种 YTN 上均显著增益 |
| **成熟 crRNA 规格** | **~50 nt**（`33-nt` Repeat + `17-nt` Spacer） | 12–26 nt 扫描显示 **17 nt** 活性达峰，>20 nt 效率下滑；PmCas12m 可体外自加工 pre-crRNA |
| **冷冻电镜结构** | **3.21 Å**（三元复合物：WT PmCas12m + 53-nt crRNA + 36-bp dsDNA） | **PDB: `9WZR`**；**EMDB: `EMD-66405`**；Glacios 2 (200 kV) + Falcon 4i，155,865 颗粒 |
| **RuvC 失活口袋** | 非经典 **N327–D494–D581**（单 $\text{Mg}^{2+}$ 螯合） | 仅 N327 与 D581 配位单个 $\text{Mg}^{2+}$；人为回补 DED（`PmCas12m(DED)`）内源 Indel 仍为 0% |
| **最佳哺乳动物构型** | **Fusion 4**：`PGK–SV40 NLS–xCas12m–Effector–2×SV40 NLS` | 非人源密码子优化序列优于密码子优化版（Fig. 3a–c） |
| **表观激活 / 抑制** | **CRISPRa**（VPR，7 内源基因）& **CRISPRi**（KRAB-MeCP2，7 基因） | 全面超越 WT 及 7 种微型编辑器；在 *CD34/IL2RA/HBG1/2* 与 *BRCA1/CHEK1/CXCR4* 媲美或超越 dCas9 |
| **碱基编辑效率** | **原文未报告** | 仅在 Discussion 提及未来潜在应用，本文未开展碱基编辑实验 |
| **错配敏感与脱靶** | PAM 近端 **1–12 nt 单错配**或 **1–14 nt 双错配**活性完全归零 | *HBG1/2* 全转录组 RNA-seq 与 anti-HA ChIP-seq 极低脱靶；HepG2-NTCP 宿主转录组扰动极微 |
| **单 AAV 体内递送** | **AAV9-xCas12m–CRISPRoff**（`1,305 aa` + U6-sgRNA 单载体） | 剂量为 `2×10¹¹ vg`；AAV8-HBV1.04 小鼠单次尾静脉注射实现 **266 天**持久抑毒（n = 5/组） |
| **数据与质粒仓库** | GEO: `GSE299788` / `GSE308905` / `GSE308918`；Addgene: `#244459–244462` | 代码仓库（GitHub 等）：**原文未报告** |

## 2. 研究背景与核心科学问题

基于催化失活型 Cas 蛋白（dCas）的 [[表观基因组编辑|Epigenome Editing]] 能够在不引入 DNA 双链断裂（DSB）的前提下，通过融合转录激活域（如 VPR）、抑制域（如 KRAB-MeCP2）或表观记忆写入模块（如 DNMT3A-3L–KRAB，即 CRISPRoff），实现对目标基因表达的可逆或可遗传调控。然而，经典 SpdCas9（约 1,368 aa）[背景补充] 在融合大型表观效应域后，编码序列远超 [[腺相关病毒|AAV]] 约 4.7 kb 的物理包装极限。若强行拆分为双 AAV 载体递送，则要求两个病毒颗粒同时转导同一靶细胞，导致体内递送效率骤降。

另一方面，近年来陆续发现的天然无核酸酶活性系统（包括 V-C 亚型 Cas12c、V-K 亚型 Cas12k 及转座子衍生的 [[TnpB 样无核酸酶阻遏蛋白|TnpB-like Nuclease-dead Repressors (TldRs)]]）各自存在明显短板：Cas12c 分子量依然偏大不利于单 AAV 包装，Cas12k 在真核细胞中几乎无活性，而 TldRs 在人源细胞中的功能尚不明确。相比之下，V-M 亚型 **Cas12m** 天然尺寸紧凑、在真核细胞中能够稳定结合双链 DNA 且原核同源体丰富，是开发单 AAV 表观编辑器的理想底盘。

在临床需求层面，慢性 HBV 感染患者肝细胞核内存在高度稳定的 [[共价闭合环状 DNA|Covalently Closed Circular DNA (cccDNA)]] 微染色体以及部分整合入宿主基因组的线性 HBV DNA。传统核苷酸类似物无法清除 cccDNA 需终身服药，而活性 Cas9 直接切割病毒 DNA 存在诱发整合位点宿主染色体重排与断裂毒性的隐患。因此，如何系统挖掘高活性的天然 dCas12m 同源体、在原子尺度解析其核酸识别与无切割机制，并将其改造为可装入单 AAV 载体的高效表观沉默器，成为本研究亟待攻克的核心科学问题。

> [!tip] 机制直觉类比：精密机械的“无刃锁钳重构”与“静电势能轨道优化”
> 可以将从天然 Cas12 家族到超紧凑 **xCas12m** 的演化与工程改造，精准映射为一套**微米级精密夹具（Clamp）的机械减重与静电势能轨道升级**：
> 1. **从“剪切钳”到“纯锁死夹具”的演化重构（RuvC 单 $\text{Mg}^{2+}$ 口袋）**：经典活性 Cas12 如同配备双液压驱动缸（双 $\text{Mg}^{2+}$ 离子）的剪切钳，闭合瞬间同时切断靶标；而 PmCas12m 移除了第二组液压缸，将原本的刀刃槽（RuvC 活性中心）重新加工为高摩擦系数的凹型咬合面（非经典 `N327–D494–D581` 结合口袋），使其在完全丧失剪切能力的同时，将全部能量转化为对双链 DNA 骨架的高亲和力机械锁死。
> 2. **入口导轨的静电势能重塑（REC1 域 `A143R/A146C/E147H`）**：PmCas12m 识别 `5′-YTN-3′` PAM 时，带负电的 DNA 磷酸骨架需要滑入由 REC1 与 WED 构成的双叶夹口。通过 DMS 锁定并引入带正电荷与极性的 `R143/C146/H147` 残基，相当于在夹口 PAM 入口处加装了定向“静电势能导轨”，降低了 DNA 双链解旋与进入中央正电通道的活化能垒，使夹具在全系列 `YTN` 轨道上均实现更快、更稳的捕捉。
> 3. **有限元拓扑减重与刚性边界探测（`Δ2–13` & `Δ594–601` 截短）**：冷冻电镜密度图如同结构有限元应力云图——N 端 1–12 与 C 端 595–601 呈无序漂浮态，属于零承重冗余配重，切除后不影响整体刚度；而 WED、RuvC 与 TNB 内部任意环区均处于承力闭环中，一旦削减（V2–V6）即导致夹具结构失稳、咬合力归零。

## 3. 结构引导的微型 Cas12m 挖掘与体内功能表征

### 3.1 融合分域 HMM 与 AlphaFold 3 的自动化挖掘管线

传统的序列同源检索（如单纯 BLAST）在挖掘远缘微型 CRISPR 效应蛋白时常受限于序列分歧度高、假阳性率高等瓶颈。为此，研究团队构建了一套“序列-基因组上下文-三维结构”三级联动的自动化搜索管线：

```mermaid
flowchart LR
    A["种子序列: MmCas12m (WP_061006603.1)"] --> B["2 轮 PSI-BLAST (NCBI nr)<br/>E-value 1e-6 / 覆盖度 >80%"]
    B --> C["尺寸过滤 (400-800 aa)<br/>MMseqs2 70% 聚类 + MAFFT-einsi"]
    C --> D["分域构建独立 HMM 谱<br/>(REC / WED / RuvC)"]
    D --> E["扫描 21 细菌科 5,663 基因组<br/>匹配 ≥2 HMM + ±5 kb ≥3 DR"]
    E --> F["过滤 RuvC 非 DED 催化失活体<br/>获得 30 个候选 Cas12m"]
    F --> G["AlphaFold 3 预测 3D 结构<br/>DALI 与 MmCas12m 结构比对"]
    G --> H["优选 Top 15 进入湿实验<br/>PAM-SCANR 筛选"]
    H --> I["锁定 3 个活性同源体<br/>PmCas12m (5'-YTN-3') 最优"]
```

通过上述管线，研究团队将候选规模精准收敛至 15 个高结构相似度候选体，并利用 [[PAM-SCANR|PAM-SCANR]] 负调控翻转报告系统在大肠杆菌 BW25113（敲除内源 `lacI`/`lacZ` 与 I-E 型 CRISPR 系统）中开展高通量 PAM 筛选。其精妙之处在于：由于 Cas12m 天然缺乏 DNA 切割活性，常规基于质粒切割降解的 PAM 耗竭实验无法检出其结合信号；而 PAM-SCANR 将 `5-bp` 随机 PAM 文库置于 `lacI` 启动子上游，一旦 Cas12m 结合有效 PAM 阻断 `lacI` 转录，即可解除 LacI 对下游 GFP 的抑制，将“无切割结合事件”翻转放大为可被 [[流式细胞分选|Fluorescence-Activated Cell Sorting (FACS)]] 捕获的绿色荧光阳性信号。

![c7p03_mech1](../attachments/Zotero/yuStructureguidedDiscoveryEngineering2026/c7p03_mech1.webp)

> [!tip] 原理插图导读
> 上图整合展示了从 5,663 个细菌基因组出发的五步挖掘管线（上栏）、适配无切割活性 dCas 的 PAM-SCANR 负调控翻转筛选原理（左下栏）以及检出的 3 个活性同源体性能对比与无切割免疫防御机制（右下栏）。注意 PmCas12m 在 `44.2%` GFP+ 富集效率与广谱 `5′-YTN-3′` PAM 兼容性上均显著领先于 MkCas12m 与 PpCas12m。

### 3.2 PmCas12m 的 PAM 谱、crRNA 加工与细菌无切割防御机制

FACS 双轮分选与深度测序结果表明，15 个候选中共有 3 个同源体诱导了显著的 GFP 信号，其中 **PmCas12m**（`WP_147798139.1`，源自 *Pelomicrobium methylotrophicum*）表现最为突出（GFP+ 细胞占比达 44.2%，$P < 0.0001$）。PAM 富集轮与序列 Logo 显示，PmCas12m 识别极为灵活的 `5′-YTN-3′`（Y = C/T）PAM，而 MkCas12m 与 PpCas12m 分别识别 `5′-YTTS-3′` 与 `5′-TTV-3′`。尤为关键的是，将 IPTG 诱导浓度在 10 µM 与 1,000 µM 之间调整并未改变 PmCas12m 的 `5′-YTN-3′` 偏好（Extended Data Fig. 1d），证明其广谱 PAM 识别源自蛋白内在亲和力而非过表达伪影。

通过大肠杆菌小 RNA 测序（small RNA-seq）与体外 pre-crRNA 加工实验，团队进一步确定了 PmCas12m 的成熟 crRNA 长度约为 **50 nt**，由 **33-nt 直接重复序列（DR）** 与 **17-nt 间隔序列（Spacer）** 组成；纯化的 PmCas12m 蛋白可在体外自主加工含 5′/3′ 延伸的 pre-crRNA，精准切割于 DR 第 2/3 位及 Spacer 第 17/18 位。与此同时，体内 PAM 耗竭实验与体外 6-FAM 标记 dsDNA 结合/切割电泳双重证实：PmCas12m 能强力结合靶标 dsDNA，但完全不具核酸酶切割活性。

![c7p03_fig1](../attachments/Zotero/yuStructureguidedDiscoveryEngineering2026/c7p03_fig1.png)

在自然界中，缺乏切割活性的 PmCas12m 如何为细菌提供针对外来 [[可移动遗传元件|Mobile Genetic Elements (MGEs)]] 的适应性免疫？研究团队利用双顺反子 `pTarget-RFP-GFP` 操纵子报告系统（Fig. 2a–c）与质粒转化干扰实验（Fig. 2d–e）揭示了其“物理路障”式防御逻辑：
- 靶向 RFP 或 GFP 编码区的任意 DNA 链，均能显著下调荧光蛋白信号与对应 mRNA 丰度，但**完全不影响细菌菌落形成单位（CFU）**，证实其作用机制为单纯的转录阻断而非质粒降解，且不存在 DNA 链偏好性。
- 当 sgRNA 靶向质粒复制起点（`ori`）或卡那霉素抗性基因（`Kan`）的任一链时，PmCas12m 的强力结合直接卡死了质粒复制或必需基因转录，致使转化效率暴跌约 2 个数量级（$10^6$ 降至 $10^4$ CFU/ng），从而在不切割 DNA 的情况下高效清除了入侵 MGE。

![c7p03_fig2](../attachments/Zotero/yuStructureguidedDiscoveryEngineering2026/c7p03_fig2.png)

### 3.3 哺乳动物细胞中的初步构型优化与保真度特征

将野生型 PmCas12m 与三联转录激活域 [[VPR|VP64-p65-Rta (VPR)]] 融合并转染至 `TRE3G–GFP` HEK293T 报告细胞后，PmCas12m-VPR 在全部 8 种 `5′-YTN-3′` PAM 位点均实现了 GFP 激活，其中 `5′-TTA-3′` 与 `5′-TTC-3′` 效率最高（Fig. 3a）。有意思的是，人源密码子优化版 PmCas12m 的活性反而低于未经密码子优化的天然编码序列，研究因此沿用非密码子优化序列开展后续构建。

随后，团队系统比较了 9 种效应域与 [[核定位信号|Nuclear Localization Signal (NLS)]] 排列组合（Fusion 1–9，Fig. 3b–c），确立了性能最优的 **Fusion 4** 架构（N 端 `SV40 NLS` + `PmCas12m` + C 端效应域 + `2×SV40 NLS`）。在此基础上开展的 12–26 nt Spacer 长度扫描表明，**17 nt** 为最佳引导长度，超过 20 nt 后激活效率持续衰减（Fig. 3d）。单碱基与双碱基错配耐受度扫描进一步揭示了 PmCas12m 极为严苛的保真度特征（Fig. 3e）：**PAM 近端 1–12 nt 内的任意单核苷酸错配，或 1–14 nt 内的任意双核苷酸错配，均会彻底消除其表观激活活性**，为其在人源基因组中实现超低脱靶奠定了生物物理基础。

![c7p03_fig3](../attachments/Zotero/yuStructureguidedDiscoveryEngineering2026/c7p03_fig3.png)

## 4. 冷冻电镜原子结构解析与分子机制（PDB: 9WZR）

为了从原子尺度阐明 PmCas12m 的核酸识别与无切割机制，研究团队重构了全长野生型 PmCas12m（601 aa）、53-nt crRNA（含 20-nt 3′ 引导区）及 36-bp 含 `5′-TTA-3′` PAM 靶标 dsDNA 的三元复合物，在 200 kV Glacios 2 电镜与 Falcon 4i 探测器上采集 13,363 张显微照片，经 cryoSPARC 处理 155,865 个颗粒，最终获得了 **3.21 Å** 整体分辨率的冷冻电镜密度图（EMDB: `EMD-66405`）并搭建了原子模型（PDB: `9WZR`）。

### 4.1 双叶拓扑结构与 17-bp 异源双链长度的物理印证

PmCas12m 呈现经典的 [[双叶架构|Bilobed Architecture]]，由一条短连接肽（Linker，312–322 aa）串联起 **REC 识别叶**（包含 `WED` [1–31, 196–312]、`REC1` [31–65, 134–196] 和 `REC2` [65–134] 结构域）与 **NUC 核酸酶叶**（包含 `RuvC` [322–548, 578–601] 和靶核酸结合域 `TNB` [548–578]）。两叶围合形成一条富含正电荷的中央通道，通过非序列特异性的糖-磷酸骨架相互作用稳固托举 crRNA–靶标 DNA 异源双链（Fig. 4a–c）。

![c7p03_fig4](../attachments/Zotero/yuStructureguidedDiscoveryEngineering2026/c7p03_fig4.webp)

在核酸构象上，33-nt crRNA 支架（`A(-33)` 至 `C(-1)`）内部形成了两段关键的经典 Watson–Crick 碱基配对茎区——`G(-28)–C(-26)` 与 `G(-15)–C(-17)` 配对、`C(-23)–C(-20)` 与 `G(-3)–G(-6)` 配对——共同维持支架的三维折叠刚性（Fig. 4d–e）。更为关键的是，尽管电镜样品提供了 20-nt 引导区（`C1–A20`），但密度图中**仅 `C1–G17` 与靶标链（TS）的 `dG17–dC1` 形成了清晰有序的 17-bp DNA–RNA 异源双链**，而 `A18–A20` 及下游重配对区部分碱基均呈高度无序态。这一结构特征直接解释了为何细胞实验中 17 nt 是最优 Spacer 长度（Fig. 3d），以及为何超出 20 nt 后多余的柔性 RNA 尾巴会引发空间位阻并降低表观编辑效率。

### 4.2 关键残基交互网络、5′-YTN-3′ PAM 读码与单 Mg²⁺ RuvC 口袋

![c7p03_mech2](../attachments/Zotero/yuStructureguidedDiscoveryEngineering2026/c7p03_mech2.webp)

> [!tip] 原理插图导读
> 上图完整映射了 PmCas12m（601 aa）的线性结构域分布与柔性末端边界（上栏）、带正电中央通道内 PAM 双链与 17-bp 异源双链的残基读码网络（左下栏），以及 PmCas12m 非经典 `N327–D494–D581` 单 $\text{Mg}^{2+}$ 锚定口袋与经典 Cas12a 双 $\text{Mg}^{2+}$ 切割中心的机制对比（右下栏）。

结合 Fig. 5 与 Extended Data Fig. 5 的全原子互作图谱，PmCas12m 对核酸的识别可拆解为三个精密模块：
1. **crRNA 支架与 TS 骨架锚定**：`G(-3)` 与 RuvC 域的 `D475` 形成氢键与堆积作用，`G(-6)` 磷酸骨架与 WED 域 `R228` 形成氢键；`A(-29)`、`G(-12)` 与 `C(-1)` 进一步与 `R262`（WED）及 `R452`、`K456`、`R457`、`K540`（RuvC）构成致密的多点锚定网络。同时，TS 链上 `dA12` 与 `dG13` 的磷酸骨架分别由 RuvC 域的 `Y528` 和 `R499` 锁定（Fig. 5a–e）。
2. **`5′-YTN-3′` PAM 的双链协同读码**：在 `5′-TTA-3′` PAM 双链处，非靶标链（NTS）的 `dT(-3*)` 与 `dT(-2*)` 磷酸骨架分别与 REC1 域的 **`Y166`** 和 **`R156`** 形成氢键，`dT(-2*)` 的碱基进一步被 REC1 域的 **`N167`** 识别；而在互补的 TS 链一侧，WED 域的 **`Q203`** 同时与 `dA19`（互补于 `dT(-2*)`）和 `dA20`（互补于 `dT(-3*)`）的碱基发生氢键相互作用（Fig. 5f）。丙氨酸点突变验证（`R156A`、`Y166A`、`N167A`、`Q203A`）显示，这四个残基中任意一个的突变都会导致全部测试 PAM（TTA/TTC/CTA/CTC）上的表观激活活性彻底归零（Fig. 5g），坐实了它们的决定性作用。
3. **非经典 RuvC 单 $\text{Mg}^{2+}$ 催化锁死机制**：经典 Cas12 家族依赖 RuvC 口袋中高度保守的 `DED` 酸性三联体螯合两个 $\text{Mg}^{2+}$ 离子以激活亲核水分子切割 DNA。而在 PmCas12m 中，对应位置演变为非经典的 **`N327–D494–D581`**，电镜密度仅观测到由 `N327` 与 `D581` 共同配位的**单个 $\text{Mg}^{2+}$ 离子**，完全缺失催化必需的第二个 $\text{Mg}^{2+}$，从而使原催化口袋转型为高亲和力 DNA 结合槽（Fig. 5h）。令人震撼的是，当团队通过定点突变将经典 `DED` 基序回补至 PmCas12m（即 `PmCas12m(DED)`）后，其在人源内源位点 *IL1RN* 与 *CHEK1* 上仍表现为 **0% Indel**，却依然保留了表观激活功能（Fig. 5i–j）。这表明 V-M 亚型的核酸酶失活是深层结构重塑的结果（作者在讨论中推测其可能源自同样缺失 DED 基序的祖先转录因子 TldRs），彻底消除了临床应用中因点突变“返祖”而意外切割基因组的生物安全隐患。

![c7p03_fig5](../attachments/Zotero/yuStructureguidedDiscoveryEngineering2026/c7p03_fig5.webp)

![c7p03_edfig5](../attachments/Zotero/yuStructureguidedDiscoveryEngineering2026/c7p03_edfig5.png)

## 5. 双阶段结构引导蛋白质工程：构建超紧凑 xCas12m（581 aa）

尽管野生型 PmCas12m 已具备天然微型与高特异性优势，但其原始表观调控强度与大型 dCas9 仍有差距，且在融合大型表观效应域（如 CRISPRoff 的 DNMT3A-3L–KRAB）时仍需进一步压缩分子量以适配单 AAV 包装。团队由此展开了“功能增益突变（DMS）+ 理性截短瘦身”的双阶段迭代工程。

### 5.1 基于 9WZR 界面的 137 残基深度突变扫描（DMS）与 RCH 组合进化

基于 3.21 Å 复合物结构，团队精准圈定了紧邻 crRNA 与靶标 DNA 界面的 4 个结构单元、共计 **137 个残基**（Unit 1: `121–185` [REC2/REC1]、Unit 2: `226–264` [WED]、Unit 3: `306–315` [WED/Linker]、Unit 4: `493–515` [RuvC]），针对每个位点构建包含全部 20 种氨基酸替换的饱和突变慢病毒文库（`Lenti-PmCas12m-VPR-P2A-mScarlet`）。为消除单细胞多突变干扰，慢病毒以 `MOI < 0.3` 分别转导表达 `5′-TTC-3′` 或 `5′-TTA-3′` PAM sgRNA 的 `TRE3G–GFP` HEK293T 细胞；感染 72 h 后首次 FACS 分选高/低 GFP 群体，继续培养 5 天后再执行第二次复选以彻底消除交叉污染，最终提取总 RNA 反转录测序并计算高/低 GFP 富集比（Fig. 6a–b）。

![c7p03_mech3](../attachments/Zotero/yuStructureguidedDiscoveryEngineering2026/c7p03_mech3.webp)

> [!tip] 原理插图导读
> 上图清晰呈现了 xCas12m 的两阶段诞生历程：上栏展示 137 界面残基的慢病毒 DMS 筛选流程、双 PAM 平行富集相关性（$R^2=0.6353$）以及从 WT 经单/双突变迭代至 **PmCas12m-RCH（`A143R/A146C/E147H`）** 的定量激活跃升；下栏汇总 V1–V6 六种理性截短变体的长度与功能表现，揭示出 581 aa 的 **xCas12m** 正是兼顾极致紧凑与满载活性的结构最优边界。

双 PAM 平行筛选结果呈现出高度一致性（$R^2 = 0.6353$，Fig. 6c–e），共同富集出 4 个位于核酸近端的优势单突变：`S128Q`、`A143R`、`A146C` 与 `E147H`。随后的三轮组合迭代验证表明（Fig. 6f）：
- **第一轮（单突变）**：4 个单突变体均带来温和的激活提升；
- **第二轮（双突变）**：6 种两两组合全面超越单突变体；
- **第三轮（三/四突变）**：在 3 种三突变与 1 种四突变中，三突变体 **`A143R / A146C / E147H`**（命名为 **PmCas12m-RCH**）展现出最高的表观激活效率（在 `TTC` 与 `TTA` PAM 上分别将 GFP+ 比例推升至约 58% 与 68%，较 WT 翻倍以上）。

从三维空间位置审视，`A143`、`A146` 与 `E147` 全部聚集于 REC1 结构域的 PAM 邻近界面（Fig. 6a）。将中性/带负电残基替换为带正电或极性的精氨酸（R）、半胱氨酸（C）与组氨酸（H），通过增强与带负电 DNA 磷酸骨架的局部静电吸引或优化微环境构象，实现了跨 PAM 的广谱结合增益。

### 5.2 理性柔性区截短（V1–V6）：探明微型蛋白的“零冗余”结构边界

为进一步释放 AAV 包装空间，团队结合冷冻电镜密度图筛选出 6 组柔性无序或低核酸接触区段，在 PmCas12m-RCH 骨架上构建了 V1 至 V6 共 6 种截短变体（Fig. 6g–h 及 Extended Data Fig. 6）：
- **V1（即 xCas12m，581 aa）**：同步截除电镜密度完全无序的 N 端 `Δ2–13` 与 C 端 `Δ594–601`（共减重 20 aa，无需额外连接肽），**几乎 100% 保留了 PmCas12m-RCH 的高表观激活活性**，且在 `TTG`、`TTT`、`CTA`、`CTC`、`CTG`、`CTT` 其余六类 `5′-YTN-3′` PAM 上均显著超越野生型 PmCas12m（$P \le 0.0014$，Fig. 6i）。
- **V2–V6（内部截短对照，517–575 aa）**：在 V1 基础上继续删减 WED（`Δ285–299` 或 `Δ241–250`）、RuvC（`Δ382–450` 或 `Δ504–511`）或 TNB（`Δ552–578`）并辅以甘氨酸/丝氨酸连接肽后，表观编辑活性无一例外出现断崖式暴跌或彻底归零。这一阴性对照集合极具工程价值：它证明 581 aa 的 xCas12m 内部结构域已处于高度致密的最小功能核心状态，任何内部环区删减均会破坏三元复合物的折叠与结合稳定性。

![c7p03_fig6](../attachments/Zotero/yuStructureguidedDiscoveryEngineering2026/c7p03_fig6.png)

## 6. xCas12m 双向表观编辑横向对标与全基因组特异性

### 6.1 11 种表观编辑系统在 14 个内源基因上的系统评测

为客观定位 xCas12m 在当前表观编辑工具版图中的竞争力，团队将其与 10 种主流及微型基准系统展开了严格同窗（narrowly overlapping promoter window）横向评测，涵盖大型标杆（`dCas9`、`dSpRY`）、野生型 Cas12m（`PmCas12m`、`MmCas12m`）、5 种微型 Cas12f 家族（`dCasMINI`、`denAsCas12f1`、`dSpaCas12f1`、`dAsCas12f-YHAM`、`dAsCas12f-HKRA`）以及超微型 IscB 变体（`dNovaIscB`，受限于稀有 `5′-ATAAA-3′` TAM）。

![c7p03_mech4](../attachments/Zotero/yuStructureguidedDiscoveryEngineering2026/c7p03_mech4.webp)

> [!tip] 原理插图导读
> 上图系统归纳了 xCas12m 的 Fusion 4 双向调控构型（左上）、17-nt 高保真错配屏障法则（右上）、11 种编辑器在 7 个激活基因与 7 个抑制基因上的横向性能矩阵（左下），以及全基因组低脱靶与小鼠原代肝细胞/活体肝脏验证结果（右下）。

RT–qPCR 定量评测结果（Fig. 7a–p）展现出极具说服力的性能优势：
- **CRISPRa（融合 VPR，7 个内源启动子：*CD34*、*IL2RA*、*HBG1/2*、*FOXA3*、*IL1RN*、*ASCL1*、*TTN*）**：xCas12m-VPR 在所有测试位点上均稳定优于野生型 PmCas12m-VPR 及全部 7 种微型编辑器（dCasMINI、MmCas12m、5 种 dCas12f 及 dNovaIscB）；尤为亮眼的是，在 ***CD34***、***IL2RA*** 与 ***HBG1/2*** 位点上，仅 581 aa 的 xCas12m-VPR 激活幅度甚至**超越了经典 dCas9-VPR**。
- **CRISPRi（融合 KRAB-MeCP2，7 个内源启动子：*BRCA1*、*CHEK1*、*CXCR4*、*MET*、*RBM3*、*HINT1*、*B2M*）**：xCas12m-KRAB-MeCP2 在所有 7 个内源基因上均实现了稳健下调，整体性能与 dCas9-KRAB-MeCP2 及 dSpRY-KRAB-MeCP2 相当，在 ***BRCA1***、***CHEK1*** 与 ***CXCR4*** 位点上抑制效率更胜一筹；而多数微型 Cas12f、MmCas12m 与 dNovaIscB 在半数以上位点几乎未呈现有效抑制。
- **全 `5′-YTN-3′` PAM 位点异质性评估（Fig. 7q–r）**：在 *CD34*、*IL1RN*、*BRCA1*、*CHEK1* 启动子上覆盖全部 8 种 `YTN` PAM 的测试表明，xCas12m 在绝大多数 PAM 上均持续优于野生型 PmCas12m，但不同位点间仍存在一定的染色质微环境依赖性，提示实际应用时宜在 TSS 附近筛选 2–3 条候选 sgRNA。

![c7p03_fig7](../attachments/Zotero/yuStructureguidedDiscoveryEngineering2026/c7p03_fig7.png)

### 6.2 全基因组特异性与小鼠原代/活体肝脏表观调控验证

特异性与生理相关性是表观编辑器走向临床的硬性门槛。针对 *HBG1/2* 启动子开展的全转录组 RNA-seq（Extended Data Fig. 8a）显示，xCas12m-VPR 仅在靶标基因 *HBG1* 与 *HBG2*（二者启动子高度同源）上诱导出极强的特异性上调，邻近基因未见异常串扰，且极少数差异表达基因均不含 sgRNA 近似序列。进一步的反 HA 标签 [[染色质免疫共沉淀测序|Chromatin Immunoprecipitation Sequencing (ChIP-seq)]]（Extended Data Fig. 8b）直接证实，xCas12m-VPR 蛋白高度富集于 *HBG1* 和 *HBG2* 启动子区域，全基因组范围内的非特异性结合峰极少。

此外，在更具生理相关性的小鼠原代肝细胞以及经水动力尾静脉注射质粒的小鼠活体肝脏（48 h 取材）中，xCas12m-KRAB-MeCP2 均成功实现了对 *Brca1*、*Chek1*、*Cxcr4* 与 *Met* 四个内源基因的显著转录抑制（原代肝细胞 $P \le 0.0006$，活体肝脏 $P \le 0.0049$，Extended Data Fig. 8c–d），为其后续进军肝脏靶向单 AAV 基因治疗奠定了坚实基础。

![c7p03_edfig8](../attachments/Zotero/yuStructureguidedDiscoveryEngineering2026/c7p03_edfig8.png)

## 7. 单 AAV 载体 xCas12m–CRISPRoff 持久沉默 HBV 表观治疗

### 7.1 突破 4.7 kb 极限：1,305 aa 单载体架构与多模型抗病毒验证

将表观记忆写入模块 `DNMT3A-3L` 与 `KRAB` 分别融合至 xCas12m 的 N 端与 C 端，团队构建了超紧凑的 **xCas12m–CRISPRoff** 融合蛋白，其全长仅 **1,305 aa**（Fig. 8a），连同 `EFS` 启动子、`SV40 NLS`、`short PA` 及 `hU6–sgRNA` 表达框可完整封装入**单一 AAV 载体**（Fig. 8h），彻底破解了经典 dCas9–CRISPRoff 必须拆分双 AAV 递送的临床转化难题。

```mermaid
flowchart TD
    A["单载体 AAV9-xCas12m-CRISPRoff<br/>(EFS-DNMT3A-3L-NLS-xCas12m-KRAB-shortPA + hU6-sgRNA)"] --> B["尾静脉单次注射 2e11 vg<br/>靶向肝细胞核内 HBV cccDNA"]
    B --> C["sg1 靶向增强子 EN I (5'-TTA-3')<br/>sg9 靶向核心启动子 CP (5'-TTA-3')"]
    C --> D["DNMT3A-3L 写入可遗传 CpG 甲基化<br/>+ KRAB 招募异染色质抑制复合体"]
    D --> E["零 DNA 双链断裂<br/>从源头关闭 HBV 总 RNA 与 pgRNA 转录"]
    E --> F["血清 HBeAg / HBsAg / HBV DNA 锐减<br/>单次给药长效维持 266 天无反弹"]
```

研究在三种递进的 HBV 细胞模型中系统评估了靶向 HBV 4 个启动子（SP I、SP II、XP、CP）与 2 个增强子（EN I、EN II）的 9 条 sgRNA（Fig. 8b–g 及 Extended Data Fig. 9a–f）：
1. **转染 1.3×HBV 质粒的 HepG2 细胞与整合型 HepAD38 细胞**：全部 9 条 sgRNA 均显著降低了培养上清中的 HBeAg 与 HBsAg 水平，优势 sgRNA 显著下调胞内 HBV 总 RNA 与前基因组 RNA（pgRNA）。
2. **HBV 真实感染的 HepG2-NTCP 细胞**：不仅 HBeAg、HBsAg、HBV 总 RNA 与 pgRNA 显著下降，全转录组 RNA-seq 亦证实 HBV 病毒转录本整体大幅压低而**人源宿主转录组几乎不受干扰**（Extended Data Fig. 9e–f）。更令人瞩目的是，细胞上清与胞内总 HBV DNA 显著下降，且作为病毒持续感染根源的胞内 **cccDNA 拷贝数较 sgNT 对照组骤降数个数量级**（Fig. 8g）。

![c7p03_mech5](../attachments/Zotero/yuStructureguidedDiscoveryEngineering2026/c7p03_mech5.webp)

> [!tip] 原理插图导读
> 上图全景展示了单载体 AAV-xCas12m–CRISPRoff 的精密元件排布（上栏）、靶向 HBV 3.2 kb 环状基因组 EN I 与核心启动子 CP 的“零断裂”表观静默级联反应（左下栏），以及在 AAV-HBV1.04 小鼠模型中单次给药后长达 266 天的血清病毒学指标与肝组织转录本持久抑制看板（右下栏）。

### 7.2 AAV-HBV1.04 小鼠模型中的 266 天长效表观沉默

在活体疗效验证中，团队先通过尾静脉注射 `1×10¹⁰ vg` 的 `AAV8-HBV1.04` 建立携带 HBV cccDNA 的 6 周龄雌性 C57BL/6J 小鼠模型；7 天后随机分为 3 组（每组 $n = 5$），单次尾静脉注射 `2×10¹¹ vg` 包装于 **AAV9** 的单载体 `AAV-xCas12m-CRISPRoff-sgNT`、`sg1`（靶向增强子 EN I，`5′-TTA-3′` PAM）或 `sg9`（靶向核心启动子 CP，`5′-TTA-3′` PAM），并持续追踪外周血指标长达 **266 天**（Fig. 8h–l）。

结果显示，仅凭**单次给药**，`sg1` 与 `sg9` 治疗组自第 7 天起即实现血清 HBeAg、HBsAg 及循环 HBV DNA 的显著大幅下降，且这种深度的抗病毒压制在长达 266 天（近 9 个月）的随访期内**未出现明显反弹**；肝组织 RT–qPCR 亦同步证实小鼠肝脏内的 HBV 总 RNA 与 pgRNA 丰度显著降低（Extended Data Fig. 9g）。这种跨越细胞更新周期的长效抑制，充分彰显了 xCas12m–CRISPRoff 可遗传表观记忆在慢性乙肝功能性治愈中的巨大临床转化潜力。

![c7p03_fig8](../attachments/Zotero/yuStructureguidedDiscoveryEngineering2026/c7p03_fig8.png)

## 8. 深度审稿式评述：突破、局限与未来方向

> [!info] 学术与工程价值总评
> 本研究完成了“**AI 结构引导挖掘 → 冷冻电镜原子机理解析 → 饱和 DMS + 理性截短双阶改造 → 单 AAV 活体长效疾病治疗**”的教科书级闭环。**xCas12m（581 aa）** 凭借广谱 `5′-YTN-3′` PAM、极高的 1–12 nt 种子区保真度、天然不可逆失活的安全性以及媲美甚至局部超越 dCas9 的内源表观调控强度，成为目前综合性能最为均衡的微型表观编辑底盘之一。

尽管该平台在体外内源调控与小鼠单载体抗 HBV 治疗中展现出显著优势，从转化医学与方法学可复现性的严谨视角审视，仍有若干关键短板与机制细节需要在后续研究中补齐：

> [!warning] 客观局限与待深化科学问题（批判性审视）
> 1. **HBV 不同基因组形态的精细区分尚未完全拆解**：作者在 Discussion 中坦诚指出，HBV 感染细胞内同时存在松弛环状 DNA（rcDNA）、微染色体 cccDNA 以及整合入宿主基因组的线性 HBV DNA；未来仍需通过单分子甲基化测序（如重亚硫酸盐测序或长读长测序）精确解析 xCas12m–CRISPRoff 在这三种不同病毒 DNA 形态上的 CpG 甲基化写入图谱与特异性清除/沉默贡献。
> 2. **活体长期安全性与免疫原性数据有待补齐**：虽然 266 天长效抑毒数据极为亮眼，但正文与附图中未系统汇报小鼠长期给药后的肝功能指标（如 ALT/AST）、肝脏组织病理学（H&E 染色）、全基因组脱靶甲基化（WGBS）以及细菌源 xCas12m 蛋白在体内诱发的体液/细胞免疫原性（**原文未报告**），这些将是临床前 IND 申报的核心考察项。
> 3. **ChIP-seq 生物学重复与性别覆盖度**：Reporting Summary 披露，*HBG1/2* 的 ChIP-seq 未设置生物学重复（$n = 1$），且动物实验仅使用了雌性 C57BL/6J 小鼠；同时，本文未公布自动化挖掘管线的开源代码仓库链接，一定程度上限制了社区直接复现其结构引导搜索流程。
> 4. **碱基编辑与多路复用潜力待实证**：尽管 581 aa 的紧凑骨架与天然无切割特征使其极具融合脱氨酶开发单 AAV 碱基编辑器（CBE/ABE）的潜力，但本研究尚未开展碱基编辑或利用 PmCas12m 自加工 pre-crRNA 特性进行单阵列多靶点表观编辑的实验验证。

## 9. 深度自测与工程实践思考题

**思考题 1（结构生物学与生物安全）**：在 PmCas12m 的 3.21 Å 冷冻电镜结构中，RuvC 活性中心由非经典残基 `N327–D494–D581` 构成且仅螯合单个 $\text{Mg}^{2+}$ 离子。当作者人为将其回补为经典 `DED` 基序得到 `PmCas12m(DED)` 时，为何内源基因位点依然检测不到 Indel，却仍能维持表观激活活性？这对表观编辑器的临床安全性有何深层启示？

> [!success]- 参考解析
> 1. **结构机制层面**：经典 Cas12 核酸酶切割双链 DNA 不仅需要 `DED` 酸性三联体螯合双 $\text{Mg}^{2+}$ 离子，还高度依赖 RuvC 催化口袋周围的构象门控元件（如 lid motif、构象重排通道等）在靶标结合后打开并引导单链 DNA 准确落入催化裂隙[背景补充]。PmCas12m 的 RuvC 域在进化中（可能源自同样缺乏 DED 的 TldRs 祖先）已发生深层结构重构，转型为高亲和力静态 DNA 锚定口袋；因此单纯回补 `DED` 三个侧链不足以重建双 $\text{Mg}^{2+}$ 催化微环境与底物呈递构象，从而表现为零切割活性，但保留了结合 dsDNA 并招募 VPR 激活转录的能力。
> 2. **临床安全性启示**：与人工点突变失活的 dCas9（如 `D10A/H840A`，理论上存在极低概率的体细胞逆突变或翻译通读返祖风险）相比，PmCas12m/xCas12m 属于**结构锁死型天然失活底盘**，从根本上杜绝了长期单 AAV 表达过程中意外恢复核酸酶活性并造成染色体断裂的安全隐患。

**思考题 2（蛋白质工程与 AAV 递送权衡）**：在从 PmCas12m-RCH（601 aa）向更小尺寸瘦身的过程中，为什么 `V1`（`Δ2–13` & `Δ594–601`，581 aa）几乎无损保留了全部活性，而仅删减 8–10 个氨基酸的 `V5`（WED `Δ241–250`）和 `V6`（RuvC `Δ504–511`）却导致活性彻底丧失或锐减？如果你的课题需要为 xCas12m 融合一个 900 aa 的新型表观效应域并装入单 AAV（上限 ~4.7 kb），你会优先采取哪些非蛋白截短策略来节省载体空间？

> [!success]- 参考解析
> 1. **结构边界解析**：在 3.21 Å 冷冻电镜密度图中，N 端 1–12 与 C 端 595–601 呈高度柔性无序态，不参与核心折叠与核酸接触，故切除 `Δ2–13` 和 `Δ594–601` 属于“零承重减重”；相反，WED 域 `241–250` 紧邻识别 PAM 互补链的 `Thr241`/`Arg243`（见 Extended Data Fig. 5），RuvC 域 `504–511` 紧邻接触异源双链的 `Val504`，微型蛋白内部骨架已高度压缩，任何内部环区删减都会直接破坏关键核酸交互界面或全局折叠。
> 2. **单 AAV 空间优化策略**（结合本文 Fig. 8h 设计范式）：若 xCas12m（581 aa）+ 900 aa 效应域 = 1,481 aa（编码区 ~4,443 bp），需对调控元件极致瘦身：① 采用超短强启动子（如本文使用的 `EFS` [~212 bp] 或 `minCMV`/肝特异性短启动子）替代冗长的 `PGK`/`EF1α`；② 使用极短终止信号 `short PA`（~49 bp）替代 `bGH`/`SV40 polyA`；③ 去除报告荧光蛋白（`P2A-RFP`）与 `WPRE` 元件；④ 利用紧凑的 `hU6` 或更短的 `7SK`/`H1` 启动子驱动 50-nt 成熟 crRNA（比 SpCas9 的 ~100-nt sgRNA 天然再省 ~50 bp）。

**思考题 3（实验设计与脱靶控制）**：如果要在人源细胞中用 `xCas12m-VPR` 精准激活某个致病基因的沉默等位基因，请结合本文的实验发现，给出完整的 sgRNA 与质粒设计规范（包括 PAM 优先级、Spacer 长度、错配筛查规则与密码子选择）。

> [!success]- 参考解析
> 1. **融合质粒构型与编码序列**：优先选用 **Fusion 4** 架构（`PGK–SV40 NLS–xCas12m–VPR–2×SV40 NLS`），且**沿用原文非人源密码子优化的编码序列**（本文 Fig. 3a 证实人源密码子优化反而降低活性）。
> 2. **PAM 优先级与 TSS 定位**：在目标基因转录起始位点（TSS）上游启动子核心区内设计多条 sgRNA（因不同位点受局部染色质状态影响，需做 3–5 位点初筛）；PAM 覆盖全部 `5′-YTN-3′`，但优先挑选 **`5′-TTA-3′` 与 `5′-TTC-3′`**（在报告基因及 HBV 活体实验 `sg1`/`sg9` 中均表现最优）。
> 3. **Spacer 长度与脱靶过滤法则**：严格设定 Spacer 长度为 **17 nt**（切勿盲目照搬 Cas9/Cas12a 的 20–23 nt，否则效率下滑）；在全基因组脱靶检索时，重点排除 **PAM 近端 1–12 nt 内无单碱基错配、且 1–14 nt 内无双碱基错配**的高危候选位点，即可充分利用 xCas12m 严苛的种子区错配屏障实现接近零脱靶的精准表观激活。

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
