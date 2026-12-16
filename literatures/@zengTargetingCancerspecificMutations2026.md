---
title: Targeting cancer-specific mutations with RNA-triggered chromatin shredding
tags:
- Literature/GeneEditing
- gene-editing/cancer-targeting
- gene-editing/rna-triggered-shredding
- gene-editing/crispr-cas12a2
- gene-editing/lnp-delivery
- literature-note/nature-2026
authors:
- Jingkun Zeng
- Zhiyuan Cheng
- Huadong Chen
- Zhaojun Wang
- Jared Thompson
- Kadin T. Crosby
- Hesong Han
- Arushi Singhal
- Wayne Ngo
- Chenglong Xia
- Daniel Rosas-Rivera
- Zeyuan Zhang
- Min Hyung Kang
- Ying Mao
- Morgan E. Diolaiti
- Giselle C. Lee
- John F. X. Diffley
- Yixuan Song
- Longhui Qiu
- Nathan M. Krah
- Niren Murthy
- Ryan N. Jackson
- Yang Liu
- Alan Ashworth
- Jennifer A. Doudna
journal: Nature
year: 2026
published: '2026-08-06'
doi: 10.1038/s41586-026-10738-7
status: 精读完成
related: []
collections:
- 基因编辑/3. CRISPR 编辑拓展与先导编辑
citekey: zengTargetingCancerspecificMutations2026
zotero-key: FSCX3ET7
zotero_uri: zotero://select/library/items/FSCX3ET7
---

