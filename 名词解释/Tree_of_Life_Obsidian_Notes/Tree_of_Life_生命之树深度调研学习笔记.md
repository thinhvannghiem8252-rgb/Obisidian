---
title: 生命之树（Tree of Life）深度调研与系统发育全景学习笔记
date: 2026-12-15
tags:
  - evolution/tree-of-life
  - evolution/phylogenomics
  - microbiology/asgard-archaea
  - microbiology/luca
  - bioinformatics/structural-phylogenetics
  - ai-for-science/bioclip
  - study-note/survey
aliases:
  - Tree of Life
  - 生命之树
  - 系统发育生命之树
status: completed
---

# 生命之树（Tree of Life）深度调研与系统发育全景学习笔记

> [!abstract] 核心摘要
> **[[生命之树|Tree of Life (ToL)]]** 是演化生物学与比较基因组学的核心认知框架，旨在刻画地球上所有细胞生命自 **[[最后共同祖先|Last Universal Common Ancestor (LUCA)]]** 分化而来的亲缘拓扑与时间演化史。过去十年间，随着宏基因组组装基因组（MAGs）、位点异质性演化模型（CAT-PMSF）与蛋白质三维结构系统发育（Structural Phylogenetics）的突破，生命之树已发生深刻的范式重构：经典的沃斯**三域模型**正让位于**“两个原生域（细菌、古菌）+ 一个次生嵌合域（真核生物）”的二域模型**；LUCA 的生存年代被分子钟定年推进至约 **42 亿年前（4.09–4.33 Ga）**；而在计算与数据层面，**Open Tree of Life**、**Darwin Tree of Life** 与 **TreeOfLife-200M / BioCLIP 2** 正将生命之树拓展为覆盖基因组学与多模态 AI 的开放科学基础设施。

## 1. 概念演进与四次范式转移

生命之树并非一成不变的静态分类表，其拓扑结构的每一次重绘，均直接由“演化信息载体（形态 → rRNA → 全基因组 → 3D 蛋白质结构）”的维度跃迁驱动。

![[assets/fig01_paradigm_evolution.webp]]

> [!tip] 原理插图导读（图 1：生命之树范式演进）
> 图 1 横向对比了 1837–2026 年间生命之树的四次关键范式跃迁：从达尔文（1837）确立“共同祖先 + 分支灭绝”的树状逻辑，到海克尔（1866）的三界树，再到沃斯（1990）基于 16S/18S rRNA 确立的三域均势格局，最终演进至 2016–2026 年宏基因组时代的==二域模型==——细菌域因[[候选门辐射群|Candidate Phyla Radiation (CPR)]]而剧烈扩张，真核生物则被定位为嵌套于[[阿斯加德古菌|Asgardarchaeota]]内部的次生分支。

| 历史阶段 | 代表人物与文献 | 核心分类依据 / 标尺 | 拓扑架构 | 核心科学突破与历史局限 |
| :--- | :--- | :--- | :--- | :--- |
| **共同祖先萌芽** (1837–1859) | Charles Darwin (*Notebook B*; *On the Origin of Species*) | 比较解剖学、化石记录、生物地理分布 | 单根分支树 | ⭐ 首次以分支树取代“自然阶梯（Scala Naturae）”，确立共同起源与灭绝概念；缺乏分子与微生物视角 |
| **经典形态分类** (1866 / 1969) | Ernst Haeckel (1866); Robert Whittaker (1969) | 细胞核有无、营养方式与宏观形态 | 三界（1866）→ 五界（1969：原核、原生、真菌、植物、动物） | 正式提出“系统发育（Phylogeny）”概念；但将所有原核生物混为一谈，严重低估微生物演化深度 |
| **分子系统发育革命** (1977–1990) | Carl Woese & George Fox (1977); Woese et al. (1990) | **16S / 18S rRNA** 通用核糖体序列 | **三域系统**：Bacteria、Archaea、Eukarya 并列 | ⭐ 发现古菌独立于细菌，打破原核/真核二分法；但单基因 rRNA 在极深节点易受长枝吸引与成分偏倚影响 |
| **宏基因组与二域范式** (2015–2026) | Spang (2015); Hug (2016); Williams (2020); Coleman (2021); Eme (2023); Moody (2024) | 宏基因组 MAGs、串联核心蛋白、基因树-物种树调和、**3D 蛋白质结构** | **二域原生 + 真核次生嵌合**；局部呈现“生命之网” | ⭐ 揭示 CPR 未培养细菌与阿斯加德古菌；精确锁定真核起源于古菌内部；融合 HGT、内共生与病毒圈视角 |

## 2. 生命之树的根部：LUCA 与细菌域的深层定根

### 2.1 LUCA（最后共同祖先）的现代重构（Moody et al., 2024）

