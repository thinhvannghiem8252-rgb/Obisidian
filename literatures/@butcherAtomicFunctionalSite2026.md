---
title: "Atomic functional site scaffolding in biopolymers with RFdiffusion3"
aliases:
  - RFdiffusion3 2026 Science 原文精读
  - Butcher 2026 RFdiffusion3
tags:
  - Literature/ProteinDesign
  - AllAtomDiffusion
  - BiopolymerDesign
  - EnzymeDesign
  - RNADesign
  - Metalloprotease
  - Phosphotriesterase
  - Science2026
authors:
  - "Jasper Butcher"
  - "Rohith Krishna"
  - "Raktim Mitra"
  - "Seth M. Woodbury"
  - "Donghyo Kim"
  - "Rafael I. Brent"
  - "Yanjing Li"
  - "Nathaniel Corley"
  - "Andrew Favor"
  - "Anqi Chen"
  - "Paul T. Kim"
  - "Jonathan Funk"
  - "Gabriela Bastidas Reinoso"
  - "Kejia Wu"
  - "Aiko Muraishi"
  - "Helen E. Eisenach"
  - "Saman Salike"
  - "Simon Mathis"
  - "Tuscan Rock Thompson"
  - "Antonia Ruder"
  - "Enisha Sehgal"
  - "Andrew Kubaney"
  - "Jie Chen"
  - "Yuliya Politanska"
  - "Brian Coventry"
  - "Odin Zhang"
  - "Florence J. Hardy"
  - "Bo Qiang"
  - "Kieran Didi"
  - "Maxwell Kazman"
  - "Lars L. Schaaf"
  - "Frank DiMaio"
  - "David Baker"
journal: "Science"
year: 2026
published: "2026-11-26"
doi: "10.1126/science.aeh2982"
status: 精读完成
related:
  - "[[@watson2023Novo]]"
  - "[[@krishna2024Generalized]]"
  - "[[@ahern2026Atomlevel]]"
  - "[[@dauparas2025Atomic]]"
  - "[[@abramson2024Accurate]]"
  - "[[@geffner2025Proteina]]"
  - "[[@lauko2025Computational]]"
collections:
  - "从头蛋白设计/5. 深度生成范式：幻觉、扩散、流匹配与多模态大模型"
citekey: butcherAtomicFunctionalSite2026
zotero-key: 32TPQ9LQ
zotero_uri: zotero://select/library/items/32TPQ9LQ
---

