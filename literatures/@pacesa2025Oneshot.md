---
title: "One-shot design of functional protein binders with BindCraft"
aliases:
  - BindCraft 2025 Nature 原文精读
  - Pacesa 2025 BindCraft
tags:
  - Literature/ProteinDesign
  - BinderDesign
  - AlphaFold2Hallucination
  - ProteinMPNN
  - CryoEM
  - XRayCrystallography
  - AAVRetargeting
  - Nature2025
authors:
  - "Martin Pacesa"
  - "Lennart Nickel"
  - "Christian Schellhaas"
  - "Joseph Schmidt"
  - "Ekaterina Pyatova"
  - "Lucas Kissling"
  - "Patrick Barendse"
  - "Jagrity Choudhury"
  - "Srajan Kapoor"
  - "Ana Alcaraz-Serna"
  - "Yehlin Cho"
  - "Kourosh H. Ghamary"
  - "Laura Vinué"
  - "Brahm J. Yachnin"
  - "Andrew M. Wollacott"
  - "Stephen Buckley"
  - "Adrie H. Westphal"
  - "Simon Lindhoud"
  - "Sandrine Georgeon"
  - "Casper A. Goverde"
  - "Georgios N. Hatzopoulos"
  - "Pierre Gönczy"
  - "Yannick D. Muller"
  - "Gerald Schwank"
  - "Daan C. Swarts"
  - "Alex J. Vecchio"
  - "Bernard L. Schneider"
  - "Sergey Ovchinnikov"
  - "Bruno E. Correia"
journal: "Nature"
year: 2025
published: "2025-10-09"
doi: "10.1038/s41586-025-09429-6"
status: 精读完成
related:
  - "[[@watson2023Novo]]"
  - "[[@bennett2023Improving]]"
  - "[[@cao2022Design]]"
  - "[[@anishchenko2021Novo]]"
  - "[[@goverde2024Computational]]"
  - "[[@bennett2026Atomically]]"
  - "[[@gao2026Novo]]"
collections:
  - "从头蛋白设计/6. 五大核心功能应用赛道（2023–2026 前沿）/6.1 通用结合蛋白（One-shot Binders）"
citekey: pacesa2025Oneshot
zotero-key: Q4SFV35D
zotero_uri: zotero://select/library/items/Q4SFV35D
---