长期以来，学术界对 [[最后共同祖先|LUCA]] 的生存年代与复杂程度存在剧烈争议——部分观点认为 LUCA 仅是依赖热液环境的极简“原始细胞”。2024 年，布里斯托大学 Edmund Moody 等人在 *Nature Ecology & Evolution* 发表的里程碑研究，通过**跨节点约束（cross-bracing）**分析 LUCA 之前的古老基因重复事件（如 ATP 合酶 $\alpha/\beta$ 亚基、延伸因子 EF-Tu/EF-G），并结合微生物化石与同位素记录校准，彻底刷新了对 LUCA 的认知：

- ⭐ **生存年代大幅前移**：LUCA 约生活于 **42 亿年前**（ILN 宽松分子钟模型 95% 置信区间为 **4.09–4.33 Ga**；GBM 模型为 **4.18–4.33 Ga**），距地球形成（约 4.54 Ga）仅约 3 亿年，意味着地球生命在冥古宙末期便已高度成熟。
- ⭐ **基因组规模接近现代原核生物**：系统发育调和模型推断，LUCA 拥有约 **2.75 Mb（2.49–2.99 Mb）** 的基因组，编码约 **2,657 个（2,451–2,855）蛋白质**，其中 399 个 KEGG 同源家族（KOs）在后验概率 $\ge 0.75$ 条件下同时见于古菌与细菌。
- ⭐ **代谢与生态特征**：LUCA 是一种**原核级别的厌氧产乙酸菌（prokaryote-grade anaerobic acetogen）**，依赖古老的 **[[Wood-Ljungdahl 通路|Wood-Ljungdahl Pathway]]**（乙酰辅酶 A 通路）利用 $\text{H}_2$ 还原 $\text{CO}_2$ 固定碳源并偶联产能，且并非孤立存在，而是早期地球微生物生态系统的一员（其代谢产物乙酸与大气光化学循环的 $\text{H}_2$ 共同支撑其他早期微生物生态位）。
- ⭐ **早期免疫防御系统**：LUCA 基因组中已可追溯到早期 **[[CRISPR-Cas 系统|CRISPR-Cas]] 效应蛋白**成分，说明在 42 亿年前，细胞生命与原始病毒（噬菌体）之间的军备竞赛就已全面展开。

![[assets/fig02_luca_metabolism_defense.webp]]

> [!tip] 原理插图导读（图 2：LUCA 代谢与防御重构）
> 图 2 展示了 Moody et al. (2024) 框架下的 LUCA 细胞模型。注意四个核心功能模块的协同：（1）左侧 **Wood-Ljungdahl 通路**通过 `[NiFe]`-氢酶与 CODH/ACS 复合体固定 $\text{H}_2$ 和 $\text{CO}_2$ 生成乙酰辅酶 A；（2）右侧 **$\text{F}_0\text{F}_1$-ATP 合酶**与离子泵偶联跨膜质子/钠离子梯度；（3）中央 **70S 核糖体与遗传密码翻译机器**；（4）底部 **早期 CRISPR-Cas 免疫系统**抵御原始病毒入侵。

> [!example]- 生化计量：LUCA 的 Wood-Ljungdahl 产乙酸总反应
> Wood-Ljungdahl 通路是已知唯一同时实现**碳固定**与**底物水平/化学渗透能量偶联**的古老自养途径，其产乙酸总反应可写为：
> $$2\text{CO}_2 + 4\text{H}_2 \longrightarrow \text{CH}_3\text{COOH} + 2\text{H}_2\text{O} \qquad (\Delta G^{\circ\prime} \approx -95\text{ kJ}\cdot\text{mol}^{-1})$$
> 该通路不依赖氧气与光合色素，以 FeS/NiS 金属簇催化核心步骤，与早期地球缺氧、富 $\text{CO}_2$/$\text{H}_2$ 的海洋热液环境高度契合。

### 2.2 细菌域的定根与 LBCA 重构（Coleman et al., 2021）

由于细菌与古菌之间的演化石枝极长，传统使用“古菌作为外群”给细菌树定根的方法极易受到系统性误差干扰。Coleman 等人（2021，*Science*）采用**无外群基因树-物种树调和法（outgroup-free ALE reconciliation）**，对覆盖细菌多样性的 **11,272 个基因家族**进行复制、转移与丢失建模，取得了三项关键结论：

1. **细菌域的两大原初分支**：细菌生命之树的根位于 **[[纤细菌超门|Gracilicutes]]**（含变形菌门 Proteobacteria、拟杆菌门 Bacteroidota 等）与 **[[陆生菌超门|Terrabacteria]]**（含厚壁菌门 Firmicutes、蓝细菌 Cyanobacteria 等）之间。
2. **重塑 CPR 的演化位置**：此前 Hug et al. (2016) 曾提示极简基因组的[[候选门辐射群|Candidate Phyla Radiation (CPR / Patescibacteria)]]可能位于细菌最基部；但 Coleman 等人的调和模型不支持 CPR 居于基部，反而将其定位于 **Terrabacteria 内部、与绿弯菌门（Chloroflexota）互为姐妹群**，说明 CPR 是次生基因组精简（genome reduction）的产物而非最原始细菌。
3. **[[最后细菌共同祖先|Last Bacterial Common Ancestor (LBCA)]] 的高度复杂性**：LBCA 已具备**双层膜包被（diderm）**、细菌型酯键磷脂膜、FtsZ 细胞分裂机制、鞭毛运动与趋化能力以及 CRISPR-Cas 抗噬菌体防御系统。

