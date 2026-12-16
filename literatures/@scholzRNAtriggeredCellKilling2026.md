---
title: RNA-triggered cell killing with CRISPR–Cas12a2
tags:
- Literature/GeneEditing
- gene-editing/cas12a2
- gene-editing/rna-triggered-killing
- gene-editing/counterselection
- gene-editing/prime-editing-enrichment
- gene-editing/kras-g12c
- literature/nature-2026
authors:
- Paul Scholz
- Jared Thompson
- Kadin T. Crosby
- Torsten Fauth
- Nathan M. Krah
- Grant Schlauderaff
- Robin Back
- Zachary A. Berkheimer
- Alivia Jolley
- Dirk Sombroek
- Rebekka Medert
- Christian Zurek
- Oleg Dmytrenko
- Emily Wilson
- Friso T. Schut
- Jared Rutter
- Xiaoyang Zhang
- Michael Krohn
- Ryan N. Jackson
- Chase L. Beisel
- Yang Liu
journal: Nature
year: 2026
published: '2026-07-02'
doi: 10.1038/s41586-026-10466-y
status: 精读完成
related: []
collections:
- 基因编辑/3. CRISPR 编辑拓展与先导编辑
citekey: scholzRNAtriggeredCellKilling2026
zotero-key: XS5FUPN9
zotero_uri: zotero://select/library/items/XS5FUPN9
---