# One-shot design of functional protein binders with BindCraft

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/Q4SFV35D)
> - **PDF 附件**：[s41586-025-09429-6.pdf](file:///C:/Users/yang/Zotero/storage/ELP3BZS6/s41586-025-09429-6.pdf)
> - **Citekey**：`@pacesa2025Oneshot`
> - **代码与 Colab**：`https://github.com/martinpacesa/BindCraft`（MIT 开源） · 结构模型档案 `https://doi.org/10.5281/zenodo.14249738`
> - **赛道定位**：[[@watson2023Novo|RFdiffusion (2023)]] · [[@bennett2023Improving|AF2-filtering (Nat Commun 2023)]] · [[@bennett2026Atomically|RFdiffusion 抗体全从头设计 (Nature 2026)]]

---

# 1. 文献元数据与全景知识地图

## 1.1 文献身份档案与时代坐标

> [!note] 文献身份档案
> - **标题**：*One-shot design of functional protein binders with BindCraft*（利用 BindCraft 进行功能性蛋白结合物的一步命中式从头设计）
> - **作者**：Martin Pacesa†✉、Lennart Nickel†、Christian Schellhaas†、Joseph Schmidt、……、Sergey Ovchinnikov✉、Bruno E. Correia✉（瑞士洛桑联邦理工学院 EPFL / MIT / Visterra 等，2025-08-27 在线发表，2025-10-09 见刊 *Nature* Vol. 646: 483–492，30 页含 7 张 Extended Data Figures）
> - **DOI**：`https://doi.org/10.1038/s41586-025-09429-6`
> - **历史地位**：**彻底免除酵母表面展示等高通量文库筛选的“低通量高命中（10%–100%，均值 46.3%）结合蛋白民主化管道”**。自 [[@cao2022Design|Cao et al. (2022)]] 到 [[@watson2023Novo|RFdiffusion (2023)]]，设计蛋白结合体始终绕不开“刚性靶标 + 纯骨架扩散 + 另挂 ProteinMPNN + 最终仍全靠 AF2 打分淘汰”的割裂管线，湿实验成功率往往在 0.1%–15% 徘徊，迫使研究者一次订购数千条基因。EPFL 与 Ovchinnikov 团队直接将 **AlphaFold2-Multimer 反向传播“幻觉优化（Hallucination）”** 作为**生成引擎本人**，不仅允许**靶蛋白主链与侧链适应性诱导契合变形（RMSD $0.5\text{–}5.5\text{ Å}$）**，还将大肠杆菌可溶性重构模块 `MPNNsol`、**AF2 Monomer 无偏独立验证（规避 Multimer 自身过拟合假阳性）** 与 Rosetta 物理过滤拧成全自动流水线。**仅每靶测试 6–16 条构建（除了首个靶标 PD-1 测 53 条），就在 12 个横跨免疫受体、膜蛋白毒力靶标、过敏原、巨型核酸酶和全新从头蛋白的棘手靶标上 100% 拿回纳摩尔（`<1 nM–793 nM`）高亲和结合物**，夺下 Adaptyv EGFR 公开赛冠军（82 nM），更交付 4 套晶体结构、2 套冷冻电镜密度与直接重靶向改造的 AAV6 基因治疗载体！

## 1.2 核心主旨与系统框架导图（TL;DR）

> [!abstract] 核心主旨（TL;DR）
> 1. **“Multimer 反向生形，MPNNsol 提溶，Monomer 严审，Rosetta 定乾坤”四级精密漏斗（Fig. 1a）**：
>    - **阶段一（AF2-Multimer 五模型轮换梯度反传幻觉）**：通过 ColabDesign 固定靶标结构模板并随机切换 AF2-Multimer 全部 5 组权重对随机初始化 $L\times 20$ 序列矩阵做四阶段退火（Logits 连续混合 $\to$ Softmax 降温 $\to$ 直通估计器 STE $\to$ 离散单点突变），联合优化 9 项损失（含 pLDDT、i_pTM、pAE、接触、回转半径、可反折 $\beta$-折叠的**负螺旋度损失**及便于插环改造的 **N/C 端距离损失**）。靶蛋白允许 $0.5\text{–}5.5\text{ Å}$ 柔性重排。
>    - **阶段二（界面锁定下的 `MPNNsol` 外围重构）**：死保距离靶标 4 Å 以内的所有界面热点氨基酸不变，仅用可溶性增强权重 `MPNNsol` 重设计核心与暴露表面 20 个变体（且全链剔除 Cys 避免错配二硫键）。
>    - **阶段三（AF2 Monomer 无偏复折 + Rosetta FastRelax 双重卡关）**：故意不用生成时的 AF2-Multimer，而切换至**仅在单体上训练的 AF2 Monomer 双模板模型**做严格复折（`ExtFig 7` 实锤证明 Multimer 自己筛会产生大量假阳性，而 Monomer 区分度最高！），叠合 Rosetta 200 步 FastRelax 后要求通过 9 条硬指标（`pLDDT > 0.8`、`i_pTM > 0.5`、`i_pAE < 0.35`、形状互补度 `SC > 0.60`、氢键 `>3`、未满足氢键 `<4`、表面疏水性 `<35%` 等）。
> 2. **12 靶标全通吃，湿实验综合成功率为 46.3%（范围 10%–100%），均不需实验亲和力成熟**：
>    - **细胞表面受体（Fig. 2）**：`PD-1`（13/53, $<1\ \text{nM}$ 竞争派姆单抗）、`PD-L1`（7/9, $615\ \text{nM}$）、`CD45`（4/16, $14.7\ \text{nM}$）、`IFNAR2`（3/9, $260\ \text{nM}$）以及借可溶性类似物 `sCLDN1` 设计、直截阻断产气荚膜梭菌肠毒素 `CpE` 致细胞毒性的 **`CLDN1`**（6/7, `<200 nM`）。
>    - **非天然蛋白 & 结构蛋白（ExtFig 3）**：完全无人造/自然演化同源物的从头 $\beta$-桶 `BBF-14`（6/11, **$20.9\ \text{nM}$**, 共晶 **`9HAC` $C_\alpha\text{ RMSD}=1.7\text{ Å}$**）与中心粒骨架蛋白 `CrSAS-6`（3/9, $4.2\text{–}5.7\ \mu\text{M}$）。
>    - **三大高带电过敏原与患者血清 IgE 阻断（Fig. 3 & ExtFig 4）**：尘螨 `Der f7`（4/10, **$12.8\ \text{nM}$**，双晶型 `P21` `9HAE` / `C121` `9HAF`，$1.7\text{ Å}$）、`Der f21`（4/7, $793\ \text{nM}$，晶体 `9HAD` $3.1\text{ Å}$）与桦树花粉主过敏原 `Bet v1`（2/7, $120\ \text{nM}$，精确抢占商业单抗 `REGN5713` 表位并在 2/3 位花粉症患者血清中单枪匹马阻断 **~50% IgE 结合**）。
>    - **核酸酶大分子抑制剂（Fig. 4 & ExtFig 5）**：`SpCas9` REC1-gRNA 口袋 **6/6 命中（100%，~$267\text{–}300\ \text{nM}$）**，HEK293T 细胞基因编辑抑制率强于天然 `AcrIIC2`，Cryo-EM（`EMD-53510`/`53511`）验证结合部位；并史上首次发现阻断细菌 Argonaute（`CbAgo`）的蛋白抑制剂（2/12, **$5\ \text{nM}$**, $k_{\text{cat}}$ 暴降 **80 倍**）。
>    - **AAV6 基因治疗病毒衣壳重靶向（Fig. 5 & ExtFig 6）**：将 `N/C` 靠近的微蛋白直接镶嵌进 VP3 497–498 位 VR-V 环（配以肝素/唾液酸结合敲除突变），无需体外筛选直转上清测细胞，实现 **`HER2-b1`（17× 信噪比）** 与 **`PD-L1-b202`（最高 100×，归一化 MOI 下精准转导 47% vs 5.8% 脱靶）**，且可被抗 PD-L1 抗体完全阻断证实严格依赖设计界面！

```mermaid
flowchart LR
    A["痛点：传统设计纯刚性靶标 + 骨架与序列割裂<br/>湿实验成功率 0.1–15% · RFdiffusion 缺乏高通量筛选替代品"] --> B["BindCraft 四阶段全自动管线 (Fig. 1a)"]
    B --> B1["1. AF2-Multimer 梯度反传生形<br/>5模型随机轮换 + 4段退火 + 9项损失<br/>靶标柔性重塑 (0.5–5.5Å) + 负螺旋度调β"]
    B --> B2["2. MPNNsol 保持界面提溶<br/>锁定4Å界面热点 · 无Cys设计表面与内核"]
    B --> B3["3. AF2 Monomer + Rosetta 无偏复筛<br/>规避Multimer过拟合假阳性(ExtFig 7)<br/>pLDDT>0.8 · i_pTM>0.5 · i_pAE<0.35 · SC>0.6"]
    B1 & B2 & B3 --> C["12 靶标全面实验验证 (平均命中率 46.3%)"]
    C --> D1["受体与毒力拦截 (Fig. 2)<br/>PD-1(<1nM) · CD45(14.7nM) · CLDN1阻断CpE"]
    C --> D2["过敏原&巨酶&共晶电镜 (Fig. 3-4, ExtFig 3-5)<br/>Bet v1血清IgE阻断 · SpCas9(6/6) · CbAgo(5nM/80×抑制)<br/>4套共晶(1.7–3.1Å) + 2套Cryo-EM"]
    C --> D3["细胞直筛重靶向 AAV6 载体 (Fig. 5, ExtFig 6)<br/>HER2(17×) & PD-L1-b202(最高100×, 47%转导)"]
```

---

# 2. 核心工作流与计算机制深度解析（Main Fig. 1 & ExtFig 1, 7）

## 2.1 AF2-Multimer 反传“四段序列退火”与九项联合损失函数（Methods）

BindCraft 将结合蛋白的从头构建彻底等价为一个“以 AlphaFold2 预测物理折叠流形为可微约束引擎”的反向优化问题（依托 ColabDesign）：
- **随机靶标柔性耦合**：输入已知靶标结构模板，但允许网络在反向传播途中同步更新预测复合物构象（如关闭模板序列屏蔽 `rm_target_seq` 时柔性更大），实测 **12 个靶标设计完成后主链均出现 `0.5–5.5 Å`（SpCas9 与 IFNAR2 中位达 ~`2.3–2.5 Å`）的诱导契合适应重排（`ExtFig 1a`）**——这是刚性对接（RIFdock）或固锁靶标骨架扩散（RFdiffusion）无法做到的关键结构微调！
- **9 项精密可微设计损失权重**：
  1. 结合物单体信心 `pLDDT`（`0.1`）+ 界面置信度 `i_pTM`（`0.05`）；
  2. 结合物内部对齐误差 `pAE`（`0.4`）+ 跨界面 `i_pAE`（`0.1`）；
  3. 结合物内部接触致密 loss（`1.0`）+ 靶标–结合物界面接触 loss（`1.0`，若指定 Hotspot 则掩码其余区域）；
  4. 结合物紧凑度回转半径 $R_g$（`0.3`）；
  5. **螺旋度控制权重 `helicity loss`（默认 `-0.3`）**：当刻意赋值为 `-1, -2, -3` 惩罚 $i, i+3$ 骨架接触时，可强制生成高比例乃至全 **$\beta$-折叠（up to 80%）** 的非典型支架（**`ExtFig 1b`**，虽会相应拉低计算通过率 `Supplementary Fig. 1b–c`）；
  6. **N/C 端距离损失（`0.1`）**：在改造 AAV 病毒衣壳环插槽（Fig. 5b）时激活，把设计蛋白头尾拉近以适配 `-(GSG)1-` 短接头无扭曲嵌合。
- **四阶段从软到硬的离散化序列优化**：
  - *Stage 1（连续软混合 `50 + 25` 步）*：以 $(1-\lambda)\text{logits} + \lambda\text{softmax}(\text{logits}/T=1)$ 探索广阔连续序列空间；50 步时早停淘汰低信心垃圾轨迹（若检测到正在长 $\beta$-折叠则将 AF2 recycle 从 1 提至 3 保证 $\beta$-片配对精度），再跑 25 步；
  - *Stage 2（Softmax 温度二次退火 `45` 步）*：温度按 $T = 0.01 + 0.99(1 - t)^2$ 二次方衰减同步缩放学习率，逐渐将混合软氨基酸分布“尖锐冻结”；
  - *Stage 3（直通估计器 STE `5` 步）*：前向只见精确 discrete one-hot 氨基酸、反向通过 Softmax 传递梯度，消除离散化瞬间跳变误差；
  - *Stage 4（MCMC 离散单步突变精修 `15` 步）*：每步从上一步概率分布独立抽样 `0.05 × L` 处离散单点突变仅保留降低总损失者，兜底清理最后轻微空间冲突（弃用 `pLDDT < 0.7` 或 `<7` 个接触的轨迹）。

![Figure 1：BindCraft 自动化设计流水线（AF2-Multimer + MPNNsol + AF2-Monomer）及 12 项跨越不同蛋白家族的高命中湿实验靶标战绩](../attachments/Zotero/pacesa2025Oneshot/Fig1_BindCraft_Pipeline_InSilico.png)

**Fig. 1 逐面板精读**：
- **Panel a（四步核心流水线示意图）**：左起绿色目标蛋白进入 `AF2 multimer` 多权重轮换反向优化（生成洋红柔性诱导结合物轨迹）$\to$ `MPNNsol`（保留界面 4 Å 核心接触不动，重构亮粉可溶性表面与内核）$\to$ `AF2 monomer` 无偏复折+Rosetta 打分筛选出深蓝高置信定稿结构。
- **Panel b（12 大硬核靶标湿实验成绩全景图）**：绿色表示实际输入模型设计区域、灰色为截断省略区域；蓝框为 **`实测结合数 / 总测试构建数`**（仅测 6–16 条居多，除 PD-1 测 53 条），淡黄框为实测精准 $K_d$，橙框为由于解离太慢或未能全曲线拟合估算的 $K_d^*$：
  - **细胞受体**：`PD-1 (13/53, <1 nM)`、`PD-L1 (7/9, 615 nM)`、`CD45 (4/16, 15 nM)`、`CLDN1 (6/7, <200 nM)`、`IFNAR2 (3/9, 260 nM)`；
  - **全新 & 结构蛋白**：从头 $\beta$-桶 `BBF-14 (6/11, 21 nM)`、中心粒 `Sas6 (3/9, 5.7 μM)`；
  - **过敏原**：`DerF7 (4/10, 13 nM)`、`DerF21 (4/7, 793 nM)`、`BetV1 (2/7, 120 nM)`；
  - **巨型多域核酸酶**：`SpCas9 (6/6 100%, 267 nM)`、`CbAgo (2/12, 5 nM)`。

## 2.2 计算机性能深度基准：与 RFdiffusion 对比及 AF2-Monomer vs Multimer / AF3 去偏洞察（ExtFig 1 & ExtFig 7）

![Extended Data Fig. 1：BindCraft 设计过程中的靶标构象弹性、负螺旋度调β效果、与 RFdiffusion 的 GPU 算力对比、界面氨基酸化学偏好及整体新颖度](../attachments/Zotero/pacesa2025Oneshot/ExtFig1_InSilico_Metrics_BetaSheet.png)

![Extended Data Fig. 7：对已发表各管线湿实验正负样本重预测检验——揭示 AF2 Monomer 比 AF2 Multimer 和 AF3 更少假阳性的关键机制](../attachments/Zotero/pacesa2025Oneshot/ExtFig7_Pipeline_Accuracy_Benchmarks.png)

**ExtFig 1（计算微观机理剖析）**：
- **Panel a**：12 靶标设计后靶标自身主链 $C_\alpha$ RMSD 发生 **`0.5–5.5 Å` 的合理微调顺应**（SpCas9 中位 ~2.3 Å，IFNAR2 ~2.5 Å），揭示幻觉算法天然携带类似分子动力学“诱导契合”的软界面塑形优势。
- **Panel b**：调节 `Helicity weight` 由 `+1` 到 `-3`（$n=200$ 轨迹），$\beta$-折叠比例中位数在 `-2` 时飙升至 **~44%**、在 `-3` 时达到 **~56%**（高至 **~80%** 的全 $\beta$ 拓扑结构）。
- **Panel c**：在 PD-L1、IFNAR2、BBF-14、DerF7 四个靶标上统计产出 **100 条通过终极计算筛滤（Pass filters）设计所需的 GPU 小时与总生成轨迹数 $n$**。虽然 BindCraft 在最难的 `IFNAR2 (180–190 aa)` 上稍慢（需 2,895 轨迹 / ~1,020 GPUh vs RFdiffusion 850h），但在 **`PD-L1`、`BBF-14`、`DerF7` 大多数长度段上效率反超或大胜 RFdiffusion**——尤以 `BBF-14 (180–190 aa)` 最为惊人：RFdiffusion 需要疯狂采样 **9,417** 条轨迹（近 1,750 GPUh）才凑够 100 个合格品，而 BindCraft 仅仅跑了 **305** 条（**~230 GPUh，轨迹效率高出 30 倍！**）。
- **Panel d**：界面氨基酸残基分布暴露两大流派的本质物理差异：**RFdiffusion+ProteinMPNN** 极度偏科丙氨酸（`A`）、亮氨酸（`L`）、谷氨酸（`E`），而在构建蛋白核心热点极具决定性的大体积芳香/疏水极性锚点氨基酸（**Phe `F`、Tyr `Y`、Trp `W`、Met `M`、His `H`**）上严重匮乏！BindCraft 在 `Y / W / F / M / H` 的使用频次远高于 RFdiffusion，这解释了为何后者在极性/芳香口袋常需大量海选。
- **Panel e（结构新颖度 $n=191$）**：Binder 自身与全 PDB 最近折叠的 `TM-score` 均值 **0.62**、序列一致性仅 **14.4%**；而最核心的 6 Å 结合**界面本身**经 PPIRef + USalign 在已知 PDB 全部界面互作库里搜索，`Interface TM-score` 均值低至 **0.15**（多数为 ~0.0–0.2），证明 BindCraft 创造了天然蛋白库中从未存在过的新式识别界面。

**ExtFig 7（方法论核心机密：为什么生成用 Multimer，过滤一定要切回 Monomer？）**：
作者汇总了此前已发表管线（`EvoPro`、`RFdiff`、`RIFdock`、`Masif-seed`）带着实测湿实验“真结合（绿 Binder）vs 真不结合（灰 Non-binder）”标签的数据集进行重预测标定（`n` 标注样本数）：
- **Panel a（BindCraft 默认过滤器：单序列双模板 AF2 Monomer）**：绿色真结合体的 `i_pTM` 中位数与上界明显拉高于灰色假结合体（如 `RIFdock` 真结合体中位 ~0.43 vs 假结合体 ~0.11；`RFdiff` 真 ~0.44 vs 假 ~0.18）。
- **Panel b（换回 AF2 Multimer 评估同一批样本）**：灾难性崩塌发生——**连灰色实验失败的 Non-binder 的 `i_pTM` 中位数也被 AF2 Multimer 盲目抬高至 `0.72–0.80` 区间，与真结合体完全糊成一片**！也就是说，如果用生成它自己的 AF2-Multimer 自己当裁判，就会严重“自己给自己打高分过拟合（False positive inflation）”；切回只学过单体的 **AF2 Monomer** 逼出模型真正的物理可信度，才是 BindCraft 高湿实验命中率的定海神针！
- **Panel c（对比 AF3 带 MSA/模板打分 BindCraft 实验样本）**：发现即使在 **AlphaFold 3** 下，`i_pTM > 0.7` 处仍然充斥大量实验未结合的灰色假阳性点（相关性极其分散），说明光靠 AF3 仍不能完全替掉 BindCraft 里的 AF2 Monomer + Rosetta 形状互补与不饱和氢键三重严格检验。

---

# 3. 十二大跨界生物靶标、高分辨结构验证与功能应用（Main Figs. 2–5 & ExtFigs 2–6）

## 3.1 细胞表面免疫受体与艰难膜蛋白靶标阻断（Fig. 2 & ExtFig 2–3）

![Figure 2：细胞表面受体（PD-1, PD-L1, IFNAR2, CD45）及以可溶性 CLDN1 类似物设计并中和肠毒素 CpE 毒性的实测验证](../attachments/Zotero/pacesa2025Oneshot/Fig2_CellSurface_Receptor_Binders.png)

![Extended Data Fig. 2：免疫检查点与 IFNAR2/CLDN1 结合体的竞争表位、SEC-MALS 计量学及零脱靶交叉特异性矩阵](../attachments/Zotero/pacesa2025Oneshot/ExtFig2_Receptor_Competition_And_BindingModes.png)

![Extended Data Fig. 3：全新从头蛋白 BBF-14 与结构蛋白 CrSAS-6 结合物的高分辨 1.7 Å 共晶及多聚体兼容验证](../attachments/Zotero/pacesa2025Oneshot/ExtFig3_Natural_And_DeNovo_Epitopes.png)

- **Fig. 2a–h & ExtFig 2a–h（免疫受体与正交特异性矩阵）**：
  - **`PD-1` (`Fig. 2a–b`, `ExtFig 2a`)**：测 53 条中 13 条，最强 `binder2`（Fc 融合二价 BLI）解离极其缓慢，表观 **`K_d^* ≤ 1 nM`**，并在 `ExtFig 2a` 竞争 BLI 实验中受 `pembrolizumab`（`Kd = 27 pM`）单抗完全阻断，确证精准命中同一免疫检查点阻断热点。
  - **`PD-L1` (`Fig. 2c–d`, `ExtFig 2b–d`)**：仅测 9 条中 7 条（77.8%），`binder4` 亲和力 `K_d^* = 615 nM`；`ExtFig 2b` SEC-MALS 显示游离 `binder4` 虽在溶液中形成二聚体（19.2 kDa），却与 PD-L1-Fc 严格呈现 **1:1 化学计量结合**（复合物 `124.2 kDa` vs 游离 PD-L1-Fc `114.1 kDa`）；并与已知结合蛋白 `DBL2_04` 竞争热点（`ExtFig 2c`）却占据异于天然 PD-1 的立体位向（`ExtFig 2d`）。
  - **`IFNAR2` (`Fig. 2e–f`, `ExtFig 2e–g`)**：3/9 中靶，`binder5` SPR 实测 `K_d = 260 nM`、纯单体（`10.1 kDa`），与天然细胞因子配体 `IFNA2` 存在空间位阻竞争。
  - **`CD45`（无已知热点且带密集 N-糖基化的 4 结构域庞大受体，`Fig. 2g–h`）**：在未预置已知位点的前提下测 16 中 4，`binder1` 以 **`K_d = 14.7 nM`** 精准夹紧 `Domain 3–4` 交界带。
  - **`ExtFig 2h`（跨受体零脱靶交联特异性测试）**：虽然 `PD-L1`、`IFNAR2`、`PD-1` 同属 Ig-like 折叠结构域，三大顶级结合物在 `1 μM` BLI 下**对非靶标靶蛋白响应完全为 `0.0 nm`**，且 `AF2 i_pTM` 准确拉开正靶（`0.76–0.85` 绿字）vs 脱靶（`0.08–0.17` 黑字）的悬殊差距。
- **Fig. 2i–l & ExtFig 2i（跨膜紧密连接蛋白 `CLDN1` 迂回破局与肠毒素中和）**：天然全长膜蛋白极难纯化初筛，作者先拿前作构造好的水溶性类似物 `sCLDN1` 设计筛选，7 测 6 中靶！强效候选 **`CLDN1-b12`（SPR 对 `sCldn1-14`/`18` 呈纳摩尔响应，Fig. 2j）** 与 **`CLDN1-b9`** 随后直接应用于表达真实野生型全长 **`CLDN1 WT` 的 Sf9 细胞毒性测试（Fig. 2k）**——完美剂量依赖地逆转产气荚膜梭菌肠毒素 `CpE` 的穿孔致死效应，保护率媲美阳性抗毒素 `CpE inhibitor (COP4 Fab)`（注：对 affinity 高 ~400 倍的同族 `CLDN4` 无法拮抗）；微尺度热泳动 **MST（Fig. 2l）** 更直观证实 `CLDN1-b12` 预孵育直接锁死阻断 `CpE` 结合真 WT CLDN1 受体！
- **ExtFig 3（完全人工折叠 `BBF-14` 单晶实锤与 `CrSAS-6` 低聚物调控）**：
  - **`BBF-14`（无任何天然同源序列的全新人工 $\beta$-桶）**：测 11 中 6，`binder4` 是以分支 $\beta$-片加 $\alpha$-螺旋侧链互动（非主链 $\beta$-拉链！）紧抱 $\beta$-桶的罕见复合体（SPR **`K_d = 20.9 nM`**, **Panel b**）；X 射线共晶结构（**PDB `9HAC`**，**Panel c–d** $2mF_o-DF_c$ 电子密度图精准覆盖界面侧链）证明设计模型与真晶体的结合态主链 **`RMSD_{Cα} = 1.7 Å`**——**彻底证明 BindCraft 不依赖共进化信息也能做高精纯几何结合设计**！
  - **`CrSAS-6`（真核中心粒车轮组装蛋白，Panel e–h）**：测 9 中 3，`binder4` 对单体/二聚体均以 $5.7 / 4.2\ \mu\text{M}$ 稳定结合，且在组装态中与知名人工纳米抗体/单抗片段 `MB_CRS6-15`（原图标签简作 `MB_CRS6-1`）精准重叠表位。

## 3.2 高极性过敏原中和、单晶精度解剖与患者血清真实竞争（Fig. 3 & ExtFig 4）

![Figure 3：靶向三大常见过敏原（Der f7, Der f21, Bet v1）的结合体亲和力、共晶比对（1.7–3.1 Å）、寡聚状态及患者血清 IgE 阻断实验](../attachments/Zotero/pacesa2025Oneshot/Fig3_Allergen_Epitope_Occlusion_CryoEM.png)

![Extended Data Fig. 4：Der f7_b2 双晶型、Der f21_b10 共晶电子云密度、SEC-MALS 聚合态与三大过敏原零交叉互作验证](../attachments/Zotero/pacesa2025Oneshot/ExtFig4_Allergen_Binders_Crystal_Density.png)

带强静电荷表面且无疏水深沟的**过敏原**向来是从头结合物设计的噩梦，BindCraft 在不加实验优化下全面突破三大靶标：
- **尘螨 `Der f7` (`Fig. 3a–b`, `ExtFig 4a–c`)**：10 中 4，`binder2` 达成 **`K_d = 12.8 nM`** 纯单体（`13.2 kDa`），**分别在 `P21`（PDB `9HAE`, `2.2 Å`）与 `C121`（PDB `9HAF`, `3.0 Å`）两种完全不同晶型中解出同一精准结合态**（**设计 vs 晶体 `r.m.s.d.Cα = 1.7 Å`**，精确命中鼠抗表位）。
- **尘螨 `Der f21` (`Fig. 3c–d`, `ExtFig 4d–e`)**：7 中 4，`binder10` 以 $K_d^* = 793\ \text{nM}$ 啃下高带电纯 $\alpha$-螺旋表面（**PDB `9HAD`, `2.6 Å` 共晶验证虽为 1:1 真实结合且溶液自二聚，主链相对设计 `r.m.s.d.Cα = 3.1 Å`——诚实剖析其微偏主要源于界面处一个酪氨酸的侧链旋转异构体发生了局部微调**）。
- **桦树花粉主过敏原 `Bet v1` (`Fig. 3e–i`, `ExtFig 4f–g`)**：仅测 **7 条命中 2 条**，**`Bet v1-binder2` 达到 $K_d = 120\ \text{nM}$**，用一条弯曲 C 端螺旋直接楔入 Bet v1 的配体结合袋（SEC-MALS 证实游离自二聚体 `22.6 kDa` 遇到 Bet v1 后拆解形成 `27.8 kDa` **1:1 异二聚复合物**）；并且 `ExtFig 4g` 在 `10 μM` 超高浓度下与 Der f7 / Der f21 毫无交叉脱靶反应（`i_pTM` 同样 0.73–0.86 vs 0.11–0.23 精准区分！）。
  - **Fig. 3g–i 临床级功能校验**：冷冻电镜参考结构 `PDB 7MXL` 显示商业三联中和抗体鸡尾酒由 `REGN5713 / 5714 / 5715` 组成，SPR 竞争曲线（h 图）确证 **`Bet v1-b2` 与 `REGN5713` 严格互斥抢占同一表位**（而放过 `REGN5714`）；进一步使用**3 位真实桦树花粉高 IgE 过敏症患者的血清**做阻断 ELISA（i 图），**单支人工蛋白 `Bet v1_b2` 在其中 2 位患者血清中成功阻断了高达 `~50%` 的过敏原–IgE 交联（追平经典单株单抗水准，仅次于 3 抗体鸡尾酒的 ~90%）**！

## 3.3 多结构域基因编辑大分子核酸酶的靶向调控（Fig. 4 & ExtFig 5）

![Figure 4：针对 SpCas9（100% 命中 + HEK293T 编辑抑制 + Cryo-EM）与 CbAgo（史上首例蛋白抑制剂，5 nM，80倍抑活）的巨型核酸酶靶向验证](../attachments/Zotero/pacesa2025Oneshot/Fig4_MultiDomain_Nucleases_Cas9_CbAgo.png)

![Extended Data Fig. 5：SpCas9 复合体 Cryo-EM 2D 分类与局部定域密度、以及 CbAgo–binder2 BLI (5 nM) 与 gDNA 通道排阻 SEC 证据](../attachments/Zotero/pacesa2025Oneshot/ExtFig5_Nuclease_Binders_CryoEM_BLI.png)

核酸结合槽极度带正电且凸起不平，历来被视作“不可成药区”。BindCraft 对两类巨型核酶展示惊人征服力：
- **`SpCas9`（针对双叶型 REC1 域 `gRNA` 结合口，`Fig. 4a–d` & `ExtFig 5a–d`）**：**送测 6 条，6 条 100% 全部实测结合 apo SpCas9**（`b3`, `b10` ~$267\text{–}300\ \text{nM}$）！尽管因 apo SpCas9 高度固有动力学摇摆，`ExtFig 5b` 显示局部密度分辨率受限（`>7.0 Å` 红色区域对应高度移动的绑定叶区，无法构建原子级侧链精细坐标，但 2D 分类黑白颗粒图像 `ExtFig 5a` 白色箭头清晰可见稳固外挂的新增结合物电子云团，完全足够确信贴合于 `REC1` 目标口袋 **Fig. 4b–c**）；转染 **HEK293T 人类细胞 CRISPR 基因编辑（靶向 `NSD2` 位点，NGS 深度测序读出）**，全部 6 个 `SpCas9-b1..10` 均将基因编辑效率由 ~47% 有效拉降至 **~14%–30%，整体甚至胜过天然抗 CRISPR 蛋白 `AcrIIC2`**（注：强效天然蛋白 `AcrIIA2`/`AcrIIA4` 直接死卡靶标 DNA 入口所以近乎归零，代表不同分子阻断机理）。
- **`CbAgo`（梭菌 Argonaute 核酸酶，史上首次实现蛋白抑制剂，Fig. 4e–g & ExtFig 5e–h）**：自然界尚未报道过任何 `Ago` 天然抑制蛋白！BindCraft 靶向 `N-PIWI` 导向 DNA 通道与 `PAZ` 域，测 12 条拿下 **`CbAgo-b2`（BLI `K_d = 5 nM`**, `ExtFig 5e`）与 **`CbAgo-b3`**。体外剪切效率测定（**Fig. 4f–g**）：$0.4\ \mu\text{M}$ 游离 CbAgo 初催化率 $k_{\text{cat}} = 0.004\ \text{s}^{-1}$ 在加入 $2\ \mu\text{M}$ `b2`/`b3` 后分别**暴跌 80 倍（$5\times 10^{-5}\ \text{s}^{-1}$）和 40 倍（$9.8\times 10^{-5}\ \text{s}^{-1}$）**；凝胶过滤排阻层析 **SEC（ExtFig 5f–g）** 进一步证明 `binder2` 可随 `CbAgo`（14.4 ml）共洗脱出稳定复合物，而一旦外加 **`gDNA` 即把 `binder2` 重新踢回 17.0 ml 游离峰**，严丝合缝坐实 `binder2` 占据的正是引导链 `gDNA` 通道！

## 3.4 免体外蛋白纯化、直接改造细胞基因治疗载体 AAV6 定向递送（Fig. 5 & ExtFig 6）

![Figure 5：将 BindCraft 紧凑 N/C 同侧设计嵌入去靶向 AAV6 衣壳 VP3 VR-V 环，细胞转导筛选实现 HER2 与 PD-L1 最高 100 倍靶向信噪比](../attachments/Zotero/pacesa2025Oneshot/Fig5_Targeted_AAV_Gene_Delivery.png)

![Extended Data Fig. 6：细胞上清直接转导快速筛选流程图、所有 AAV 变体病毒滴度（VG/mL）及靶细胞受体稳转表达检验](../attachments/Zotero/pacesa2025Oneshot/ExtFig6_CellType_Specific_AAVs.png)

凭借高达 46.3% 的“未筛选直接命中率”，作者跳过大肠杆菌纯化/SPR 亲和测定这一步，开启全新**“计算设计 $\to$ 直接融合上病毒组装 $\to$ 培养上清直接细胞转染（`ExtFig 6a`）”细胞功能一步通管线**：
- 选定 `AAV6-cmv-GFP` 为底盘并点突变彻底敲除原生肝素/唾液酸非特异黏附（**`KO`**，转导近归零）；启用 **`N&C termini loss`**（拉近头尾距）搭配两侧短 **`-(GSG)1-` 接头**，把抗 `HER2` 和 `PD-L1` 微结合物按 `1:2` 镶嵌率拼装入较少人探索但高耐受的三重轴附近 **VP3 497–498 (`VR-V` 环)**。
- **高特异性靶向翻转（Fig. 5c–g & ExtFig 6b–c）**：所有变体均顺利包装出可观滴度（~$10^8\text{–}10^{10}\ \text{vg/mL}$）。十选一的 **`HER2-b1`** 在混合上清即呈 **`17×` HER2(+)/PD-L1(+) 转导信噪比**；而 11 个 PD-L1 候选中**连出 `b200, b201, b202, b203` 四个高特异性重靶向 AAV**，最高实现 **`100×`（`PD-L1-b200`）** 信噪比！将滴度极高的 **`PD-L1-b202`**（27×）和 **`HER2-b1`** 浓缩至统一感染复数（**$\text{MOI} = 1\times 10^5\ \text{vg/cell}$**，**Fig. 5f** 热图）测定：**`PD-L1-b202` 精准转导 47% 的 PD-L1(+) 细胞，脱靶 HER2(+) 仅 5.8%；`HER2-b1` 精准转导 18% vs 8.3% 脱靶（WT 对两种皆 96%–98% 毫无选择性，KO 则 <1%）**；向体系提前加入**抗 PD-L1 中和抗体（Fig. 5g 下灰蓝峰）瞬间彻底封闭 `AAV-b202` 的 GFP 转染**，铁证证实病毒完全由人工设计结合界面锚定入侵！

---

# 4. 学术价值批判、横向对比与术语表

## 4.1 学术贡献（优点）与核心局限（缺点）辩证评价

| 评估维度 | 突出优势（Pros） | 核心局限与风险（Cons） |
| :--- | :--- | :--- |
| **工程实用性与设计机制** | 1. **“低筛高命（46.3%）+ 开箱即用 MIT 全开源”**：几乎消除对超大规模展示文库的物理硬件依赖，彻底降低科研门槛；<br>2. **天然的“靶标柔性 + 化学热点多样性”**：`0.5–5.5 Å` 靶标适应重排与富芳香疏水锚点设计（`ExtFig 1d`），补齐了 RFdiffusion 在高带电或平面浅口处必须死靠大量采样碰运气的软肋；<br>3. **极具启发性的防过拟合验证体系（`ExtFig 7`）**：深刻揭示 `AF2 Multimer` 自评价幻觉会引爆假阳性，而强行切换到 `AF2 Monomer` + Rosetta 物理学指标实现极其稳健的质量兜底。 | 1. **依赖单一序列模式且缺少天然抗体级超长柔顺环灵活性**：主干产出仍偏爱三螺旋束或紧凑混合域（若不手动加重 `negative helicity loss` 很难自动生成全 $\beta$ 结构，而强行加负螺旋度损失又会导致计算通过率大幅下降 `Supplementary Fig. 1b–c`）；<br>2. **计算成本高、推理依赖大显存梯度反传**：正如作者末段坦承，直接通过庞大 AF2 权重做 100 多步反向传播相比前向流匹配/扩散（如 RFdiffusion3）非常吃 GPU 算力（在 `IFNAR2 180-190 aa` 上甚至耗时反超 RFdiffusion），且难拓展至含小分子配体或核酸全原子体系（AF2 本身不识非蛋白）。 |
| **实验与评估边界** | 1. **湿实验跨度堪称“小型百科全书”**：一次性打穿 12 类绝异难度的蛋白质靶点并直接拓展到人类患者血清真样本与 AAV 基因治疗，加上 4 套 X 射线晶体与 2 套 Cryo-EM 实测复合物结构直接检验原子偏差（1.7–3.1 Å）；<br>2. **诚实汇报所有瑕疵与非优结果**：不隐瞒 Der f21 `3.1 Å` 偏转、不隐瞒 IFNAR2 计算耗时劣势、不隐瞒多款候选蛋白在溶液存在自我二聚（如 PD-L1_b4、Der f21_b10、Bet v1_b2）及未能抢赢高亲和 CLDN4-CpE 等情况。 | 1. **排序指标 `i_pTM` 仅擅长“二元判活”而不擅长“排序亲和力”**：作者指出（并另见 EGFR 公开赛观察），AF2 `i_pTM` 能很好地帮你在 1 和 0 之间砍掉死胎（结合 vs 不结合），但无法精确预言谁是 1 nM、谁是 500 nM（与解离常数 $K_d$ 线性相关较差）；且 AF2 同样对单个核心点突变不够敏感；<br>2. **合成微型蛋白免疫原性风险未在体内评估**：虽然 `60–240 aa` 全新合成结合物非常耐热稳健，但正如作者自身在总结里承认，反复静脉输注后在体内的免疫原性挑战尚未开展动物模型免疫原性实测。 |

## 4.2 跨文献横向对比表（“2025–2026 四大主流 Binder 设计体系正面剖析”）

| 对比维度 | **`BindCraft`（2025，本作）** | `RFdiffusion`（[[@watson2023Novo|2023]]） | `RFdiffusion3`（[[@butcherAtomicFunctionalSite2026|Science 2026]]） | `RFdiffusion Antibodies`（[[@bennett2026Atomically|Nature 2026]]） |
| :--- | :--- | :--- | :--- | :--- |
| **生成核心机制** | **AF2-Multimer 反向传播序列优化（Hallucination）** + `MPNNsol` | 刚体骨架 $SE(3)$ 扩散 + `ProteinMPNN` | 全原子 14/23 槽自由点云 U-Net 扩散 + `MPNN` | 专用微调版 **抗体框架 + HCDR3/六CDR** 扩散 + **微调 RF2** 筛选 |
| **靶蛋白构象是否柔性** | **是（主侧链全柔，RMSD $0.5\text{–}5.5\text{ Å}$）** | 否（传统保持靶标绝对刚性） | 允许在全原子条件框架下高精耦合微调 | 对抗原结合表位做局域侧链微松弛重排 |
| **结合物支架拓扑类型** | 自由通用迷你蛋白（默认偏 $\alpha$-束，可强制变全 $\beta$） | 自由通用迷你蛋白（偏向螺旋束） | 任意蛋白 + **RNA/DNA 适配体** | **严格天然免疫球蛋白 VHH（纳米抗体）与 scFv** |
| **湿实验命中率（代表范围）** | **10%–100%（均值 46.3%，测 6–53 条直出 nM 级）** | 常见 0.1%–15%（常需筛选数百–上万条） | 专注极端复杂酶/蛋白-核酸（酶高达 58% *cis* 活性） | VHH/scFv 初始极低（需酵母展示或挑出低nM再亲和成熟至亚nM） |
| **临床免疫原性风险** | 较高（全新非天然人造小蛋白，需脱免疫原化） | 较高（需表面优化） | 视用途而定（偏向酶工业催化剂与探针） | **天然自带临床极低免疫原性与完备 Fc/半衰期平台优势** |

## 4.3 核心术语表（Glossary）

| 术语英文 | 中文释义与在 BindCraft 中的功能作用 |
| :--- | :--- |
| **AF2 Backpropagation / Hallucination** | AlphaFold2 梯度反传“幻觉”设计：跳过随机采样再打分，直接对输入连续氨基酸概率矩阵沿可微结构损失函数求导（$L\times 20$ 梯度），迭代雕刻出与靶标深度契合的序列与折叠。 |
| **MPNNsol（Soluble ProteinMPNN）** | Goverde 等（2024）研发的水溶性增强型 ProteinMPNN 权重；BindCraft 在锁死距离靶标 4 Å 的所有相互作用关键残基不变的前提下，用其重设计内核与表层显著大幅挽救大肠杆菌表达溶解度。 |
| **AF2-Monomer vs. AF2-Multimer Asymmetry** | 作者方法学杀手锏：利用仅吃单条多肽链折叠数据训练的 `AF2-Monomer` 来作为独立无偏“冷酷裁判”，消除使用 `AF2-Multimer` 既当设计师又当裁判导致的严重假阳性膨胀（ExtFig 7）。 |
| **Negative Helicity Loss** | `weights_helicity` 设成负值（如 -1 到 -3）即可对 $i\to i+3$ 螺旋骨干接触施加罚分，打破深度网络重 $\alpha$ 轻 $\beta$ 魔咒，强迫出最高达 80% 的全 $\beta$ 折叠结合体。 |
| **sCLDN1 Soluble Analogue** | 用 `Goverde 2024` 可溶化算法改造天然多跨膜紧密连接蛋白 CLDN1 得到的水溶性替代物，令膜蛋白结合物可先在溶液中轻松用 SPR 初筛再回去中和天然细胞表面野生型受体。 |
| **AAV VR-V (497–498) Insertion & N/C Termini Loss** | 将 `N/C` 端距离惩罚损失开启使设计蛋白变成近似环状出入口，并经 `-(GSG)1-` 插入 AAV6 病毒 VP3 表面新位点 497–498（VR-V 环）替换原始肝素受体的重靶向工程技术。 |

---

# 5. 自测练习与深度思考题（点击展开答案）

> [!question] 思考题 1：为什么 BindCraft 不直接使用最新最强大的 AlphaFold3（或直接让 AF2-Multimer 一站式搞定），反而偏偏执着于“**AF2-Multimer 生成 + MPNNsol 改写表层 + AF2-Monomer（无多序列比对单序列）打分过滤**”这一套看似兜圈子的混搭设计？
> > [!success]- 点击查看参考解析
> > 1. **为何生成端用 Multimer 而不是 Monomer**？因为 `AF2-Multimer` 在大量天然蛋白–蛋白复合体上训练，比只见过单体链折叠的 `AF2-Monomer` 生成的界面平均大 **20%**、包含更灵活多样的环形界面并更懂诱导契合重塑；
> > 2. **为何中间非要插 `MPNNsol`**？因为纯靠梯度反传“幻觉”出来的序列往往带有奇特氨基酸配比（为迎合 AF2 内部激活值）导致大肠杆菌包涵体不溶、表达极差；固定界面 4 Å 核心不变，只让 `MPNNsol` 优化外面疏水核心与水溶表面完美解决表达问题；
> > 3. **为何裁判端坚决舍弃 `AF2-Multimer`（乃至谨慎看待 `AF3`）而重用 `AF2-Monomer`**？ExtFig 7 用实测阴/阳性样本大比拼证明：`AF2-Multimer` 一旦对同样由 Multimer 体系设计的界面打分，甚至会给实验死活不结合的假阳性阴性样本打出 `i_pTM ≈ 0.72–0.80` 的极高分；甚至连强大的 `AF3`（ExtFig 7c）仍给出大量假高分点；反倒是从未过度迎合复合体虚假接缝的 `AF2-Monomer` 在“真绑定 vs 假绑定”上能保留清晰锐利的分水岭，加上 Rosetta 氢键/形状互补把关才铸就 46.3% 均值成功率！

> [!question] 思考题 2：面对“同一批骨架与序列设计流程”，为什么 BindCraft 设计出的界面富含大体积芳香/杂环锚点残基（Tyr, Trp, Phe, His, Met），而 RFdiffusion 产出的设计却极度偏向小残基（Ala, Leu, Glu）且总轨迹通过率比有些靶标低十几倍（如 BBF-14 需要 9,417 条 vs BindCraft 305 条）？
> > [!success]- 点击查看参考解析
> > 1. **先骨架后序列的物理信息断层 vs 全原子/软侧链端到端耦合**：`RFdiffusion1` 扩散过程中靶标是死板不动的、扩散出来的骨架**根本没有实体侧链**，它只能大致摆出离表面 4–6 Å 的主链圆柱（多半排成最容易凑出的普通 $\alpha$-螺旋束），等后续 `ProteinMPNN` 填侧链时，狭窄空间已很难舒展塞进需要特定精确二面角才能插进凹槽的大块芳香侧链（Trp/Tyr/Phe），于是 MPNN 被迫退化挑选体积保险的 Ala/Leu 等小氨基酸；
> > 2. **BindCraft 的全序列协同与靶标微松弛红利**：AF2-Multimer 从第 1 步开始就携带了全 20 种氨基酸的连续隐式侧链构象推演与全蛋白耦合能量评价，同时**允许靶蛋白自身侧链与局部主链发生 `0.5–5.5 Å` 诱导避让/迎合移动**，于是能手把手把大色氨酸、酪氨酸精确卡入目标表面微坑里锁死亲和力。

> [!question] 思考题 3：当针对没有任何可溶性膜外大域的多跨膜蛋白 `CLDN1` 设计中和药物时，BindCraft 如何巧妙绕开“膜蛋白极难大规模重组纯化上芯片测 SPR”的工程死胡同？又为何对高亲和同族蛋白 `CLDN4` 失效？
> > [!success]- 点击查看参考解析
> > - **破局“膜蛋白纯化难”的两段式策略**：利用同期工作设计的、完美保存野生 CLDN1 胞外表面全部立体表位的**水溶性全人工类似物 `sCLDN1`（sCldn1-14 / 18）** 充当替代设计靶标兼 SPR 初筛钓饵；先快速筛选拿回低纳摩尔/百纳摩尔级结合体（`b9`, `b12`），验证结合后再直接丢进**表达天然野生全长膜蛋白 `CLDN1 WT` 的真实真核活细胞系（Sf9）** 里用 `CpE` 毒素杀伤实验和 MST 验证生理活性（Fig. 2j–l）；
> > - **对 CLDN4 失效的原因**：一是序列特异性设计本来就是贴着 `CLDN1` 胞外环表位雕刻的，二更重要的是产气荚膜梭菌肠毒素 `CpE` 本身对 `CLDN4` 的原生结合亲和力比对 `CLDN1` **高出足足 ~400 倍**，非同源设计体在此高亲和力竞争壁垒下不足以压过内源毒素。

> [!question] 思考题 4：尽管 BindCraft 在通用微蛋白结合物（Miniprotein Binders）上表现亮眼，为什么半年后 David Baker 团队的 [[@bennett2026Atomically|RFdiffusion Antibodies (Nature 2026)]] 仍要专门费劲去死磕成功概率极低得多的“从头设计 VHH / scFv 抗体”，而不能全部用 BindCraft 迷你螺旋束一统天下？
> > [!success]- 点击查看参考解析
> > 1. **临床免疫原性（Immunogenicity）与成药代谢鸿沟**：BindCraft 生成的全人工合成 60–240 aa 螺旋束虽热稳定性高、亲和力轻易达纳摩尔，但它们与人体天然免疫球蛋白组几乎无序列同源性（平均 PDB 序列一致性仅 **14.4%**），在人体重复给药极易引发强烈抗药抗体（ADA）清零免疫反应与快速肾脏清除（需额外工程改造融合 Fc 等）；
> > 2. **构象动力学拓扑差异**：天然抗体（VHH / scFv）依靠极其刚硬保守的 $\beta$-三明治框架托举高度柔顺的 1–6 条长环形 **CDR 环** 进行分子识别——这恰好碰到了纯 AF2 梯度反传与默认通用损失偏爱的软肋（AF2 单序列模式下对长非规则环与抗体框架配对极不敏感），必须借由专门针对抗体结构微调的扩散与全细粒度 CDR 评估器方能跨入真正的临床抗体赛道。

> [!question] 思考题 5：BindCraft 的 `AF2 i_pTM` 到底应该怎么正确使用？为何论文结尾明确告诫用户“不要试图只靠排高 `i_pTM` 挑出最高亲和力 $K_d$ 候选”？
> > [!success]- 点击查看参考解析
> > 1. **强二元分类器而非线性回归器**：在 `ExtFig 2h`、`ExtFig 4g`、`ExtFig 7a` 及 Adaptyv EGFR 比赛复盘中，高 `i_pTM`（如 `> 0.75–0.85`）确实与“**是否真实发生交叉/靶向结合**”高度相关——能帮你高置信剔除 `i_pTM < 0.5` 的纯无效随机蛋白；
> > 2. **与物理结合自由能 $\Delta G$ 脱钩的原因**：`i_pTM` 度量的是 AlphaFold2 在统计结构训练分布下对界面接触拓扑几何**存在不确定性的位置置信度（期望 TM）**，而不是基于精细量子静电力学、去溶剂化熵损和范德华堆积紧密度的热力学结合吉布斯自由能 $\Delta G$（且 AF2 对单个致命界面热点突变的敏感性很迟钝）。因此最佳实践是先用 **`i_pTM > 0.5` + Rosetta 接口物理指标（`SC > 0.6`、埋藏不饱和氢键 `< 4`、多氢键）** 共同筛出安全稳健前 20 池，再从中选测多样拓扑约 10 条做实测 `SPR/BLI`，以“高命中稳拿可用范围”替代盲赌单一最高分！

---

## 6. PDF 高亮批注同步区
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