![[assets/fig07_deep_time_luca_scale.webp]]

> [!tip] 原理插图导读（图 7：深时演化标尺与细菌“树性 vs 网性”定量格局）
> 图 7A 直观呈现了地球 45.4 亿年历史中 LUCA（~4.20 Ga，95% CI 4.09–4.33 Ga）、大氧化事件（~2.4 Ga）、LECA 窗口（~1.8–1.6 Ga）与寒武纪大爆发（~0.54 Ga）的深时比例；图 7B 量化了 Coleman et al. (2021) 对“细菌究竟是树还是网”的经典解答：==尽管 92% 的细菌基因家族在演化史上发生过水平基因转移（HGT），但在所有单次基因传递事件中，约 2/3（66.7%）仍沿有根物种树垂直遗传==，证明“有根生命之树”依然是理解细菌演化的有效骨架。

## 3. 核心拓扑之争：二域模型与真核生物的阿斯加德起源

现代演化生物学最具颠覆性的进展之一，是将真核生物从与古菌并列的“独立第三域”重新锚定为**古菌域内部的次生分支**——即 **[[二域假说|Two-Domain (Eocyte) Hypothesis]]**。

### 3.1 阿斯加德古菌（Asgardarchaeota）与真核特征蛋白（ESPs）

2015 年，Spang 等人在北大西洋“洛基城堡”深海热液口沉积物中通过宏基因组测序发现了**洛基古菌（Lokiarchaeia）**；随后 Zaremba-Niedzwiedzka 等人（2017）发现索尔、奥丁、海姆达尔等近缘类群，共同构成 **[[阿斯加德古菌|Asgardarchaeota]]**（现亦正式命名包含 **Prometheoarchaeota**）。2023 年，Eme 等人在 *Nature* 上利用扩展基因组采样与复杂演化模型进一步将真核生物的核基因组祖先高置信度地定位为海姆达尔古菌纲（Heimdallarchaeia）内部新目 **[[霍德古菌目|Hodarchaeales]]** 的姐妹群，并推演阿斯加德古菌共同祖先为嗜热化能无机营养菌，而走向真核的谱系逐渐适应了中温环境并获得了异养代谢潜能。

阿斯加德古菌之所以成为连接原核与真核的“演化桥梁”，在于其基因组编码了丰富且具结构同源性的 **[[真核特征蛋白|Eukaryotic Signature Proteins (ESPs)]]**：
- **细胞骨架系统**：普遍编码高度保守的肌动蛋白（Actin）及 profilin/gelsolin 调控因子；冷冻电子断层扫描（cryo-ET）已在纯化富集培养的 *Candidatus Lokiarchaeum ossiferum*（Rodrigues-Oliveira et al., 2023）中直接观测到由双链扭曲肌动蛋白丝构成的细胞骨架，且部分阿斯加德谱系还可由微管蛋白异二聚体组装管状微管结构。
- **膜重塑与囊泡运输机器**：编码完整的 **ESCRT-I/II/III 与 Vps4** 复合体及关联的**泛素化（ubiquitylation）级联系统**（体外实验证实可发挥类似真核的泛素介导功能），同时具备 Longin 结构域、TRAPPC3 蛋白、Sec61 转位子、小 GTP 酶（Rab/Rag 同源物）以及衣被蛋白（COPI）亚基同源物。
- **免疫防御传承**：近年系统发育研究表明，真核生物的多类先天免疫与抗病毒防御系统最初起源于细菌，经水平转移进入阿斯加德古菌宿主，最终被真核细胞继承。

### 3.2 内共生机制与真核起源（Eukaryogenesis）

2020 年，日本 Imachi 等人耗时 12 年成功分离培养出首株阿斯加德古菌——***Prometheoarchaeum syntrophicum* MK-D1**，观测到其细胞表面伸出细长分枝状膜突起，并与硫酸盐还原细菌/产甲烷菌形成 obligate syntrophy（专性互养共生），从而提出了著名的 **“纠缠-吞噬-内源化”（Entangle–Engulf–Endogenize, E3）模型**。

![[assets/fig03_asgard_eukaryogenesis.webp]]

> [!tip] 原理插图导读（图 3：二域模型与真核起源机制）
> 图 3 按时间轴拆解了从阿斯加德古菌到 [[最后真核共同祖先|Last Eukaryotic Common Ancestor (LECA)]] 的三阶段跃迁：阶段 1 为阿斯加德古菌借由肌动蛋白支撑的分枝状膜突起，与 $\alpha$-变形菌建立 $\text{H}_2$/甲酸/乙酸互养共生；阶段 2 为膜突起逐步包围吞噬共生细菌，伴随 ESCRT 介导的膜融合与大规模**内共生基因转移（EGT）**；阶段 3 演化出具有核膜、内膜系统（ER/高尔基体）、复杂细胞骨架与线粒体的完整真核细胞 LECA。