# RNA-triggered cell killing with CRISPR–Cas12a2

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/XS5FUPN9)
> - **PDF 附件**：[Scholz 等 - 2026 - RNA-triggered cell killing with CRISPR–Cas12a2.pdf](file:///C:/Users/yang/Zotero/storage/TYFY7CVI/Scholz%20%E7%AD%89%20-%202026%20-%20RNA-triggered%20cell%20killing%20with%20CRISPR%E2%80%93Cas12a2.pdf)
> - **Citekey**：`@scholzRNAtriggeredCellKilling2026`

---

> [!abstract] 文献核心导读与范式突破
> 在原核生物中，CRISPR 核酸酶（如 Cas9、Cas12a、Cas13a）早已被广泛用于基于序列特异性的[[反向筛选|Counterselection]]与靶向抗菌；但在真核细胞中，高度发达的[[非同源末端连接|NHEJ]]与[[同源定向修复|HDR]]系统能迅速修复 Cas9/Cas12a 引入的局部双链断裂（DSB），而 Cas13 家族的反式 RNA 切割在真核细胞中通常难以稳定诱导强效细胞死亡，导致“基于转录组身份的可编程真核细胞清除”长期受限。
>
> Scholz 等人（2026, *Nature*）首次在酿酒酵母、多种人源肿瘤细胞系及患者来源异种移植瘤（PDX）小鼠模型中系统证实：**V 型 CRISPR 核酸酶 [[Cas12a2 核酸酶|CRISPR–Cas12a2]]（以宏基因组来源的 GeCas12a2 与 *Sulfuricurvum* 来源的 SuCas12a2 为代表）可在特异性识别携带 3' 端富腺嘌呤[[原间隔序列侧翼序列|PFS]]的目标转录本后，通过变构激活释放无差别反式[[双链 DNA 切割酶|dsDNase]]活性，在真核细胞核内引发全基因组范围的“双链 DNA 粉碎（DNA shredding）”**，彻底压垮真核 DNA 修复机制并诱导以[[细胞凋亡|Apoptosis]]为主、伴随有丝分裂灾难与炎症死亡信号的可编程细胞清除。该平台无需靶向高重复基因组位点，兼具单碱基分辨率与零检测脱靶激活特征，成功实现了**高危型 HPV 病毒感染细胞清除（体内外）、基因编辑（Cas12a Indel 与先导编辑 PEmax5b）细胞富集（最高 4.3 倍）以及致癌点突变 *KRAS* G12C 细胞选择性杀伤与 Sotorasib 耐药逆转**。

## 1. 研究背景与核心科学问题

在生命科学基础研究、精准肿瘤治疗、生物制造及农业育种中，依据细胞的遗传变异或特定转录状态将其选择性清除是一项核心底层需求。现有的小分子抑制剂、毒素偶联物、单克隆抗体、溶瘤病毒及工程化免疫细胞主要依赖特定蛋白质靶点或存活信号通路，难以覆盖“不可成药”突变、非编码 RNA、剪接异构体或复杂转录特征。

> [!info] 传统 CRISPR 工具在真核细胞清除中的三大瓶颈
> 1. **DNA 切割型核酸酶（Cas9 / Cas12a）的修复逃逸**：在真核细胞中，单一位点 DSB 会被 NHEJ 或 HDR 高效修复，不仅无法有效致死，反而会通过插入/缺失（Indel）或同源重组破坏靶位点产生耐受逃逸；仅当靶向基因组高拷贝重复序列时才能诱导细胞死亡，且完全无法感知基因表达状态（转录水平）。
> 2. **RNA 切割型核酸酶（Cas13a / Cas13d）的杀伤乏力**：激活后的 Cas13 在真核细胞内通常仅表现为靶标转录本降解，其反式（collateral）RNA 切割往往不足以驱动稳健的细胞休眠或死亡（例如本研究中 LbuCas13a 靶向 GFP 仅实现 37% 细胞清除）。
> 3. **多亚基蛋白酶系统（Type III-E CRISPR-associated protease）与 ADAR RNA 传感器的工程局限**：前者由多亚基复合物构成，体内递送负载受限；后者（如基于 ADAR 消除终止密码子诱导毒素表达的系统）存在无靶标时的本底渗漏、难以区分单核苷酸多态性（SNP）以及脱靶 RNA 编辑风险。

2023 年，Dmytrenko 等人与 Bravo 等人（*Nature* 613, 582–594）报道了一类全新的 V 型单效应蛋白 CRISPR–Cas12a2，其在细菌中通过识别互补 RNA 触发无差别 dsDNA、ssDNA 与 ssRNA 降解，诱导细菌 SOS 反应与流产感染（Abortive Infection）。本研究直面核心科学问题：**Cas12a2 的 RNA 触发反式 dsDNA 粉碎活性能否在具有强大染色质保护与 DSB 修复能力的真核细胞中生效？其杀伤机制、特异性边界及实际工程应用场景如何？**

## 2. 核心工程参数速查表

> [!info] 工程参数与实验验证全览（严格提取自正文、Methods 与 Extended Data）

| 参数维度 | 核心指标 / 工程规格 | 来源与备注 |
| :--- | :--- | :--- |
| **核心效应蛋白架构** | **GeCas12a2**：宏基因组来源，**1,230 aa**；**SuCas12a2**：*Sulfuricurvum* sp. PC08-66 来源，**1,233 aa**（Cryo-EM 结构 PDB: `8D4A`）；两者氨基酸序列一致性 **89%** | 正文 p.2；Extended Data Fig. 1 |
| **核定位与标签工程** | 真核应用采用 **NLS 融合型**（GeCas12a2-NLS，含 FLAG 标签用于纯化与免疫荧光检测；SuCas12a2 稳定表达株融合**双 NLS**，但无 NLS 的 SuCas12a2 RNP 电转亦具杀伤活性） | 正文 p.3, p.7；Methods；Supplementary Fig. 4, 12 |
| **催化失活对照突变** | **Ge(d)Cas12a2**：RuvC 催化失活突变体（具体突变位点编号：**原文未报告**；[背景补充] 参考 Dmytrenko et al. 2023，SuCas12a2 典型 RuvC 失活突变为 D848A/E1063A/D1213A 等保守酸性残基突变） | 正文 p.3；Fig. 1c；Supplementary Fig. 3 |
| **引导 RNA（gRNA）结构** | **5' 端直接重复发夹（19 nt）**：`5'-AAUUUCUACUGUUGUAGAU-3'`；**3' 端间隔区（Spacer）**：常规实验用 **21 nt** 截短型（与 24 nt 活性相当），*KRAS* G12C 单碱基区分实验用 **24 nt** | 正文 p.3, p.7；Extended Data Fig. 3d, 5a |
| **靶标 RNA 识别约束（PFS）** | 位于靶标 RNA **3' 端紧邻原间隔序列下游**的 5 nt 富腺嘌呤基序：**`5'-BARAN-3'`**（`B`=C/G/U 排斥 A，`R`=A/G 偏好 A，`N`=任意碱基；+2/+3/+4 位强富集 A） | 正文 p.2；Extended Data Fig. 2b, 3a |
| **体外附属切割底物谱** | 仅由 **Target RNA** 激活（Target ssDNA / dsDNA 均不能激活）；激活后无差别反式切割 **dsDNA、ssDNA 与 ssRNA**（体外验证条件：50–250 nM RNP，1× 或 0.1× NEB 3.1 缓冲液；脱靶验证降至生理 **1 mM Mg²⁺**） | Extended Data Fig. 2c, 5b；Methods |
| **错配敏感度与单碱基分辨率** | **全长 21 nt 连续双碱基错配**（1–2 至 19–20 位，10 组）：100% 丧失细胞杀伤活性；**单碱基错配**（HPV18 E6）：PFS 近端及中央区（**1、3、5、12 位**）完全丧失杀伤，仅 PFS 远端（**17 位**）保留部分活性（~67% 清除） | Fig. 3g–h；Extended Data Fig. 6 |
| **代表性细胞清除定量数据** | • 酵母 *ADE2* 靶向：转化子减少 **134 倍**（无论有无修复模板，无 HDR 逃逸）<br>• HeLa-GFP（靶向 GFP）：SRB 总蛋白减少 **86%**（同期 LbuCas13a 仅 **37%**）<br>• HeLa-GFP（靶向 HPV18 E6/E7）：均减少 **94%**（未感染 HEK293-GFP 零显著杀伤）<br>• HeLa-GFP/RFP 共培养：GFP 细胞减少 **93%**，邻近 RFP 细胞无旁观者损伤<br>• U2OS 过表达模型：*KRAS* G12C 清除 **62%**，WT *KRAS* 清除 **0%**（NS）<br>• 杂合 *KRAS* G12C NCI-H23 肺癌株：单用清除 **50%**，联用 5 μM Sotorasib 协同清除 **>85%**；Sotorasib 耐药株单用仍清除 **51%** | Fig. 1c, 1f–g, 4c, 4f, 5e, 5g, 5i–j |
| **DNA 损伤与死亡动力学** | • **24 h**：53BP1 损伤灶中位数升高 **≥5.2 倍**（媲美 1 μM 顺铂/依托泊苷）<br>• **48 h**：G1 期比例下降 **2.5 倍**，出现 Sub-G1 与 **>4N** 异常倍体；Annexin V⁺ 与 Caspase-3/7⁺ 均达 **~40%**；DAPI 单独阳性（坏死特征）**~20%**；差异表达基因 **>800 个**，显著富集凋亡、TNF/NF-κB 及类 Nigericin 炎症通路 | Fig. 2b–h；Supplementary Fig. 7–8 |
| **正常细胞安全性与脱靶评估** | 无靶标 HeLa 细胞中：SRB 存活率无下降、53BP1 损伤灶无升高、GUIDE-seq 改造的 **dsODN-qPCR 断裂整合倍数为 1×（无升高）**、RNA-seq 差异表达基因为 **0**；全基因组/cDNA 检索 2–4 错配候选脱靶 RNA 仅 1 个低表达转录本（1–2.5 FPKM）在体外呈微弱激活 | Fig. 3a–f, 3i；Fig. 5f |
| **基因编辑富集效率** | • **FnCas12a Indel（GFP 位点）**：富集 **3.1 倍**（11% 提升至 ~35%，显著富集大片段缺失）<br>• **PEmax5/5b 先导编辑（内源 GAPDH）**：单碱基编辑富集 **1.7–3.2 倍**，双碱基编辑富集 **4.3 倍** | Fig. 4g–i；Extended Data Fig. 8 |
| **递送体系与给药参数** | • **酵母**：LiAc/PEG 质粒共转化（1 μg 表达质粒 + 500 ng HDR 模板）<br>• **哺乳动物体外 RNP**：Neon / NEPA21 电转（1×10⁵ 细胞用 **50 pmol** 1:1 预组装 RNP；5×10⁵–1×10⁶ 细胞用 **250 pmol**）<br>• **体外 LNP**：Cytiva Ignite+ 制备，GeCas12a2 mRNA 与 gRNA 按 **60:40 (w/w)** 共包封，HEK293T 96 孔板每孔 40 ng × 2 次（间隔 6 h，含 1 μg/mL ApoE3）<br>• **体内 PDX 小鼠**：免疫缺陷 NOG 雌鼠（n=5/组），HPV16⁺ HNSCC 瘤体 ~150 mm³ 时**瘤内注射** LNP（Day 1 与 Day 7，每日 2 针间隔 6 h，每针 25 μL 含 **10 μg 总 RNA**） | Methods；Fig. 1i, 4d–e |
| **验证物种与细胞模型** | 酿酒酵母（S288c）；9 种人源细胞系（HeLa、HeLa-GFP、HeLa-RFP、HEK293T、HEK293-GFP、SK-MEL-30 黑色素瘤、COR-L23 肺癌、SCC-4 头颈鳞癌、PC3-GFP 前列腺癌、SiHa HPV16⁺ 宫颈癌、U2OS 骨肉瘤、NCI-H23 肺癌及 Sotorasib 耐药株）；HPV16⁺ HNSCC PDX 荷瘤 NOG 小鼠 | 正文 p.2–8；Methods |

## 3. 分子机制深度解析与工程架构

### 3.1 RNA 触发的变构激活与真核“全基因组 dsDNA 粉碎”

> [!tip] 机制直觉类比：配备“分子密钥锁”的核内碎纸机
> 传统的 Cas9/Cas12a 如同**精准手术剪**，它在基因组 DNA 上剪开一道固定切口，但真核细胞内常驻着极高效率的“外科缝合团队”（NHEJ 与 HDR），能迅速将这道切口缝合并顺手改写切口序列，使手术剪下次无法识别而导致细胞逃逸。相比之下，Cas12a2 是一台配备了**双因子分子密钥锁（互补 RNA 序列 + 3' 富腺嘌呤 PFS）的碎纸机**：在没有插入正确 RNA 密钥时，它的 RuvC 刀片槽完全闭合锁定，对周围基因组秋毫无犯；一旦在细胞内捕获哪怕低丰度的靶标 RNA 密钥，蛋白构象剧烈张开，暴露出无差别的 RuvC 催化口袋，将核内染色质 dsDNA 持续、随机地绞碎为成百上千处双链断裂。面对全基因组范围的“结构性坍塌”，细胞的 DNA 修复团队瞬间过载崩溃，只能被迫启动程序性自杀。

![c3p09_scholz2026_mech1](../attachments/Zotero/scholzRNAtriggeredCellKilling2026/c3p09_scholz2026_mech1.webp)

> [!tip] 原理插图导读
> 上图完整拆解了 CRISPR–Cas12a2 在真核细胞内执行可编程杀伤的三步级联反应：（1）休眠态 GeCas12a2-NLS:gRNA 复合物通过识别靶标 RNA 及 3' 端 `BARAN` PFS 发生变构激活，暴露 RuvC 催化位点；（2）激活态三元复合物在核内引发全基因组无差别 dsDNA 粉碎，诱导 53BP1 损伤灶激增 ≥5.2 倍，从根本上克服了 Cas9/FnCas12a 易被 NHEJ/HDR 修复逃逸、以及 LbuCas13a 仅切割 RNA 导致杀伤乏力（37%）的局限；（3）不可逆基因组崩解驱动 G1 期耗竭（下降 2.5 倍）与 >4N 有丝分裂灾难，最终经由细胞凋亡（~40%）及伴随坏死/炎症信号完成高效清除。

从结构与生化机制来看，GeCas12a2 与 SuCas12a2 共享 89% 序列一致性，进化树上共同聚为独立于 Cas12a 的 Cas12a2 分支（Extended Data Fig. 2a）。在体外变性尿素聚丙烯酰胺凝胶电泳（Urea-PAGE）附属切割实验中（Extended Data Fig. 2c），GeCas12a2 严格受 **Target RNA** 门控——目标 ssDNA 或 dsDNA 均无法将其激活；一旦被靶标 RNA 激活，其单一 RuvC 催化域同时释放对 **dsDNA、ssDNA 和 ssRNA** 的强效反式切割活性。其中，催化失活突变体 `Ge(d)Cas12a2` 在酵母与人源细胞中均完全丧失杀伤功能（Fig. 1c, Supplementary Fig. 3），证明细胞死亡严格依赖于 RuvC 核酸酶催化活性而非单纯的转录本结合占位效应。

值得注意的是，作者在研究中发现一个有趣的细胞生物学细节：**即便是不携带 NLS 的 SuCas12a2 RNP 电转入 HEK293-GFP 或 HeLa-GFP 细胞，依然能诱导显著的 53BP1 核内损伤灶与细胞凋亡**（Supplementary Fig. 4, 9）。这可能源于细胞分裂期核膜解体、蛋白被动入核或核质穿梭机制；但在低 RNP 浓度梯度下，融合相同 NLS 的 **GeCas12a2 的细胞清除效力显著优于 SuCas12a2**（Supplementary Fig. 6），因此 GeCas12a2 成为后续体内外工程验证的主力骨架。

```mermaid
flowchart TD
    A["休眠态 Cas12a2-NLS:gRNA RNP 复合物"] --> B{"是否结合互补靶标 RNA<br/>且 3' 端携带 BARAN PFS?"}
    B -- "否（无靶标或核心区存在错配）" --> C["RuvC 催化口袋保持闭合"]
    C --> D["零 dsDNA 断裂 / 零转录组扰动<br/>非靶标细胞正常增殖"]
    B -- "是（精确配对与 PFS 识别）" --> E["蛋白变构重排：RuvC 催化位点完全暴露"]
    E --> F["反式无差别粉碎染色质 dsDNA<br/>（伴随 ssDNA / ssRNA 附属降解）"]
    F --> G["全基因组海量 DSB 形成<br/>53BP1 损伤灶飙升 ≥5.2 倍（压垮 NHEJ/HDR）"]
    G --> H["细胞周期崩溃：G1 降 2.5 倍<br/>Sub-G1 与 >4N 异倍体激增（有丝分裂灾难）"]
    H --> I["主要途径：细胞凋亡<br/>Annexin V⁺ / Caspase-3/7⁺ 约 40%"]
    H --> J["伴随途径：坏死与炎症信号<br/>DAPI 单阳约 20%，TNF/NF-κB 与类 NLRP3 基因集富集"]
```

### 3.2 靶向 RNA 识别规则、PFS 门控与单碱基错配分辨率

> [!tip] 机制直觉类比：五齿防盗钥匙与“前 12 位零容忍”密码锁
> Cas12a2 对靶标 RNA 的识别并非简单的“碱基互补粘贴”，而是一套**两级串行安检系统**：第一级是 3' 端 5 位 PFS（`5'-BARAN-3'`），如同钥匙前端的 5 个特定齿槽，第 +1 位严格排斥腺嘌呤（A），而 +2、+3、+4 位强偏好腺嘌呤；第二级是间隔区 1–12 位的“种子与核心检验带”，只要在此区间出现任意 1 个碱基错配，构象激活的链式传导即被瞬间阻断（如同密码锁前 12 位错一位即拒绝开锁）。这种近乎苛刻的双重门控，赋予了 Cas12a2 在庞大的人类转录组中以单碱基精度区分致癌点突变（如 *KRAS* G12C 的 `G>U` 突变）的天然能力。

![c3p09_scholz2026_mech2](../attachments/Zotero/scholzRNAtriggeredCellKilling2026/c3p09_scholz2026_mech2.webp)

> [!tip] 原理插图导读
> 上图系统汇总了 Cas12a2 的 gRNA 设计规范与特异性门控特征：（1）目标转录本上游 21–24 nt 原间隔序列紧邻 3' 端 `5'-BARAN-3'` PFS，gRNA 由 5' 端固定 19 nt 发夹序列 `AAUUUCUACUGUUGUAGAU` 与 3' 端互补间隔区构成；（2）单碱基与连续双碱基错配扫描揭示 1–12 位为单碱基绝对敏感区，而全长任意位置双碱基错配均导致细胞杀伤归零；（3）针对 *KRAS* G12C 突变的三条 24 nt 候选 gRNA 分选实验直观展示了“突变位点相对位置”决定单碱基区分成败的核心工程法则。

根据 Extended Data Fig. 2b 与 Fig. 3，工程化设计一条高效的 Cas12a2 gRNA 遵循清晰的三步流程：
1. **锁定 3' 端 PFS**：在目标基因的编码链（对应转录出的 RNA `5'→3'` 序列）上搜索满足 `5'-BARAN-3'`（如 `CAAAG`、`CAAAA`、`CAAGAG` 等）的 5 nt 区域；
2. **截取反向互补间隔区**：取 PFS 紧邻上游（5' 侧）的 **21–24 nt** 序列，取其反向互补 RNA 序列作为 gRNA 的 3' 端靶向区（常规清除用 21 nt 即可，单碱基区分时可根据突变位点微调至 24 nt 并筛查最优移位）；
3. **拼接 5' 端直接重复发夹**：在间隔区 5' 端直接连接 19 nt 恒定发夹序列 `5'-AAUUUCUACUGUUGUAGAU-3'`，即构成完整可用的成熟 crRNA/gRNA。

## 4. 正文核心图表逐 Panel 深度拆解

### 4.1 Fig. 1：RNA 触发的 Cas12a2 在酵母与人源细胞中实现跨物种、多模态清除

![c3p09_scholz2026_fig1](../attachments/Zotero/scholzRNAtriggeredCellKilling2026/c3p09_scholz2026_fig1.webp)

- **Panel a（分子机制示意图）**：概括了 Cas12a2-NLS:gRNA 结合携带 3' PFS 的目标 RNA 后发生构象激活，进而反式切割双链 DNA 的核心反应循环。
- **Panel b–c（酿酒酵母 *ADE2* 反向筛选与修复逃逸对比）**：在 *S. cerevisiae* S288c 中共转化表达核酸酶/gRNA 的质粒与可破坏 *ADE2*（导致菌落呈红色色素累积）并破坏靶位点的 HDR 修复模板（RT）。结果显示：无论是否提供 RT，靶向 *ADE2* 转录本的 GeCas12a2 均使转化子数量锐减 **134 倍**，且**未观察到红色菌落比例上升**，彻底排除了通过局部 HDR 修复逃逸的可能；催化失活的 `Ge(d)Cas12a2` 对转化子无影响（NS）。作为对照，经典 DNA 切割酶 FnCas12a 在无 RT 时虽能清零菌落，但一旦提供 RT，转化子仅下降 **4 倍**，且 **90%** 的存活菌落呈现红色（成功发生 HDR 修复并逃逸杀伤）。这一对比一针见血地揭示了 Cas12a2 区别于所有 DNA 靶向 CRISPR 酶的底层优势。
- **Panel d–f（人源 HeLa-GFP 细胞电转清除）**：将 50 pmol 预组装的 GeCas12a2-NLS RNP（21 nt 截短型 gRNA）电转入稳转 HeLa-GFP 细胞。荧光与相差显微镜追踪（Panel e）显示，非靶向对照（`g-NT`，靶向人类基因组缺失的曲霉 *AspLigD* 转录本）细胞在 120 h 内长满汇合，而靶向 GFP 组细胞停止增殖并显著减少；第 5 天磺酰罗丹明 B（SRB）总蛋白定量（Panel f）证实细胞清除率达 **86%**。
- **Panel g（头对头对比 LbuCas13a）**：靶向 GFP 转录本同一区域（Extended Data Fig. 4c）时，尽管体外荧光报告实验确认 LbuCas13a 被充分激活，但其在 HeLa-GFP 细胞内仅造成 **37%** 的相对汇合度下降，而 GeCas12a2 造成约 **89%** 清除，优势悬殊。
- **Panel h（跨细胞系、跨丰度内源转录本广谱验证）**：在 4 种来源迥异的人源细胞系（HeLa-GFP 宫颈癌、SK-MEL-30 黑色素瘤、COR-L23 肺癌、SCC-4 头颈鳞癌）中靶向 6 个内源基因（*KRAS-PAN*、*EGFR*、*TP53*、*CD8A*、*MALAT1*、*GAPDH*）及 *GFP*。结果表明：清除效率与目标转录本表达量（FPKM）呈明显剂量依赖关系——高表达基因（10²–10⁴ FPKM）清除极为彻底，而**低表达转录本（约 10 FPKM 级别）仍能有效触发显著细胞杀伤**；未检测到表达的基因（0 FPKM，如非 T 细胞中的 *CD8A*）则完全不引起细胞减少，印证了严格的转录本门槛效应。此外，对依托泊苷耐药且倍增缓慢的 PC3 细胞同样有效（Supplementary Fig. 5）。
- **Panel i（LNP 共包封 mRNA + gRNA 非病毒递送）**：将 GeCas12a2 mRNA 与靶向 *GAPDH* 的 gRNA 按 60:40 质量比共包封于脂质纳米颗粒（LNP）中递送至 HEK293T 细胞，72 h 后相对汇合度下降约 **75%**，而非靶向 LNP 对照与 GFP mRNA LNP 相比无统计学毒性，为体内临床转化奠定了递送基础。

### 4.2 Fig. 2：Cas12a2 在核内诱导海量 dsDNA 断裂、细胞周期崩溃与凋亡/炎症死亡

![c3p09_scholz2026_fig2](../attachments/Zotero/scholzRNAtriggeredCellKilling2026/c3p09_scholz2026_fig2.webp)

- **Panel a（体外人基因组 DNA 粉碎验证）**：琼脂糖凝胶电泳显示，纯化的 HeLa-GFP 高分子量基因组 DNA（>10 kb）仅在同时存在 GeCas12a2、`g-GFP` 与 GFP 转录本时才被彻底降解为 1–10 kb 弥散拖尾条带（Shredded DNA）；缺失任一激活组分或替换为 `g-NT` 时，基因组 DNA 保持完整。
- **Panel b–c（共聚焦显微成像定量 53BP1 双链断裂损伤灶）**：电转 24 h 后，免疫荧光检测内源性 DSB 修复标志蛋白 53BP1。靶向 GFP 或 GAPDH 组核内布满密集洋红色 53BP1 斑点，每细胞中位损伤灶数较非靶向组和缓冲液组升高 **≥5.2 倍**（约 36–39 个/细胞 vs 对照 ~5–7 个/细胞），其损伤强度与经典化疗药 **1 μM 顺铂（Cisplatin）及 1 μM 依托泊苷（Etoposide）**处于同一量级，但具有化疗药完全不具备的“转录本门控选择性”。
- **Panel d–e（流式细胞术 DNA 含量与细胞周期分析）**：处理 48 h 后，靶向 GFP 组细胞出现典型的周期崩解——G1 期细胞比例锐减 **2.5 倍**（由 ~62% 降至 ~25%），同时代表凋亡碎片化的 **Sub-G1** 群与代表染色体分离失败、[[有丝分裂灾难|Mitotic Catastrophe]]的 **>4N 多倍体群**（飙升至 ~32%）急剧扩张。
- **Panel f–g（凋亡标志物定量）**：处理 48 h 后，Annexin V 表面磷脂酰丝氨酸外翻阳性率（Panel f）与活化的 Caspase-3/7 底物阳性率（Panel g）均跃升至 **~40%**（对照组仅 ~8–10%）；同期 DAPI 单独阳性比例约 **20%**（Supplementary Fig. 7），提示以凋亡为主导、并伴随一定比例坏死样膜破裂。
- **Panel h（RNA-seq 基因集富集分析 GSEA）**：将 Cas12a2（GFP vs NT）的转录组变化与经典 NLRP3 炎症小体/裂解性死亡诱导剂 **Nigericin**（vs Vehicle）进行二维 GSEA 相关性比对，发现两者在第一象限高度协同富集 **Apoptosis（凋亡）**、**Inflammatory response（炎症反应）**以及 **TNF signalling via NF-κB** 通路。作者在讨论中指出，这种伴随损伤相关分子模式（DAMPs）释放的炎症性死亡特征，在实体瘤治疗中可能类似溶瘤病毒，有助于激活局部抗肿瘤免疫应答以清除逃逸的邻近肿瘤细胞。

### 4.3 Fig. 3：人类细胞中极低脱靶激活与 Cas12a2 专属脱靶评估新范式

![c3p09_scholz2026_fig3](../attachments/Zotero/scholzRNAtriggeredCellKilling2026/c3p09_scholz2026_fig3.png)

- **Panel a–d（缺失靶标细胞中的四重安全性阴性验证）**：在天然不含 GFP 的野生型 HeLa 细胞中递送 `g-NT` 或 `g-GFP` RNP，结果证明：（1）SRB 总蛋白定量无细胞清除（Panel a）；（2）53BP1 核内损伤灶无增加（Panel b）；（3）借鉴 GUIDE-seq 原理共电转平末端双链寡脱氧核苷酸条形码（dsODN）并通过接头 qPCR 定量全基因组 DSB 捕获整合量（Panel c–d），靶向内源 GAPDH 组引发高达 **~72 倍** 的 dsODN 整合，而 `g-NT` 与 `g-GFP` 组整合倍数与缓冲液对照完全一致（~1 倍，NS）。
- **Panel e–f（全基因组/转录组同源脱靶预测与生理 Mg²⁺ 体外验证）**：使用 Cas-OFFinder（SpRY NNN PAM）与 NCBI RefSeq RNA BLAST（无 PFS 限制，最大保守策略）检索人类基因组与 cDNA，未发现 1 错配位点，仅检出 2 错配（NT 4 个、GFP 1 个）与 3 错配（NT 37 个、GFP 10 个）候选序列。将 2 错配及携带可能 PFS 的 3–4 错配候选转录本在**生理浓度 1 mM Mg²⁺** 下进行体外 dsDNA 切割检验，仅 `g-NT` 的 OT1 呈现微弱切割条带，且该转录本在 HeLa-GFP（1 FPKM）与 HEK293-GFP（2.5 FPKM）中极低表达，不足以在细胞内触发毒性。
- **Panel g–h（全长 21 nt 连续双碱基错配扫描）**：沿 GFP 靶标 21 nt 间隔区设计 10 组两两相邻双碱基错配（`g-MM 1–2` 至 `g-MM 19–20`），电转 HeLa-GFP 后**全部 10 组均彻底丧失细胞杀伤能力**（相对总蛋白 ~85–115%，与对照无差异），说明 Cas12a2 极难被含 ≥2 个错配的非靶标转录本意外激活。
- **Panel i（全转录组 RNA-seq 火山图）**：在 HeLa-GFP 细胞处理 48 h 后，`g-NT` 组与缓冲液对照相比**未检出任何显著差异表达基因（0 DEGs）**，而 `g-GFP` 阳性组诱导了 **>800 个基因** 的剧烈转录重塑。这强有力地证实休眠态 Cas12a2 在人源细胞中具备极高的生物惰性与安全性。

### 4.4 Fig. 4：选择性清除 HPV 感染细胞（体内外）与普适性基因编辑富集

![c3p09_scholz2026_fig4](../attachments/Zotero/scholzRNAtriggeredCellKilling2026/c3p09_scholz2026_fig4.png)

![c3p09_scholz2026_mech3](../attachments/Zotero/scholzRNAtriggeredCellKilling2026/c3p09_scholz2026_mech3.webp)

> [!tip] 原理插图导读
> 上图全景式整合了本研究验证的三大转化应用场景：（A）靶向整合态高危 HPV18/16 E6/E7 癌基因转录本，实现体外 94% 特异性清除与体内 LNP 瘤内给药显著抑瘤；（B）作为与编辑器类型无关的通用反向筛选模块，靶向未编辑转录本清除未编辑细胞，分别实现 FnCas12a Indel 3.1 倍富集与 PEmax5b 先导编辑最高 4.3 倍富集；（C）以单碱基精度选择性杀伤 *KRAS* G12C 肿瘤细胞，与 FDA 批准药物 Sotorasib 产生 >85% 协同清除，并在 Sotorasib 耐药株中保持 51% 高效杀伤。

- **Panel a–c（HPV18 阳性癌细胞的体外选择性清除）**：高危型 HPV18 整合入 HeLa 基因组后持续表达病毒癌蛋白 E6 与 E7 转录本（人类正常转录组缺失）。靶向 E6 或 E7 的 GeCas12a2 RNP 在 HPV18⁺ HeLa-GFP 细胞中均实现 **94%** 细胞清除，而在未感染病毒的 HEK293-GFP 细胞中无显著杀伤；作为阳性对照的 `g-GFP` 则同时清除两种细胞系。Extended Data Fig. 6 进一步在 E6 靶点证实，1、3、5、12 位单碱基错配即完全消除杀伤。
- **Panel d–e（HPV16⁺ 头颈鳞癌 PDX 小鼠体内 LNP 治疗）**：选取携带高危型 HPV16 的患者来源头颈鳞癌（HNSCC, HN11303）皮下移植至 NOG 免疫缺陷鼠。先在 SiHa（HPV16⁺）细胞验证 HPV16 E6 gRNA 的高度特异性（不杀伤 HPV18⁺ HeLa，Extended Data Fig. 7a–b）；待肿瘤生长至 ~150 mm³ 时，于第 1 天与第 7 天瘤内注射 LNP 共包封的 GeCas12a2 mRNA + HPV16 E6 gRNA（每日 2 次间隔 6 h，每次 10 μg 总 RNA）。结果显示给药组相对肿瘤体积增长受到显著抑制（第 18–29 天各时间点均具统计学显著性），且冰冻切片免疫组化证实给药 24 h 后瘤内高效表达 FLAG-GeCas12a2，72 h 后出现延迟性 Caspase-3 凋亡信号（Extended Data Fig. 7c–d），与体外凋亡动力学高度吻合。
- **Panel f（混合共培养验证零旁观者毒性）**：将过量 HeLa-GFP 与少量 HeLa-RFP 混合共培养后电转 `g-GFP` GeCas12a2 RNP。4 天后荧光显微成像与流式细胞术证实，HeLa-GFP 亚群被精准清除 **93%**，而同皿接触生长的 HeLa-RFP 细胞未受任何旁观者毒性（bystander toxicity）影响并正常增殖至汇合。
- **Panel g–h（FnCas12a 介导 Indel 编辑细胞的反向筛选富集）**：由于 Cas12a 与 Cas12a2 共享靶序列结构，作者先用 FnCas12a 在 GFP 基因引入约 **11%** 的初始 Indel，随后导入靶向同一未编辑位点的 GeCas12a2 RNP 清除未编辑细胞。7–12 天后 Sanger 测序 TIDE 分析显示，总 Indel 频率被富集 **3.1 倍**（升至 ~35%），且大片段缺失（更易彻底破坏 Cas12a2 结合）获得显著偏好性富集（Extended Data Fig. 8b–c）。
- **Panel i（先导编辑 PEmax5/5b 精确单/双碱基编辑的富集）**：利用基于 Cas9 的先导编辑器 `PEmax-P2A-hMLH1dn` 在内源性 *GAPDH* 基因引入低频单碱基（SE1、SE2）或双碱基（DE）精准替换，5 天后电转靶向未编辑 *GAPDH* 转录本的 GeCas12a2 RNP。长读长纳米孔测序证实，SE1 富集 **1.7 倍**、SE2 富集 **3.2 倍**，而破坏配对更彻底的双碱基编辑 DE 富集高达 **4.3 倍**（由 ~5% 跃升至 ~22%）。

### 4.5 Fig. 5：单碱基分辨率清除致癌点突变 *KRAS* G12C 细胞及逆转 Sotorasib 耐药

![c3p09_scholz2026_fig5](../attachments/Zotero/scholzRNAtriggeredCellKilling2026/c3p09_scholz2026_fig5.webp)

- **Panel a–b（*KRAS* G12C 单碱基特异性 gRNA 经验性筛选）**：*KRAS* G12C 仅由第 12 位密码子单个 `G>T`（RNA 水平 `G>U`）点突变驱动。作者在突变位点下游锁定 `CAAGAG` PFS，设计 3 条移位不同的 24 nt 候选 gRNA（`g-KRAS(1)`–`(3)`）进行体外基因组 DNA 粉碎测试。结果显示：`g-KRAS(1)` 激活过弱；`g-KRAS(3)` 虽强效切割 G12C 但对 WT 转录本亦有明显脱靶切割；唯独 **`g-KRAS(2)`** 完美实现“G12C 转录本彻底粉碎 DNA、WT 转录本零切割”的二元开关行为。
- **Panel c–f（等丰度过表达 U2OS 细胞系严格对照验证）**：U2OS 细胞内源 WT *KRAS* 转录本仅约 11 拷贝/细胞（Extended Data Fig. 9a–b）。作者构建了稳定过表达等量 WT *KRAS*-P2A-GFP 或 *KRAS* G12C-P2A-GFP 的两株细胞（RNA-FISH 积分荧光强度无差异，Panel c–d）。电转 `g-KRAS(2)` RNP 后，*KRAS* G12C 过表达细胞被选择性清除 **62%**，而**即便在高水平过表达 WT *KRAS* 的细胞中，仍未检测到任何细胞清除（Panel e）或 dsODN 断裂整合升高（Panel f）**。
- **Panel g–h（天然杂合突变肺癌细胞 NCI-H23 的精准杀伤）**：在天然携带单等位基因 *KRAS* G12C 突变的非小细胞肺癌细胞系 NCI-H23-GFP 中，单次电转 `g-KRAS(2)` RNP 诱导了显著的 53BP1 损伤灶增加（Panel h）和 **50%** 细胞清除（Panel g）。关键的是，RNA-FISH 检测存活细胞中的 *KRAS* 转录本丰度未发生显著下调（Extended Data Fig. 9c–d），表明细胞并未通过“下调致癌基因表达”逃逸，而主要受限于单次电转递送效率；在稳转双 NLS-SuCas12a2 的 NCI-H23 中连续多次转染 gRNA 可进一步放大杀伤比例（Supplementary Fig. 12）。
- **Panel i–j（与 Sotorasib 协同增效及克服获得性耐药）**：针对 *KRAS* G12C 的 FDA 批准共价小分子抑制剂 Sotorasib（5 μM）单药可清除 65% NCI-H23 细胞，但临床极易因 Wnt/β-catenin 通路重编程产生获得性耐药。将 GeCas12a2 与 Sotorasib 联用可将敏感株清除率协同推高至 **>85%**（Panel i）；更令人振奋的是，在经梯度加药（1→10 μM）驯化出的 Sotorasib 耐药株中，Sotorasib 药效大幅衰减（仅 ~35% 抑制），但 **GeCas12a2 依然维持 51% 的完整清除能力**（Panel j），因为耐药细胞尽管绕过了蛋白级信号依赖，却依然持续转录突变型 *KRAS* G12C mRNA。

## 5. 横向技术对比：Cas12a2 与现有可编程细胞清除平台

| 技术维度 | **CRISPR–Cas12a2 (GeCas12a2)** | **DNA 切割酶 (Cas9 / FnCas12a)** | **RNA 切割酶 (LbuCas13a / RfxCas13d)** | **Type III-E CRISPR 蛋白酶 (Cas7-11/Csx29)** | **ADAR RNA 传感器 (RADAR / CellREADR)** |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **触发信号** | 特异性靶标 RNA（含 3' `BARAN` PFS） | 基因组 DNA 序列（含 PAM） | 特异性靶标 RNA（部分需 PFS） | 特异性靶标 RNA | 特异性靶标 RNA（需形成双链底物） |
| **致死分子机制** | 变构激活反式 **dsDNA 粉碎** → 53BP1 过载 → 凋亡 + 炎症死亡 | 局部 DSB（易被 NHEJ/HDR 修复；需靶向高重复序列致死） | 反式 **ssRNA 降解**（真核细胞内常仅降解靶标，难致死） | 蛋白酶激活切割下游效应蛋白诱导细胞焦亡 | A-to-I 编辑消除终止密码子 → 翻译外源毒素蛋白 |
| **组分复杂度** | **单效应蛋白 (~1,230 aa) + 40–43 nt gRNA** | 单效应蛋白 + gRNA | 单效应蛋白 + gRNA | **多亚基大型复合物** + 效应底物 | 依赖内源/过表达 ADAR + 较长传感器 RNA |
| **真核清除效力** | **高（86–94% 体外；PDX 体内抑瘤）** | 低（单点易逃逸；酵母仅降 4 倍且 90% HDR） | 弱至中等（同位点仅 37%） | 中高（体内递送受限于多组分尺寸） | 中等（依赖毒素表达效率） |
| **无靶标本底渗漏** | **零检出**（0 DEGs, 1× dsODN 整合） | 存在 DNA 脱靶切割风险 | 存在低水平非特异性转录本扰动 | 原文未直接对比 | **存在无靶标时的本底渗漏翻译** |
| **单碱基分辨率** | **高**（1–12 位敏感，可区分 *KRAS* G12C vs WT） | 中高（依赖 PAM 邻近种子区） | 较弱（往往需额外引入合成错配） | 取决于 RNA 识别机制 | **较难直接区分单核苷酸多态性（SNP）** |
| **主要局限与瓶颈** | 依赖 3' 富腺嘌呤 `BARAN` PFS；受递送效率与低拷贝转录本阈值制约 | 无法感知转录状态；受 NHEJ/HDR 修复对抗 | 缺乏基因组级不可逆破坏力 | 多亚基体积庞大，LNP/AAV 递送困难 | 本底毒性、内源 ADAR 依赖及脱靶 RNA 编辑 |

## 6. 局限性、未解科学问题与工程转化展望

> [!warning] 客观审视当前系统的四大工程边界与安全考量
> 1. **PFS 序列约束限制靶点覆盖率**：当前 GeCas12a2/SuCas12a2 严格偏好靶标 RNA 3' 端富腺嘌呤 `5'-BARAN-3'` PFS。对于固定位置的体细胞点突变（如非富 A 区域的致癌突变），可能无法将突变精准落入 1–12 位单碱基高敏区。未来需通过结构导向蛋白工程或宏基因组挖掘获得**宽谱/无 PFS 限制（PFS-relaxed）**且更高活性的紧凑型 Cas12a2 变体。
> 2. **存活逃逸细胞的基因组稳定性隐患**：文中虽然证明 NCI-H23 存活细胞未下调 *KRAS* 转录本，但对于那些**接受了亚致死剂量激活态 Cas12a2 却侥幸存活的细胞**，其是否因部分 dsDNA 粉碎与不完美 NHEJ 修复而遗留大规模染色体易位、缺失或表观遗传畸变，本研究尚未开展单细胞全基因组测序（scWGS）追踪——这在临床抗肿瘤与基因编辑富集场景中是至关重要的安全红线。
> 3. **靶标转录本丰度与亚细胞定位阈值**：Fig. 1h 提示极低表达转录本（接近 0–1 FPKM）难以触发有效杀伤，且不同核/质定位的 RNA（如核滞留 lncRNA *MALAT1* vs 胞质高翻译 mRNA）激活核内 Cas12a2-NLS 的动力学差异仍有待定量解析。
> 4. **体内递送效率与免疫原性挑战**：本研究体内验证采用的是免疫缺陷 NOG 小鼠的**瘤内直接注射** LNP，尚未验证系统性静脉给药的肿瘤靶向富集效率，也尚未在免疫健全小鼠中评估细菌来源 Cas12a2 蛋白的适应性免疫原性以及 Cas12a2 诱导的炎症性细胞死亡（TNF/NF-κB 激活）与宿主抗肿瘤免疫的交互效应。

> [!example]- 拓展阅读：Cas12a2 未来五大前沿应用场景（基于原文 Discussion 提炼）
> 1. **难治性非编码区与融合/剪接靶标清除**：可针对肿瘤特有的异常剪接连接点（splice junctions）、环状 RNA（circRNA）、融合转录本（如 *BCR-ABL*）乃至化学修饰 RNA（如 A-to-I 编辑位点）设计自杀开关。
> 2. **通用型基因编辑与高通量 CRISPR 筛选富集**：不仅限于 Indel 与先导编辑，未来可拓展至碱基编辑（BE）及精准敲入筛选（注意在 HDR 富集时需控制竞争性 Indel 以防副产物同步逃逸）。
> 3. **基因驱动（Gene Drive）与性别选择**：将 Cas12a2 细胞杀伤与配子形成期或性染色体特异性转录本偶联，实现农业害虫或病媒生物的精准种群调控。
> 4. **细胞治疗产品的智能安全开关**：替代传统小分子诱导型自杀基因（如 iCasp9），利用内源性异常分化或恶性转化标志转录本自动触发问题细胞清除。
> 5. **AI 驱动的 gRNA 设计与脱靶预测模型**：结合高通量文库筛选与深度学习，建立类似 Cas13d 预测模型的 Cas12a2 活性与脱靶激活预测算法，系统降低临床开发试错成本。

## 7. 高阶自测与深度思考题

**问题 1**：在酿酒酵母 *ADE2* 实验中（Fig. 1b–c），为何在提供 HDR 修复模板后，经典 DNA 核酸酶 FnCas12a 的细胞杀伤效率从近乎完全清除骤降至仅 4 倍（且 90% 存活菌落为红色），而 GeCas12a2 依然保持 134 倍强效清除且无红斑逃逸？这一差异对设计“基因编辑富集”工作流有何启示？

> [!success]- 点击展开参考解析
> - **机制根源**：FnCas12a 仅在 *ADE2* 基因座 DNA 上引入单一局部 DSB，提供修复模板后，酵母高效利用 HDR 将该位点修复并同时破坏 PAM/靶序列，产生红色 *ade2* 突变逃逸株。而 GeCas12a2 由已经转录出的 *ADE2* mRNA 激活，一旦激活即在全基因组范围内无差别粉碎染色质 dsDNA，局部单点修复模板无法挽救成百上千处随机染色体断裂，因此彻底阻断了 HDR 逃逸。
> - **对基因编辑富集的启示**：正因 Cas12a2 杀伤的是**仍表达未编辑转录本的细胞**，在编辑富集工作流中必须采用**分步时序策略**（先用 FnCas12a 或 PEmax5b 完成 DNA 编辑并等待数天让编辑后细胞的旧野生型 mRNA 代谢降解，再导入 Cas12a2），否则若同时共转，细胞内残留的未编辑 mRNA 仍会激活 Cas12a2 误杀刚完成编辑的细胞。

**问题 2**：为什么传统的全基因组脱靶检测金标准（如 GUIDE-seq 测序定位整合热点、DISCOVER-Seq 捕获 MRE11 结合位点或 Cas13 的差异基因下调分析）均不适用于直接评估 Cas12a2 的脱靶效应？本文提出了怎样的替代评估范式？

> [!success]- 点击展开参考解析
> - **传统方法失效的原因**：Cas9 的脱靶发生在特定基因组 DNA 相似位点，因此可以通过定位 DSB 热点识别脱靶；Cas13d 的脱靶表现为特定相似转录本被降解下调。但 Cas12a2 一旦被任何脱靶 RNA 错误激活，其释放的是**全基因组随机 dsDNA 粉碎活性**，断裂位点均匀散布于整个基因组而无序列特异性热点，且最终结果是细胞死亡，因此既无法通过定位断裂坐标反推脱靶 RNA，也无法靠常规转录本下调识别。
> - **本文提出的三位一体评估范式**：（1）**生物信息学保守预测**（Cas-OFFinder + NCBI RefSeq RNA BLAST 全基因组/cDNA 检索低错配候选 RNA）；（2）**生理离子浓度（1 mM Mg²⁺）体外 dsDNA 切割验证**候选 RNA 的实际激活能力；（3）**无靶标对照细胞体系的多维阴性验证**（结合 SRB 存活率、53BP1 损伤灶定量、不测序仅做全基因组总断裂整合定量的 **dsODN-qPCR** 以及全转录组 RNA-seq 差异基因检测）。

**问题 3**：在针对非小细胞肺癌 NCI-H23 细胞的实验中（Fig. 5i–j），为何对 FDA 批准的共价抑制剂 Sotorasib 已产生高度耐药的细胞株，依然能被 `GeCas12a2 + g-KRAS(2)` 清除 51%（与敏感株 50% 几乎一致）？如果要将单次 50% 的杀伤效率进一步提升至临床级完全清除，根据全文数据可采取哪些工程优化策略？

> [!success]- 点击展开参考解析
> - **机制正交性克服耐药**：Sotorasib 作用于 KRAS(G12C) 蛋白的构象锁定口袋，肿瘤细胞可通过激活 Wnt/β-catenin 等旁路信号（非遗传/遗传代偿）摆脱对 KRAS 蛋白活性的依赖而耐药；但这些耐药细胞基因组中仍携带突变等位基因并持续转录 *KRAS* G12C mRNA。Cas12a2 不依赖 KRAS 信号通路，而是直接将突变 mRNA 作为“分子引信”引爆全基因组 DNA 粉碎，因此与小分子靶向药在作用机制上完全正交。
> - **提升清除效率的工程策略**：（1）**多剂次序贯给药**（Supplementary Fig. 12 证实序贯递送 gRNA 可叠加放大清除比例，突破单次电转/LNP 转染效率上限）；（2）**与小分子靶向药联用**（Fig. 5i 证实联用 Sotorasib 协同清除率 >85%）；（3）**提升酶催化活性与核内递送效率**（如利用 GeCas12a2 替代 SuCas12a2 在低 RNP 浓度下已展现出更高活性，进一步定向进化高活性变体并优化肿瘤靶向 LNP 处方）。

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
