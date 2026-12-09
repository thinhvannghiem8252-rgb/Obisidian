---
title: "De novo design of high-affinity protein binders with AlphaProteo"
tags:
  - Literature/ProteinDesign
authors:
  - "Vinicius Zambaldi"
  - "David La"
  - "Alexander E. Chu"
  - "Harshnira Patani"
  - "Amy E. Danson"
  - "Tristan O. C. Kwan"
  - "Thomas Frerix"
  - "Rosalia G. Schneider"
  - "David Saxton"
  - "Ashok Thillaisundaram"
  - "Zachary Wu"
  - "Isabel Moraes"
  - "Oskar Lange"
  - "Eliseo Papa"
  - "Gabriella Stanton"
  - "Victor Martin"
  - "Sukhdeep Singh"
  - "Lai H. Wong"
  - "Russ Bates"
  - "Simon A. Kohl"
  - "Josh Abramson"
  - "Andrew W. Senior"
  - "Yilmaz Alguel"
  - "Mary Y. Wu"
  - "Irene M. Aspalter"
  - "Katie Bentley"
  - "David L. V. Bauer"
  - "Peter Cherepanov"
  - "Demis Hassabis"
  - "Pushmeet Kohli"
  - "Rob Fergus"
  - "Jue Wang"
journal: ""
year: 2024
published: 2024-09-05
doi: ""
status: "精读完成"
related:
  - "[[@watson2023Novo]]"
  - "[[@abramson2024Accurate]]"
  - "[[@pacesa2025Oneshot]]"
  - "[[@bennett2023Improving]]"
collections:
  - "从头蛋白设计/6. 五大核心功能应用赛道（2023–2026 前沿）/6.1 通用结合蛋白（One-shot Binders）"
citekey: zambaldi2024Novo
zotero-key: J582D2K9
zotero_uri: zotero://select/library/items/J582D2K9
---