```mermaid
flowchart TD
    LUCA["LUCA (~4.20 Ga)<br/>厌氧产乙酸原核生物 · 2.5–2.99 Mb"]
    LUCA --> LBCA["LBCA (细菌域 Bacteria)<br/>双层膜 · 鞭毛 · CRISPR-Cas"]
    LUCA --> LACA["LACA (古菌域 Archaea)<br/>醚键脂质膜 · 信息处理系统"]

    LBCA --> Grac["Gracilicutes<br/>(变形菌门 / 拟杆菌门等)"]
    LBCA --> Terra["Terrabacteria<br/>(厚壁菌门 / 蓝细菌 / CPR)"]

    LACA --> DPANN["DPANN / Euryarchaeota / TACK"]
    LACA --> Asgard["Asgardarchaeota (阿斯加德古菌)<br/>编码 Actin, Tubulin, ESCRT, GTPases"]
    Asgard --> Hod["Heimdallarchaeia / Hodarchaeales<br/>(真核最近古菌姐妹群)"]

    Grac -. "初级内共生 (α-变形菌 → 线粒体)" .-> LECA["LECA (~1.8–1.6 Ga)<br/>最后真核共同祖先 (次生嵌合域)"]
    Hod --> LECA

    LECA --> Supergroups["现代真核超群 (eToL)<br/>TSAR · Amorphea · Archaeplastida · Discoba · Metamonada · CRuMs"]
    Terra -. "初级质体内共生 (蓝细菌 → 叶绿体)" .-> Supergroups
```

## 4. 现代真核生命之树（eToL）超群全景

在传统教科书中，真核生物常被简化为“植物、动物、真菌 + 原生生物”四类；然而系统发育基因组学彻底粉碎了这一以肉眼可见生物为中心的偏见——**绝大多数真核演化深度存在于单细胞原生生物（Protists）中**。根据 Burki 等人（2020，*Trends in Ecology & Evolution*）及 2025–2026 年独立系统发育基因组重评估，真核生命之树被重组为若干核心**超群（Supergroups）**与新兴独立谱系：

![[assets/fig04_eukaryotic_supergroups_etol.webp]]

> [!tip] 原理插图导读（图 4：现代真核生命之树 eToL 超群全景）
> 图 4 以 LECA 为中心辐射展开了 Burki et al. (2020) 的真核共识框架：动物与真菌仅占据 **Amorphea** 中的一隅（Opisthokonta）；传统“色藻界（Chromalveolata）”已解体并重组为 **TSAR**、**Haptista** 与 **Cryptista**；而传统“古虫界（Excavata）”则被拆分为 **Discoba**、**Metamonada** 等独立分支，同时新增 **CRuMs**、**Hemimastigophora** 与捕食性新门 **Provora** 等深层谱系。

| 真核超群 / 谱系                               | 核心包含类群                                                                      | 生态与细胞生物学特征                                       | 演化地位与最新共识                                                 |
| :-------------------------------------- | :-------------------------------------------------------------------------- | :----------------------------------------------- | :-------------------------------------------------------- |
| **TSAR**                                | Telonemia + **SAR**（不等鞭毛类 Stramenopiles、囊泡虫 Alveolata、有孔虫界 Rhizaria）        | 包含硅藻、褐藻、纤毛虫、疟原虫（顶复门）、甲藻、放射虫；SAR 估计涵盖多达**半数真核物种** | ⭐ 目前支持度最高的真核超群之一；多次发生红藻来源的次级质体内共生                         |
| **Amorphea**                            | **后鞭毛生物（Opisthokonta：动物、真菌、领鞭毛虫）** + 变形虫门（Amoebozoa）+ Obazoa                | 多具单鞭毛或伪足运动形态；人类与所有多细胞动物均归属于此                     | 高度稳健单系群，与 CRuMs、Malawimonadida 等共同组成更宏大的 **Opimoda** 巨群假说 |
| **Archaeplastida**（原始质体生物）              | 陆生植物与绿藻（Chloroplastida）、红藻（Rhodophyta，含非光合姐妹群 *Rhodelphis*）、灰藻（Glaucophyta） | ⭐ 源自约 15 亿年前一次**蓝细菌初级内共生**事件，获得原生叶绿体             | 多数系统发育分析支持 Cryptista 与其存在紧密亲缘关系                           |
| **Discoba & Metamonada**（原 Excavata 拆分） | 眼虫、锥虫（Discoba）；贾第虫、毛滴虫（Metamonada）                                          | 许多成员具腹面摄食沟；Metamonada 多为厌氧寄生虫，线粒体退化为氢酶体或纺锤剩体     | 传统 Excavata 的单系性已瓦解，其摄食沟特征可能是 LECA 的祖先共征                  |
| **Haptista & Cryptista**                | 定鞭金藻 / 颗石藻、中阳虫（Haptista）；隐藻（Cryptista）                                      | 海洋初级生产力重要贡献者，部分保留次级内共生核形体（nucleomorph）           | 过去归于 Chromalveolata，现证实分别与 TSAR 或 Archaeplastida 近缘       |
| **CRuMs / Hemimastigophora / Provora**  | Collodictyonidae、Rigifilida、Mantamonas（CRuMs）；半鞭毛虫；捕食性微真核 Provora           | 自由生活异养原生生物，多为近年通过单细胞转录组与环境宏基因组新发现                | 代表真核深层树根附近的关键“孤儿分支”，是锁定 eToL 树根位置的决定性拼图                   |

