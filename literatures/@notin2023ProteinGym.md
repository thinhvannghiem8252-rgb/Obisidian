---
title: "ProteinGym: Large-Scale Benchmarks for Protein Fitness Prediction and Design"
tags:
  - Literature/ProteinDesign
authors:
  - "Pascal Notin"
  - "Aaron Kollasch"
  - "Daniel Ritter"
  - "Lood Van Niekerk"
  - "Steffanie Paul"
  - "Han Spinner"
  - "Nathan Rollins"
  - "Ada Shaw"
  - "Rose Orenbuch"
  - "Ruben Weitzman"
  - "Jonathan Frazer"
  - "Mafalda Dias"
  - "Dinko Franceschi"
  - "Yarin Gal"
  - "Debora Marks"
journal: "Advances in Neural Information Processing Systems 36"
year: 2023
published: 2023
doi: "10.52202/075280-2810"
status: "精读完成"
related:
  - "[[@lin2023Evolutionaryscale]]"
  - "[[@madani2023Large]]"
  - "[[@dauparas2022Robust]]"
  - "[[@huang2016Coming]]"
collections:
  - "从头蛋白设计/6. 五大核心功能应用赛道（2023–2026 前沿）/6.5 核心评测基准（Benchmarks）"
citekey: notin2023ProteinGym
zotero-key: GURCVCZI
zotero_uri: zotero://select/library/items/GURCVCZI
---

