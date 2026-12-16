---
title: 第 3 类专题横向演化全景导读：CRISPR 编辑拓展与先导编辑
tags:
- MOC
- Literature/GeneEditing
- 导读
domain: 基因编辑
---

# 第 3 类专题横向演化全景导读：CRISPR 编辑拓展与先导编辑

> [!info] 本专题精读笔记直达（[[00_基因编辑文献全景导航_MOC|返回基因编辑全景导航]]）
> - **已同步文献（16 篇）**：[[@duanPESTARPrimeEditing2026]] · [[@gaoEfficientPreciseProgrammable2026]] · [[@hoffmannExaptedCRISPRCas12f2026]] · [[@jungPreciseGenomicIntegration2026]] · [[@lampeProgrammableEnzymesTargeted2026]] · [[@mendelTunableGeneControl2026]] · [[@sahaMolecularMechanismsBiotechnology2026]] · [[@sakaiDirectedEvolutionSmall2026]] · [[@scholzRNAtriggeredCellKilling2026]] · [[@songNoninvasiveControlGene2026]] · [[@villegaswarrenSizeSequenceVariation2026]] · [[@xiaoStructuralBasisRNAguided2026]] · [[@zengTargetingCancerspecificMutations2026]] · [[@adelCuffedCRISPRGuide]] · [[@calvertStructuresTRNAboundCRISPRCas13]] · [[@kelloggProgrammableDNAIntegration]]

> [!abstract] 专题定位与知识版图
> 本专题收录的 **16 篇 2025–2026 年顶刊及前沿预印本**系统勾勒了现代 CRISPR 基因组工程从“单一双链断裂（DSB）敲除工具”向**“无 DSB 千碱基写入 + 原子级构象门控 + RNA 触发细胞清除 + 多维时空/内源信号开关”**全面跃迁的技术版图。全专题围绕四大核心方向展开：**先导编辑增强与无 DSB 大片段精准整合**（6 篇）、**Cas12 家族催化门控与驯化型 RNA 引导转录**（4 篇）、**RNA 触发附属切割与 HEPN 催化机制**（3 篇），以及**临床小分子/聚焦超声/内源 miRNA 门控开关**（3 篇）。

## 1. 四大技术集群与 16 篇文献横向对比总表