## 5. 从“生命之树”到“生命之网”：HGT、内共生与病毒圈

1999–2000 年，W. Ford Doolittle 在 *Science* 与 *Scientific American* 提出“连根拔起生命之树（Uprooting the Tree of Life）”的著名挑战：如果基因可以在亲缘关系极远的物种之间横向穿梭，单一分叉树还能代表生命史吗？

![[assets/fig05_tree_to_web_hgt_virosphere.webp]]

> [!tip] 原理插图导读（图 5：从“生命之树”到“生命之网”）
> 图 5 整合了当代“模式多元主义（Pattern Pluralism）”共识：生命演化既不是纯粹的树，也不是完全混乱的网，而是**以垂直遗传为主干（图下方粗枝）、叠加三类网状机制（水平基因转移虚线、初级/次级内共生融合桥、以及外围病毒圈基因穿梭网络）的复合演化图景**。

| 模型范式 | 核心数学结构 | 主导演化机制 | 适用范围与解释力边界 |
| :--- | :--- | :--- | :--- |
| **经典三域树** (Woese 1990) | 严格分叉有向无环树（三主干） | 垂直遗传（核心信息基因） | 适合教学与 rRNA 粗粒度分类；无法解释真核的古菌嵌套性与质体嵌合来源 |
| **二域嵌合树** (Williams 2020 / Eme 2023) | 二原生域主干 + 内共生网状节点 | 垂直遗传 + 关键内共生融合 | ⭐ **当代主流共识**，精确统一了核基因组（古菌源）与线粒体/代谢基因（细菌源）的二元起源 |
| **生命之网 / 生命之环** (Doolittle 2007; Spang 2022) | 含横向边的系统发育网络（Phylogenetic Network） | HGT（质粒/转座子/噬菌体）、基因渐渗、杂交、病毒圈穿梭 | 精确刻画微生物泛基因组（pangenome）、耐药基因扩散与免疫系统跨界演化 |

> [!warning] 常见认知误区：HGT 普遍存在 $\neq$ 生命之树失效
> 必须区分**基因家族层面的 HGT 发生率**与**单次遗传事件的垂直比例**。如 Coleman et al. (2021) 所示，虽然 92% 的细菌基因家族在数十亿年中至少经历过一次 HGT，但任意世代间约 **66.7% 的基因传递仍是垂直的**。因此，以“物种树为统计骨架 + 基因树调和捕捉 HGT/内共生事件”的层次化模型，才是当代系统发育基因组学的标准范式。

## 6. 现代建树方法学：从系统发育基因组学到 3D 结构与 AI

构建跨越 42 亿年的生命之树，面临三大计算与统计难题：**长枝吸引（Long-Branch Attraction, LBA）**、**位点间氨基酸组成异质性**以及**深时序列饱和（Twilight Zone，序列一致性 $<20\%$）**。

![[assets/fig06_phylogenomics_3d_ai_stack.webp]]

> [!tip] 原理插图导读（图 6：现代生命之树构建与 AI 赋能技术栈）
> 图 6 将当代前沿建树技术拆解为三条互补轨道：**Track A（序列系统发育基因组学）**利用位点异质性模型（CAT-GTR / CAT-PMSF）与物种树调和（IQ-TREE / ASTRAL）克服深层建树伪影；**Track B（3D 结构系统发育）**借助 AlphaFold 与 FoldTree / 3Di 结构字母表突破序列同源性极限；**Track C（生物多样性基因组与 AI）**将千万至亿级物种图像与基因组映射到生命之树层级表征中。

### 6.1 位点异质性演化模型（CAT-GTR 与 CAT-PMSF）

传统均匀替换模型（如 LG+G）假设蛋白质所有位点服从相同的 20 种氨基酸平衡频率，在深层系统发育中会严重低估趋同替换并诱发 LBA 伪影。现代深层建树普遍采用**位点异质性混合模型（Site-Heterogeneous Mixture Models）**：