# Atomic functional site scaffolding in biopolymers with RFdiffusion3

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/32TPQ9LQ)
> - **PDF 附件**：[science.aeh2982.pdf](file:///C:/Users/yang/Zotero/storage/TARJSDPR/science.aeh2982.pdf) · [Butcher 等 - 2026 - Atomic functional site scaffolding in biopolymers with RFdiffusion3.pdf](file:///C:/Users/yang/Zotero/storage/S5CGRCNR/Butcher%20%E7%AD%89%20-%202026%20-%20Atomic%20functional%20site%20scaffolding%20in%20biopolymers%20with%20RFdiffusion3.pdf)
> - **Citekey**：`@butcherAtomicFunctionalSite2026`
> - **统一开源生态**：Rosetta Commons Foundry（`https://github.com/RosettaCommons/foundry` · 数据构建引擎 AtomWorks · 本作实验流水线 `https://github.com/baker-laboratory/Metallohydrolase_Enzyme_Design`）
> - **核心关联**：[[@ahern2026Atomlevel|RFdiffusion2 (Nat Methods 2026)]] · [[@abramson2024Accurate|AlphaFold 3 (Nature 2024)]] · [[@dauparas2025Atomic|LigandMPNN (Nat Methods 2025)]]

---

# 1. 文献元数据与全景知识地图

## 1.1 文献身份档案与时代坐标

> [!note] 文献身份档案
> - **标题**：*Atomic functional site scaffolding in biopolymers with RFdiffusion3*（基于 RFdiffusion3 的生物大分子原子级功能位点从头设计）
> - **作者**：Jasper Butcher†、Rohith Krishna†*、Raktim Mitra†、Seth M. Woodbury†、Donghyo Kim†、Rafael I. Brent†、Yanjing Li†、Nathaniel Corley†、……、Frank DiMaio、David Baker*（华盛顿大学 IPD / HHMI 等多单位合作，*Science* 2026-10-15 在线发表，2026-11-26 见刊 Vol. 394: eaeh2982）
> - **DOI**：`https://doi.org/10.1126/science.aeh2982`
> - **历史地位**：**彻底告别“残基刚体 Frame”的生物大分子全原子通用生成引擎**。如果说 `RFdiffusion1` 是骨架级扩散、`RFdiffusion2` 是“局部原子化催化位点 + 残基刚体骨架”的半过渡态，那么 **`RFdiffusion3（RFD3）` 则是整个扩散生成范式的彻底重构**：它抛弃了繁琐的 $SE(3)$ 刚体框架、高耗时 RoseTTAFold 三轨三角模块以及序列预设，改用仅含 **168M 参数的 AF3 式轻量化“2 层 Pairformer + 局部稀疏原子-Token U-Net Transformer”** 对蛋白、小分子、金属、DNA/RNA 中的**每一个自由重原子直接执行全原子三维扩散**（推理速度比 RFD1/RFD2 **快约 10 倍**！）。这使单个模型同时解锁非经典 RNA 适配体共设计、蛋白–核酸混合催化剂（核糖核酸酶 P）以及单盘 96 孔零样本筛选即获双锌金属磷酸三酯酶（`ZAPP-1`~`ZAPP-5`）与专一性降解致病性甲状腺素运载蛋白（TTR）淀粉样纤维靶点的锌金属蛋白酶（`TTRg11`, 56/96 有活）。

## 1.2 核心主旨与系统框架导图（TL;DR）

> [!abstract] 核心主旨（TL;DR）
> 1. **14 原子（蛋白）/ 23 原子（含核酸）“虚拟原子填充”全原子统一表述**：所有蛋白残基统一扩充为 **4 主链原子 + 10 侧链原子**（色氨酸最大值），所有核酸核苷酸统一扩充为 **12（RNA）/ 11（DNA）糖磷骨架原子 + 11 碱基原子**，较小基团多余的虚拟槽位折叠在 $C_\beta$ 或独立索引上（从而让等构型的 `Cys/Ser` 与 `C/U` 依然清晰可辨）。全长序列与侧链在纯三维点云空间同步扩散，非索引催化固定原子本身直接作为额外自由原子 Token 原生嵌入扩散轨迹。
> 2. **轻量级 AF3 式 U-Net Diffusion + 2 层 Pairformer（168M 参数，快 10×）**：砍掉原 AF3 的 48 层 Pairformer（AF3 约 350M 参数）与极其耗时的 **三角乘法更新 / 三角注意力（Triangle updates/attention）**，只用 2 层轻量特征初始化器 + `Atom Transformer (3层, 局部空间邻域稀疏注意力) → Token Transformer (18层交叉池化主干) → Atom Transformer (3层)`，并首创 **扩散单步内循环（Stepwise Recycling）** 在不增加参数下提升细腻几何精修；推理耗时相对 RFD1/RFD2 暴降 **一个数量级（50–400 aa 仅 ~1–11 s/design）**。
> 3. **超越蛋白疆界：RNA 复杂伪结与混合蛋白–RNA 催化核心**：在 Eterna OpenKnot 57 项高难度 RNA 折叠中（`W05`, `P08` 等），RFD3 直接同步生成可折叠的 RNA 序列与结构，`LDDT > 0.9` 达 **21 例**（vs `RFDpoly` 10 例），并在非经典碱基配对（Leontis–Westhof `SW`/`HS`/`SH` 等）复现率上达到 **~33%–50%**（`RFDpoly` 在 `SW`、`HW` 上彻底为 0）；成功生成靶向 `AMP`（RMSD `2.99 Å`）和 `FMN`（RMSD `2.52 Å`）的全新三茎环 RNA 适配体，以及重现核糖核酸酶 P 蛋白–RNA 混合水分子激活核心（**插入 RMSD 低至 `0.36 Å`**）。
> 4. **双峰超高难度零样本体外酶设计（各仅测 96 株全部命中）**：
>    - **六残基双核锌磷酸三酯酶 `ZAPP-1`–`ZAPP-5`**：从头构建包含**翻译后氨甲酰化赖氨酸（$\text{Lys-CO}_2$）桥联两个 $\text{Zn(II)}$ 离子**、并按 RASA 定向暴露对硝基苯酚离去基的超复杂口袋（6 个分离孤岛）。首轮仅测 96 株获 4 株有活，最佳 `ZAPP-1` 与 AF3 预测 `Cα RMSD = 0.53 Å`，具经典 $\text{HCO}_3^-$ 依赖的 $\text{Lys-CO}_2$ 可逆激活动力学（$+ \text{Bicarbonate}$ 催化速率暴增 **11 倍**，$k_{\text{cat}}/K_M = 2.0\pm 0.6\ \text{M}^{-1}\text{s}^{-1}$，$k_{\text{cat}}/k_{\text{uncat}} = 3\times 10^5$，经质谱与六位点 Ala 突变彻底确证，文末补注更显示其晶体结构 `39CY`/`39CX` 已成功解析！）；第二轮 ML 力场复优化再中 `ZAPP-2`（$4\ \text{M}^{-1}\text{s}^{-1}$，加速 $5\times 10^5$ 倍）。
>    - **抗淀粉样纤维 TTR 靶向金属蛋白酶 `TTRg11`**：针对人甲状腺素运载蛋白（TTR）病理核心 $\beta$-链表位 `PAINVAVHVF`（PDB `8GBR`），构建引导 $\beta$-链+锌水激活+氧阴离子洞复合模板，**单轮 96 株筛选即在顺式（*cis*）裂解检测命中高达 56 / 96（58.3%）活性克隆！** 反式（*trans*）FRET 筛选的 **`TTRg11`**（`0.95 Å` $C_\alpha$ RMSD vs AF3）**无需任何进化优化即达成 $k_{\text{cat}}/K_M = \mathbf{1,100 \pm 300\ \text{M}^{-1}\text{s}^{-1}}$**（$k_{\text{cat}}=0.072\ \text{s}^{-1}, K_M=70\ \mu\text{M}$），严格依赖 $\text{Zn(II)}$ 且精准区分开 Tau、SAA、$\alpha$-Synuclein、TDP-43 等六种其他淀粉样 $\beta$-序列！

```mermaid
flowchart LR
    A["架构革命：由 Residue Frame → Free-Atom 自由原子流<br/>蛋白(4+10=14原子) + 核酸(12+11=23原子) 虚拟原子统一表达<br/>2层轻量Pairformer + 稀疏Atom/Token U-Net (168M, 提速10×)"] --> B["全能多模态生成条件<br/>Target靶标 · Polymer类型 · 对称群(C2等) · 氢键/RASA/质心 · SMILES"]
    B --> B1["1. 核酸共设计 (Fig. 2)<br/>OpenKnot 57题 LDDT>0.9翻倍(21 vs 10)<br/>Leontis-Westhof 非经典配对最高 50% · AMP/FMN 适配体"]
    B --> B2["2. 全原子酶设计超越 RFD2 (Fig. 3)<br/>AME 41酶 37/41 胜出 RFD2 · 侧链Dunbrack构象更天然<br/>C2 酶多聚体 + RNase P (RNA+蛋白混合活性中心, 0.36Å)"]
    B --> B3["3. 两场 <96构体 零样本高难催化湿实验 (Fig. 4)<br/>ZAPP-1..5 双锌磷酸三酯酶 (Lys-CO₂ PTM, 5×10⁵× 提速)<br/>TTRg11 靶向致病淀粉样蛋白酶 (56/96中靶, 1100 M⁻¹s⁻¹)"]
```

---

# 2. 核心架构革命：自由原子扩散 Transformer 与速度飞跃

## 2.1 从 RFD2 “外挂原子的刚体网络”到 RFD3 “原位原子级 U-Net”（Fig. 1 & Fig. 3B）

![Figure 1：RFdiffusion3 自由原子 100 步去噪轨迹、全生物学多模态控制接口、U-Net Transformer 网络架构与十倍推理加速曲线](../attachments/Zotero/butcherAtomicFunctionalSite2026/Fig1_RFdiffusion3_AllAtom_Trajectory.png)

> [!question] 为什么仅仅将催化基团“原子化”的 RFdiffusion2 还不够，非要推出全原子自由扩散的 RFdiffusion3？
> 在 [[@ahern2026Atomlevel|RFdiffusion2]]（**Fig. 3B 对比示意**）中，骨架本身仍然只是一团无侧链的三维刚体坐标系 `Frame`（$X_t$ 轨道），而那几个局部催化重原子是作为独立异质特征外挂进去的（$S_t$ 轨道）。这就带来了三大致命短板：
> 1. **其余非催化骨架根本看不见自己侧链与配体怎么撞车或互补**：生成过程中网络不能围绕配体氢键给/受体特征主动铺设次级相互作用网（因为非基序骨架压根没有显式侧链原子）；
> 2. **无法精确按“单个氢键原子 / 碱基边缘”控制界面**，也难以自然统一扩散拥有截然不同骨架环系的 DNA 和 RNA 核酸大分子；
> 3. **沿用老式 RoseTTAFold 三角更新架构导致推理极其缓慢**（400 残基单次往往突破数百秒）。

**RFD3 通过三大底层创新一举解决以上所有障碍（Fig. 1A–D）**：
1. **统一虚拟原子填充表征（Universal 14/23-Atom Padding Scheme）**：扩散启动前序列尚未知晓，不同氨基酸与核苷酸原子的数量各不相同。作者将**所有蛋白残基一律分配 4 个主链重原子 + 10 个侧链槽位（以最大的 Trp 为标杆）**；**核酸则分配 12（RNA）/ 11（DNA）糖磷骨架 + 11 个碱基槽位（合 23 原子最大值）**。未用到的冗余虚拟原子在训练真值中折回锚定于 $C_\beta$（等几何同分异构体如 `Cys/Ser` 与 `C/U` 则刻意错开分配不同虚拟原子槽序号以让模型精准区分）。这样全蛋白所有主链与侧链重原子就在同一张无界张量内自由扩散（**Fig. 1A** 可清晰看到 $t=100 \to 0$ 从杂乱全原子球云协同塑形为紧密咬合侧链的折叠晶体）。
2. **AF3 式跨尺度稀疏“原子-Token” U-Net Transformer + 极简初始化（168M 参数，Fig. 1C）**：
   - **极简条件前端（Feature Initializer）**：将 AF3 极其庞大的 48 层 Pairformer **大幅裁剪为仅仅 2 层**（仅作条件几何预编码），并**全面剔除所有计算爆炸的三角乘法/三角注意力更新层**！整网参数量精简至 **168M**（不到 AF3 的一半）；
   - **三段式跨尺度交互主干**：① 3 层 **Atom Transformer**（仅在噪声坐标空间彼此距离相近的原子间做**局部距离键稀疏注意力**，防止长链显存爆表与裁切伪影）；② 经注意力权重池化（Cross-attention Down-pooling）汇总至 **18 层核心 Token Transformer** 交换远距全局语义；③ 再经反池化读出（Up-pooling）回送至 3 层 **Atom Transformer** 雕琢埃级原子碰撞；
   - **扩散步内循环（Stepwise Recycling）**：每一步去噪可沿虚线将上一微步原子状态与表征回灌，在不增加模型参数前提下换取更深层迭代精修能力。
3. **十倍级硬件推理速度碾压（Fig. 1D，NVIDIA A6000 实测）**：横跨 50 至 400 残基，**RFdiffusion3（绿色折线）全程只需约 ~0.9 秒（50 aa）至 ~11 秒（400 aa）即可完成一条全原子设计**，较同步最新模型 `BoltzGen` 快超 2 倍、较同门上代 **`RFdiffusion1` 和 `RFdiffusion2`（蓝/粉线动辄几十至近三百秒）直接提速约 10 倍以上**！

**Fig. 1 逐面板速览**：
- **Panel A**：直观演示 100 步去噪过程中，$x_t(\text{input})$ 自由原子混合云（按链/区域着色）与对应一步干净预测 $\hat{x}_0$ 如何同步长出二级螺旋片层并定型精准的侧链包装；
- **Panel B**：支持五大工业级条件直接混搭输入——靶标结合蛋白（`Binder targets`）、混合聚合链型（`Polymer type`，如蛋白+RNA）、任意点群对称性（`Symmetry Group` 如 `C3`）、任意原子级活性位点（`Active site`）及高自由度 `Ligand SMILES`——全由同一个 RFD3 架构统一输出五大类别高精复合物；
- **Panel C–D**：模块化数据流图与 A6000 上 RFD3 vs BoltzGen / RFD1 / RFD2 对数尺度单样本耗时定量实测曲线。

## 2.2 分阶段层级训练策略与原子条件新能力（Methods & Supplementary Figs. S1–S5）

- **AtomWorks 与全库混合层级训练**：基于 2024 年 12 月前的全量 PDB 生物复合物（蛋白–蛋白、蛋白–小分子、纯核酸、蛋白–核酸、RNA–小分子），叠加高质量 AlphaFold2 蛋白蒸馏预测集与 **RoseTTAFold3 (RF3)** 预测的 RNA 结构蒸馏集，采用**先全任务预训练 $\to$ 再按特定核酸/蛋白接口任务重点微调**的两段式防过拟合配方（另单独放出专门精调的 `RNA-tuned checkpoint`）。
- **下游赋序的双轨制实践发现**：尽管 RFD3 连蛋白与核酸序列都能同步直接生成（Fig. 1C 右下粉字），作者实测发现——**对于蛋白质，Diffusion 后继续用 `ProteinMPNN` / `LigandMPNN` 重新赋序能大幅拉高折叠回代自洽性；而对于 RNA，RFD3 直接联生的 RNA 序列本身就已经高度可折叠（无需外挂反折工具直接采纳）**！
- **多方位基准横扫（Figs. S3–S5）**：蛋白结合蛋白测试（5 靶标各 200 设计，RF3 评估）：RFD3 **5/5 全胜 RFdiffusion1**、**3/5 胜过同步模型 `BoltzGen`** 且结构多样性在全 5 靶标居冠、速度快 >2 倍；小分子结合袋设计（4 分子基准，AF3 复折验证）：RFD3 在 **3/4** 上全面超越 RFdiffusionAA 与 BoltzGen，配合 `RASA` 埋藏度 + 原点质心引导精确控制配体口袋朝向。此外还支持单个原子级的**氢键供体/受体状态（H-bond donor/acceptor status）**指定！

---

# 3. 生物大分子全场景验证：从 RNA 适配体到复杂杂合酶（Figs. 2–3）

## 3.1 高复杂度 RNA 折叠、非经典碱基配对与 RNA 适配体共设计（Fig. 2）

![Figure 2：RFdiffusion3 在 RNA 碱基配对条件约束、OpenKnot 基准测试、非经典 Leontis-Westhof 配对复现与 AMP/FMN RNA 适配体设计上的全盘展现](../attachments/Zotero/butcherAtomicFunctionalSite2026/Fig2_Nucleic_Acid_Codesign_RNA_DNA.png)

**Fig. 2 逐面板深度精读**：
- **Panel A（Token 级二级结构碱基配对条件）**：用户可用经典点括号矩阵把二级配对地图（绿色 `Paired`、橙色 `Unpaired`、灰色自由推理 `Mask`）直接作为特征输入，约束高阶假结（Pseudoknot）构象生长。
- **Panel B（Eterna OpenKnot 57 项高难 RNA 折叠共设计 `LDDT` 散点对决）**：取每题 5 样本最优 LDDT 对比基于 RFAA 的专职核酸模型 `RFDpoly`。绝大多数气泡稳居对角线左上 **RFD3 胜出区**：**RFD3 取得 `LDDT > 0.9` 高精谜题高达 21 个（`RFDpoly` 仅 10 个），`RMSD < 4 Å` 达 9 个（vs `RFDpoly` 5 个）**！
- **Panel C（非 PDB 原生高阶假结实例叠加检验）**：2 阶假结 `W05`（RFD3 设计蓝 vs AF3 预测灰，**全原子 RMSD 仅 `1.94 Å`**）与极难 3 阶假结 `P08`（**`3.98 Å`**），结构轮廓几乎高度重合。
- **Panel D（Classifier-Free Guidance `CFG` 强度 $\gamma_{\text{CFG}}$ 调控箱线图）**：随 $\gamma_{\text{CFG}}$ 从 `1` 增至 `3`（注：原文图轴 `□_CFG` 即图注中的 $\gamma_{\text{CFG}}$），**条件吻合度加权 F1 分数（Condition adherence，上图）稳定爬升至完全达到甚至稳超 `RFDpoly` 中位虚线**，而同时下图的折叠结构 `LDDT`（~0.79）毫无下降损伤！
- **Panel E–F（非经典 Leontis–Westhof 碱基对几何保真度统计）**：RNA 丰富三级催化结构的核心在于糖缘（`S`）/Hoogsteen 缘（`H`）/经典 WC 缘（`W`）构成的**非经典氢键碱基对**。E 图显示 `SW`、`HS`、`HW` 三种复杂配对设计（蓝）与 AF3 复折（灰）几乎零误差重合；F 柱状图更揭示：在 `HW`（Hoogsteen-Watson）与 `SW`（Sugar-Watson）这两类关键非经典作用上 **`RFDpoly`（黄柱）的 AF3 复现率居然为彻底的 `0%`，而 `RFD3`（绿柱）一举拿下 `33%` 和 `~50%`**，`HS/SH/WH` 也达到 ~42%–47%（2–3 倍领先 `RFDpoly`）！
- **Panel G–H（全新从头小分子结合 RNA 适配体 Aptamer：`AMP` 与 `FMN`）**：联合启用“埋藏 RASA 条件 + 50% 样本施加氢键约束”，各采 1,200 设计：H 图显示虽受限于柔性 RNA 适配体自身多构象离散性（AF3 中位配体 RMSD ~`3.42 Å`），依然拿下 **~1%（$\le 4\text{ Å}$ 严格线）** 与 **~24%（AMP）/ ~30%（FMN）的 8 Å 内结合态**；G 图具体展示了三茎环包绕 `AMP`（`2.99 Å`）和 `FMN`（`2.52 Å`）并在非配对核心形成密集氢键堆积网的高精度实例！

## 3.2 酶活性中心设计碾压 RFD2、C2 对称酶与核酶（RNase P）杂合共设计（Fig. 3）

![Figure 3：RFdiffusion3 自由原子酶活性中心扩散机制、AME 与四类六残基设计尺度对比、C2 对称多聚酶及蛋白-RNA 杂合 RNase P 成功重构](../attachments/Zotero/butcherAtomicFunctionalSite2026/Fig3_InSilico_Enzyme_Active_Sites.png)

**Fig. 3 逐面板深度精读**：
- **Panel A & B（全原子直接扩散 vs RFD2 的双轨折衷方案）**：
  - **B 图原理对照**：RFD2（上）必须把完整扩散骨干（$x_t$ 粉色 `N-Cα-C`）与侧链原位（$s_t$ 深蓝）割裂开（图右显示 RFD2 催化侧链硬塞回主链时产生机械撕扯），而 RFD3（下）直接把**每残基全 14 个原子（$I\times 14$）**拉平到同一连续点云轨迹，仅将需固定催化端原子（`Tip atoms` `C`）作为等地位 Token 原位锁定；
  - **A 图过程追踪**：展示 `Cys–His–Asp–Gln` 四联催化口如何在 $t=100 \to 30 \to 20 \to 10 \to 0$ 的 100 步中动态寻觅最合理的蛋白螺旋片层承载链并从容“连线挂接”每一条侧链重原子。
- **Panel C（同一糖苷酶催化中心实例对照）**：在极严苛的 6 残基糖苷酶（Glycosidase）底部视角中，RFD2（左粉）与天然期望催化微环境的侧链配合明显生硬失配，而 **RFD3（右绿）精准摆出周围所有催化谷氨酸（Glu）与糖底物之间的多重致密氢键桥**！
- **Panel D（AME 41 反应标准基准对决 RFD1 & RFD2）**：按残基孤岛（1–7 islands）统计 `Chai-1`（侧链主链对齐全原子 `<1.5 Å`）通过率，**RFD3（青绿圆点）在 37 / 41（90%）任务上全面击败上一代 RFD2（米黄方块）**，尤其在 2–6 孤岛极难多片段酶设计上甩开巨大代差！
- **Panel E（四类真实“6 残基设计尺度”理论酶极限压测）**：考察醛缩酶（Aldolase）、鸟氨酸脱羧酶（Ornithine decarboxylase）、糖苷酶（Glycosidase）、磷酸三酯酶（Phosphotriesterase）各含 6 个催化残基的大规模任务（门槛极度收紧至 **侧链 `Motif RMSD < 1.25 Å`**！）：
  - **上图（严格通过百分比）**：在这项地狱级精度考验下，**RFD2 在除磷酸三酯酶有一丝极其微弱苗头外几乎全部归零，而 RFD3 四项全部稳定跑出约 1.5%–4% 合格结构！**
  - **下图（Dunbrack 旋转异构体概率损失，`<1` 代表构象能量极其自然）**：RFD3 产出的催化侧链 $\chi$ 角旋转异构体损失中位数全部稳稳处于天然虚线（`1.0`）之下（即**既卡住原子位置、侧链扭角又绝不别扭畸变**），明显优于 RFD2。
- **Panel F（首次实现无索引原子基序上的 $C_2$ 对称多聚体酶设计）**：在 AME 基准 15 个具有天然 $C_2$ 对称性的酶案例上（多达每亚基 7 个催化残基！），展示 `M0643` 交界双亚基对称体与 AF3 预测叠加，**全局及对称接口 RMSD 低至 `0.73 Å`**！
- **Panel G（蛋白 + RNA 核酶混合活性中心重构：`RNase P` Holozyme，PDB `3Q1Q`）**：选定需要“4 个催化 RNA 核苷酸（A 链 49–52）+ 1 个支撑 RNA（A 321）+ **3 个蛋白辅基侧链残基（B 链 56–58）** + 固定 RNA 底物（C 链 1–4 & 79–86）”共同螯合催化金属离子激发亲核水分子的 **核糖核酸酶 P 全酶活性中心**！RFD3 在单次推理中同时联合扩散出 **50–80 nt RNA + 100–120 aa 蛋白辅因子，使这 8 个跨越蛋白和 RNA 边界的催化原子的插入重定位 RMSD 竟然低至惊人的 `0.36 Å`！**

---

# 4. 体外双宗硬核酶设计湿实验（各仅测 $\le 96$ 构体全胜，Fig. 4）

![Figure 4：RFD3 零样本设计的两代双核锌磷酸三酯酶（ZAPP-1..5）及 TTR 靶向金属蛋白酶（TTRg11）体外催化机制、突变消融、米氏动力学与底物专一性验证](../attachments/Zotero/butcherAtomicFunctionalSite2026/Fig4_Phosphotriesterase_Metalloprotease_Exp.png)

作者挑选了两项公认极难、远超 [[@ahern2026Atomlevel|RFdiffusion2]] 单核锌水解酶实验难度的生物化学战役，且均**不依赖任何天然同源酶折叠，直接从化学反应过渡态原子蓝图“零样本单盘 96 孔（One-shot）”推进到湿实验验证**：

## 4.1 战役一：从头设计含 PTM 翻译后修饰 $\text{Lys-CO}_2$ 的双核锌磷酸三酯酶（`ZAPP-1`–`ZAPP-5`，Fig. 4A–I）

- **难题极大，几何极端复杂**：拟降解模型有机磷底物对氧磷（**Paraoxon**，水解产物对硝基苯酚 PNP 在 **405 nm** 呈强烈黄色光吸收，**Fig. 4A**）。天然磷酸三酯酶活性中心由分居 **6 个完全独立残基孤岛** 的残基构成：**4 个 His、1 个广义碱 Asp/Glu、以及 1 个极其罕见的翻译后氨甲酰化赖氨酸（$\text{Lys-CO}_2$）** 同时作为桥联配体锚定 **两颗 $\text{Zn(II)}$ 金属离子** 来极化激活桥联水分子发起进攻！此外底物本身极柔性。作者用量子化学计算过渡态并配合 **RASA 条件（Fig. 4B）** 把疏水乙基链严密埋进疏水核心、特意把硝基苯酚离去基朝向开放水相溶剂出口，随后 `LigandMPNN` 赋序，并用 `AF3 + Chai-1` 共检挑选 96 条在大肠杆菌表达 + C 端 Strep-tag II 亲和纯化并补锌测活！
- **首战即命中 `ZAPP-1` 与 $\text{Lys-CO}_2$ 可逆碳酸氢盐机制确证（Fig. 4C–F）**：
  - 96 株里一次拿到 **4 株** 显著多周转（Multiple turnover）活性酶，均出自同一 RFD3 基础骨架，代表性最优者 **`ZAPP-1` 与 AF3 对带 PTM $\text{Lys-CO}_2$+双锌+底物复合物全重折预测图吻合至惊人的 `Cα RMSD = 0.53 Å`**（**Fig. 4C** 展示它是一个全新人工设计的螺旋束顶盖口袋结构，`H89, H93, E92, H133, H170, K16` 精准合围，且**文末 Note added in proof 宣布 ZAPP-1 已正式成功解出两套单晶结构 PDB `39CY` 和 `39CX`！**）。
  - **生化学铁证三连击**：
    1. **$\text{HCO}_3^-$ / $\text{CO}_2$ 动态氨甲酰化调控（Fig. 4D–E）**：如未额外补充 $\text{NaHCO}_3$ 促进赖氨酸自发与 $\text{CO}_2$ 可逆形成氨甲酰修饰，活力大降；**加入碳酸氢盐后 $k_{\text{cat}}$ 狂翻 11 倍**（$0.0013 \to \mathbf{0.015\pm 0.003\ \text{s}^{-1}}$），催化效率暴增 4 倍达 **$k_{\text{cat}}/K_M = 2.0\pm 0.6\ \text{M}^{-1}\text{s}^{-1}$**（$K_M = 8\pm 2\ \text{mM}$，相对于自发水解速率提升 **$k_{\text{cat}}/k_{\text{uncat}} = (3\pm 1)\times 10^5$ 倍**！）；
    2. **质谱直捕获 PTM**：使用三乙基氧鎓四氟硼酸盐将不稳定的 $\text{Lys-CO}_2$ 乙基化锁定后，ESI-MS 质谱（`fig. S14`）直接检出完全符合该修饰质量的谱峰；
    3. **六位点丙氨酸扫描零容忍敲除（Fig. 4F）**：将预测的 `H89, H93, K16, H170, H133, E92` 挨个突变为 Ala，全部引发活力断崖归零或崩溃，证明催化剂绝对精确依赖设计活性口工作！
- **第二轮机器学习力场重优化多骨架全面开花（`ZAPP-2`–`ZAPP-5`，Fig. 4G–I）**：基于 ZAPP-1 上跑机器学习势场（MACE MLFF）过渡态精细优化所得 Theozyme 重投 RFD3 另测 192 株，直接横跨 **4 套截然不同立体拓扑骨架（Scaffold 2–5）** 诞生一众新催化酶！最精彩的是 **Fig. 4H 的序列位置条带图**：清晰标出 `H1–H4 / K / E` 在 ZAPP-2 / ZAPP-3 / ZAPP-4 / ZAPP-5 一级氨基酸序列中的相对排布位置与先后顺序完全自由重洗牌（如 ZAPP-2 里 `H1(41)-K(64)-H3(148)-H2/E/H4(184-188)` vs ZAPP-3 里全盘逆序重组）！**其中 `ZAPP-2` 进一步把指标刷高到 $k_{\text{cat}} = 0.023\pm 0.006\ \text{s}^{-1}$、$k_{\text{cat}}/K_M = 4\pm 3\ \text{M}^{-1}\text{s}^{-1}$、催化倍增 $k_{\text{cat}}/k_{\text{uncat}} = (5\pm 2)\times 10^5$！**

## 4.2 战役二：零样本设计降解致病淀粉样蛋白 TTR 的序列特异金属蛋白酶（`TTRg11`，Fig. 4J–P）

- **疾病靶标与精细氢键模板设计（Fig. 4J–K）**：针对引发严重家族性及野生型淀粉样心肌病/神经病的甲状腺素运载蛋白（**Human Transthyretin, TTR**，`UniProt P02766`），锁定其病理淀粉样原纤维晶体（PDB `8GBR`）最核心最长的一条 $\beta$-链区域：**`PAINVAVHVF`**。不同于以往需要双向妥协修改底物序列的做法，作者以“天然真实致病肽段 `PAINVAVHVF`”为死命令，融拼 `4QHP` 氨肽酶 N 金属催化锌配位核心 + `AF3` astacin–底物氢键引导 $\beta$-链骨干模板（要求蛋白酶自发生成一条**引导 $\beta$-链（Guide strand）**与底物 P1/P1' 主链咬合并配以 $\text{Glu}$ 广义碱与 $\text{Tyr}$ 氧阴离子洞）。
- **超高命中率（56 / 96）与精专蛋白水解动力学（Fig. 4L–P）**：
  - 将 96 株新设计直接融合底物–`mScarlet` 作顺式（*cis*）裂解筛选（37 °C 孵育 18 小时），**竟然高达 56 / 96（58.3%）的构体展示出 $>10\%$ 实测切割活性（`fig. S18`）**！
  - 转入反式（*trans*）真实催化双荧光 FRET（`sfGFP–肽段–mScarlet`）测试选出最优酶 **`TTRg11`**（**Fig. 4L**：AF3 预测结构重折贴合度达 **`Cα RMSD = 0.95 Å`**，`H47, H51, E120` 三位协同螯合 $\text{Zn}^{2+}$、`E48` 当广义碱、`Y165` 充当稳定过渡态的氧阴离子洞）；**SDS-PAGE（Fig. 4M）** 见 1 小时内即可高效把全长底物 `S` 切断为产物 `P`，质谱精确定位断裂点恰在预设肽键，而阴性对比 `TTRg9` 完全不切断。
  - **铁一般的靶向专一性与金属依赖性（Fig. 4N–P）**：虽同属高度倾向折叠成 $\beta$-折叠的淀粉样疾病衍生短肽（横比 **Tau1、Tau2、SAA、$\alpha$-Syn1、$\alpha$-Syn2、TDP-43** 共 6 种），`TTRg11` 只猛烈切割其原配靶标 **`TTR`** 而对其他六者几乎零脱靶误切（Fig. 4N）；加入金属螯合剂 **EDTA** 夺走 $\text{Zn}^{2+}$ 后水解曲线彻底打平至本底零线（Fig. 4O）；**反式米氏动力学测定（Fig. 4P）直达 $k_{\text{cat}} = 0.072\pm 0.008\ \text{s}^{-1}$、$K_M = 70\pm 10\ \mu\text{M}$、$k_{\text{cat}}/K_M = \mathbf{1,100 \pm 300\ \text{M}^{-1}\text{s}^{-1}}$**——**不经任何定向进化摸索即一步迈入天然生物蛋白酶催化效率工作区**！

---

# 5. 学术价值批判、横向对比与术语表

## 5.1 学术贡献（优点）与核心局限（缺点）辩证评价

| 评估维度 | 突出优势（Pros） | 核心局限与风险（Cons） |
| :--- | :--- | :--- |
| **底层表征与模型效率** | 1. **“全原子自由点云 + 轻量 U-Net”完美范式替代旧刚体框架**：用 14/23 虚拟原子槽实现蛋白、小分子、金属与 DNA/RNA 一体化统一扩散；砍去三角层与精简 Pairformer 为 2 层让参数缩水一半、**单次推理骤快 10 倍**，从容应对海量采样与代理式（Agentic）闭环设计。<br>2. **无索引活性口极精定位与细粒度开关**：支持单个原子氢键供受体、`RASA`、对称点群（$C_2/C_3$）等，37/41 击败 RFD2，在 1.25 Å 地狱门槛下侧链 Dunbrack 旋转角极自然。 | 1. **蛋白序列本身仍需外接 `ProteinMPNN` / `LigandMPNN`**：虽然 RFD3 形式上能同步生成序列和全原子坐标，作者自己测得蛋白结构–序列自洽性仍明显不及后续用 MPNN 重设计（反而是 RNA 直出序列已经够好，呈现“蛋白靠外挂 MPNN、RNA 直接自生成”的混合形态）。<br>2. **依赖高质量初始结构先验与计算筛滤器（AF3/Chai-1/RF3）**：当遭遇高度柔性的 RNA 适配体时（Fig. 2G–H，AF3 中位配体偏差已达 `3.42 Å`），严格 `<=4 Å` 门槛的计算机过关率仍停留在约 **1%**。 |
| **功能跨界与湿实验深度** | 1. **真正跨入核酸从头创造并突破非经典几何**：RFD3 不只是加了“读核酸开关”，而是连复杂 2–3 阶 RNA 假结和曾完全崩溃的 `SW`/`HW` 非经典氢键配对都显著修复，打开计算设计核酶与核酸适配体的实用化门径。<br>2. **双高难度零样本全胜酶设计与单晶破冰**：在 `ZAPP` 系列搞定包含 $\text{Lys-CO}_2$ 翻译后修饰与双金属桥联的 6 残基超难有机磷水解口袋并快速追出晶体结构（`39CY`/`39CX`）；在真实病理靶标 TTR 原纤维核心 `PAINVAVHVF` 上实现 **58.3% *cis* 命中** 与 **$1,100\ \text{M}^{-1}\text{s}^{-1}$ *trans* 高专一金属蛋白酶**。 | 1. **本文的“核酸与蛋白–RNA 杂合体”完全未做湿实验验证**：尽管 `Fig. 2`（OpenKnot、AMP/FMN 适配体）与 `Fig. 3G`（RNase P 杂合催化核）在计算机 AF3 验证中惊艳无比，全文两条湿实验线全部集中在蛋白质酶（ZAPP 与 TTR）；RNA 适配体与人工核酶的体外真实验证仍属待填空白（文中提及 DNA 结合体另于同期预印本验证）。<br>2. **酶催化绝对上限尚未敌过经定向进化的天然或精雕酶**：`ZAPP-1/2` 对对氧磷虽已实现 $10^5$ 倍速率增强，绝对 $k_{\text{cat}}/K_M$ 仍只有 $2\text{–}4\ \text{M}^{-1}\text{s}^{-1}$（天然细菌磷酸三酯酶逼近扩散极限 $10^7\text{–}10^8\ \text{M}^{-1}\text{s}^{-1}$）；且在 **Fig. 2D 坐标轴中存在字符排版符号替换瑕疵**（$\gamma_{\text{CFG}}$ 框显为方框 `□_CFG`）。 |

## 5.2 跨文献横向对比（“全原子设计新时代三部曲”对比）

| 对比维度 | `Proteína`（[[@geffner2025Proteina|ICLR 2025]]） | `RFdiffusion2`（[[@ahern2026Atomlevel|Nat Methods 2026]]） | **`RFdiffusion3`（2026，本作）** | `La-Proteina` / `BoltzGen`（文中引用同时期竞品） |
| :--- | :--- | :--- | :--- | :--- |
| **基本自由度与表示** | 纯蛋白 $C_\alpha \in \mathbb{R}^{3L}$ 连续流 | 主链刚体 $SE(3)$ + 局部催化侧链 $\mathbb{R}^3$ 混杂 | **全原子自由 $\mathbb{R}^3$ 点云（14 蛋白原子 / 23 核酸原子）** | 全原子潜流或 AF3/Boltz 式原子扩散 |
| **网络架构特征** | 非等变 DiT/AF3 式 Transformer（含 Registers，可去三角层扩至 800 aa） | RFAA 三轨架构（含三角计算，偏慢） | **2 层 Pairformer + 局部稀疏 Atom/Token U-Net + 循环（无三角层）** | 各异，多数仍沿用复杂 Pairformer / 三角模块 |
| **推理耗时（400 aa）** | 无三角层极速（数秒–数十秒，支持大 Batch） | 较慢（$\sim 200\text{–}300\text{ s}$/设计） | **提速 $\sim 10\times$（约 11 s / 400 aa）** | BoltzGen 比 RFD3 慢约 2× |
| **核酸 & PTM & 湿实验** | 无核酸 / 无小分子 / 无湿实验 | 无核酸 / PDB & DFT 四机制单核酶全中 | **RNA 假结/适配体 + 蛋白-RNA 杂合 + $C_2$ 对称酶 + 双锌含 PTM $\text{Lys-CO}_2$ 酶 & TTR 蛋白酶（晶体已解）** | BoltzGen 主打通用结合体 |

## 5.3 核心术语表（Glossary）

| 术语英文 | 中文释义与在本作中的关键机理作用 |
| :--- | :--- |
| **Free-Atom Diffusion（自由原子扩散）** | 不预先定义刚体坐标系框架（如 `N-Cα-C` Frame），直接在连续三维空间对生物大分子的每一颗独立重原子（蛋白 14 槽/残基、核酸 23 槽/碱基）实施扩散去噪。 |
| **2-Layer Pairformer + Sparse Atom U-Net** | RFD3 核心轻量架构：把 AF3 原先极重的 48 层 Pairformer 削减到 2 层条件编码器、全砍三角乘法/注意力层，在粗细池化的 Atom Transformer 之间用局部距离阈值稀疏注意力捕捉氢键与微碰撞，总参仅 168M 却降耗 10 倍。 |
| **AtomWorks & Rosetta Commons Foundry** | 华盛顿大学 IPD 联合重构的新一代生物分子数据预处理统一框架（AtomWorks）及基础模型统一基础设施底座（Foundry，统一调度 RFD3、RF3、ProteinMPNN）。 |
| **Leontis–Westhof Classification** | RNA 非经典碱基配对的经典几何分类体系，按参与氢键的三条边缘——经典 Watson-Crick（`W`）、Hoogsteen（`H`）和核糖 Sugar（`S`）以及顺反式构型组合（如 `SW`, `HS`, `HW`）分类。 |
| **Posttranslational Carbamylated Lysine ($\text{Lys-CO}_2$)** | 磷酸三酯酶核心赖氨酸在细胞环境吸收 $\text{CO}_2$（或外加 $\text{NaHCO}_3$ 平衡供给）后于 $\epsilon$-氨基上自发发生的可逆氨甲酰化修饰，利用带负电的氨基甲酸根氧作为双核桥联配体同步固定两颗 $\text{Zn}^{2+}$。 |
| **TTR Fibril Target & *cis*/*trans* Protease Assay** | 针对导致系统性淀粉样变的甲状腺素运载蛋白 TTR 核心 $\beta$-链片段 `PAINVAVHVF`，先将酶与底物蛋白共价相连测 *cis* 自剪切初筛（56/96 有活），再拆为两个独立蛋白分子用 `sfGFP-substrate-mScarlet` FRET 测精确 *trans* 多周转催化效率（`TTRg11` $1,100\ \text{M}^{-1}\text{s}^{-1}$）。 |

---

# 6. 自测练习与深度思考题（点击展开答案）

> [!question] 思考题 1：为什么在序列尚未知晓、各氨基酸和碱基天然原子数相差悬殊（如甘氨酸 Gly 无侧链 vs 色氨酸 Trp 有 10 个侧链重原子；嘧啶 vs 嘌呤）的扩散初始阶段，RFD3 还能直接跑全原子三维点云扩散而不产生通道混乱？
> > [!success]- 点击查看参考解析
> > RFD3 巧妙引入了**固定上界的“统一虚拟原子填充槽（Universal Padding）”**策略（`figs. S1–S2`）：
> > 1. 所有蛋白位置无论之后解出什么氨基酸，都一律预设 **4 主链原子 + 10 侧链原子（共 14 槽）**；所有核酸位置（RNA/DNA）一律按最高配额给出 **12/11 骨架原子 + 11 碱基原子（共 23 槽）**；
> > 2. 在构建训练数据时，实际原子少于槽位的残基把多余的“虚拟占位原子”折迭放到自己的 $C_\beta$（或标准锚点）上。尤其精妙的是，针对键合几何几乎长得一模一样的**等构型同分异构体（如蛋白里的半胱氨酸 `Cys` 与丝氨酸 `Ser`，或者 RNA 里的胞嘧啶 `C` 与尿嘧啶 `U`）**，作者故意为它们指派了**彼此错开的虚拟原子索引顺序**——这样网络仅看哪几号虚拟原子脱离了 $C_\beta$ 就能一秒分辨化学身份与极性，彻底解决匿名点云扩散的原子数不匹配难题。

> [!question] 思考题 2：在设计降解致病 TTR 纤维的锌蛋白酶 `TTRg11` 时，RFD3 为何能在不扭曲目标天然底物序列的前提下，仅筛一盘 96 孔即取得高达 **56 / 96（58.3%）** 的实测剪切命中率，并且不误伤 Tau、$\alpha$-Synuclein 等同样富含 $\beta$-折叠倾向的淀粉样肽段？
> > [!success]- 点击查看参考解析
> > 1. **氢键互补导向的极度精确口型定制（Fig. 4K）**：RFD3 首次允许在单个原子粒度上直接强制指定“生成骨架的 Guide strand 主链氢键供/受体与底物肽段 `PAINVAVHVF` P1/P1' 主链形成反平行 $\beta$-折叠拉链配对”，同时严丝合缝包裹住锌水激活三联配体（`H47, H51, E120`）、广义碱 `E48` 和氧阴离子洞 `Y165`（全原子 `Cα RMSD = 0.95 Å`）。这种双链贴合把过渡态精确锁定于可裂解肽键之前；
> > 2. **序列定制裂解槽的立体+静电排斥护城河**：由于 RFD3 + LigandMPNN 在围绕 `PAINVAVHVF` 全重原子直接塑形蛋白口袋侧链（不同于过往蛋白酶“先做通用大口再勉强挑能切的多肽”），其裂解裂隙深处的凹凸口袋和侧链疏水/极性匹配严密服从 `PAINVAVHVF` 独特的侧链序列分布，从而对同样是 $\beta$-折叠、但侧链化学排布不同的 `Tau`、`SAA`、`$\alpha$-Syn`、`TDP-43` 形成天然立体排阻（Fig. 4N）。

> [!question] 思考题 3：ZAPP-1 磷酸三酯酶的活性中心包含自然界极罕见的翻译后修饰 **$\text{Lys-CO}_2$**，模型如何确保纯靠大肠杆菌体外表达出来后该位点真能与溶解的二氧化碳可逆组装并工作？实验设计又是怎样排除假阳性测活假象的？
> > [!success]- 点击查看参考解析
> > 1. **计算端把 $\text{Lys-CO}_2$ 当作不可分割的非标准侧链整体显式输入**：在 Theozyme 输入图（Fig. 4B）中，带着两个桥联负电氧的氨甲酰化赖氨酸被作为核心原子锚点同步桥连两颗 $\text{Zn}^{2+}$，周边仅放通用极性/组氨酸协调且由 RASA 迫使氨甲酰微环境深埋保稳；
> > 2. **生化验证三重铁证排除假象**：① 体外故意不加与添加 $\text{NaHCO}_3$ 对比动力学（Fig. 4E）：加碳酸氢盐驱动可逆 $\text{CO}_2$ 加成后 $k_{\text{cat}}$ 立即暴增 **11 倍**（证实催化依赖可逆氨甲酰化开关）；② 使用三乙基氧鎓四氟硼酸盐做化学捕获衍生化，由质谱（ESI-MS）直接检出氨甲酰化共价加合物（`fig. S14`）；③ 针对全部 6 个催化残基一一做成单个 Ala 突变体并大肠杆菌单克隆纯化测定，全员大幅或彻底失活（Fig. 4F），外加文末单晶结构（`39CY`/`39CX`）实锤认证。

> [!question] 思考题 4：为什么 RFD3 要在极力效仿 AlphaFold 3 扩散架构的同时，又狠心把 AF3 最核心的 48 层 Pairformer 削砍成仅仅 2 层、且全部删掉三角更新（Triangle updates），这样做到底牺牲了什么又赚回了什么？
> > [!success]- 点击查看参考解析
> > - **为什么 AF3 需要 48 层 Pairformer，而 RFD3 不需要**：AlphaFold 3 做的是**“从一维氨基酸序列推导未知全局三维拓扑”**（折叠问题），全靠超深层 Pairformer + 三角注意力从共进化多序列比对 MSA 里“脑补出全图成对距离矩矩阵”；相反，RFD3 做的是**“多模态条件生成（给定部分目标靶标/基序坐标与长度约束）”**，设计对象的宏观拓扑根本就是**从零采样生成的变量**，并不需要提前从一条给定序列死算全图精确距离约束；
> > - **巨大收益**：删掉 46 层 Pairformer 与所有 $O(L^3)$ 三角模块使网络锐减至 168M，直接换来 **10 倍级（~11 s @ 400 aa）推理加速**，把大量算力释放到反复跑 `Atom Transformer`（局部 3D 距离稀疏注意力）+ `Stepwise Recycling` 上，使“生成大量全原子方案并用 AF3/RF3 下游淘汰筛选”成为高性价比实用流水线。

> [!question] 思考题 5：对比 **RFdiffusion3** 与我们在 [[@geffner2025Proteina|Proteína]]（纯骨架扩散/流匹配）和 [[@hayes2025Simulating|ESM3]]（离散多模态 LM）中看到的方法，当下（2026）蛋白质/生物大分子生成模型的路线分化呈现出什么全景规律？
> > [!success]- 点击查看参考解析
> > 当代底层生成基础设施已清晰分化出**三条各司其职的旗舰主轴**：
> > 1. **极致纯骨架尺度与可编程宏观拓扑线（Proteína）**：纯 $C_\alpha$ 非等变流匹配去掉三角层后专攻“极速、高多样性、800 aa 超长折叠与 CATH 拓扑控制”，负责大框架工业底座；
> > 2. **序列-结构-功能亿级 Token 统一演化语言模型线（ESM3）**：在 31.5 亿序列演化谱系上做跨模态可编程“思维链”寻路，专攻极端远缘序列跳跃创新（如 `esmGFP`）；
> > 3. **微米/埃级原子精准催化与跨生物分子界面线（RFdiffusion3）**：放弃序列预知与宏大语言词表，专注将“氢键供受体、$\text{Lys-CO}_2$ PTM、金属水活化、DNA/RNA 非经典配对与多聚体对称组装”推进**亚埃级连续三维扩散精雕**，并与 AF3/RF3 + `LigandMPNN` 在 Foundry 平台合龙成为当前功能蛋白与核酶设计的最锐利手术刀！

---

## 7. PDF 高亮批注同步区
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