# ProteinGym: Large-Scale Benchmarks for Protein Fitness Prediction and Design

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/GURCVCZI)
> - **PDF 附件**：[GURCVCZI.pdf](file:///C:/Users/yang/Zotero/storage/GSU4DASG/GURCVCZI.pdf)
> - **Citekey**：`@notin2023ProteinGym`
> - **发表期刊与年份**：*Advances in Neural Information Processing Systems 36 (NeurIPS Datasets and Benchmarks Track)*，2023；DOI `10.52202/075280-2810`

> [!abstract] 文献精要（Executive Summary）
> 本论文针对蛋白质适应度预测（protein fitness prediction）与设计模型长期存在的“评测数据集规模过小、忽视插入缺失（indels）、缺乏统一泄漏控制划分及实验偏差（assay bias）考量”等系统性痛点，推出了迄今最全面标准化的基准套件 **ProteinGym v1.0**。该基准整合了 **3,422 个经去重筛选的独特蛋白质** 与总计约 **270 万（2.7M）条突变体实测记录**，横跨 **217 项深度突变扫描（DMS）替换实验（2.4M 突变）**、**66 项 DMS 插入/缺失实验（0.3M 突变）** 及 **ClinVar 临床致病变异（63k 替换 / 3k indels，匹配 gnomAD $>5\%$ 良性对照）**。作者同步统一度量了超过 **70 个基线模型**（涵盖多序列比对模型、自回归/掩码蛋白语言模型 PLM、混合检索模型、逆折叠结构模型以及监督回归微调架构 `ProteinNPT`），并提出了 **UniRef 聚类纠正平均法**、**多维分层剖析（MSA 深度、突变深度、物种分类、功能属性）** 与 **Contiguous / Modulo / Random 三套五折交叉验证（5-fold CV）**。基准测试清晰揭示：目前无监督蛋白语言模型（如 [[@lin2023Evolutionaryscale]] ESM-2、[[@madani2023Large]] ProGen2）与单纯结构逆折叠模型（[[@dauparas2022Robust]] ProteinMPNN）在整体 Spearman 排序上仍普遍落后于精细利用演化检索信息的混合/MSA 模型（**TranceptEVE L** 0.456、**GEMME** 0.455），而利用蛋白适应度表征的端到端半监督结构化模型（**ProteinNPT**）能在低数据与远缘泛化场景下取得最优监督性能（Avg. Spearman **0.613**）。

---

# 1. 研究背景与既有评测体系的四大痛点

尽管计算蛋白设计与突变效应预测在近年迎来从 Potts 模型、VAE 到超大规模蛋白语言模型（PLM）与三维结构逆折叠网络的爆发式进步，但评测体系的滞后严重掩盖了真实模型能力边界：
1. **规模与覆面不足（Scale & Taxa Gap）**：早年如 EVmutation（26 个 DMS，0.1M 突变）、DeepSequence（38 个 DMS，0.7M）、FLIP 或 ProteinGym v0.1（87 个替换 DMS，1.6M；仅 7 个 indel）样本覆盖偏窄，高度偏向原核模式酶与小蛋白。
2. **长期回避非替换突变（Missing Indels）**：多数自然演化适应与人工蛋白改造依赖插入/缺失（indels），但大量仅针对定点词表概率建模的传统模型无法处理变长序列。
3. **跨数据与同源泄漏失控（Bias & Data Leakage）**：简单的随机（Random）训练/测试分割会让模型通过邻近单点共变异或位置记忆作弊，无法反映现实中对“全新未见位点区间”外推改造的真实难度；同时早期基准直接对所有 DMS 求简单算术平均，导致样本数极多的少数热门家族（如泛素、GFP 或病毒蛋白）严重主导总体排行。
4. **工程复现门槛极高（Inconsistent Scoring Interface）**：各基线模型开源代码对序列长度截断（如超过 ESM 上下文长度时的分窗策略）、MSA 预处理与打分口令极不一致，研究者难以直接苹果对苹果公平对比。

---

# 2. ProteinGym v1.0 整体三层架构与数据集构成

![ProteinGym基准全景、三层结构与五大维度细分覆盖统计](../attachments/Zotero/notin2023ProteinGym/Fig1_ProteinGym_Overview_ThreeLayers.png)

> [!info] Figure 1 深度解图：三层分级架构与功能/物种均衡分布
> - **Fig 1（总架构与数据统计）**：ProteinGym 由三大核心支柱构成：
>   1. **数据集层（Substitution & Indel DMS + Clinical）**：覆盖功能维度均衡的 5 大功能类别——热稳定性（Stability，66 项含 Tsuboyama 等大规模折叠稳定度库）、结合力（Binding）、表达量（Expression）、有机体适合度（Organismal Fitness）与催化活性（Activity）。物种分布涵盖人类（Human，62 项替换 DMS）、原核生物（Prokaryotes）、真核生物（Eukaryotes）及病毒（Viruses），MSA 深度由低到高全频覆盖，且包含超过 69 项含双位点及多位点上位效应（epistasis / multiple mutations）的 DMS。
>   2. **评估协议层（4 大基准赛道 + 多维切片 + 统一打分指标）**：提供零样本（Zero-shot）与监督（Supervised）两条路径；不仅测量全谱非线性等级相关性 **Spearman $\rho$**，还专设 **AUC**、**MCC**（基于人工或天然阈值二值化），以及直接对应高通量实验筛选“只挑前 10% 最优设计”现实痛点的排序指标 **NDCG@10%** 与 **Top 10% Recall**。
>   3. **开源基础设施层（Codebase + Assets + Website）**：统一所有模型的 MSA 输入、AlphaFold2 / 实验 3D 骨架与推理评分脚本。

## 数据集体量与演进对比表（来自 Table 1 & Table A1）

| 基准板块 | 突变类型 | 关键组成（ProteinGym v1.0） | 对比历史里程碑（DeepSequence → v0.1 → **v1.0**） |
| :--- | :--- | :--- | :--- |
| **DMS 适应度（Zero-shot / Supervised）** | **替换（Substitutions）** | **217 项测定** / **2,465,767** 条突变体（217 个去重蛋白，涵盖多位点上位组合） | 38 (0.7M) → 87 (1.6M) → **217 (2.4M)** |
| **DMS 适应度（Zero-shot / Supervised）** | **插入缺失（Indels）** | **66 项测定** / **289,144** 条突变体（包含自然序列对比与人工微蛋白 Indel 库） | 0 → 7 (270k) → **66 (289k)** |
| **Clinical 临床变异（Zero-shot / Clinical）** | **替换（Substitutions）** | **2,525 个基因** / **63,304** 条变异（ClinVar 致病注释 + gnomAD $>5\%$ 等位基因频率良性对照） | 首次系统集成标准化基因水平 AUC 对照 |
| **Clinical 临床变异** | **插入缺失（Indels）** | **1,555 个基因** / **3,055** 条 Indels 变异 | 填补人类致病 Indel 统一评估空白 |

---

# 3. 核心防偏差机制：UniRef 聚类加权与三向五折交叉验证（5-Fold CV）

为了修复传统均值排名极易向重复热门蛋白族偏斜以及监督过拟合的缺陷，ProteinGym 在评测数学协议上设定了两条关键防线：
1. **UniRef 聚类校正平均（UniRef-Cluster Corrected Average）**：先将同属一个 UniRef90（或同源蛋白）簇内的多项 DMS 测定求簇内均值，再跨独立蛋白簇平均。这一处理避免了仅凭在单一超热门蛋白（如 GFP、GB1 或 T4 溶菌酶）的多个不同条件重复实验上过分刷高均值。
2. **三类监督 5 折交叉验证（Contiguous / Modulo / Random 5-fold CV）**：
   - **Random（随机划分）**：最宽松，仅考核同一蛋白内部高密度位点的插值能力（容易漏入相邻残基微环境知识）。
   - **Modulo（模数步长划分，每 $k$ 位抽 1 折）**：强迫模型跨单个残基跳跃预测，检验序列位置非局域依赖建模。
   - **Contiguous（连续块划分，如按序列 5 等分大段盲测）**：最严苛且贴合蛋白结构域改装场景——模型必须凭借在 N 端大段学到的序列-表型关系，零先验地直接外推至未知 C 端功能域（在传统 One-Hot 编码 OHE 上该项成绩立刻断崖崩塌至 Spearman 0.064）。

---

# 4. 全方位基准评测结果深度解析（Tables 2–4 & Figures 2 & A1）

![跨ClinVar临床标签、DMS相关性与NDCG顶部筛选指标基线全景对比](../attachments/Zotero/notin2023ProteinGym/Fig2_Baseline_Comparison_DMS_Clinical.png)

> [!info] Figure 2 深度解图：临床泛化一致性与“全谱相关性 vs Top-10% 富集”分离现象
> - **Fig 2A（ClinVar 临床 AUC vs 人类基因 DMS Spearman）**：横轴 ClinVar 致病分类 AUC 与纵轴人类蛋白 DMS Spearman 呈现显著正相关（说明在无监督条件下准确感知进化适应度地貌确实有助于致病变异判定）。**EVE (ensemble)** 与 **TranceptEVE** 等高阶演化模型稳居右上象限；相比之下，传统单纯依赖序列局部特征或低深度统计的基线则明显落后。
> - **Fig 2B（Median NDCG@10% vs Median Spearman）**：一个极具实践指导价值的发现——部分在全谱 Spearman 排名中不起眼（甚至整体偏低）的模型在 **Top-10% 头部优秀变体检索（NDCG@10%）** 中并不逊色，例如 **EVmutation**、**ProGen2 XL** 以及纯结构逆折叠模型 **ProteinMPNN**（[[@dauparas2022Robust]]）在识别极高适应度变体与极劣破坏性突变时表现出相对更优的尾部抓取力。

## 表一：Zero-shot 替换突变 DMS 核心性能排行（摘自 Table 2，UniRef 校正均值）

| 模型家族 | 代表模型 | Spearman ($\uparrow$) | AUC ($\uparrow$) | MCC ($\uparrow$) | NDCG@10% ($\uparrow$) | Top 10% Recall ($\uparrow$) | 核心特征总结 |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **混合（Hybrid）** | **TranceptEVE L** | **0.456** | **0.751** | **0.356** | **0.786** | **0.230** | **综合第一名**：融合自回归推理与检索 MSA VAE（EVE）全局先验 |
| **比对（Alignment）** | **GEMME** | **0.455** | 0.749 | 0.352 | 0.777 | 0.211 | 基于演化树追踪与保守性上位矩阵的非神经轻量神作，与大模型几近打平 |
| **比对（Alignment）** | EVE (ensemble) | 0.439 | 0.741 | 0.342 | 0.783 | 0.230 | 贝叶斯潜在空间 VAE，临床与进化对齐极其稳健 |
| **蛋白语言（PLM）** | **VESPA** | **0.436** | 0.742 | 0.346 | 0.775 | 0.201 | 基于 ProtT5 表征的半监管微调序列预测器（在纯序列线中最强） |
| **混合（Hybrid）** | MSA Transformer (ens.) | 0.434 | 0.738 | 0.340 | 0.779 | 0.224 | 轴向注意力直接抽取 MSA 共进化耦合 |
| **混合（Hybrid）** | Tranception L | 0.434 | 0.739 | 0.341 | 0.779 | 0.220 | 自回归 Transformer 结合推理期 MSA 伪计数检索 |
| **逆折叠（Inverse Fold）** | **ESM-IF1** | **0.422** | 0.730 | 0.331 | 0.748 | 0.223 | 结构+序列条件化在热稳定性测试上表现强悍 |
| **比对（Alignment）** | DeepSequence (ens.) | 0.419 | 0.729 | 0.328 | 0.776 | 0.226 | 早期深度 VAE 演化概率基线 |
| **蛋白语言（PLM）** | ESM-1v (ens.) | 0.407 | 0.723 | 0.320 | 0.749 | 0.211 | 多模型集成无监督掩码打分 |
| **蛋白语言（PLM）** | **ESM-2 (15B)** | **0.401** | 0.720 | 0.314 | 0.759 | 0.208 | 参数量扩张达 150 亿后单序列零样本仍显著弱于显式读入 MSA 的模型 |
| **逆折叠（Inverse Fold）** | MIF-ST | 0.401 | 0.718 | 0.311 | 0.766 | 0.226 | — |
| **比对（Alignment）** | EVmutation | 0.395 | 0.716 | 0.305 | 0.777 | 0.222 | 成对 Potts/马尔可夫随机场，NDCG 表现亮眼 |
| **蛋白语言（PLM）** | ESM-1b / ProGen2 XL | 0.394 / 0.391 | 0.719 / 0.717 | 0.311 / 0.306 | 0.747 / 0.767 | 0.203 / 0.199 | ProGen2 XL（[[@madani2023Large]]）在 NDCG@10% 上相对高于同级 ESM |
| **蛋白语言（PLM）** | RITA XL / CARP (640M) | 0.372 / 0.368 | 0.707 / 0.701 | 0.293 / 0.285 | 0.751 / 0.748 | 0.193 / 0.208 | 卷积网络 CARP 与自回归 RITA 基线 |
| **比对（Alignment）** | WaveNet / Site-Indep. | 0.373 / 0.359 | 0.707 / 0.696 | 0.294 / 0.286 | 0.761 / 0.747 | 0.203 / 0.201 | — |
| **逆折叠（Inverse Fold）** | **ProteinMPNN** | **0.258** | 0.639 | 0.196 | 0.713 | 0.186 | 基于单一静态骨架噪声设计，极擅稳定折叠但不擅长捕捉功能催化/结合代价 |
| **蛋白语言（PLM）** | UniRep | 0.190 | 0.605 | 0.147 | 0.647 | 0.139 | 早期 mLSTM 语言模型 |

> [!important] 关键深度洞察：为什么 `ProteinMPNN` 零样本 Spearman 仅为 0.258？
> 在从头蛋白设计领域大放异彩的 [[@dauparas2022Robust]] 在整体 ProteinGym 上表现明显不及 ESM-IF1（0.422）与序列演化模型，根本原因在于两方面：**（1）训练目标差异**：ProteinMPNN 完全舍弃演化同源与功能背景，仅基于骨架局部几何做序列重构并刻意加入骨架噪声以促进“折叠稳定性”与天然残基恢复，因此在 ProteinGym 的 **Stability 子集上极强，但在 Binding、Activity（催化位点微调）和 Organismal Fitness 上往往把“进化必须保留的有害代价”或“变构调控位点”视为非最优热力学堆积而打错分**；**（2）静态骨架假设**：许多点突变依赖微小的局部重排乃至水分子介入，固定刚性骨架的逆折叠对此天然失敏。

## 表二：Supervised 监督替换基准对比（摘自 Table 3，三套 5-fold CV 均值）

| 模型类型 | 输入表征 / 架构 | Contig. Spearman ($\uparrow$) | Modulo Spearman ($\uparrow$) | Random Spearman ($\uparrow$) | **Avg. Spearman ($\uparrow$)** | Contig. MSE ($\downarrow$) | Avg. MSE ($\downarrow$) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **One-Hot (OHE)** | None（纯位置独热） | 0.064 | 0.027 | 0.579 | **0.224** | 1.158 | 1.061 |
| **零样本特征 + 岭回归** | ESM-1v Embeddings | 0.481 | 0.506 | 0.639 | **0.542** | 0.937 | 0.787 |
| **零样本特征 + 岭回归** | MSAT Embeddings | 0.525 | 0.538 | 0.642 | **0.568** | 0.836 | 0.735 |
| **零样本特征 + 岭回归** | Tranception Embeddings | 0.490 | 0.526 | 0.696 | **0.571** | 0.972 | 0.769 |
| **零样本分数组合（线性）** | DeepSeq / ESM-1v / MSAT / Tranception / TranceptEVE (Score + OHE) | 0.400–0.441 | 0.400–0.440 | 0.521–0.550 | **0.440–0.477** | 0.953–0.985 | 0.870–0.897 |
| **半监督非参数 Transformer** | **ProteinNPT** | **0.547** | **0.564** | **0.730** | **0.613** | **0.820** | **0.683** |

- **核心结论**：纯粹在序列 OHE 上训练监督模型，只要离开 Random 划分就会在 Contiguous（0.064）和 Modulo（0.027）测试上彻底失效（几乎随机猜测）；而基于预训练模型嵌入向量（Embeddings）优于单纯拼接零样本预测分数（0.542–0.571 vs 0.440–0.477）；真正将序列内部交叉表征与同数据集实验标签在非参数注意力框架中联合协同建模的 **ProteinNPT**，成为所有监督评测划分中的全能第一（Avg. Spearman **0.613**，Avg. MSE **0.683**）。

## 表三：Zero-shot Indel（插入/缺失）基准对比（摘自 Table 4）

| 模型家族 | 模型名称 | Library DMS Spearman ($\uparrow$) | Designed / Natural DMS Spearman ($\uparrow$) | All Indel Spearman ($\uparrow$) | **All AUC ($\uparrow$)** |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **自回归 PLM** | **ProGen2 M** | **0.472** | 0.205 | **0.465** | **0.776** |
| **自回归 PLM** | **RITA L** | 0.443 | 0.519 | **0.457** | 0.773 |
| **混合检索** | **TranceptEVE M** | 0.426 | **0.587** | 0.424 | 0.754 |
| **混合检索** | Tranception L / M | 0.387 / 0.395 | 0.563 / 0.544 | 0.395 / 0.394 | 0.741 / 0.733 |
| **比对模型** | HMM | 0.373 | 0.518 | 0.389 | 0.744 |
| **比对模型** | WaveNet / PROVEAN | 0.323 / 0.306 | **0.597** / 0.585 | 0.368 / 0.347 | 0.720 / 0.725 |
| **自回归 PLM** | ProtGPT2 | 0.185 | 0.128 | 0.191 | 0.620 |

- **关键分离现象**：在 **Designed/Natural Indel**（例如天然微蛋白及合成诱导库片段长度变化）方面，结合检索比对机制的模型（`WaveNet` 0.597、`TranceptEVE M` 0.587）大幅超越纯单序列自回归大模型（`ProGen2 M` 剧跌至 0.205），而后者仅在大规模微扰突变扫描文库（`Library` 0.472）中表现较优——提示当前大语言模型对变长序列的结构重折适应度预测存在严重域偏（domain shift）。

![UniRef聚类校正前后的榜单稳定性与多指标相关比较](../attachments/Zotero/notin2023ProteinGym/AppFigA1_ZeroShot_Clustering_NDCG.png)

> [!info] Appendix Figure A1 深度解图：聚类校正方法稳健性与排序鲁棒性验证
> - **AppFig A1**：对比未加权算术均值与“按 UniRef90 家族簇加权”校正以及“直接对不同蛋白族先分组再算相关”等多种度量口径时，各大主流方法簇的相对阶梯排序（`TranceptEVE L ≈ GEMME > EVE / VESPA / MSAT / Tranception > ESM-IF1 / ESM-2 15B > ProteinMPNN`）保持高度一致，验证了 ProteinGym 统计汇总方式不受特定单一实验数据集过多污染的数学稳健性。

---

# 5. 学术评价：贡献、局限与领域警示（Appendix A.2 总结）

## 核心学术贡献（Strengths）
1. **统一标准与工程除障**：不仅公开 2.7M 条高质量清理后的序列–功能与临床对应集，还把原本互相隔离的 70+ 模型的 MSA 检索文件、PDB/AF2 预测结构和长度截断打分接口全盘封装进同一套 Python 生态与可视化网页，大幅终结了论文之间“各自洗测试集各说各话”的混乱局面。
2. **揭示“缩放定律（Scaling Law）失效区”与演化先验的核心价值**：ProteinGym 实打实地给蛋白大模型领域降了一盆清醒的冷水——当模型仅仅在单体自然序列上无监督扩容到 150 亿参数（[[@lin2023Evolutionaryscale]] ESM-2 15B，Spearman 0.401），其单序列适应度理解仍被参数小几个数量级、甚至零参数神经训练的演化比对模型 **GEMME (0.455)** 与 **EVE (0.439)** 轻松击败，证明了在缺乏显式进化上下文（MSA）检索或混合推理条件下，纯自回归/MLM 语言模型的容量效率远未触及同源比对信号的天花板。
3. **直面监督外推现实**：以 Contiguous / Modulo 五折切分击破了传统的 Random 切分幻觉，树立了检验表征通用泛化的金标准。

## 局限性与数据隐患（Limitations，见 Appendix A.2）
1. **DMS 测量噪音、动态范围截断（Floor/Ceiling Effect）与异质预处理**：不同实验室在算术富集分数（enrichment ratio）计算、测序深度阈值过滤上标准不一；而且高通量测定往往在活性过高或过低端出现饱和效应，直接压低理论上能触及的 Spearman 上界（即模型分永远不可能达到 1.0）。
2. **蛋白种类与实验偏倚（Bias）**：DMS 试验天平严重向易高通量测定的病毒包膜、抗体/纳米抗体、已知催化小酶以及**耐受酵母/细菌胞内展示的球状可溶蛋白**倾斜，几乎排除膜蛋白大型机器与本质无序蛋白（IDPs）。此外很多测定只反应“单一指标（如结合或荧光强度）”而非完整的生理适合度（organismal fitness）。
3. **ClinVar 临床数据集的双向循环偏倚（Circularity, Grimm et al. 2015）**：作者坦率警告，不仅监督训练容易发生基因/家族内部信息泄露，即便对**无监督模型（zero-shot）**而言，ClinVar 的人类病理专家分级指南（ACMG 标准）本身就把“物种演化保守性”作为辅助诊断规则之一——这意味着进化建模分数与 ClinVar 金标准之间原本就存在先天的规则耦合环。
4. **仅聚焦编码区突变与单链表达**：ProteinGym v1.0 尚未涵盖非编码调控区（UTR、内含子、启动子）变异，也主要反映独立单体分子的行为，对多聚体复合物长程别构协作的评估仍有限。

---

# 6. 谱系定位与关键术语表

## 蛋白质适应度基准谱系定位
```text
[EVmutation (2017, 26 DMS)] ──> [DeepSequence (2018, 38 DMS)] ──> [ProteinGym v0.1 (2022, 87 Sub)] ──> [ProteinGym v1.0 (2023)]
                                                                                                         217 Sub + 66 Indel + 63k ClinVar + 70+ Baselines
```

## 核心术语表（Bilingual Glossary）
- **DMS (Deep Mutational Scanning，深度突变扫描)**：将海量饱和单点或组合突变库导入细胞展示、生长竞争或荧光分选体系，结合高通量测序（NGS）定量反推出上万乃至十万级变体的相对生物适合度（fitness）。
- **Contiguous 5-fold CV（连续切片交叉验证）**：把蛋白质氨基酸主键线性切成 5 块连续区段，用其中 4 块上的突变训练，预测第 5 块“未见过序列区域”内突变的适应度效应——检验模型向新表位/新结构域真实外推能力的最高标尺。
- **NDCG@10% (Normalized Discounted Cumulative Gain at top 10%)**：信息检索加权排序指标，重点评估模型预测分数排在最顶部前 10% 的候选突变体与真实最高实验活性变体吻合程度（特别适合定向进化与筛选预算有限蛋白设计的痛点）。
- **TranceptEVE**：将自回归蛋白 Transformer 结合推断期 MSA 检索（Tranception）与家族特异性变分自编码器（EVE）先验概率融合的混合框架，兼得零样本单序列适应与深层同源协同耦合捕捉。

---

# 7. 自测与思考题（Active Recall）

> [!question] Q1：为什么 ProteinGym 设计了 `UniRef 聚类纠正平均` 与 `Contiguous / Modulo / Random` 三套监督划分，而不是使用常规的全局算术平均和随机 80/20 划分？
> > [!success]- 查看解析
> > 1. **聚类纠正平均**：由于科学文献中热门蛋白族（如 GFP、P53、泛素、SARS-CoV-2 RBD）反复被测定产生大量重名或高度同源的 DMS，直接平均会让总分退化成“这少数蛋白谁调得好”。按 UniRef 簇等权合并后，能真实体现模型跨广大蛋白质结构空间的泛化能力。
> > 2. **三向 CV 划分**：如果只做 Random 划分，一个纯记位置的 One-Hot 编码（OHE）模型都能凭借“同一个位点换另一种氨基酸或相邻点耦合记忆”骗取 **0.579** 的 Spearman；一旦改做 `Contiguous`（0.064）或 `Modulo`（0.027）划断外推测试，浅层位置过拟合原形毕露，真正掌握物化与进化表示的模型（如 **ProteinNPT** 0.547/0.564）优势才得以显现。

> [!question] Q2：在 ProteinGym 榜单中，为什么基于 150 亿参数的单序列模型 `ESM-2 (15B)` 零样本平均 Spearman（0.401）反而比“无需参数微调的轻量对比演化算法 `GEMME`（0.455）”低了超过 0.05？且为何 `ProteinMPNN` 跌到了 0.258？
> > [!success]- 查看解析
> > 1. **ESM-2 vs GEMME**：当输入仅包含单条野生型序列而不利用多序列比对（MSA）时，单序列 PLM 必须把跨万个蛋白质超家族的模糊共进化知识全部死记硬背地压缩进权重里；对于特定同源家族中微小且关键的功能特异性上位约束，`GEMME`（以及 `EVE`、`TranceptEVE`）直接针对目标家族展开精确进化树深度分析与局部残基共变建模，信息密度与针对性远胜“一刀切”通用大模型单序列概率分布。
> > 2. **ProteinMPNN 落差**：它本质上是“在固定骨架上追求高热力学热稳定性的序列恢复器”（刻意引入加噪骨架与低温度），极擅识别破坏折叠核的错误残基，因此其优势局限在 **Stability** 赛道；在演化功能代价巨大（活性口袋催化残基通常热力学亚稳）、变构调控或宿主–受体特异性表面，热力学稳定往往跟高功能相悖，导致整体 Spearman 大跌。

> [!question] Q3：仔细对比 Figure 2B 中的 `NDCG@10%` 与全谱 `Spearman`：你在工业酶定向改造中“每轮只能合成测试 20 个顶尖突变”，应该如何借助 ProteinGym 结果挑模型？
> > [!success]- 查看解析
> > 当实际实验预算极窄（只要挑对头部最优 10% 甚至前几条高增益变体，不需要精确把各种死掉的零活性突变从低排到更低）时，不能仅仅迷信 Spearman 总分，而必须盯紧 **`NDCG@10%` 与 `Top 10% Recall`**。例如在 Fig 2B 中，**EVmutation**、**ProGen2 XL** 甚至结合 **ProteinMPNN** 在头部高增益富集区间的表现相对其全谱 Spearman 排名显著提升；最佳实战策略是用 **TranceptEVE L** 或 **ProteinNPT**（若有首轮少量实测标签监督）配合针对热稳定性的 **ESM-IF1 / ProteinMPNN** 做双端筛选，避开只刷假稳定低活性的陷阱。

> [!question] Q4：ClinVar 数据集上的基准测试为何存在即便是无监督（zero-shot）模型也无法完全豁免的“循环论证（Circularity）”隐患？
> > [!success]- 查看解析
> > 根据 Grimm et al. (2015) 及本文附录 A.2 的拆解，监督类预测器在 ClinVar 中面临同基因其他位点的显式标签数据泄露；而即使是完全不接触疾病临床标签的**无监督/进化比对模型（如 EVE、GEMME、ESM）**，在评估其 ClinVar AUC 时也会被“标签自身产生机制”所偏置——因为临床遗传学家和 ACMG 分类指南当年将 ClinVar 变异归类为致病或良性时，**早已直接把跨物种演化保守性（如 PhyloP/SIFT/PolyPhen 逻辑）作为核心判定证据**，这等于用同源保守性特征去考基于同源演化构造出来的统计模型，不可避免会系统性地高估进化打分器相对于纯生物物理/动力学模型在临床数据集上的优势。

---

# 个人思考与研究关联
- 如果将本仓库的 `[[@madani2023Large]]`（ProGen2）、`[[@lin2023Evolutionaryscale]]`（ESM-2）、`[[@dauparas2022Robust]]`（ProteinMPNN）与后来的 `[[@hayes2025Simulating]]`（ESM3）串联阅读，ProteinGym v1.0 恰好给出了这三类路线各自真实能力光谱的定量标尺：没有无敌的单一工具，**热稳定性重于结构逆折叠，功能耦合与适应性演化重于混合 MSA 与监督检索模型**。

## 4. PDF 高亮批注同步区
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