- **CAT-GTR（PhyloBayes）**：通过贝叶斯狄利克雷过程为不同位点分配独立的氨基酸频率谱 $\pi_c$，极大幅度降低 LBA，但 MCMC 采样在大型超矩阵上计算开销极高且收敛缓慢。
- ⭐ **CAT-PMSF（Posterior Mean Site Frequency）**：2023–2026 年迅速普及的混合策略，先在引导树上估计每个位点的后验平均氨基酸频率向量 $\hat{\pi}_i$，再代入最大似然框架（如 **IQ-TREE 2**）进行拓扑搜索与超快自举（Ultrafast Bootstrap），兼顾了贝叶斯模型抗伪影精度与最大似然法的高通量速度。其单一位点 $i$ 的对数似然可概念化表示为：
  $$\ell_i(T, \mathbf{b}) = \ln \sum_{k=1}^{K} w_k \, P\!\left(\mathbf{D}_i \mid T, \mathbf{b}, Q(\hat{\pi}_i, \mathbf{R}), r_k\right)$$
  其中 $T$ 为树拓扑，$\mathbf{b}$ 为枝长向量，$\hat{\pi}_i$ 为位点特异性频率向量，$\mathbf{R}$ 为通用交换率矩阵，$r_k$ 为 $\Gamma$ 分布离散速率类别。

### 6.2 蛋白质三维结构系统发育（Structural Phylogenetics）

在追溯 LUCA 与跨域古老蛋白家族时，氨基酸序列往往已完全饱和，但蛋白质的空间折叠拓扑在数十亿年中高度保守。随着 AlphaFold2/3 与 ESMFold 预测出覆盖生命之树数亿条蛋白的三维结构，**FoldTree（Moi et al., 2023/2025）** 与 **3Di 结构字母表（Foldseek）** 将局部三维骨架几何编码为 20 态结构字符，结合专为结构演化设计的通用替换矩阵（2025 年 *Molecular Biology and Evolution*），使得研究者能够直接基于 3D 构象重建极深层蛋白家族与古老谱系的演化树。

## 7. 当代重大“生命之树”大科学工程与 AI 生态

当今“Tree of Life”不仅代表基础演化理论，更演化为支撑生物多样性保护、合成生物学与 AI for Science 的四大旗舰基础设施：

![[assets/fig08_tol_projects_ai_scale.webp]]

> [!tip] 原理插图导读（图 8：全球生命之树数据库与 AI 数据集规模全景）
> 图 8A 以对数坐标横跨三个数量级，对比了从参考基因组级工程（Darwin Tree of Life 3,000+ → 70,000 物种）到全生命系统发育合成树（Open Tree of Life 240 万末梢）的覆盖梯度；图 8B 展示了 AI 图像组学数据集从 **TreeOfLife-10M** 到 **TreeOfLife-200M** 的跨越式扩容（图像量 21.4×、分类单元 2.1×）。

| 工程 / 平台 | 牵头机构与定位 | 核心数据规模与 2025–2026 进展 | 核心技术与科研应用场景 |
| :--- | :--- | :--- | :--- |
| **[[Open Tree of Life\|Open Tree of Life (OToL)]]** | 国际开源协作项目（CC0 公共领域） | 整合 **1,216 篇**系统发育论文与 **10 套**分类体系，构建含 **240 万个末梢（tips）** 的动态合成树（含 4,500+ 策展研究） | 基于 Propinquity 超级树算法；提供 TNRS 物种名标准化、Newick/NeXML/JSON API，并驱动 OneZoom 交互式生命之树浏览器 |
| **[[Darwin Tree of Life\|Darwin Tree of Life (DToL)]]** | 英国惠康桑格研究所（Wellcome Sanger Institute）牵头，属全球地球生物基因组计划（EBP）核心节点 | 目标测序英国及爱尔兰约 **70,000 种**真核生物高质量参考基因组；截至 2025 年已发布超 **3,000 个**完成基因组（2025 年速率达**每 6 小时发布 1 个**），冲刺 2026 年 **5,000 个**与 2028 年全覆盖目标 | 长读长（PacBio HiFi）+ Hi-C 染色体级组装；支撑濒危物种保护、农业抗逆育种、入侵物种防控及天然产物/新药代谢通路发掘 |
| **[[TimeTree 5\|TimeTree of Life (TToL5)]]** | Temple University（Sudhir Kumar 团队） | 整合自 1985 年以来 **4,075 篇**文献，覆盖 **137,306 个物种**（含 124,654 个规范二名法物种） | 提供物种分歧时间（Divergence Time）查询、演化时间轴生成与无化石类群的次级分子钟校准 API |
| **[[BioCLIP\|TreeOfLife-10M / 200M & BioCLIP 生态]]** | NSF Imageomics 研究所 | **TreeOfLife-10M**（1,000 万图、45.4 万分类单元）→ **TreeOfLife-200M**（**2.14 亿–2.33 亿张图**、**93.3 万–95.2 万分类单元**，整合 GBIF/EOL/BIOSCAN-5M/FathomNet） | 训练 **BioCLIP / BioCLIP 2 (ViT-L/14) / BioCLIP 2.5 Huge (ViT-H/14)** 与 **BioCAP**；通过林奈七级分类层级对比学习，在零样本物种识别、濒危物种监测（Rare Species 基准）与形态性状推断中展现涌现能力 |

## 8. 易混概念辨析与非生物学语境速览

### 8.1 生命之树四大高频易混概念辨析