| 编号 | 文献精读笔记 | 所属集群与核心平台 | 核心架构与尺寸特征 | 关键量化性能与安全指标 | 核心机制 / 工程突破 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **01** | [[01_Duan2026_PE-STAR先导编辑与SOS_RecJ修复增强_精读笔记\|Duan et al. (2026) NAR]] | **先导编辑增强**（PE-STAR） | 三重 3' 外切酶敲除 + RecJ + SOS-LexA-MAD7-CcdB | 大肠杆菌效率 80%–90%（最高 16 倍）；46 bp 插删；联用 Bxb1 整合 8.0 kb | 保护编辑链 + 切除竞争链 + 负筛选未编辑细胞三维协同 |
| **08** | [[08_Sakai2026_定向进化小RNA稳定基序增强先导编辑_精读笔记\|Sakai et al. (2026) Nat Biotechnol]] | **先导编辑增强**（PE-PRISM） | 27–37 nt 第二代 3' 假结基序（`tevo2.0`/`eHAV`/`eSBRMV1-A`） | >90% ClinVar 位点超越 `tevopreQ1`；小鼠脑 eVLP 2.6×、肝 LNP 2.1–4.6× | 人类细胞自靶向慢病毒池化定向进化 2,858 个 RNA 稳定基序 |
| **02** | [[02_Gao2026_无DSB高效精准可编程DNA敲入_精读笔记\|Gao et al. (2026) Nature]] | **无 DSB 大片段写入**（CRISPR KNIT） | nCas9(D10A)–mSA（KE1）或 24×SunTag–scFv–mSA（KE2） | 0.7–10.5 kb 敲入最高 89.1%；Indel 降 215 倍至 0.46%；CAR-T *TRAC* 40.6% | 生物素化 dsDNA 供体高浓度锚定单切口激活邻近增强单切口 HDR |
| **04** | [[04_Jung2026_供体导向退火精准整合大片段DNA_精读笔记\|Jung et al. (2026) Nat Biotechnol]] | **无 DSB 大片段写入**（Prime Assembly） | PE7 同步在靶点与供体合成互补 3'-flap（SF/SFn/DF-PA） | 2.9 kb 替换达 57.8%（精准率 93.7%，脱靶 <0.06%）；支持 1 Mb 敲除替换 | 供体导向 3'-flap 互补退火驱动 RAD51 依赖性类 SDSA 精准整合 |
| **16** | [[16_Kellogg_计算蛋白设计构建自然界全新可编程DNA整合工具_精读笔记\|Wallace & Kellogg (2026) bioRxiv]] | **无 DSB 大片段写入**（NovoCAST） | `dCas9_r2` + 从头设计桥接蛋白 `NovoQ_r3` + `TnsC` + `TnsAB_d5` | 细菌活性增 ~500 倍，99.96% 单向插入；人源细胞 ~2.1 kb 整合 1.4%–5.0% | 计算蛋白设计（1.13 Å RMSD）取代 5 亚基 Cascade 打造全新 4 蛋白 CAST |
| **05** | [[05_Lampe2026_靶向基因插入的可编程酶体系综述_精读笔记\|Lampe & Sternberg (2026) Nat Rev Genet]] | **大片段写入综述** | 横向评述转座酶 / SSR / Bridge RNA / R2 / CAST 五大体系 | 系统界定 ~100 bp PE 上限与 kb 级超级外显子写入的脱靶-递送权衡 | 构建按可编程性递增的靶向基因插入技术选型框架 |
| **07** | [[07_Saha2026_CRISPR-Cas12a分子机制与生物技术应用_精读笔记\|Saha & Palermo (2026) Nat Rev MCB]] | **Cas12 催化门控综述** | V-A 型 Cas12a 单 RuvC 活性中心双叶架构 | 系统整合单分子、Cryo-EM 与多微秒 MD 动力学及诊断/多重编辑应用 | 阐明 REC2 延迟停靠校对与 RuvC 盖环相变顺序切割机制 |
| **11** | [[11_VillegasWarren2026_Cas12a核酸酶域Lid区变异与功能分化_精读笔记\|Villegas Warren (2026) NAR]] | **Cas12a 切口酶工程**（LbCas12a–Lid2） | 12 aa α-螺旋 Lid 替换为 4 aa 柔性环 `YCSS`（PDB `9WNE`） | 2.54 Å Cryo-EM；高特异性 PAM 下游 14 nt 单链 NTS 切割、阻断 TS 切割 | Lid–REC2–TNB 变构解耦（W355 外移 3.4 Å），奠定 Cas12a PE 底盘 |
| **03** | [[03_Hoffmann2026_驯化Cas12f同源体驱动RNA引导转录_精读笔记\|Hoffmann & Sternberg (2026) Nature]] | **驯化型 RNA 引导转录**（*Fta* dCas12f） | 失活 dCas12f + 共演化 ECF σE（携带独特 CTD） | 仅需 `5′-G` TAM + 14 nt 配对；TAM 下游 46 bp 从头起始，激活 ~140 倍 | 发现自然界原生“类 CRISPRa”体系，无需内源启动子基序 |
| **12** | [[12_Xiao2026_dCas12f-sigmaE-RNAP复合物RNA引导转录结构基础_精读笔记\|Xiao, Sternberg & Chang (2026) Nature]] | **驯化型 RNA 引导转录结构**（5 态 Cryo-EM） | dCas12f–gRNA–σE–RNAP 超分子全酶（最高 2.88 Å） | 解析 5 套 PDB（`9N9C`–`9N9Q`）；7 bp 盖环检查点 + 16 bp 桥连 DNA | 揭示 `LidLoop→LidHelical` 开关与三点物理锚定重构启动子识别 |
| **09** | [[09_Scholz2026_Cas12a2介导RNA触发细胞杀伤_精读笔记\|Scholz, Beisel & Liu (2026) Nature]] | **RNA 触发细胞清除**（Ge/SuCas12a2） | V-A2 型核酸酶，识别富 A PFS 靶 RNA 变构激活 | 真核反式 dsDNA 粉碎；PE/Indel 富集高达 4.3×；清除 HPV 与 *KRAS* G12C | 建立基于转录组身份的可编程真核反向筛选与耐药逆转平台 |
| **13** | [[13_Zeng2026_RNA触发染色质碎裂靶向肿瘤特异性突变_精读笔记\|Zeng & Doudna (2026) Nature]] | **RNA 触发肿瘤清除**（SuCas12a2 + SORT-LNP） | 核定位 SuCas12a2 mRNA + gRNA（假尿苷修饰） | 优先切割核小体连接区诱发有丝分裂灾难；显著抑制 *c-MYC* 肝癌与 *TP53* R248Q 肺癌 | 绕开“不可成药突变蛋白修复”，以突变 RNA 触发选择性染色质碎裂 |
| **15** | [[15_Calvert_tRNA结合CRISPR-Cas13揭示HEPN通用机制_精读笔记\|Calvert & Knott (2025) bioRxiv]] | **Cas13 / HEPN 催化机制**（LbuCas13a） | 6 套 2.3–3.1 Å tRNA 反密码子环结合态 Cryo-EM | 阐明 Cas13 细胞毒性源自内源 tRNA 切割；`N1055D` U→C 重编程，`+C` 提速 4.5× | 确立跨界通用 HEPN 形状捕获 + 碱基翻转 2',3'-cP 转酯化机制 |
| **06** | [[06_Mendel2026_临床小分子RNA剪接可调基因控制_精读笔记\|Mendel & Schukur (2026) Nat Commun]] | **小分子剪接开关**（RisdiON） | 636–641 bp 人源 *SMN2* 剪接元件 + Split-ATG（零标签） | FDA 获批口服药利司扑兰调控；~1,000 倍动态范围；单 AAV9（4.2 kb）可逆控释 | 彻底摒弃免疫原性外源反式激活蛋白，实现药理级线性滴定控制 |
| **10** | [[10_Song2026_光控开关Cas12f体内无创基因编辑调控_精读笔记\|Song, Hong & Lin (2026) Cell]] | **深层无创声光控编辑**（psCas12f + FUS） | N 端融合 `pdDronpa2` 的 779 aa 单链光控 Cas12f（~2.3 kb） | 单 AAV 共递送；1.5 MHz 聚焦超声激发 MLNT 声致发光实现颅下脑区与肝脏 *TTR* 编辑 | 无光纤植入、无需紫外活体再充能的深层组织时空精准编辑 |
| **14** | [[14_Adel_袖口式向导RNA介导miRNA活性依赖性编辑_精读笔记\|Adel, Nureki & Yachie (2026) bioRxiv]] | **内源信号门控开关**（cgRNA V3） | ~164 nt 环状置换拓扑向导 RNA（PDB `24LS`/`24LT`） | 3.08 Å Cryo-EM 揭示三阶抑制；覆盖 1,871 条 miRNA 文库并实现 *Nanog*/*Acta2* DNA 记忆 | 胞质 miRNA/AGO2 切割解封环状张力，将细胞状态转化为永久 DNA 突变 |

## 2. 认知演化链条与四大集群关系图谱

```mermaid
flowchart TB
    Root["现代 CRISPR 工具四大核心瓶颈<br/>(写入上限 / 单活性中心门控 / 真核毒性 / 组成型失控)"] --> C1["集群一：先导编辑与无 DSB 大片段写入"]
    Root --> C2["集群二：Cas12 构象门控与驯化转录"]
    Root --> C3["集群三：RNA 触发附属切割与 HEPN 机制"]
    Root --> C4["集群四：多维时空与内源信号开关"]

    C1 --> C1a["短片段提效：01 PE-STAR / 08 PE-PRISM 假结"]
    C1 --> C1b["千碱基无 DSB 写入：02 KNIT / 04 Prime Assembly / 16 NovoCAST / 05 综述"]

    C2 --> C2a["单 RuvC 门控：07 Cas12a 综述 / 11 Lid2 纯 NTS 切口酶"]
    C2 --> C2b["天然 CRISPRa：03 dCas12f-σE 功能 / 12 五态 Cryo-EM 结构"]

    C3 --> C3a["Cas12a2 细胞清除：09 编辑富集与 KRAS / 13 SORT-LNP 靶向 TP53"]
    C3 --> C3b["Cas13 毒理与重编程：15 tRNA-HEPN 通用机制"]

    C4 --> C4a["外源无创调控：06 利司扑兰 RisdiON / 10 声光控 psCas12f"]
    C4 --> C4b["内源状态感知：14 袖口式 cgRNA 响应 miRNA"]
```

本专题 16 篇文献呈现出四条清晰的工程演进主线：
1. **写入尺度由“数十碱基”向“千碱基乃至兆碱基无 DSB 重写”全面突破**：[[01_Duan2026_PE-STAR先导编辑与SOS_RecJ修复增强_精读笔记|Duan2026]] 与 [[08_Sakai2026_定向进化小RNA稳定基序增强先导编辑_精读笔记|Sakai2026]] 分别从 DNA 修复通路与 3' 假结抗降解端补齐经典 PE 短板；[[02_Gao2026_无DSB高效精准可编程DNA敲入_精读笔记|Gao2026（KNIT）]]、[[04_Jung2026_供体导向退火精准整合大片段DNA_精读笔记|Jung2026（PA）]] 与 [[16_Kellogg_计算蛋白设计构建自然界全新可编程DNA整合工具_精读笔记|Kellogg2026（NovoCAST）]] 则分别以单切口邻近 HDR、双 3'-flap 供体导向退火及从头计算设计的 4 蛋白 CAST 引擎，在不引入暴露 DSB 的前提下跨入 2–10.5 kb 乃至 1 Mb 替换区间（[[05_Lampe2026_靶向基因插入的可编程酶体系综述_精读笔记|Lampe2026]] 给出了完整横向坐标）。
2. **Cas12 单活性中心门控与“去启动子”原生转录激活的原子级解密**：[[07_Saha2026_CRISPR-Cas12a分子机制与生物技术应用_精读笔记|Saha2026]] 与 [[11_VillegasWarren2026_Cas12a核酸酶域Lid区变异与功能分化_精读笔记|VillegasWarren2026]] 证明 RuvC Lid 区不仅是物理盖子，更是偶联 REC2 与 TS 夹持态的变构核心，截短重塑为 4 aa `YCSS` 即可获得纯 NTS 切口酶；[[03_Hoffmann2026_驯化Cas12f同源体驱动RNA引导转录_精读笔记|Hoffmann2026]] 与 [[12_Xiao2026_dCas12f-sigmaE-RNAP复合物RNA引导转录结构基础_精读笔记|Xiao2026]] 姊妹篇则揭示自然界如何利用失活 dCas12f 借由 Lid 构象开关与 ECF σE 实现完全不依赖 `-35`/`-10` 盒的 RNA 引导从头转录。
3. **从“规避附属切割”到“武器化反式切割”并破解其底层毒理**：[[09_Scholz2026_Cas12a2介导RNA触发细胞杀伤_精读笔记|Scholz2026]] 与 [[13_Zeng2026_RNA触发染色质碎裂靶向肿瘤特异性突变_精读笔记|Zeng2026]] 背靠背将 Cas12a2 的 RNA 触发反式 dsDNase 活性转化为靶向不可成药突变（*KRAS* G12C、*TP53* R248Q）与富集精准编辑细胞的利器；[[15_Calvert_tRNA结合CRISPR-Cas13揭示HEPN通用机制_精读笔记|Calvert2025]] 则通过 6 套 tRNA 结合态结构首次锁定 Cas13 真核毒性的核心元凶（内源 tRNA 反密码子环切割），给出理性解耦与底物重编程路线。
4. **基因编辑控制从“永久常开”升级为“临床口服滴定、深层声光无创与内源 miRNA 门控”**：[[06_Mendel2026_临床小分子RNA剪接可调基因控制_精读笔记|Mendel2026（RisdiON）]] 用临床口服药利司扑兰驱动零标签 Split-ATG 剪接；[[10_Song2026_光控开关Cas12f体内无创基因编辑调控_精读笔记|Song2026（psCas12f）]] 以聚焦超声激发声致发光纳米颗粒穿透完整颅骨；[[14_Adel_袖口式向导RNA介导miRNA活性依赖性编辑_精读笔记|Adel2026（cgRNA）]] 则将开关直接编码于 164 nt 向导 RNA 的环状机械张力中，实现细胞谱系特异性编辑与永久 DNA 事件记录。

## 3. 四组核心易混概念辨析

> [!warning] 科研与阅读高频易混点对比
> 1. **CRISPR KNIT（02）vs Prime Assembly（04）vs NovoCAST（16）的无 DSB 大片段写入机制差异**：**KNIT** 不依赖外源酶，依靠 nCas9 单切口 + mSA/SunTag 高密度锚定生物素化 dsDNA 供体激发内源单切口 HDR；**Prime Assembly** 依赖 PE7 在靶点与供体同步逆转录合成互补 3'-flap，借核酸退火触发 RAD51 依赖性类 SDSA 替换（可同步切除 Mb 级序列）；**NovoCAST** 则完全不依赖宿主同源修复，利用从头设计的 NovoQ 将 dCas9 偶联至细菌 Tn7 样转座引擎（TnsC + TnsAB），以催化转座完成单向 DNA 插入。
> 2. **Cas12a2 染色质碎裂（09、13）vs Cas13a 反式 RNA 切割（15）的真核杀伤差异**：**Cas13a** 仅切割单链 RNA（尤其是内源 tRNA 反密码子环），在真核细胞中主要诱发核糖体停滞与翻译应激，难以稳定彻底清除肿瘤细胞；而 **Cas12a2** 在结合靶标 RNA 后变构激活的是广谱反式 **dsDNase** 活性，直接在核内密集切断核小体连接区 DNA，瞬间压垮 NHEJ/HDR 修复系统并触发不可逆凋亡与有丝分裂灾难。
> 3. **驯化型 dCas12f–σE–RNAP（03、12）vs 人工 CRISPRa 融合体**：传统人工 CRISPRa 需将 dCas9 共价融合外源转录激活域（如 VPR）并仍依赖内源核心启动子定位转录起始位点；而天然 *Fta* dCas12f 通过非共价三点锚定（16 bp 桥连 DNA + σE CTD + RNAP ω 酸性插入区）直接招募全酶，在完全缺乏 `-35`/`-10` 基序的沉默区于 TAM 下游精确 **46 bp** 处从头启动转录。
> 4. **RisdiON 剪接开关（06）vs cgRNA 袖口开关（14）的调控层级差异**：**RisdiON** 作用在编码基因的 **pre-mRNA 剪接层级**，由外源口服小分子（利司扑兰）控制 Split-ATG 拼接，呈高度可逆、线性剂量滴定特征；**cgRNA** 则作用在 **CRISPR 向导 RNA 拓扑构象层级**，由内源细胞特异性 miRNA 经 AGO2 不可逆切割解封环状张力，适合细胞类型门控与分子事件永久 DNA 记忆。

## 4. 推荐阅读路径

- **路径 A｜无 DSB 大片段写入与先导编辑工程师**：[[05_Lampe2026_靶向基因插入的可编程酶体系综述_精读笔记|05 Lampe2026 综述]] → [[08_Sakai2026_定向进化小RNA稳定基序增强先导编辑_精读笔记|08 Sakai2026]] → [[02_Gao2026_无DSB高效精准可编程DNA敲入_精读笔记|02 Gao2026（KNIT）]] → [[04_Jung2026_供体导向退火精准整合大片段DNA_精读笔记|04 Jung2026（PA）]] → [[16_Kellogg_计算蛋白设计构建自然界全新可编程DNA整合工具_精读笔记|16 Kellogg2026（NovoCAST）]] → [[01_Duan2026_PE-STAR先导编辑与SOS_RecJ修复增强_精读笔记|01 Duan2026]]。
- **路径 B｜结构生物学与 V/VI 型 CRISPR 门控研究者**：[[07_Saha2026_CRISPR-Cas12a分子机制与生物技术应用_精读笔记|07 Saha2026 综述]] → [[11_VillegasWarren2026_Cas12a核酸酶域Lid区变异与功能分化_精读笔记|11 VillegasWarren2026]] → [[03_Hoffmann2026_驯化Cas12f同源体驱动RNA引导转录_精读笔记|03 Hoffmann2026]] → [[12_Xiao2026_dCas12f-sigmaE-RNAP复合物RNA引导转录结构基础_精读笔记|12 Xiao2026]] → [[15_Calvert_tRNA结合CRISPR-Cas13揭示HEPN通用机制_精读笔记|15 Calvert2025]]。
- **路径 C｜肿瘤靶向治疗与体内精准可控递送研究者**：[[09_Scholz2026_Cas12a2介导RNA触发细胞杀伤_精读笔记|09 Scholz2026]] → [[13_Zeng2026_RNA触发染色质碎裂靶向肿瘤特异性突变_精读笔记|13 Zeng2026]] → [[06_Mendel2026_临床小分子RNA剪接可调基因控制_精读笔记|06 Mendel2026（RisdiON）]] → [[10_Song2026_光控开关Cas12f体内无创基因编辑调控_精读笔记|10 Song2026（psCas12f）]] → [[14_Adel_袖口式向导RNA介导miRNA活性依赖性编辑_精读笔记|14 Adel2026（cgRNA）]]。