# De novo design of high-affinity protein binders with AlphaProteo

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/J582D2K9)
> - **PDF 附件**：[arxiv_2409.08022.pdf](file:///C:/Users/yang/Zotero/storage/QISK7NYC/arxiv_2409.08022.pdf)
> - **Citekey**：`@zambaldi2024Novo`
> - **发表状态**：Google DeepMind 技术报告（`arXiv:2409.08022v1`，2024-09-05；无正式期刊卷期与 DOI）

> [!abstract] 文献精要（Executive Summary）
> 本技术报告由 Google DeepMind 团队发布，推出面向高亲和力蛋白结合子（binder）从头设计的机器学习系统 **AlphaProteo**。与依赖“大规模随机建库（$10^4$–$10^5$ 克隆）+ 多轮定点突变/亲和力成熟”的传统物理/早期深度学习流程不同，AlphaProteo 在 PDB 实验结构与大规模 AlphaFold（[[@jumper2021Highly]] / [[@abramson2024Accurate]]）预测结构上联合训练，并集成改进后的 **AlphaFold 3（AF3）** 复合物置信度筛选器，在**仅筛选不到 200 个（通常 31–94 个）零样本（zero-shot）设计且不经任何后续实验优化**的前提下，在 **8 个生物医学重要靶标中的 7 个**（BHRF1、SARS-CoV-2 Spike RBD、IL-7Rα、PD-L1、TrkA、IL-17A、VEGF-A）上稳定获得纳摩尔至皮摩尔级强结合子（最佳 $K_D$ 高达 **82 pM**）。其中 **VEGF-A** 尚属首次通过纯从头计算获得微摩尔以下强结合子（$K_D = 0.48\text{ nM}$，细胞功能活性超越等摩尔商业抗体贝伐珠单抗 bevacizumab）；而在 **BHRF1、IL-7Rα、PD-L1、TrkA** 4 个共有靶标上，未经优化的 AlphaProteo 结合子亲和力已直接超过文献中**历经实验亲和力成熟优化后**的最佳从头设计。

---

# 1. 研究背景与核心科学问题

在生物医学与合成生物学中，快速按需制造针对任意靶标蛋白的高特异性、高亲和力结合分子（binders）是疾病诊断、中和抗体替代和靶向治疗的基础能力：
1. **传统路径与早期的“数量换质量”困境**：早期从头蛋白结合子设计（如以 RifDock + Rosetta 为代表的 [[@cao2022Design]]）通常需要合成数万至十万级寡核苷酸库（例如对 IL-7Rα、PD-L1、TrkA、SARS-CoV-2 筛选 $14{,}912$ 至 $100{,}000$ 个设计），且命中率往往低于 $0.2\%$，初始结合亲和力常在数百纳摩尔至微摩尔区间，还必须追加定点饱和突变（SSM）与组合文库（affinity maturation）才能进入实用区间。
2. **扩散模型时代的新瓶颈**：以 [[@watson2023Novo]]（RFdiffusion）+ [[@dauparas2022Robust]]（ProteinMPNN）+ [[@bennett2023Improving]]（AF2 initial guess 筛选）为代表的第一代深度生成管线将每靶标测试通量大幅压低到 $\sim 95$ 个设计，将命中率提升至 $6\%$–$34\%$；但在 **TrkA**、强极性扁平表位或 **VEGF-A** 等同源二聚体难靶标上，RFdiffusion 仍常表现为亲和力不足（如 TrkA 实测 HTRF $K_D = 370\text{ nM}$ 且酵母展示验证 $0/95$）或直接受挫。
3. **AlphaProteo 的核心目标**：探索当生成模型与复合物结构过滤器深度耦合后，能否仅凭借**一轮中通量测试（medium-throughput single-round screening，几十到两百条序列）**，就以零样本（zero-shot）方式稳定输出可直接在细胞功能与病毒中和中“开箱即用（ready-to-use）”的亚纳摩尔/皮摩尔结合子——甚至超越历史上耗时数月优化后的从头结合子。

---

# 2. 方法体系与整体工作流（Method Architecture）

> [!warning] 信息公开边界说明（重要限制）
> 出于生物安全与商业考量，本文是一篇**性能评测与实验验证导向的技术报告**：作者明确说明**不公开 AlphaProteo 生成模型的具体网络架构、损失函数细节、超参数、训练采样配方及代码权重**（Section S1/S2 仅披露训练数据来源与评测流程）。可复核的方法学组成与筛选准则归纳如下。

1. **输入条件设定（Zero-shot Conditioning）**：
   - 输入为靶标蛋白（target）的三维骨架结构（源自高分辨晶体结构，部分体系按 [[@watson2023Novo]] 规范定义，Table S1）及指定结合区域的热点残基（hotspot residues，4–6 个位于天然配体界面或功能表位处的残基）；对 `SC2RBD` 的其中 $47$ 个设计还额外测试了**无热点（no-hotspot）无条件生成**（表 S2 中标为 $\dagger$）。
   - 预设生成结合子长度为 **50–140 个氨基酸**，生成阶段协同产出骨架结构与氨基酸序列，而非单纯“仅骨架生成后再接独立序列逆折叠”（文中暗示联合生成模型 v1 与迭代升级版 v2，但在技术细节部分未披露是全原子扩散、流匹配还是自回归联合建模）。
2. **双阶段训练数据策略**：
   - 使用蛋白质数据库（PDB）中的真实蛋白复合物与单体结构；
   - 大规模引入 **AlphaFold 预测结构库（AFDB / AF 预测结构增强）**，扩大序列–结构–界面构象几何先验。
3. **基于 AlphaFold 3 的全新体内前代理筛选基准（In Silico AF3 Benchmark）**：
   - 作者先前的 [[@bennett2023Improving]] 基准依赖 **AF2 initial guess (AF2ig)** 的三维判据：$\text{interchain pAE} < 10$、$\text{binder-aligned binder RMSD} < 1\text{ Å}$、$\text{pLDDT} > 80$。
   - 在 Section S2.2 中，作者利用 [[@cao2022Design]] 公开发表的 **640,000 个未经 AF2/AF3 预过滤的实验测试结合子数据集（覆盖 11 个靶标）**，以单序列无 MSA、靶标作为模板（5 个扩散头样本中取 $0.8\,\text{iptm} + 0.2\,\text{ptm}$ 最高分）方式运行 [[@abramson2024Accurate]]（AF3），在网格搜索后确立了与 $4000\text{ nM}$ 结合成功率显著更相关的新组合过滤标准（Figure S1B–C）：
     - 界面最小预测对齐误差：$\min(\text{pAE}_{\text{interaction}}) < 1.5$；
     - 整体预测 TM 分数：$\text{pTM} > 0.8$；
     - 设计模型与预测复合物 RMSD：$\text{complex RMSD} < 2.5\text{ Å}$。
   - 为验证不是在重复训练集中已知结合子，作者用 Pairwise TM-score 聚类检验多样性，并用 `pHMMER`（bit-score $< 50$ vs UniRef50）评估新颖性（Figure S1D）。

---

# 3. 实验设计与全套 8 靶标定量性能验证

作者选取了 **8 个极具生物医学与药物研发挑战性的靶标蛋白**（前人可比基线与难靶标兼具），涵盖病毒糖蛋白/抗凋亡因子、细胞因子受体、免疫检查点、神经生长因子受体及炎症/血管生成二聚体。

![AlphaProteo工作流架构与八靶标实验成功率和亲和力全景对比](../attachments/Zotero/zambaldi2024Novo/Fig1_AlphaProteo_Overview_Performance.png)

> [!info] Figure 1 深度解图：工作流总览与跨方法实验跃升
> - **Fig 1A–C**：AlphaProteo 仅以“靶标蛋白三维结构 + 指定热点残基”为输入（如 `SC2RBD`、`IL-7Rα`、`PD-L1`、`TrkA`、`VEGF-A`、`IL-17A`、`BHRF1` 与失败靶标 `TNFα`），经历模型生成与 AF3 等物理/置信筛选后，每靶标仅送检 **63–172** 个设计进行单一轮次**酵母表面展示（YSD）**初筛 + 大肠杆菌可溶表达纯化 + **均相时间分辨荧光（HTRF）** 平衡解离常数测定。
> - **Fig 1D（实验成功率对比）**：在 **7 个成功靶标**上，AlphaProteo 成功率全部超过 $5\%$，其中 6 个超过 $10\%$、5 个超过 $20\%$，范围从 `TrkA` 的 $9\%$ 至 `BHRF1` 的 $88\%$。反观早年 [[@cao2022Design]] 需要测 $\sim 15{,}000$ 条基因（成功率 $<0.2\%$），即便是同一实验室内按严格一致口径复现的 [[@watson2023Novo]]（RFdiffusion），在 `TrkA` 上的 YSD 验证成功率为 $0/95$（$0\%$）。
> - **Fig 1E（最佳结合亲和力 $K_D$ 跃升）**：AlphaProteo 全线压低最佳结合子 $K_D$ 至皮摩尔/低纳摩尔区间，不仅在未优化组比竞争基线强 **3 至 300 倍**，甚至在 `BHRF1`（$8.5\text{ nM}$ vs $16\text{ nM}$）、`IL-7Rα`（$82\text{ pM}$ vs $0.31\text{ nM}$）、`PD-L1`（$0.18\text{ nM}$ vs $0.65\text{ nM}$）和 `TrkA`（$0.96\text{ nM}$ vs $1.4\text{ nM}$）上，**纯零样本一次通过即击败了历史上经过实验突变亲和力成熟优化的最佳设计**！

## 多靶标综合战绩与对照组汇总表（整合 Table 1、Table S2、Table S3）

| 靶标蛋白 | 生物医学功能 / 难点特征 | AlphaProteo 成功率（汇总 / 测试数） | AlphaProteo 最佳 $K_D$（nM） | RFdiffusion 本研究实测 YSD 成功率 / HTRF $K_D$ | 其他计算方法最佳未优化 $K_D$ / 优化后最佳 $K_D$ |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **BHRF1** | EBV 病毒 Bcl-2 同源物，疏水凹槽表位 | **88%**（83/94，v1） | **8.5 nM** | — | $58\text{ nM}$ (n=17) / $16^*\text{ nM}$ |
| **SC2RBD** | SARS-CoV-2 刺突蛋白 RBD（ACE2 结合面；高度易变表位） | **12%**（v1 8.5%；无热点 $\dagger$ 8.5%；改用优化过滤器后 **29%**） | **26 nM**（无热点组；有热点 v1 $30\text{ nM}$） | — | $100\text{ nM}$ (n=100,000) / $16^*\text{ nM}$ |
| **IL-7Rα** | 白介素-7 受体（强极性/电荷相互作用表位，免疫调节） | **25%**（23/94，v1 24.5%） | **0.082 nM (82 pM)** | $16.8\%$（16/95）/ $14.1^*\text{ nM}$ | $3\text{ nM}$ (n=14,912) / $0.31\text{ nM}$ |
| **PD-L1** | 免疫检查点分子（偏扁平疏水 $\beta$-折叠界面） | **15%**（v1 9.6%，优化过滤器 16.1%，**v2 26.5%**） | **0.18 nM**（v2） | $12.6\%$（12/95）/ $1.56^*\text{ nM}$ | $0.9\text{ nM}$ (n=16) / $0.65\text{ nM}$ |
| **TrkA** | 神经营养因子受体（早期最难的混合极性小表面凹槽靶标） | **9%**（v1 9.6%，v2 8.1%） | **0.96 nM**（v1） | **$0.0\%$**（0/95）/ $370^*\text{ nM}$ | $3000\text{ nM}$ (n=14,982) / $1.4\text{ nM}$ |
| **IL-17A** | 同源二聚体促炎细胞因子（自身免疫病靶点） | **14%**（9/63，v1 14.3%） | **8.4 nM** | — | $47\text{ nM}$ (n=15,000) / **$0.01\text{ nM}$** |
| **VEGF-A** | 同源二聚体血管生成关键因子（无成功从头计算先例） | **33%**（31/94，v1） | **0.48 nM** | — | 文献无成功计算从头设计先例 |
| **TNFα** | 强极性同源三聚体促炎因子（跨亚基凹槽界面） | **0%**（0/54；v1 0/30 + v2 0/24） | 未测得结合子 | — | 文献无计算从头设计先例 |

> 注：RFdiffusion 在“其他实验测定口径（Table S2 ‘published’）”中基于 BLI 的数据为 IL-7Rα $33.7\%$ ($30\text{ nM}$)、PD-L1 $12.6\%$ ($1400\text{ nM}$)、TrkA $6.3\%$ ($328\text{ nM}$)；而在本报告采用统一 YSD + 溶液平衡 HTRF 重测后，因 BLI 存在表面多位点/重构伪影差异或亲和力下限，部分数值（如 PD-L1 对照从 $1400\text{ nM}$ 修正为 $1.56\text{ nM}$）在统一实验口径下更公正可比（Section S4 详述了两种实验测定法差异）。此外 Table S3 显示：送入大肠杆菌可溶表达的 YSD 命中设计中，除 TrkA ($5/10$) 外，其余靶标表达成功率高达 **$93\%$–$100\%$**，全部表达产物中有 **$43\%$–$100\%$**（IL-7Rα 与 BHRF1 为 $100\%$）保留溶液相 HTRF 结合，绝大多数表现为单体高度热稳定蛋白（熔解温度 $T_m > 95^\circ\text{C}$）。

---

# 4. 生化结合动力学、特异度与结构多样性精析

![HTRF与SPR动力学曲线验证高亲和力及总计9株亚纳摩尔结合子](../attachments/Zotero/zambaldi2024Novo/Fig2_Biochemical_SPR_HTRF_Binders.png)

> [!info] Figure 2 深度解图：独立溶液态 HTRF 与 SPR 双重交叉验证
> - **Fig 2A–E**：HTRF 平衡解离滴定曲线展示跨靶标极高的信噪比与明确平台区。全研究总计在 4 个靶标上斩获 **9 个亚纳摩尔级（$<1\text{ nM}$）结合子**：`IL-7Rα` 4 株（最佳 `IL7RA_70`，$K_D = 82\text{ pM}$）、`PD-L1` 2 株（最佳 `GDM_PDL1_205`，$K_D = 0.18\text{ nM}$）、`TrkA` 1 株（`GDM_TrkA_50`，$K_D = 0.96\text{ nM}$）、`VEGF-A` 2 株（最佳 `GDM_VEGFA_54` 等，$K_D = 0.48\text{ nM}$）。
> - **Fig 2F–H（SPR 交叉核对）**：对部分样本加测单循环动力学/多浓度 SPR 验证：`GDM_IL7RA_70` 与 `GDM_VEGFA_71` 等呈现极其缓慢的解离速率（$k_{\text{off}}$ 极小，长停留时间），彻底排除了荧光干扰或非特异性聚集假阳性。

![结合特异性矩阵、序列骨架新颖性与结构多样性散点图](../attachments/Zotero/zambaldi2024Novo/Fig3_Specificity_And_Diversity.png)

> [!info] Figure 3 深度解图：热图正交特异性、骨架新颖性与多样性验证
> - **Fig 3A（全靶标矩阵 HTRF 交叉反应测试）**：挑选 21 个高亲和力结合子对 7 个靶标交叉检测，对角线极其干净，仅 `GDM_SC2RBD_109` 与同为多抗结合热点的 BHRF1 或脱靶区呈现微弱交叉或局部识别差异，证明 AlphaProteo 并非靠“泛黏性疏水斑”获得假阳性结合。
> - **Fig 3B–C（新颖性与非同源性验证）**：通过 TM-align 检索 PDB（如对比天然 IL-7、PD-1、NGF 及已知 VEGF 结合体）以及 `pHMMER` 对比 UniRef50，AlphaProteo 设计的结合子折叠类型丰富（含螺旋束及混合 $\alpha/\beta$ 拓扑，如 VEGF-A 结合子），序列上在自然界无显著同源物（bit-score $<50$），结构上与对应天然配体的相互作用模体也保持低 TM-score 差异，属于真正的**从头创造（de novo）**序列与几何拓扑，而非训练集记忆复制。

---

# 5. 功能性生物医学应用：SARS-CoV-2 广泛中和与 VEGF-A 信号阻断

结合子除了“黏得住”，还必须能精确定向锚定关键功能表位（epitope）并产生生理学竞争抑制：

![SARS-CoV-2全谱活病毒中和与VEGF-A磷酸化及血管出芽抑制实验](../attachments/Zotero/zambaldi2024Novo/Fig4_SARS_CoV2_VEGF_Inhibition.png)

> [!info] Figure 4 深度解图：体外/细胞层次功能验证与临床抗体级性能对比
> - **Fig 4A–C（SARS-CoV-2 广谱活病毒中和，Table S4）**：
>   - 作者测试设计结合子对多种奥密克戎（Omicron）演化毒株的中和活性。`GDM_SC2RBD_50` 阻断原始毒株（Ancestral）的 $\text{EC}_{50}$ 达到 **$0.089\text{ }\mu\text{M}$**（重复 $0.090\text{ }\mu\text{M}$）；
>   - 更重要的是，面向 `BA.1` 时 `GDM_SC2RBD_27` 与 `_104` 仍维持 $0.167\text{–}0.405\text{ }\mu\text{M}$ 效力；而 `GDM_SC2RBD_104` 在 `XBB.1.5` 保持 $1.96\text{–}2.54\text{ }\mu\text{M}$ 中和活性，`GDM_SC2RBD_11` 对免疫逃逸株 `JN.1` 依然保留 **$1.019\text{ }\mu\text{M}$** 抑制能力。这说明小尺度（70–100 aa）从头结合子能够紧密贴合受限的 ACE2 核心功能界面，天然不易因周边抗体逃逸突变而全盘失效。
> - **Fig 4D–E（VEGF-A 细胞功能阻断超越 Bevacizumab）**：
>   - 利用 AlphaLISA 测定人源细胞系（HUVECs）中 VEGFR2 Tyr1175 位点磷酸化与 Erk1/2 下游信号阻断，**多种单体 AlphaProteo VEGF-A 结合子在等摩尔浓度下对信号抑制效果优于临床金标准单抗贝伐珠单抗（bevacizumab）与对照抗体 Aflibercept**（注：其高亲和力且仅单价小尺寸高摩尔比优势在抑制中十分突出）。
>   - **Fig 4F–G（人脐静脉内皮细胞 3D 血管生成出芽实验 HUVEC sprouting assay）**：在模拟实体瘤促血管生成微环境中，AlphaProteo 设计的结合子（如 `GDM_VEGFA_54` 等）以剂量依赖形式显著压缩内皮出芽长度与管腔密度，达到甚至超过临床抗体对照水平。

---

# 6. 实验结构原子级验证与内部基准测试深度复盘

为了确认“高亲和力 + 高活性”确实源自模型设想的原子级界面氢键与疏水互补，团队解析了 4 套低温电镜（Cryo-EM）复合物与 1 套高分辨 X 射线晶体结构：

![四套SC2RBD电镜结构与VEGF-A结合子2.56埃晶体结构精准原子级叠加](../attachments/Zotero/zambaldi2024Novo/Fig5_CryoEM_Crystal_Structures.png)

> [!info] Figure 5 深度解图：Cryo-EM（4.5–6.0 Å）与 X-ray（2.56 Å）原子级吻合实证
> - **Fig 5A–D（4 套 SARS-CoV-2 Spike 三聚体复合物 Cryo-EM，Table S5）**：`SC2RBD_11`（$4.7\text{ Å}$）、`SC2RBD_50`（$4.6\text{ Å}$）、`SC2RBD_104`（$6.0\text{ Å}$）与 `SC2RBD_129`（$4.5\text{ Å}$）均严丝合缝结合在 RBD 的预设目标界面上，复合物实测与设计模型的界面 Cα RMSD 介于 $0.84\text{–}3.14\text{ Å}$（单体拓扑几乎零偏差），并证实它们以不同对接姿态精准阻塞 ACE2 结合面。
> - **Fig 5E–G（`GDM_VEGFA_71 / VEGF-A` $2.56\text{ Å}$ X 射线共晶结构，PDB/Table S6）**：
>   - 空间群为 $P 4_1 2_1 2$，Rwork/Rfree $= 0.225 / 0.227$；
>   - 设计结合子单体全原子（/主链）精确复现设计构象（单体 $\text{RMSD} = 0.78\text{ Å}$，整体复合物仅 **$1.65\text{ Å}$**）；
>   - **关键极性氢键精准命中（Fig 5G）**：VEGF-A 表面的极性残基 **His24** 侧链与设计结合子 **Tyr12** 形成的跨界面关键极性氢键在电子密度图中清晰可辨、位置完全重合——这标志着早期计算蛋白设计最脆弱的“包埋极性氢键精确配位”难点已被联合端到端深度生成与 AF3 过滤联合攻克。

![AF2ig与AF3体内前筛选基准对比及多样性新颖性校正曲线](../attachments/Zotero/zambaldi2024Novo/SuppFig1_AF3_Binder_Benchmark.png)

> [!info] Supplementary Figure 1 深度解图：为何用 AF3 取代 AF2ig 作为黄金滤波器
> - **Fig S1A（9/5 靶标 AF2ig 基准）**：在沿用 [[@watson2023Novo]] 的 AF2ig 判据（IL-7Rα, PD-L1, TrkA, InsulinR, HA-H1）时，AlphaProteo v2 在 **4/5** 靶标上计算成功率击败 RFdiffusion（noise=0/1）。
> - **Fig S1B（64 万样本溯源校验）**：在无偏差大库（[[@cao2022Design]] 11 靶标）排名前 1% 的富集对比显示，AF3 衍生组合标准（$\min\text{pAE}_{\text{int}} < 1.5,\ \text{pTM} > 0.8,\ \text{complex RMSD} < 2.5\text{ Å}$）相比 AF2ig 对实验真阳性具有显著更高的区分富集力。
> - **Fig S1C–D（AF3 9 靶标基准与去重/新颖性检验）**：在 AF3 新基准下，AlphaProteo v2 在**全部 9 个测试靶标**上的计算通过率均稳居 RFdiffusion 之上；即使按序列/结构多样性聚类或限定与 UniRef50 低序列相似性（bit-score $<50$），领先优势依然稳固成立。

![八靶标实验测试总体成功率分布与无热点生成对比](../attachments/Zotero/zambaldi2024Novo/SuppFig2_Success_Rate_Distribution.png)

> [!info] Supplementary Figure 2 深度解图：模型迭代与表位难度的统计全景
> - 展示了不同模型版本（v1、v1+新滤波器、v2）与 RFdiffusion 在相同实验体系下的成功率对照柱状图：在 `SC2RBD` 与 `PD-L1` 中仅改进滤波器（特别是纳入更严格的 AF3 界定）就将成功率翻倍甚至翻三倍（SC2RBD $8.5\% \to 29\%$）；而升级生成器至 v2 将 PD-L1 成功率进一步拉升至 **$26.5\%$**（$0.18\text{ nM}$）。

---

# 7. 学术评价：核心优势、局限性与未来方向

## 核心学术贡献与突破点（Strengths）
1. **单轮次（One-shot / Single-round）高成功率闭环落地**：彻底证明从头蛋白结合子正从“高通量百万文库盲筛”迈入“几十条设计即可产出亚纳摩尔可用抗体替代物”的高效工程化阶段。
2. **首次突破多个经典难靶与临床金标准功能对标**：首次对 **VEGF-A** 达成计算从头微摩尔级以下设计并展现超越单抗 Bevacizumab 的体内/外细胞通路抑制效能；同时对 `TrkA` 的 9% 命中与 $0.96\text{ nM}$ 亲和力一举打破此前 1.5 万次盲筛才得微摩尔结合子的困局。
3. **建立开源可复用的 AF3 结合子评分标准**：通过 64 万无滤除实验数据集的系统网格校准（Section S2.2），验证 $\min(\text{pAE}_{\text{interaction}})<1.5 + \text{pTM}>0.8 + \text{RMSD}<2.5\text{ Å}$ 明显优于早期 AF2ig，为整个社区（后续如 [[@pacesa2025Oneshot]]、[[@bennett2026Atomically]]）指明了过滤范式迁移方向。
4. **实验验证严谨公正**：作者没有盲目抄录他人早期论文的 BLI 数值作对比，而是主动用一致的 **YSD + 溶液相 HTRF** 并行重测 RFdiffusion 已发表阳性分子并揭示 BLI 表面重结合（avidity/re-binding）导致的偏差（Section S4），树立了难得的对照规范。

## 局限性与未解挑战（Limitations）
1. **严重“黑箱化”带来的学术不可复现性**：与 [[@watson2023Novo]]、[[@dauparas2022Robust]] 及后续 [[@pacesa2025Oneshot]]（BindCraft）完全开源不同，本文**未提供模型架构、权重、代码或线上推理接口**。社区无法独立在盲测靶标上消融检验其性能究竟有多少归功于“AlphaProteo 生成先验”，多少归功于“AF3 精准过滤”——后续工作（[[@pacesa2025Oneshot]]）证明在 AF2/AF3 自身梯度的引导下同样能获得 comparable 成功率，更加剧了这一“归因归谁”的争议。
2. **`TNFα`（0/54）揭示高度极性/三聚体界面仍是硬伤**：即使动用了 AlphaProteo v2（0/24），针对具有高度极性电荷网络且拓扑紧凑的 `TNFα` 三聚体界面仍全面失败，表明当前基于刚性靶标热点条件的生成模型在重度水合极性表面（polar patches）和伴随受体诱导契合的界面上存在明显物理短板。
3. **测试靶标的划分存在“开发集泄漏嫌疑”**：正如文本披露，`SC2RBD`、`PD-L1` 和 `TrkA` 曾在 AlphaProteo 体系研发调优阶段充当测试/迭代靶标，只有其余靶标为真正的前瞻性盲测。

---

# 8. 谱系演化定位与关键术语表

## 从头蛋白结合子谱系位置
```text
[Rosetta/RifDock 海量库] ──> [RFdiffusion + MPNN + AF2ig] ──> [AlphaProteo v1/v2 + AF3 filter] ──> [BindCraft / RFantibody]
  ([[ @cao2022Design ]])       ([[ @watson2023Novo ]])             (本文：闭源黑箱极致跃迁)             ([[ @pacesa2025Oneshot ]]/[[ @bennett2026Atomically ]])
  ~10^4–10^5测试，<0.2%        ~95测试，6–34%                     63–172测试，9–88% / 82 pM          全开源、无训练梯度/全原子抗体环从头设计
```

## 核心术语表（Bilingual Glossary）
- **HTRF (Homogeneous Time-Resolved Fluorescence，均相时间分辨荧光)**：一种在纯溶液态而非固定化芯片表面测定蛋白–蛋白平衡解离常数（$K_D$）的灵敏免疫化学方法，可避免 BLI/SPR 表面固定化引起的多价亲和假象。
- **AF2ig (AlphaFold2 initial guess，AlphaFold2 初猜策略)**：源自 [[@bennett2023Improving]]，将待测设计复合物坐标作为初猜模板注入 AF2 结构模块以评估结合界面的刚性与置信度。
- **$\min(\text{pAE}_{\text{interaction}})$**：AlphaFold 3 输出的跨链预测对齐误差矩阵中的**最小值**（而早期 AF2ig 多取跨链均值），本文证实其对高亲和力热点咬合与极低解离速率具有远高于均值的判别力。
- **One-shot / Zero-shot Binder Design**：不依赖已知天然/抗体结合子骨架出发，亦不经定向进化或饱和突变文库，直接通过一轮中低通量实验筛选获得实用级高亲和结合子。

---

# 9. 自测与思考题（Active Recall）

> [!question] Q1：为什么 AlphaProteo 在 64 万个无筛选数据集上的回溯测试表明，AF3 过滤准则比 AF2 initial guess (AF2ig) 更适合作为结合子前筛门控？它们具体考核哪些指标阈值？
> > [!success]- 查看解析
> > 1. AF3 的扩散架构天然原生适配复合物协同建模，且作者选用单序列（无 MSA）+ 靶标模板模式并跨 5 个扩散头以 $0.8\,\text{iptm}+0.2\,\text{ptm}$ 排序。
> > 2. 在经网格扫参验证后，AF3 指标组合 **$\min(\text{pAE}_{\text{interaction}}) < 1.5$、$\text{pTM} > 0.8$ 与 $\text{complex RMSD} < 2.5\text{ Å}$** 能以显著更高的富集倍率选中能在 $4000\text{ nM}$ 下实测结合的真阳性样本（Figure S1B）。同时在 `SC2RBD` 与 `PD-L1` 中仅替换优化滤波器即让湿实验成功率成倍提升（例如 `SC2RBD` 从 $8.5\%$ 跳至 $29\%$）。

> [!question] Q2：本文对 RFdiffusion 对照组做出了“Published”与“Our measurement”两组不同数据（例如 PD-L1 对照的 $K_D$ 相差数百倍），其方法学原因是什么？这给计算蛋白设计的横向评测带来什么启示？
> > [!success]- 查看解析
> > 1. `RFdiffusion (published)` 采用 Yeast Display 筛选后接 **BLI** 测定亲和力，易受传感器芯片高密度固定导致的局部重结合（avidity/re-binding）或动力学非平衡拟合误差影响（如原文中 PD-L1 对照旧值报告为 $1400\text{ nM}$，而 AlphaProteo 团队在完全相同纯溶液 **HTRF** 体系下重测同款文献分子得 $1.56\text{ nM}$；对 TrkA 则甚至未能重现其 YSD 结合信号得 $0/95$）。
> > 2. **启示**：不同实验室、不同平台（BLI 固相 vs HTRF 液相 vs SPR、不同酵母展示载体与抗原偶联形式）间的原始成功率不可直接跨文硬拼，必须引入严格的双盲对照或同平台阳参复测。

> [!question] Q3：为什么 `TNFα` 成为 AlphaProteo（包括 v1 与 v2）唯一“全军覆没（0/54）”的靶标？这暴露了当前生成式蛋白设计模型的哪类物理机制局限？
> > [!success]- 查看解析
> > 1. `TNFα` 是高度极性且携带密集表位电荷网络的同源三聚体，其生理性结合区域水合层致密、缺乏深邃的疏水小口袋作为锚点（anchor hotspots）。
> > 2. 当前以骨架生成/序列共设计为主导的深度模型极其擅长填充或延展中等疏水互补表面（如 `BHRF1`、`PD-L1`、`VEGF-A`），但在如何精确构建多水分子桥接、长程静电网络并同时抑制去溶剂化惩罚（desolvation penalty）的强极性表面上仍严重受限（这一点也在 `VEGF-A` 上靠精选有限的几个极性锚定如 `Tyr12-His24` 才侥幸成功）。

> [!question] Q4：从方法学诚实性与科研规范审视，为什么尽管 AlphaProteo 数据惊艳，科学界仍对其存在强烈的“可复现与归因质疑”？如何设计实验将其模型能力与 AF3 过滤器解耦？
> > [!success]- 查看解析
> > 1. 因为论文完全闭源了生成模型（架构、采样、训练集配比），导致整个流水线在外界看来等价于“未知生成器 + 已知高性能 AF3 过滤器”。无法排除仅凭大幅暴力采样后依赖 AF3 精筛就能达成高成功率的可能性（例如在海量候选样本中选出极少数极值）。
> > 2. **解耦对照设计**：应当用开源的 [[@watson2023Novo]]（RFdiffusion）+ [[@dauparas2022Robust]]（ProteinMPNN）按完全相同的 AF3 过滤阈值与相同生成预算（如均生成 $N$ 万条经相同计算耗时筛选出 94 条上机）送同一实验室 YSD/HTRF 测试；事实上后续 [[@pacesa2025Oneshot]] 与部分社区工作（如 [[@bennett2026Atomically]]）已间接对比了“结构模型引导梯度 vs 自由生成过滤”的贡献边界。

---

# 个人思考与研究关联
- 可以将 `Table S7` 披露的高亲和力序列与已上传的 `4.5–6.0 Å` Cryo-EM 及 `2.56 Å` `GDM_VEGFA_71` 晶体结构纳入我们后续评估“[[@pacesa2025Oneshot]]（BindCraft）vs RFdiffusion + AF3 过滤”在难度各异表位上（尤其是高极性表面与扁平多亚基界面）的对照评测集。
- 注意在综述（如 [[@yang2026Present]]、[[@gao2026Novo]]）引用本报告数据时，务必注明其**未经同行评审（arXiv 预印本技术报告）**且**模型闭源**这两大前提条件。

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