| 易混概念对 | 核心差异与辨析要点 |
| :--- | :--- |
| **LUCA vs. 地球上第一个生命** | ==LUCA 并非地球上最早出现的原始细胞==，而是所有**现存**细胞生命的最后共同祖先。在 42 亿年前的 LUCA 之前，已存在更早的前细胞化学演化与已灭绝的姐妹谱系，因此 LUCA 才可能已具备 ~2.75 Mb 基因组与 CRISPR-Cas 防御系统。 |
| **基因树（Gene Tree）vs. 物种树（Species Tree）** | 单一基因的演化历史常因**不完全谱系分选（ILS）**、基因重复/丢失（GDL）与水平基因转移（HGT）而与物种分叉史不一致。现代建树必须使用多物种溯祖（ASTRAL）或基因树-物种树调和法从成百上千棵基因树中推断真实物种树。 |
| **原核生物（Prokaryotes）vs. 单系群（Monophyletic Clade）** | “原核生物”是描述无细胞核形态的**并系群（Paraphyletic Grade）**而非单系演化支——古菌与真核生物的亲缘关系远近于古菌与细菌，因此在严格系统发育分类中应区分细菌域与古菌域。 |
| **系统发育树（Phylogeny）vs. 分类学（Taxonomy）** | 分类学（界门纲目科属种）是人为层级命名系统；系统发育树反映真实演化亲缘。许多经典分类群（如“原核生物”、“原生生物”、“爬行纲”、“古虫界 Excavata”）在基因组系统发育树上均非严格单系群。 |

### 8.2 非生物学语境下的“Tree of Life”速览

> [!info] 跨学科消歧：人文、宗教与艺术中的生命之树
> 若调研范围延伸至非自然科学语境，“Tree of Life”主要指代：（1）**神话与宗教原型**——象征宇宙秩序、创生与轮回，如犹太神秘主义的**卡巴拉生命之树（Sephirot）**、北欧神话连接九界的**世界树（Yggdrasil）**、《圣经·创世记》伊甸园的生命树及玛雅圣树（Ceiba）；（2）**影视艺术**——泰伦斯·马力克（Terrence Malick）2011 年获戛纳金棕榈奖的哲学电影《生命之树》（*The Tree of Life*）。

## 9. 进阶自测与思考题

1. **为什么说“发现 92% 的细菌基因家族经历过水平基因转移（HGT）”并不意味着细菌演化完全没有“树状结构”？**
> [!success]- 点击展开参考答案
> 关键在于区分**时间累积的家族级统计**与**单次遗传事件比例**。一个基因家族在 30–40 亿年演化中只要发生过一次 HGT，就会被计入“92% 含 HGT 历史”的集合；但 Coleman et al. (2021) 通过 ALE 基因树-物种树调和量化所有分支上的单次基因传递事件后发现，约 **2/3（66.7%）的基因传递依然是沿物种树垂直继承的**。因此，细菌演化是“以垂直物种树为统计主干、叠加高频 HGT 网状修饰”的双重结构。

2. **阿斯加德古菌的发现如何从分子机制与系统发育拓扑两个维度撼动了沃斯的经典三域模型？**
> [!success]- 点击展开参考答案
> （1）**拓扑维度**：采用位点异质性模型（如 CAT-GTR/CAT-PMSF）并纳入阿斯加德古菌扩展采样后，真核核基因组高置信度地嵌套于古菌域内部的阿斯加德超门（特别是 Heimdallarchaeia 的 Hodarchaeales 姐妹群），使古菌在三域框架下沦为并系群，从而支持“二原生域 + 真核次生域”的二域模型。（2）**机制维度**：阿斯加德古菌编码大量真核特征蛋白（ESPs，如 Actin/Tubulin 细胞骨架、ESCRT-泛素膜重塑复合体、小 GTP 酶及 COPI 亚基），且 *Prometheoarchaeum* 与 *Lokiarchaeum ossiferum* 的培养/cryo-ET 观测证实其可形成分枝膜突起并与细菌互养共生，为真核内共生吞噬提供了直接的细胞学前体。

3. **在 Moody et al. (2024) 的研究中，为何能将 LUCA 的年代精确推算至约 42 亿年前，且为何 LUCA 基因组中会出现早期免疫系统基因？**
> [!success]- 点击展开参考答案
> （1）**定年方法突破**：传统分子钟依赖稀缺的太古宙化石，误差极大；Moody 等人利用 **pre-LUCA 基因重复**（在 LUCA 之前即已分化、因此在细菌和古菌中成对镜像保留的古老旁系同源基因）结合 **cross-bracing** 约束（强制镜像节点共享后验时间密度），配合微生物化石与同位素校准，将 LUCA 锁定于 4.09–4.33 Ga。（2）**早期免疫意义**：在 LUCA 时代已检测到早期 CRISPR-Cas 效应蛋白成分，说明 LUCA 并非独居的“原始前细胞”，而是处于包含原始病毒（噬菌体）与其他竞争/互养微生物的早期生态系统中。