# Targeting cancer-specific mutations with RNA-triggered chromatin shredding

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/FSCX3ET7)
> - **PDF 附件**：[Zeng 等 - 2026 - Targeting cancer-specific mutations with RNA-triggered chromatin shredding.pdf](file:///C:/Users/yang/Zotero/storage/39DZVNII/Zeng%20%E7%AD%89%20-%202026%20-%20Targeting%20cancer-specific%20mutations%20with%20RNA-triggered%20chromatin%20shredding.pdf)
> - **Citekey**：`@zengTargetingCancerspecificMutations2026`

---

> [!abstract] 核心摘要与范式突破
> **文献元数据**：Jingkun Zeng, Zhiyuan Cheng†, Huadong Chen†, Zhaojun Wang†, ..., Ryan N. Jackson, Yang Liu, Alan Ashworth & **Jennifer A. Doudna***（通讯作者，UC Berkeley / Gladstone Institutes / IGI / HHMI）。*Nature*（Accelerated Article Preview，收稿 2025-11-04，接收 2026-05-29，2026 年在线发表），DOI: `10.1038/s41586-026-10738-7`。
>
> **核心科学问题**：抑癌基因 *TP53* 在泛癌中突变率高达 40%–50%（在卵巢癌、非小细胞肺癌 NSCLC 与胰腺癌中达 70%–90%），且多为早期出现的克隆性突变。然而突变 p53 蛋白缺乏可成药小分子结合口袋，直接恢复其野生型转录激活功能不仅极为困难，且非靶向激活 p53 易诱发正常组织衰老与[[全基因组加倍|whole-genome duplication, WGD]]，导致严重的剂量限制性毒性。
>
> **突破性方案**：本研究另辟蹊径，将源自原核生物免疫防御的 V-A2 型核酸酶 **SuCas12a2** 改造为哺乳动物核内“分子自毁开关”。一旦 SuCas12a2–gRNA 核糖核蛋白复合体识别肿瘤特异性 mRNA（包括癌基因过表达转录本、框内缺失新连接点及单碱基错义突变），即发生变构激活并释放非特异性反式核酸酶活性，优先切割核小体连接区 DNA，引发[[反式染色质碎裂|trans chromatin shredding]]、急性 DNA 双链断裂响应与[[有丝分裂灾难|mitotic catastrophe]]，从而在不触碰野生型正常细胞的前提下实现肿瘤细胞选择性清除。通过[[选择性器官靶向脂质纳米颗粒|selective organ targeting lipid nanoparticles, SORT-LNPs]]体内共递送假尿苷修饰 Cas12a2 mRNA 与 gRNA，研究在 *c-MYC* 驱动小鼠原位肝癌及内源性 *TP53* R248Q 人源肺癌原位移植瘤模型中均实现了显著抑瘤与转移延迟。

## 1. 研究背景与策略演进：从“修复不可成药蛋白”到“突变 RNA 触发的染色质自毁”

长期以来，针对肿瘤驱动突变的精准治疗高度依赖蛋白质水平的小分子抑制剂或蛋白降解剂。然而，以 *TP53* 为代表的抑癌基因突变体普遍缺乏清晰的配体结合口袋；更关键的是，与纯合基因缺失（Deep Deletion）不同，临床肿瘤在演化过程中往往积极保留克隆性的 *TP53* 错义突变等位基因并持续高表达突变 mRNA（部分赋予功能获得性选择优势），这意味着绝大多数肿瘤细胞内部均稳定存在区别于正常组织的“突变转录本指纹”。

在原核生物免疫系统中，CRISPR-Cas12a2 与 CRISPR-Cas13 均通过[[流产感染|abortive infection]]策略抵御噬菌体：当识别外源病毒 RNA 后，效应蛋白被变构激活并无差别降解胞内宿主核酸，通过牺牲受感染个体来保护菌落整体。既往哺乳动物工程研究多致力于消除 Cas13 的旁路反式 RNA 切割活性以提高 RNA 敲低特异性；而本研究反其道而行之，利用 **Cas12a2 独有的 RNA 激活、反式切割双链 DNA（dsDNA）与真核染色质** 的能力，将其重编程为针对“不可成药”肿瘤突变的精准细胞杀伤工具。

> [!tip] 机制直觉类比：生物体内的“加密声控自毁装置”
> 传统小分子靶向药如同试图用一把特制钥匙去锁住一台已经变形卡死的发动机（突变 p53 蛋白），不仅难以找到锁孔，还可能误锁正常机器。Cas12a2 染色质碎裂策略则完全绕开了受损蛋白本身，相当于在细胞核内预置了一套**休眠态的“声控碎纸机”**：它在绝大多数时间处于完全静默的机械闭锁状态；唯有当细胞内响起肿瘤独有的“高频或错字声纹口令”（过表达癌基因 mRNA、框内缺失新连接点或单碱基突变 mRNA）时，声控锁才会被精准解锁，瞬间启动碎纸机将细胞核内的染色质连接区剪成碎片，令该细胞在有丝分裂期彻底崩解，而未发出该口令的正常细胞则安然无恙。

## 2. 核心工程参数速查表

> [!info] 参数提取口径说明
> 下表严格依据正文、Methods、Figure Legends 及 Extended Data Fig. 1–9 原始实测数据提取；原文未披露项标注“原文未报告”，必要领域背景以 `[背景补充]` 明确区分。

| 工程维度 | 具体指标 / 参数名称 | 原文实测数值与细节 | 关键注释与证据位置 |
| :--- | :--- | :--- | :--- |
| **效应蛋白与架构** | 核酸酶同源物 | *Sulfuricurvum* sp. PC08-66 来源 **SuCas12a2**（约 1,233 aa `[背景补充]`；具体残基数原文未报告） | N 端融合核质蛋白核定位信号（nucleoplasmin NLS）；稳转质粒 `pJZ012`（EFS-NLS-SuCas12a2-P2A-PuroR）与 `pJZ015`（P2A-TagBFP） |
| **mRNA 与 gRNA 修饰** | 体内递送核酸形式 | IVT 合成 mRNA：**CleanCap AG** 共转录加帽 + **100% 假尿苷（$\Psi$）** 替代；化学合成 gRNA（IDT） | HiScribe T7 试剂盒合成，LiCl 纯化；LNP 装载时 mRNA:gRNA 质量比 **1:1**（Methods） |
| **RNA 识别与 PFS 约束** | [[原间隔区侧翼序列|protospacer flanking site, PFS]] | 靶 RNA 3′ 端 `-1` 至 `-5` 位弱保守富腺嘌呤基序 `5'-GAAAG-3'`；中间 3 nt 含 1–2 个 A 即可支持激活 | 哺乳动物胞内 PFS 偏好与细菌体外体系存在差异（可能受胞内低 $\text{Mg}^{2+}$ 与 RNA 二级结构影响） |
| **$\text{Mg}^{2+}$ 动力学耐受** | 体外 dsDNA 反式切割速率 $k$ | 10 mM: $0.347\text{ min}^{-1}$；1 mM: $0.117\text{ min}^{-1}$；0.5 mM: $0.055\text{ min}^{-1}$；0.1 mM: $0.039\text{ min}^{-1}$ | 生理游离 $\text{Mg}^{2+}$（0.1–1 mM）下仍保留显著切割与细胞杀伤活性（Extended Data Fig. 1f, g） |
| **染色质切割动力学** | 重组核小体 & 哺乳动物核提取物 | 10,577 bp 酵母重组染色质（`pGCL42`）**1 h** 显现单/双/三核小体 DNA 梯带；HEK293 核提取物 **24 h** 彻底降解 | 优先切割核小体间连接区 DNA（类 MNase 模式）；裸露质粒在 10 min 即几乎完全降解（Fig. 1c, d） |
| **转录本拷贝数阈值** | [[单分子荧光原位杂交|smFISH]] 实测拷贝数 | HEKGFP Low: ~550；HEKGFP Mid: ~1,100（RNA-seq CPM=678，排第 140 位）；CCNE1 -Dox: ~70 vs +Dox: ~640；RPE1 p53 突变株: ~400–500；PC9 内源 p53 R248Q: **~83 copies/cell** | 细胞杀伤效率与靶转录本丰度正相关，但仅 ~83 copies/cell 的内源性突变 *TP53* 亦足以触发强效杀伤（Extended Data Fig. 1d, 3d, 4f） |
| **框内缺失选择性** | *EGFR* E746_A750del（15 bp 缺失） | 突变 RPE1 株 $GR_{50} = \mathbf{0.055 \pm 0.026\text{ nM}}$（$R^2=0.96$）；WT 株无抑制（$R^2=-0.07$） | 同步在携带内源突变的 NSCLC 细胞系 PC9 中验证强效生长抑制与 p-KAP1 激活（Fig. 3c–e; ED Fig. 3h, i） |
| **SNV 单碱基区分度（PFS 模式）** | *TP53* R248Q (G→A) / R280K (G→A) / E285K (G→A) | **R248Q gRNA3**：突变株 $GR_{50} = \mathbf{0.39 \pm 0.11\text{ nM}}$，对比 R175H 对照 $>35\text{ nM}$（**~100 倍**细胞选择性），WT 无抑制；体外 1 mM $\text{Mg}^{2+}$ 速率 **28 倍**差异（$0.028$ vs $0.001\text{ min}^{-1}$）。**R280K gRNA1**：$GR_{50} = \mathbf{1.65 \pm 0.30\text{ nM}}$，WT 与 R175H 均无毒 | 28 条平铺 gRNA 筛选：R248Q 仅 1 条激活（gRNA3），R280K 有 6 条激活（最强为 PFS 位 gRNA1，其余 4 条位于间隔区）；E285K 同原理验证成功（Fig. 4; ED Fig. 4–5） |
| **SNV 单碱基区分度（间隔区模式）** | *TP53* M246I (G→C) & R280K (gRNA16/20/24/26) | M246I gRNA6 选择性抑制内源突变 NCI-H23 细胞（$p=0.0022$），对同等 *TP53* 表达的 WT U2OS 无影响 | 打破“仅限 B→A 突变”限制；只要下游 24 nt 存在天然富 A 基序即可利用间隔区单碱基错配实现区分（ED Fig. 6） |
| **泛癌临床覆盖率** | 16,708 例肿瘤样本 *TP53* 编码区统计 | 模式 A（B→A 创建/增强 PFS）：**25.7%**；模式 B（3′ 下游 24 nt 含 A/AA/ABA PFS）：**69.7%** | 数据来源：TCGA Pan-Cancer Atlas 与 MSK-CHORD（Extended Data Fig. 6g, h） |
| **DNA 损伤响应动力学** | 急性损伤标志物与细胞周期命运 | RPE1 p21-GFP 报告系：**4 h 内** GFP 升高，**24–36 h** 达峰；$\gamma\text{H2AX}$ (S139) 与[[异染色质 DNA 损伤标志物|p-KAP1 (S824)]] 强力上调 | FUCCI 成像证实 p53 突变株发生持久 G2 阻滞与核碎裂/巨核化；96 h PC9 死亡细胞群显著上升（$p=0.0033$） |
| **SORT-LNP 制剂与递送效率** | 五组分脂质配方 & DLS 表征 | 可电离脂质 4A3-SC8 / DOPE / 胆固醇 / DMG-PEG₂K + 导向脂质（肝：10% DOTAP 或 20% DODAP；肺：40% DOTAP）；肺 LNP 粒径 **54.84–64.30 nm**，PDI **0.149–0.231**；体内剂量 **2 mg/kg** 总 RNA（i.v.） | Ai9 Cre 报告系统测得单次 20 μg Cre mRNA 对肺部 PC9 原位瘤递送效率为 **7%–18%**（Extended Data Fig. 7e, 8e–g） |
| **体内抗肿瘤药效** | 肝癌 & 肺癌双原位小鼠模型 | **肝癌（FVB/NJ + HDTVi *c-MYC*）**：6 次给药后肿瘤表面积占比显著降低（vs PBS $p=0.014$；vs NT $p=0.031$，$n=9$）。**肺癌（NSG + PC9-Fluc）**：早期 6 次给药 Day 15 肺瘤信号显著下降（vs PBS $p=0.021$，$n=8$）；晚期 3 次给药 Day 28 转移灶信号显著延迟（vs PBS $p=0.016$，$n=4\text{–}5$） | 肝脏、肺、脾、肾、心全切片 H&E 病理评估无明显毒性；但晚期残留瘤 *TP53* mRNA 下调约 **60%**（$*p<0.05$），提示转录本下调为潜在耐药机制（Fig. 5; ED Fig. 9） |
| **全基因组 / 转录组脱靶谱** | 存活野生型细胞的非偏倚全基因组测序或深度 RNA-seq 旁路切割评估 | **原文未报告** | 本文主要通过 WT/R175H 增殖曲线、p-KAP1/$\gamma\text{H2AX}$ 免疫印迹及小鼠脏器 H&E 组织病理学评估安全性 |

## 3. 核心分子机制深度解析

### 3.1 SuCas12a2 的两阶段变构激活与核小体连接区反式碎裂

> [!tip] 机制直觉类比：受核小体“护甲”阻挡的分子剪刀
> 真核细胞核内的基因组 DNA 并非裸露线团，而是紧密缠绕在组蛋白八聚体（核小体核心）上，形如“串珠”。活化后的 Cas12a2 RNP 就像一把分子剪刀：面对裸露质粒时，它能在 10 分钟内将整段 DNA 剪得粉碎；面对缠绕着组蛋白的染色质时，组蛋白八聚体充当了物理护甲，使剪刀优先剪断核小体之间暴露出来的“连接区细绳（Linker DNA）”，从而释放出类似微球菌核酸酶（MNase）消化后的单、双、三核小体特征梯带，最终导致整条染色体结构崩塌。

SuCas12a2 属于 Class 2 Type V-A2 CRISPR 效应蛋白，其催化核心与传统 Cas12a 具有进化同源性，但在靶标识别与激活机制上截然不同：
1. **阶段 I（Activation，靶标 RNA 识别与变构解锁）**：Cas12a2–gRNA RNP 扫描胞内单链 RNA。当 gRNA 间隔区与靶标 mRNA 互补配对，且靶标 RNA 3′ 端 `-1` 至 `-5` 位存在富腺嘌呤的 **PFS** 序列（细菌共识为 `5'-GAAAG-3'`，中间 3 nt 含 1–2 个 A 即可）时，PFS 识别模块触发剧烈构象重排，将原本被遮蔽的 RuvC 催化裂隙暴露于溶剂中 `[背景补充]`。
2. **阶段 II（Effector Phase，反式核酸与染色质碎裂）**：激活态 RNP 进入无差别反式切割模式，不仅降解游离 ssRNA 与线性/超螺旋 dsDNA，更关键的是能够克服真核染色质的高级结构障碍，切割核小体连接区 dsDNA。
3. **生理 $\text{Mg}^{2+}$ 浓度下的催化韧性**：既往原核生化实验均在 $10\text{ mM MgCl}_2$ 下进行，而哺乳动物胞内游离 $\text{Mg}^{2+}$ 仅约 $0.1\text{–}1\text{ mM}$。作者通过梯度动力学测定证实，虽然一级表观速率常数 $k$ 随 $\text{Mg}^{2+}$ 降低而从 $0.347\text{ min}^{-1}$（10 mM）降至 $0.117\text{ min}^{-1}$（1 mM）与 $0.039\text{ min}^{-1}$（0.1 mM），但即便在 0.1 mM 生理下限仍保持明确反式切割活性；且 RNP 预孵育阶段的 $\text{Mg}^{2+}$ 浓度（0.1–10 mM）不影响电转后的细胞致死效率，证明 SuCas12a2 天然适配真核胞内离子微环境。

![c3p13_zeng2026_mech1](../attachments/Zotero/zengTargetingCancerspecificMutations2026/c3p13_zeng2026_mech1.webp)

> [!tip] 原理插图导读（机制图 1）
> 上图将 Zeng et al. 的核心分子级联拆解为三个递进阶段：**阶段 I** 对比肿瘤突变 mRNA 触发构象开放与正常野生型 mRNA 维持静息闭锁态的二元开关；**阶段 II** 展示激活态 Cas12a2 在核内优先切割核小体连接区形成 DNA 梯带，并嵌入了 Extended Data Fig. 1f 的四梯度 $\text{Mg}^{2+}$ 一级速率常数 $k$ 实测柱状图；**阶段 III** 揭示双链断裂引发的 $\gamma\text{H2AX}$ / p-KAP1 急性响应如何在 p53 野生型与 p53 缺陷型肿瘤细胞中分化为“p21 介导周期阻滞”与“G2 期阻滞 → 有丝分裂灾难与核碎裂死亡”。

```mermaid
flowchart TD
    A["核内 SuCas12a2-NLS + gRNA 休眠态 RNP"] --> B{"扫描胞内 mRNA 转录本"}
    B -->|"正常细胞: 野生型 WT mRNA (无有效 PFS 或存在错配)"| C["构象维持闭锁态"]
    C --> D["无反式染色质切割 → 正常细胞安全存活"]
    B -->|"肿瘤细胞: 过表达 / 框内缺失 / SNV 突变 mRNA"| E["富 A PFS 识别 + 间隔区精准配对"]
    E --> F["SuCas12a2 变构激活 (暴露 RuvC 活性中心)"]
    F --> G["反式切割核小体连接区 dsDNA (形成核小体梯带)"]
    G --> H["广泛 DSBs → ATM 通路激活 (γH2AX / p-KAP1 S824 升高)"]
    H --> I{"宿主细胞 p53 功能状态"}
    I -->|"p53 野生型 (如 RPE1 报告系)"| J["4 h 内快速诱导 p21 (CDKN1A) → 强效周期阻滞"]
    I -->|"p53 突变 / 缺陷型肿瘤 (如 PC9 / HEK293T)"| K["G1/S 检查点缺失 → 持续 G2 阻滞 → 有丝分裂灾难与核碎裂死亡"]
```

### 3.2 三类肿瘤特异性转录本识别策略与单碱基分辨原理

> [!tip] 机制直觉类比：生物识别中的“音量门限 + 拼接密码 + 单字防伪水印”
> 肿瘤转录本区别于正常组织的特征可分为三个层级：一是**音量过高**（癌基因扩增过表达），需调节传感器灵敏度（选用中等亲和力 gRNA），使其在低音量时不触发、仅在高音量时报警；二是**断句拼接**（框内缺失产生的新连接点），原本相隔 15 个碱基的序列被直接焊在一起，形成正常基因组绝不存在的专属密码；三是**单字错别字**（SNV 点突变），Cas12a2 既可以将这个错别字当作“启动密钥”（PFS 创建型，如 G→A 补全富 A 激活序列），也可以在下游借用天然密钥的同时对错别字本身进行严格拼写核验（间隔区错配分辨型）。

本研究系统验证了 Cas12a2 靶向三类肿瘤转录本特征的工程边界：
1. **表达量窗口（Overexpressed Oncogenes）**：利用多西环素（Dox）诱导的 U2OS TetOn *CCNE1* 模型（smFISH 实测 -Dox ~70 copies/cell vs +Dox ~640 copies/cell），作者发现高活性 gRNA（gRNA3/4/5）在高低表达态下均具杀伤力，而中等活性 gRNA（gRNA1/2）则精准卡在 ~70 与 ~640 copies/cell 之间的阈值窗口内，实现仅杀伤过表达细胞的“剂量门控”。该策略随后在 *c-MYC* 驱动小鼠肝癌中获得体内验证。
2. **框内缺失新连接点（Neo-junctions）**：针对占 NSCLC *EGFR* 突变约 45% 的外显子 19 缺失（*EGFR* E746_A750del，15 bp 缺失），设计跨越缺失连接点的 `EGFRdel gRNA`。由于野生型转录本在连接点处插入了 15 nt，完全破坏了 gRNA 连续配对，因此在 RPE1 等基因对照模型中实现了 $GR_{50} = 0.055 \pm 0.026\text{ nM}$ 的亚纳摩尔级杀伤，而野生型细胞在最高测试浓度（38.4 nM）下仍无任何生长抑制或 p-KAP1 激活。
3. **单核苷酸变异双模态分辨（SNV Dual-Mode Discrimination）**：
   - **模式 A（PFS 创建/增强型）**：当肿瘤点突变为 **B→A 替换**（B = G/C/T）时，将突变位点精准置于靶 RNA 3′ 端的富 A PFS 区域内。对于 *TP53* 第一大热点突变 R248Q（`CGG`→`CAG`，占所有 *TP53* 突变 ~7%），`R248Q gRNA3` 在 1 mM $\text{Mg}^{2+}$ 体外反应中对突变 RNA 的反式 dsDNA 切割速率高达 WT RNA 的 **28 倍**（$0.028$ vs $0.001\text{ min}^{-1}$），在细胞内实现 $GR_{50} = 0.39 \pm 0.11\text{ nM}$ 对抗 R175H 对照 $>35\text{ nM}$ 的 **~100 倍选择性窗口**。同原理设计的 `R280K gRNA1`（$GR_{50} = 1.65 \pm 0.30\text{ nM}$）与 `E285K gRNA` 均在 WT 与 R175H 对照中实现近乎零背景毒性的精准清除。
   - **模式 B（间隔区错配分辨型）**：针对非 B→A 突变（如 *TP53* M246I 的 G→C 替换）及 R280K 筛选中获得的 gRNA16/20/24/26，只需突变下游 24 nt 范围内存在天然的 A、AA 或 ABA 富 A 基序作为 PFS，即可将突变碱基放置在 Protospacer 内部，依靠单个错配抑制野生型转录本的变构激活。对 16,708 例临床肿瘤样本（TCGA Pan-Cancer Atlas + MSK-CHORD）的生信统计表明，模式 A 可覆盖 **25.7%** 的 *TP53* 突变患者，而模式 B 将理论可靶向比例大幅拓展至 **69.7%**。

![c3p13_zeng2026_mech2](../attachments/Zotero/zengTargetingCancerspecificMutations2026/c3p13_zeng2026_mech2.webp)

> [!tip] 原理插图导读（机制图 2）
> 上图全景展示了 Cas12a2 识别三类肿瘤转录本的序列设计与定量边界：左上为 *CCNE1* 9 倍表达差对应的 gRNA 亲和力调谐窗口；右上精确对齐了 *EGFR* 外显子 19 的 15 nt 缺失连接点与 $GR_{50}=0.055\text{ nM}$ 指标；左下对比了 *TP53* SNV 的模式 A（PFS 创建型：R248Q / R280K / E285K）与模式 B（间隔区错配型：M246I）；右下呈现了基于 16,708 例患者数据的泛癌临床覆盖率（25.7% vs 69.7%）。

## 4. 正文核心图表逐 Panel 深度拆解

### 4.1 Figure 1：SuCas12a2 体外反式切割裸露核酸、重组核小体与哺乳动物细胞核染色质

![c3p13_zeng2026_fig1](../attachments/Zotero/zengTargetingCancerspecificMutations2026/c3p13_zeng2026_fig1.png)

- **Panel a（总体工作模型）**：将 SuCas12a2 的作用划分为“I. 激活期（Cas12a2–gRNA 识别含 PFS 的靶标 RNA）”与“II. 效应期（反式切割染色质）”，下游经由 DNA 损伤响应驱动细胞周期阻滞或死亡。
- **Panel b（荧光标记反式底物验证）**：使用纯化 SuCas12a2 RNP（250 nM）与 FAM 标记的线性非靶标 dsDNA（左）及 ssRNA（右）共孵育 2 h。仅在同时存在 SuCas12a2、靶标 RNA 与靶向 gRNA（Targeting gRNA）的泳道中，未切割底物条带完全消失并出现低分子量切割产物；缺少任一组分或替换为非靶向 gRNA（NT gRNA）时均无任何本底切割，证实激活具有严格的 RNA 序列依赖性。
- **Panel c（裸露质粒 vs 重组染色质切割动力学，10,577 bp `pGCL42`）**：在 14 nM RNP + 25 nM 靶标 RNA 条件下，左侧裸露超螺旋质粒在 **10 min** 内几乎被完全切碎；右侧由酵母组蛋白八聚体组装的染色质底物降解速率明显放缓，但在 **60 min 与 120 min** 处清晰显现与微球菌核酸酶（MNase，10 min 对照）高度一致的**单/双/三核小体 DNA 梯带（Nucleosome ladder）**。这一关键生化证据首次确立了 Cas12a2 优先切割核小体连接区 DNA 的染色质作用机制。
- **Panel d（HEK293 哺乳动物细胞核提取物染色质降解）**：将 250 nM 预激活 RNP 加入 HEK293T 细胞核提取物，在 0.5–24 h 追踪基因组染色质完整性。NT gRNA 组在 24 h 内高分子量染色质条带保持完整；而 Targeting gRNA 组自 1–6 h 起出现弥散拖尾，至 **24 h** 时高分子量染色质完全消失并转化为低分子量碎片，证实 SuCas12a2 可直接瓦解真实人源细胞核染色质。

### 4.2 Figure 2：哺乳动物细胞内的靶标依赖性杀伤、核碎裂表型与急性 DNA 损伤动力学

![c3p13_zeng2026_fig2](../attachments/Zotero/zengTargetingCancerspecificMutations2026/c3p13_zeng2026_fig2.webp)

- **Panel a–c（HEK293-GFP 细胞 RNP 电转杀伤与活细胞动态监测）**：将 10–100 pmol SuCas12a2–GFP gRNA RNP 通过 Lonza 4D-Nucleofector 电转入稳转 GFP 的 HEK293T 细胞。Incucyte 连续 72 h 监测显示，NT gRNA 组细胞融合度由 ~8% 指数增长至 ~88%，而 GFP gRNA 组几乎完全停止增殖（72 h 融合度停滞于 ~18%）；且在不表达 GFP 的亲本 HEK293T 细胞中无任何生长抑制（Extended Data Fig. 1b）。72 h 高倍放大图（Panel b 右侧）清晰捕捉到**巨核（Enlarged nucleus）**与**碎裂核（Fragmented nucleus）**形态，这是广泛 DNA 损伤后有丝分裂跳过或有丝分裂灾难的经典标志。
- **Panel d（DNA 双链断裂与异染色质损伤免疫印迹）**：电转 48 h 后的 Western blot 显示，仅 GFP gRNA 组强烈诱导 **$\gamma\text{H2AX}$**（~15–20 kDa，全局 DNA 双链断裂标志）与 **p-KAP1（S824）**（~100 kDa，ATM 磷酸化修饰的异染色质 DNA 损伤标志），而未处理组与 NT gRNA 组均维持极低基线。
- **Panel e–f（p53 野生型 RPE1 p21-GFP 报告系的急性损伤动力学）**：为排除 HEK293T 中 SV40 大 T 抗原失活 p53/RB 的干扰，作者在非转化、p53 野生型的 hTERT-RPE1 细胞中构建了内源 *CDKN1A*（p21）C 端 GFP 敲入报告系并稳转 NLS-SuCas12a2。转染靶向内源看家基因 *ACTB* 的 `ACTB gRNA7` 后，p21-GFP 信号在 **4 h 内**即显著攀升，并于 **24–36 h** 达到峰值（超过 NT gRNA 对照 3.5 倍以上），直接证明 Cas12a2 识别内源 mRNA 后的染色质碎裂与 DDR 激活极为迅速。

### 4.3 Figure 3：精准靶向 *EGFR* 外显子 19 框内缺失新连接点（E746_A750del）

![c3p13_zeng2026_fig3](../attachments/Zotero/zengTargetingCancerspecificMutations2026/c3p13_zeng2026_fig3.png)

- **Panel a（缺失连接点 gRNA 设计）**：对比 *EGFR* WT 与 E746_A750del 突变转录本。15 nt（`GAAUUAAGAGAAGCA`）的框内缺失使 745 位赖氨酸（K）直接连接 751 位苏氨酸（T），`EGFRdel gRNA` 精准横跨该新连接点，仅与突变 mRNA 完全互补。
- **Panel b（等基因细胞验证范式）**：在稳转 Cas12a2-NLS 的 RPE1 细胞中分别慢病毒导入等表达水平的 *EGFR* WT 或 E746_A750del（RT-qPCR 验证表达相当，Extended Data Fig. 3g），转染梯度浓度 gRNA 后同步评估生长速率与 DNA 损伤。
- **Panel c–d（剂量-效应曲线与 $GR_{50}$ 定量）**：在 0.0024 nM 至 38.4 nM 的 7 个浓度梯度下，RPE1 *EGFR* WT 细胞所有浓度曲线完全重合于 38.4 nM NT 对照，归一化生长速率保持 ~100%（$R^2 = -0.07$）；而 RPE1 *EGFR* E746_A750del 细胞呈现极锐利的剂量依赖性增殖阻滞，**$GR_{50} = 0.055 \pm 0.026\text{ nM}$**（$R^2 = 0.96$），意味着在皮摩尔级（55 pM）gRNA 浓度下即可将突变细胞生长速率压低一半。
- **Panel e（剂量依赖性 p-KAP1 免疫印迹）**：转染 24 h 后，RPE1 *EGFR* WT 在最高 38.4 nM 浓度下完全未见 p-KAP1 条带；而突变株低至 0.06–0.31 nM 即出现清晰 p-KAP1 激活，且在 1.54–38.4 nM 呈强烈饱和信号，与生长抑制曲线高度吻合。

### 4.4 Figure 4：基于 PFS 创建机制高选择性靶向 *TP53* 单碱基热点突变（R248Q 与 R280K）

![c3p13_zeng2026_fig4](../attachments/Zotero/zengTargetingCancerspecificMutations2026/c3p13_zeng2026_fig4.png)

- **Panel a（泛癌 p53 突变频谱）**：展示 cBioPortal TCGA Pan-Cancer Atlas 3,949 例肿瘤样本中 p53（393 aa）的突变分布，绝大多数热点集中于 DNA 结合域（约 100–290 aa），其中本研究成功靶向的 **R248**、**M246**、**R280**、**E285** 均位于高频突变簇。
- **Panel b–d（R248Q gRNA3 与 R280K gRNA1 的 PFS 定位原理）**：Panel d 阐明 Cas12a2 的识别几何学——靶标 RNA 3′ 端紧邻 Protospacer 的 `-1` 至 `-5` 位为富 A PFS。在 R248Q（`CGG`→`CAG`）与 R280K（`AGA`→`AAA`）中，单碱基 G→A 错义突变恰好落在 3′ 端 PFS 核心位置，将原本缺乏足够腺嘌呤的野生型侧翼序列转化为高效激活 PFS。
- **Panel e–f（三株等基因对照的 $GR_{50}$ 单碱基选择性定量）**：作者同时引入了 RPE1 p53 WT 与表达水平相当（~400–500 copies/cell）的无关突变株 RPE1 p53 R175H 作为双重阴性对照，以排除 p53 过表达或野生型 p53 功能缺失本身的混杂效应：
  - **R248Q gRNA3（Panel e）**：对 p53 R248Q 细胞的 $GR_{50} = \mathbf{0.39 \pm 0.11\text{ nM}}$（$R^2=0.96$），对 WT 细胞完全无效应（$R^2=-0.42$），仅在极高浓度下对 R175H 产生微弱抑制（$GR_{50} > 35\text{ nM}$，选择性窗口约 **100 倍**）。
  - **R280K gRNA1（Panel f）**：对 p53 R280K 细胞的 $GR_{50} = \mathbf{1.65 \pm 0.30\text{ nM}}$（$R^2=0.98$），对 WT 与 R175H 对照在全部测试浓度下均无任何可检测抑制或 p-KAP1 激活，展现出近乎绝对的单碱基特异性。

### 4.5 Figure 5：SORT-LNP 体内共递送 Cas12a2 mRNA 与 gRNA 实现肝癌与肺癌抑瘤及转移延迟

![c3p13_zeng2026_fig5](../attachments/Zotero/zengTargetingCancerspecificMutations2026/c3p13_zeng2026_fig5.png)

- **Panel a（核酸载荷与 LNP 组装）**：体外转录制备 `m7Gppp-Cas12a2-NLS-UTR-Poly(A)` 假尿苷修饰 mRNA，与化学合成 gRNA 按 1:1 质量比经微流控包载进 SORT-LNPs。
- **Panel b–c（*c-MYC* 驱动小鼠原位肝癌治疗）**：雌性 FVB/NJ 小鼠第 0 天经高压尾静脉注射（HDTVi）导入人源 *c-MYC* 与 SB13 转座酶质粒建模；第 6、7、8、14、15、16 天共尾静脉注射 6 次 LNP（2 mg/kg 总 RNA，前 3 次 10% DOTAP + 后 3 次 20% DODAP SORT-LNP），第 36 天评估肝脏肿瘤表面积占比（$n=9$）。LNP MYC 组肿瘤面积占比显著低于 PBS 组（$p=0.014$）与 LNP NT 组（$p=0.031$），且多只小鼠呈现肉眼近乎无瘤结节（Extended Data Fig. 7d），同时小鼠体重与肝体比未见异常。
- **Panel d–e（PC9 肺癌原位瘤模型与体外 LNP 药效）**：构建表达 zsGreen-Fluc 的内源性 p53 R248Q PC9 细胞系。Panel e 显示 40% DOTAP 肺靶向 SORT-LNP 在体外 96 h 内将 PC9 细胞增殖倍数由 ~10 倍骤降至 ~2 倍（$***p=0.0002$）。
- **Panel f（早期肺癌治疗队列，Day 15 肺部生物发光）**：尾静脉接种 $2\times 10^5$ PC9-Fluc 细胞，自第 5 天起隔日给药 6 次（Day 5, 7, 9, 11, 13, 15，$n=8$）。LNP p53 R248Q 组第 15 天肺部生物发光信号显著低于 PBS 组（$p=0.021$）；LNP NT 组相对 PBS 略有非显著下降（$p=0.721$，与既往文献报道阳离子 SORT-LNP 载体本身对肺瘤具有轻微抑制一致），LNP p53 R248Q 对比 LNP NT 呈下降趋势（$p=0.105$）。
- **Panel g（晚期肺癌治疗队列，Day 28 肺外转移灶生物发光）**：接种 $1\times 10^6$ 细胞并任其生长 21 天至肺部信号接近饱和后再启动 3 次给药（Day 21, 28, 31）。尽管原位饱和肺瘤信号未明显下降，但 LNP p53 R248Q 显著抑制并延迟了肺外远处转移灶的形成（vs PBS $p=0.016$；vs LNP NT $p=0.111$）。
- **Panel h（临床转化愿景模型）**：同一 Cas12a2–gRNA 药物进入体内后，仅在表达肿瘤特异性转录本的癌细胞内触发染色质碎裂与死亡，而在表达野生型转录本的正常细胞中保持静默。

## 5. 体内递送工程、耐药演进与横向技术对比

### 5.1 SORT-LNP 递送体系与耐药逃逸的真实转化边界

![c3p13_zeng2026_mech3](../attachments/Zotero/zengTargetingCancerspecificMutations2026/c3p13_zeng2026_mech3.webp)

> [!tip] 原理插图导读（机制图 3）
> 上图系统拆解了本研究的体内转化闭环：**左栏**归纳假尿苷 mRNA/gRNA 制备工艺、五组分 SORT-LNP 脂质配方、DLS 粒径（54.8–64.3 nm）及 Ai9 Cre 报告系统测得的 7%–18% 肺瘤单次递送效率；**中栏**并排呈现肝癌与早/晚期肺癌模型的精确给药时间轴与统计学结果；**右栏**直面临床转化的三大核心瓶颈（转录本下调逃逸、实体瘤穿透率不足、哺乳动物 gRNA 设计规则未明）并给出对应工程对策。

> [!warning] 关键批判性审视：原文数据揭示的三大转化瓶颈
> 1. **靶转录本下调介导的适应性耐药（Adaptive Resistance）**：在晚期肺癌终点回收的残留肿瘤细胞中，RT-qPCR 显示 LNP p53 R248Q 治疗组的 *TP53* mRNA 表达量显著下降约 60%（Extended Data Fig. 9g，$*p<0.05$）。这表明在单靶点强选择压力下，低表达突变 *TP53* 的肿瘤亚克隆能够逃逸 Cas12a2 致死阈值并发生正向选择。作者提出利用 Cas12a2 自身加工 CRISPR 阵列（self-processing CRISPR array）的能力，单次递送同时靶向多个独立肿瘤转录本（或同时靶向突变位点与扩增癌基因）以封堵逃逸路径。
> 2. **实体瘤 LNP 穿透率与载体本底效应**：Ai9 Cre 报告实验测得 40% DOTAP SORT-LNP 单次注射对肺部 PC9 瘤灶的转染效率仅为 **7%–18%**，因此必须依赖 6 次高频给药补偿覆盖率；且在早期肺癌模型中，LNP p53 R248Q 虽显著优于 PBS（$p=0.021$），但对比 LNP NT 尚未达到统计学显著性（$p=0.105$），提示 LNP 载体本身的非特异性肿瘤影响与递送效率仍是当前药效天花板的主要制约因素。
> 3. **哺乳动物 gRNA 命中率偏低与设计规则缺失**：在针对 R248Q 的 28 条平铺 gRNA 中，仅 1 条（gRNA3）在细胞内诱导明显 DNA 损伤；在 R280K 的 28 条中仅 6 条有效。这反映出原核体外总结的 PFS 共识规则并不能直接外推至哺乳动物细胞，胞内低游离 $\text{Mg}^{2+}$、mRNA 局部二级结构与 RNA 结合蛋白遮蔽共同决定了实际激活效率，亟需高通量人源细胞文库筛选与 AI 预测模型支持。

### 5.2 主流精准靶向肿瘤突变核酸/蛋白技术横向对比

| 技术范式 | 代表工具 | 识别靶标与层级 | 效应机制 | 针对 *TP53* 错义突变的适用性 | 核心优势 | 核心局限 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **RNA 触发染色质碎裂** | **SuCas12a2**（本研究） | 肿瘤特异性 mRNA（过表达 / Indel / SNV） | 变构激活 → 反式切割核小体连接区 dsDNA → 急性 DSB 与有丝分裂灾难 | **高度适用**（理论覆盖 69.7% 患者，首次实现精准靶向） | 绕开蛋白结合口袋；直接杀伤而非修复；单碱基区分度达 ~100×；可自加工多靶点阵列 | 实体瘤 LNP 递送效率低（7%–18%）；面临靶转录本下调逃逸；gRNA 命中率待提升 |
| **CRISPR-Cas13 旁路 RNA 切割** `[背景补充]` | LbuCas13a / RfxCas13d | 靶标 ssRNA | 反式降解胞内 ssRNA | 理论可行但杀伤力常不足 | 仅作用于 RNA 层面，不直接切割基因组 DNA | 哺乳动物细胞对 ssRNA 降解耐受度高，易通过新转录补偿而难以彻底致死 |
| **Cas9 DNA 水平等位基因切割** `[背景补充]` | SpCas9 + 突变特异性 PAM | 基因组突变 DNA 位点 | 顺式（*cis*）单点 DSB 敲除突变基因 | **效果有限**（敲除突变 *TP53* 通常不致死，甚至维持 p53 缺失表型） | 基因组水平永久编辑，工具成熟度高 | 单点 DSB 难以直接杀死肿瘤细胞；需依赖突变恰好创造新 PAM 或诱导广泛多拷贝切割 |
| **突变 p53 小分子再激活剂** | APR-246 / PC14586 等 `[背景补充]` | 突变 p53 蛋白构象 | 尝试折叠稳定突变蛋白以恢复 WT 转录功能 | **局限于极少数特定构象突变**（如 Y220C 口袋突变） | 口服生物利用度高，实体瘤穿透力强 | 绝大多数热点突变无口袋；非靶向 p53 激活可致正常组织衰老与 WGD 剂量限制性毒性 |

## 6. 实验设计与关键对照剖析

> [!example]- 展开查看：本文严谨的对照体系与方法学细节
> 1. **双阴性对照排除 p53 过表达与功能缺失混杂**：在验证 R248Q gRNA3 与 R280K gRNA1 时，作者不仅设置了内源 p53 WT 的 RPE1 细胞，更专门构建了由相同 EF1α 启动子驱动、表达量经 smFISH 标定高度一致（~400–500 copies/cell）的无关热点突变株 **RPE1 p53 R175H**。这一设计排除了“仅因外源 *TP53* mRNA 高表达或 p53 通路失活导致细胞对 DNA 损伤普遍敏感”的假阳性可能，严格锁定了单碱基序列特异性。
> 2. **混合群体竞争性生长实验（Competitive Growth Assay）**：将红色荧光标记的 RPE1 p53 R248Q 细胞与绿色荧光标记的 RPE1 WT 细胞混合共培养（Extended Data Fig. 5f–h）。处理 `R248Q gRNA3` 后，绿色 WT 细胞比例单调上升并主导群体，而红色突变细胞被选择性清除；阳性对照 `ACTB gRNA7` 则同步清除两群细胞，直观验证了在异质性微环境中的旁观者安全性。
> 3. **RPE1 亲本 PuroR 敲除预处理（Methods 细节）**：由于常规 hTERT-RPE1 细胞在永生化建系时已携带嘌呤霉素抗性基因（*PuroR*），作者预先利用 SpCas9（gRNA: `5'-GCAACCTCCCCTTCTACGAG-3'`）敲除亲本 *PuroR* 并筛选单克隆，才得以顺利开展后续 `EFS-SuCas12a2-P2A-PuroR` 慢病毒稳转筛选，体现了极高的实验严谨性。
> 4. **体内模型的盲法与统计透明性**：Reporting Summary 如实披露动物实验未实施研究者设盲（因采用 IVIS 生物发光、流式门控与 FIJI ROI 等客观定量指标），且细胞系未进行支原体常规检测；病理切片（肺、肝、脾、肾、心 WSI）交由 Histowiz 平台认证高级病理学家全切片审查，确认无明显器官毒性。

## 7. 深度思考与高阶自测题

**问题 1（分子机制与动力学）**：在体外生化实验中，SuCas12a2 在 10 mM $\text{Mg}^{2+}$ 下的反式 dsDNA 切割速率（$k = 0.347\text{ min}^{-1}$）比生理低浓度 0.1 mM $\text{Mg}^{2+}$（$k = 0.039\text{ min}^{-1}$）快近 9 倍，且组装为核小体的染色质切割速度远慢于裸露质粒。为何在真实哺乳动物细胞（游离 $\text{Mg}^{2+}$ 仅 0.1–1 mM、基因组高度染色质化且内源 *TP53* R248Q 仅 ~83 copies/cell）中，Cas12a2 仍能在 4 小时内触发强烈 DDR 并高效杀死肿瘤细胞？

> [!success]- 点击展开解析（问题 1）
> 这一现象源于**“酶促催化放大效应 + 细胞周期损伤放大”**的双重机制：
> 1. **催化周转放大（Catalytic Amplification）**：与 Cas9 一次性顺式切割不同，每一分子被肿瘤突变 mRNA（即使仅 ~83 拷贝）变构激活的 SuCas12a2 RNP 均是一个持续运转的多周转（multi-turnover）核酸酶。即便在 0.1–1 mM $\text{Mg}^{2+}$ 下单次切割速率降至 $0.039\text{–}0.117\text{ min}^{-1}$，在数小时时间窗口内仍可在基因组核小体连接区累计制造远超细胞修复上限的广泛双链断裂（DSBs），这与 RPE1 p21-GFP 在 4 h 内即显著上升的动力学完全一致。
> 2. **p53 缺陷肿瘤对 DSBs 的合成脆弱性**：正常细胞遭遇少量 DSBs 时可经 p53–p21 检查点停滞修复；而 *TP53* 突变肿瘤细胞丧失了 G1/S 检查点，携带大量碎裂染色质强行推进细胞周期并滞留于 G2 期，最终在有丝分裂期发生不可逆的[[有丝分裂灾难|mitotic catastrophe]]与核碎裂死亡。

**问题 2（gRNA 工程与突变分辨策略）**：若某位胰腺癌患者携带 *TP53* 编码区的 `C→T` 错义突变（非 B→A 突变），能否使用本研究的 SuCas12a2 策略进行精准靶向？在设计 gRNA 时应优先采用哪种模式，其关键序列约束是什么，又可能面临哪些筛选风险？

> [!success]- 点击展开解析（问题 2）
> **可以靶向**，应采用**模式 B（间隔区错配分辨型）**而非模式 A（PFS 创建型）：
> 1. **序列约束**：由于 `C→T`（RNA 中为 `C→U`）无法在 3′ 侧翼引入腺嘌呤以创建或增强富 A PFS，必须检查该突变位点 **3′ 下游 24 nt 范围内**是否存在天然的 `A`、`AA` 或 `ABA`（B = G/C/U）富 A 基序作为内源 PFS（临床统计显示 69.7% 的 *TP53* 突变满足该条件）。
> 2. **设计方法**：固定下游天然富 A PFS，设计多条平铺 gRNA，将 `U` 突变位点分别置于间隔区的不同位置（参考 R280K gRNA16/20/24/26 与 M246I gRNA6），使突变转录本完全配对、野生型转录本形成单碱基错配。
> 3. **筛选风险**：本研究显示哺乳动物胞内 Cas12a2 的错配敏感位点与 RNA 二级结构规律尚未完全解析（28 条平铺 gRNA 命中率偏低），且 `G·U` 摆动配对（wobble pairing）在某些位点可能削弱单碱基区分度，因此必须通过等基因 WT vs 突变细胞株的梯度 $GR_{50}$ 实验进行实证筛选。

**问题 3（临床转化与耐药博弈）**：在晚期 PC9 肺癌小鼠模型中，LNP p53 R248Q 显著抑制了肺外转移（$p=0.016$），却未能降低已达饱和的原位肺瘤生物发光信号，且终点残留肿瘤出现 *TP53* mRNA 表达下调约 60%。请从肿瘤演进与递送物理学两个维度解析该现象，并提出至少两项可落地的工程升级方案。

> [!success]- 点击展开解析（问题 3）
> **成因双维度拆解**：
> 1. **递送物理学瓶颈**：晚期大体积实体瘤存在异常高间质流体压、致密细胞外基质与血管灌注不均，40% DOTAP SORT-LNP 原本在较小病灶中单次递送效率仅 7%–18%，面对 Day 21 饱和原位瘤时难以穿透肿瘤核心；相反，循环肿瘤细胞或早期微转移灶血管暴露充分、体积微小，更易被尾静脉注射的 LNP 捕获清除，因而呈现“原发灶难缩、转移灶显著延迟”的分化药效。
> 2. **进化选择与耐药逃逸**：Cas12a2 杀伤具有拷贝数阈值依赖性（如 HEKGFP Low vs High 与 CCNE1 -Dox vs +Dox 所示），在单靶点选择压力下，瘤内原本 *TP53* 表达偏低的亚克隆得以存活并优势扩增，表现为整体残留瘤 *TP53* mRNA 下降 ~60%。
>
> **工程升级方案**：
> 1. **多靶点正交阵列（Multiplexed CRISPR Array）**：利用 Cas12a2 自主加工 pre-crRNA 阵列的天然特性，在单一 LNP 中同步靶向多个独立肿瘤必需/驱动转录本（例如同时靶向 *TP53* R248Q + *EGFR* E746_A750del 或高表达 *MYC*），大幅提高肿瘤同时下调多个靶标的演化门槛。
> 2. **载体与效应蛋白协同进化**：一方面开发主动靶向肿瘤微环境或酸响应降解型 LNP 以将单次瘤内递送率从 7%–18% 提升至 >50%；另一方面通过定向进化筛选在低游离 $\text{Mg}^{2+}$（0.1–0.5 mM）下具有更高 $k_{\text{cat}}/K_m$ 的增强型 SuCas12a2 变体，压低低拷贝逃逸亚克隆的致死门槛。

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