4. **当分析跨度达数十亿年的深层同源蛋白时，为何基于 AlphaFold 与 3Di 的结构系统发育（Structural Phylogenetics）能弥补传统序列建树的不足？**
> [!success]- 点击展开参考答案
> 在几十亿年的演化尺度上，DNA 与氨基酸序列经历反复多重替换，进入序列一致性 $<20\%$ 的“暮光区（Twilight Zone）”，导致多序列比对不可靠、系统发育信号被噪声淹没且极易触发长枝吸引（LBA）。相比之下，蛋白质的三维空间折叠构象承受更强的功能选择约束，演化速率远慢于一级序列；**FoldTree / 3Di** 将局部 3D 几何结构离散化为结构字母表并配以结构替换矩阵，从而在序列信号完全耗尽的极深节点上保留了可检测的演化同源信号。

5. **TreeOfLife-200M 与 BioCLIP 2 在设计理念上与通用视觉-语言模型（如标准 CLIP）最本质的区别是什么？**
> [!success]- 点击展开参考答案
> 标准 CLIP 使用互联网泛化图文对（如 LAION-2B）训练，缺乏生物学细粒度分类学约束，难以区分近缘物种；而 **BioCLIP / BioCLIP 2** 基于专门策展的 **TreeOfLife-10M / 200M**（涵盖超 93–95 万分类单元、2.14 亿+ 图像），将每张生物图像与完整的**林奈七级分类层级文本（界-门-纲-目-科-属-种 + 俗名）**进行**层级对比学习（hierarchical contrastive training）**，迫使视觉嵌入空间的几何结构与真实生命之树的演化层级对齐，从而在零样本物种识别、濒危物种监测及跨性状泛化中涌现出卓越性能。

## 10. 核心参考文献与权威资源索引

1. **Moody, E. R. R., Álvarez-Carretero, S., Mahendrarajah, T. A., et al. (2024).** *The nature of the last universal common ancestor and its impact on the early Earth system.* Nature Ecology & Evolution, 8(9), 1654–1666. [PubMed](https://pubmed.ncbi.nlm.nih.gov/38997462/)
2. **Eme, L., Tamarit, D., Caceres, E. F., et al. (2023).** *Inference and reconstruction of the heimdallarchaeial ancestry of eukaryotes.* Nature, 618(7967), 992–999. [PubMed](https://pubmed.ncbi.nlm.nih.gov/37316666/)
3. **Coleman, G. A., Davín, A. A., Mahendrarajah, T. A., et al. (2021).** *A rooted phylogeny resolves early bacterial evolution.* Science, 372(6542), eabe0511. [PubMed](https://pubmed.ncbi.nlm.nih.gov/33958449/)
4. **Burki, F., Roger, A. J., Brown, M. W., & Simpson, A. G. B. (2020).** *The New Tree of Eukaryotes.* Trends in Ecology & Evolution, 35(1), 43–55. [ResearchGate](https://www.researchgate.net/publication/336404898_The_New_Tree_of_Eukaryotes)
5. **Spang, A., Mahendrarajah, T. A., Offre, P., & Stairs, C. W. (2022).** *Evolving perspective on the origin and diversification of cellular life and the virosphere.* Genome Biology and Evolution, 14(6), evac072. [Oxford Academic](https://academic.oup.com/gbe/article/14/6/evac072/6602138)
6. **Toward a genomic understanding of the tree of life (2026).** *Molecular Biology and Evolution / Society for Molecular Biology and Evolution.* [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13001809/)
7. **The archaeal roots of eukaryotic life (2025/2026).** *PNAS.* [PNAS](https://www.pnas.org/doi/10.1073/pnas.2516062123)
8. **Kumar, S., Suleski, M., Craig, J. M., et al. (2022).** *TimeTree 5: An Expanded Resource for Species Divergence Times.* Molecular Biology and Evolution, 39(8), msac174. [Oxford Academic](https://academic.oup.com/mbe/article/39/8/msac174/6657692)
9. **General Substitution Matrix for Structural Phylogenetics (2025).** *Molecular Biology and Evolution*, 42(6), msaf124. [Oxford Academic](https://academic.oup.com/mbe/article/42/6/msaf124/8157654)
10. **Open Tree of Life (OToL) Resource Overview (2025).** [KG-Registry](https://kghub.org/kg-registry/resource/open-tree-of-life/open-tree-of-life.html)
11. **Darwin Tree of Life Project & Tree of Life Gateway Milestones (2025–2026).** [Wellcome Open Research Blog](https://blog.wellcomeopenresearch.org/2025/08/27/tree-of-life-gateway-celebrating-1000-published-genome-notes-on-wellcome-open-research/) | [Frontier Economics Report (April 2026)](https://zenodo.org/records/19472560/files/THE%20VALUE%20OF%20REFERENCE%20GENOMES%20AND%20THE%20DARWIN%20TREE%20OF%20LIFE%20PROJECT_Final%20April%202026.pdf?download=1)
12. **Imageomics BioCLIP Ecosystem & TreeOfLife-10M / TreeOfLife-200M (2024–2026).** [Hugging Face Collection](https://huggingface.co/collections/imageomics/bioclip) | [BioCLIP Ecosystem](https://imageomics.github.io/bioclip-ecosystem/)
