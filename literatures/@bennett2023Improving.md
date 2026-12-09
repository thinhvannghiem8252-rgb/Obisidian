---
title: "Improving de novo protein binder design with deep learning"
tags:
  - Literature/ProteinDesign
  - 文献笔记
  - 从头蛋白设计
  - 结合蛋白设计
  - 干实验过滤
  - AF2-Initial-Guess
  - ProteinMPNN-FastRelax
authors:
  - "Nathaniel R Bennett"
  - "Brian Coventry"
  - "Inna Goreshnik"
  - "Buwei Huang"
  - "Aza Allen"
  - "Dionne Vafeados"
  - "Ying Po Peng"
  - "Justas Dauparas"
  - "Minkyung Baek"
  - "Lance Stewart"
  - "Frank DiMaio"
  - "Steven De Munck"
  - "Savvas N Savvides"
  - "David Baker"
journal: "Nature Communications"
year: 2023
published: "2023-05-06"
doi: "10.1038/s41467-023-38328-5"
status: "精读完成"
related:
  - "[[@cao2022Design]]"
  - "[[@jumper2021Highly]]"
  - "[[@baek2021Accurate]]"
  - "[[@dauparas2022Robust]]"
  - "[[@watson2023Novo]]"
collections:
  - "从头蛋白设计/3. 结构预测、共折叠与干实验过滤体系"
citekey: bennett2023Improving
zotero-key: IJ2VLPAP
zotero_uri: zotero://select/library/items/IJ2VLPAP
---

# Improving de novo protein binder design with deep learning — 利用深度学习结构预测过滤与图神经网络赋序将从头结合蛋白设计成功率暴拉近十倍 (`dl_binder_design`)

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/IJ2VLPAP)
> - **PDF 附件**：[IJ2VLPAP.pdf](file:///C:/Users/yang/Zotero/storage/25DZ4G2F/IJ2VLPAP.pdf)
> - **核心元数据**：*Nature Communications* 14, 2625 (2023; Accepted 2023-04-24) · DOI: `10.1038/s41467-023-38328-5` · 标配工具库：[nrbennet/dl_binder_design](https://github.com/nrbennet/dl_binder_design)
> - **主题坐标**：`3. 结构预测、共折叠与干实验过滤体系`（结合蛋白两大失败根因定位 × `AF2 Initial Guess` 与 **`pAE_interaction < 10`** 黄金滤网 × **`ProteinMPNN-FastRelax`** 协同循环 × 湿实验命中率暴增 `8–30×`）

---

# 一、核心结论与时代意义（TL;DR）

## 一句话核心贡献

**如果说 [[@cao2022Design]] 用经典 `Rosetta` 打通了“仅凭靶蛋白三维结构从头设计全新结合蛋白”的路径但苦于成功率多低于 `0.05%`（常需测试数万条基因才能换来寥寥几例），本文则精准破译了其背后深层病因，并用“深度学习正交过滤 + 深度学习快速赋序”将这台传统引擎的干实验筛选命中率一举暴拉近 `10` 倍（甚至在纯物理工具完全失灵的靶标上实现 `0` 到 `1` 的突破）：**作者首先针对 Cao 等人跨 `10` 个靶点的 `~100 万` 条实测设计进行大规模回顾性诊断，明确界定出两类核心失败模式——**Type 1（单体未能按设计折叠）** 与 **Type 2（折叠好了却未按设计姿势结合靶点，实为主导因素）**；随后发明关键工程协议 **`AF2 Initial Guess`**（向 AlphaFold2 注入靶点模板并将 Rosetta 设计复合体原子坐标写入首轮 `prev_pos` 初始状态），确立了决定性的界面筛选黄金阈值 **`pAE_interaction < 10`**。在随后针对 `ALK`、`LTK`、`IL-10Rα` 及 `IL-2Rα` 四大极具生物学价值的新靶标进行 **`~80,000` 条酵母展示 + BLI 验证的前瞻性双盲大战** 中，`AF2` 过滤组在 `LTK` 和 `IL-2Rα` 上将成功率狠抬 **`8` 倍与 `30` 倍**，更救活了纯物理过滤全军覆没（0 命中）的 **`ALK`** 与 **`IL-10Rα`**！最后团队将耗时的 Rosetta 序列设计替换为 **`ProteinMPNN` 联合 Rosetta `FastRelax` 循环（`ProteinMPNN-FR`）**，使单位等价 CPU 计算时间产出高通过率候选设计的能力进一步提升 **`~8` 倍**——所开源的 **`dl_binder_design`** 至今仍是整个 `RFdiffusion` 结合蛋白生态下游不可替代的事实标准后处理与质检工具箱。

## 四大关键数据与工程创新速览

| 维度 | 核心痛点（`Cao 2022` 经典物理时代） | 本文 `dl_binder_design` 革新方案 | 实证效果与定量提升 |
| :--- | :--- | :--- | :--- |
| **1. 结合设计失败归因与诊断** | 虽经严苛 `Rosetta score_per_res` 与 `ddG` 过滤，湿实验真命中仍往往不足千分之一 | 回顾剖析 `10` 个靶点 **`~100 万`** 实验序列：对照测试单体 (`AF2`/`RF2`/`DAN`/`Rosetta`) 与复合物界标，定位主因为 **Type 2 界面结合失败** | 单体 `pLDDT` 仅局部区分；而引入 **`AF2 pAE_interaction < 10`** 与结构 RMSD 瞬间在 Top 1% 中把所有真阳性显著富集分离 |
| **2. `AF2 Initial Guess` 突破共折叠失明** | 单体设计序列无 MSA（单序列），而复杂靶点含长环（如 Spike）或互作偏弱时原生 AF2 直接判为游离态 (`Unbound`) | 引入 **靶蛋白模板** 并将 Rosetta/扩散复合体坐标写入首轮循环 **`prev_pos`** 作为初始猜测状态（跳过随机搜索噪声），再让 AF2 自由弛豫验证是否“弹开” | 成功以 `1.0–2.0 Å Cα RMSD` 全数精准复现 **`5/5`** 已知晶体微型结合蛋白复合物（包括此前原生 AF2 判不结合的 **`LCB1/LCB3`**） |
| **3. 四大医学新靶标前瞻盲战（~80k 序列）** | `Rosetta` 对光滑或极性界面（如 `ALK`、`IL-10Rα`）筛出的顶分候选往往是“能量自欺假阳性” | 四靶点各自从 ~10M RifDock $\rightarrow$ ~1M 设计经统一 `AF2` 打分拆两组盲订基因库做 YSD 滴定（`SC50 < 4 μM`）与 BLI 验证 | 物理过滤在 `ALK`/`IL-10Rα` **均收获 0 命中**，而 **`AF2` 过滤在两靶点成功拿下标的**；在 **`LTK` 提速 8×、`IL-2Rα Site 1` 狂提 30×**！ |
| **4. `ProteinMPNN-FR` 极速序列协同引擎** | 单条 `AF2` 过滤需 `~30 GPU-s` 且仅 `~2.3%` 通过率；传统 Rosetta 设计单链就要 `~350 CPU-s`（效率 `7.6e-7`） | 用 **`ProteinMPNN`**（`~2 CPU-s`）取代 Rosetta 设计，并结合类似柔性设计的 **`ProteinMPNN + FastRelax` (`ProteinMPNN-FR`)** 交替迭代微调骨架（`~120 CPU-s`） | AF2 过检率（`pAE_int < 10`）由 `2.3%` 翻倍跃至 **`6.6%`**；等算力下生成合格设计效率 `ProteinMPNN` 提 **`~5×`**、**`ProteinMPNN-FR` 提 `~8×`（`2.2e-6`）** |

---

# 二、核心技术路线与工程协议拆解

## 1. 微型结合蛋白设计失败的物理学两分法（Fig. 1a–c）

作者创造性地从构象自由能面角度把一切设计失败清晰解构为互相关联的两大关口：

- **Type 1 Failure（单体折叠能量陷阱，Fig. 1b）**：合成出来的一维序列在溶液中并非停留在预设的迷你螺旋束能谷，而是掉入了另一条能更低的“错误单体折叠态”。由于 Rosetta 早已在输入筛选中强制压低 `score_per_res`，该单一物理分几乎丧失额外鉴别力（Fig. 1d）；反观基于单序列输入的深度学习折叠器 **`AF2` / `RF2`**（预测单体与设计 C$\alpha$ RMSD 吻合度及 **`pLDDT`**）以及局部三维卷积 **`DeepAccuracyNet (DAN)`**（单单体仅 `~0.5 GPU-s` vs AF2 `~5 GPU-s`）能明显分离折叠可靠的样本。
- **Type 2 Failure（假阳性绑定能陷阱，Fig. 1c——首要主谋！）**：即使单体序列老实折对了构象，其与靶点相互作用热力学能量井往往不及“二者各自水化自由游离态（Unbound）”稳定；加之 Rosetta 的两体可分解近似打分难以精准权衡远程脱溶剂化与柔顺熵损失，造成海量“表面看 **`ddG`** 很负、实则根本粘不上去”的空炮设计。

## 2. `AF2 Initial Guess` 工作机理：把结构预测器变成“稳定度物理检验仪”

为什么可以直接拿几乎没见过多少从头设计小蛋白的 AlphaFold2 来鉴别绑定？团队深刻指出其底层逻辑完全不同于单纯在局域极小点算微分的 Rosetta 或 DAN：

1. **隐式能量地貌的全局对比**：AlphaFold2 在训练时读遍了所有天然折叠蛋白与界面，“默认知道一个稳态折叠和紧实相互作用面应当满足何等苛刻的局部接触与极性饱和规律”。如果把设计复合体喂进去它竟然“稳稳留在了原位且高度自信（低 `pAE_interaction`）”，实质上等价于该界面通过了整个天然折叠空间的全局热力学抗漂移考验（Global folding landscape consistency check）！
2. **三项极简关键改写（Methods & `dl_binder_design`）**：
   - 仅给大分子靶蛋白生成真实 MSA（或更快捷地给靶点直接挂上实验晶体结构作为 Template），而**对人为新造的小分子/微蛋白结合体仅输纯单序列，并彻底关闭或极大幅削减多余附加 MSA 特征（极大提速推理）**；
   - 为了消除自由从零搜寻时因靶标某个非重要长 Loop 误褶而全盘跑飞（例如早先 `AF2` 预测 `LCB1/LCB3` 对接新冠 Spike 失败即因 Spike 含一段未稳长环），在首个循环把原生全零初始化的变量 **`prev_pos` 直接赋值为 Rosetta 设计的复合体全原子初始猜测坐标**；
   - 如果该设计接口天生虚假（例如氢键未满足、疏水不贴合），哪怕开头“把你硬塞进靶蛋白口袋里”，经过 `AF2` 几轮 Recycle 的注意力迭代后模型也会自动把它“弹开或漂歪”、令跨链对齐误差 **`pAE_interaction`** 飙升至 **`>10–25`**；唯有真正的黄金接口才能牢牢吸在指定结合位点并斩获 **`pAE_interaction < 10`** 与低复合物 `Cα RMSD (< 5 Å, 目标域 < 2 Å)`。

## 3. `ProteinMPNN` 与 `ProteinMPNN-FastRelax (ProteinMPNN-FR)` 双剑合璧（Methods）

- 传统流程用 Rosetta 氨基酸设计平均每个序列耗时高达 **`~350 CPU-s`**（按论文硬件基准 `1 GPU-s = 100 CPU-s` 折算，加之 `AF2` 通过率仅 **`~2.3%`**，综合有效产出率仅 **`7.6 × 10^-7` 个合格设计 / 等价 CPU-s**）。
- 团队直接固定靶标序列并掩蔽结合体链，用 **`ProteinMPNN`** 进行逆折叠赋序（单次仅耗时 **`~2 CPU-s`**，暴快约 **`175×`**！），实验湿验证其真实成活率竟然与慢得多的 Rosetta 几乎一致（效率一跃翻约 **`5×`** 至 `1.6 × 10^-6`）。
- 敏锐洞察到 **`ProteinMPNN` 只做死骨架设计会过度受制于初始刚体骨架的细微误差**，团队受 Rosetta 柔性设计交替思想启发，构建了极简循环管线 **`ProteinMPNN-FR`**：`ProteinMPNN` 赋新序列 $\rightarrow$ 穿回骨架运行一次短平快 **`Rosetta FastRelax`** 微调释放新侧链碰撞或氢键微距 $\rightarrow$ 把微调后的新骨架再次交还 `ProteinMPNN` 重新赋序。仅耗 **`~120 CPU-s`** 却令设计样本一举穿透 `AF2` 的比例狂飙至 **`~6.6%`（近三倍提高！）**，综合产出效率达到惊人的 **`2.2 × 10^-6`**，在所有测验靶点上平均击败传统 Rosetta 高达 **`~8` 倍**！

---

# 三、全文献图表逐帧深度解析（Main Figures）

## Fig. 1：结合蛋白失败病理剖析及回顾性大样本（~100 万设计）筛选力对比

![Fig. 1 结合蛋白设计两类失效机制及DL与物理指标在Cao2022百万样本上的鉴别力对比](../attachments/Zotero/bennett2023Improving/Fig1_AF2_Metrics_Separate_Binders.png)

- **Panel a–c（从序列 $\rightarrow$ 折叠 $\rightarrow$ 结合的双级能量面模型）**：清晰对比 `Type 1 Failure`（设计单体构象落在一个浅局部极大能谷，真实溶液滑向深误折能谷）与 `Type 2 Failure`（结合态能量谷高于游离态能谷，复合体在平衡态解离）。
- **Panel d（在 `Cao 2022` `10` 个靶点上取各指标 Top 1% 候选的实验真阳性率：单体类指标对比）**：考察 `SC50 < 4 μM` 阳性富集度可见，经过前筛洗礼的传统 **`Rosetta (score_per_res)`（橙红斜纹）** 鉴别力几近于零；深度学习指标 **`AF2 pLDDT` / `AF2 Monomer RMSD` / `RF2 Confidence` / `DAN monomer LDDT`** 在 `FGFR2`、`IL7Ra`、`InsulinR`、`VirB8` 等上拉出了 `~1%–2.8%` 的区分力，证实排除错折单体确实有实质助益，但最高也只在 `~2%` 出头水平（说明仅折对单体还远远不够）。
- **Panel e（同组数据集上界面/复合物类指标对抗赛）**：画风骤变！当看 **`AF2 Confidence (pAE_interaction)`（深蓝实心柱）** 与 **`RF2 Confidence (pAE_interaction)`（洋红实心柱）** 以及 `AF2 Complex RMSD` 时，`FGFR2`、`IL7Ra`、`InsulinR`、`TrkA`、`VirB8` 的 Top 1% 结合率陡增冲破 **`3%–7%`**（相比传统 **`Rosetta (ddG)`**（橙柱 `~0.1%–1.2%`）暴涨数倍乃至高出十余倍）！这组背靠背对比强有力地宣告：**`Type 2` 结合界面误判才是压垮第一代物理设计命中率的真正元凶，而 `pAE_interaction` 是击穿该瓶颈的最利之矛**。

## Fig. 2：四项全新治疗靶标前瞻性湿实验验证与 `ProteinMPNN-FR` 效率碾压

![Fig. 2 深度学习过滤在四个新靶标前瞻实验及ProteinMPNN-FR效率提升验证](../attachments/Zotero/bennett2023Improving/Fig2_AF2_Filtering_Experimental_Success.png)

- **Panel a（`IL2RA`、`IL10RA`、`ALK`、`LTK` 前瞻大筛查 `SC50` 散点图及代表结合复合物结构）**：
  - 顶部直方图统计测验库体积：作者故意为传统 **`Old Method (Rosetta)`** 订购了更大的多达 `~1.5 万` 条候选，而仅仅给 **`New Method (AF2 pAE_interaction < 10)`** 分配了精干的约 `~2,000–5,000` 条预算（外加几万条 `Off-target` 对照）；
  - 中部散点（蓝点低于绿线 `4,000 nM` 即算阳性命中，纵轴对数 `SC50` 越靠下亲和力越强）：传统方法在 **`IL10RA`** 与 **`ALK`** 颗粒无收，甚至 `IL2RA` 也仅有 1 株命中；反观 **`New Method`** 不仅在全四靶标全员斩获极低至 **纳摩尔（`1–100 nM`）** 的优质结合物（随后全部通过大肠杆菌独立表达 + `BLI` 生物膜干涉证实无一例酵母展示假阳！），且底部展示的四张 AF2 复合物模型精确贴合目标表面（注：`IL-2Rα` 另一个极端棘手的 `Site 2` 上双方皆未拿到命中，如实汇报）。
- **Panel b（前瞻性真实实验成功率提升直观对比柱状图）**：青蓝 **`DL-Based Filtering`** 对比橘红 **`Physically-Based Filtering`**，实打实将 **`IL2Ra`** 从约 `~0.03%` 一脚踢至近 **`~0.9%`（暴涨 `30` 倍）**、**`LTK`** 暴涨 **`8` 倍**，并从 `0%` 空白处直接凿出 **`ALK (~0.18%)`** 与 **`IL10Ra`**。
- **Panel c（八大靶标 `ProteinMPNN` vs `ProteinMPNN-FR` vs `Rosetta Design` 等价算力有效产出效率图）**：横跨 `IL2Ra`、`IL10Ra`、`ALK`、`LTK`、`ROR1`、`cKIT`、`CD86`、`Tie2` 共 `8` 个临床/受体靶标，单位 `CPU-s` 等价计算时间产出的合格设计（`pAE_interaction < 10`）：灰色原生 `Rosetta` 全部低伏贴底；紫色单轮 `ProteinMPNN` 即大幅跃升 **约 `5` 倍**；黑色加入轻量微调轮替的 **`ProteinMPNN-FR`** 几乎在全部 `8` 靶中全面超越，综合效率飙升至 **`~8` 倍**！

---

# 四、方法论优势、局限性与跨代演进定位

## 核心优势

1. **学术史上少见的“从诊断病理到双盲湿实验闭环验证”典范**：没有停留在回顾性数据集做 ROC 曲线自嗨，而是同时利用 `100 万` 历史样本拆解真因、再投入约 `8 万` 条实体基因合成展开前瞻 A/B 盲测+独立纯化 `BLI` 验证，直接交出 `8–30×` 成功率提升的硬核成绩单。
2. **极简工程巧思发挥巨大杠杆（`AF2 Initial Guess` + `pAE_interaction < 10`）**：没有重头重新训练专门打分模型，仅仅改写了 AlphaFold2 代码里对首轮 `prev_pos` 变量的零初始化逻辑外加挂入模板、再以极低计算复杂度（略去额外 MSA）运作，立即驯服了一个原本为自然蛋白预测而生的庞然大物充当超高敏结合能“稳定性判官”。
3. **`ProteinMPNN-FR` 为后续整个行业确立了“固定骨架序列设计+轻微骨架弛豫”的标准工业协同配方**，且整个 `dl_binder_design` 代码完全开源开箱即用。

## 局限性与使用边界

1. **绝对命中率仍居于较低台阶（多为 `<1%`，且难靶如 `IL-2Rα Site 2` 仍旧失败）**：哪怕暴涨了 10 倍，单靶标成功率仍多停留在千分之一到百分之一水平（远未达到几成乃至全中的高度确定性），且初筛亲和力仍普遍落在中高纳摩尔范围，高亲和力常常还需二次亲和成熟（如饱和突变或后续扩散迭代）；这主要因为初代工作前端骨架依然出自相对老套僵化的天然迷你库刚体 `RifDock`，尚未切换为原生全从零扩散骨架生成器 **`RFdiffusion`**（[[@watson2023Novo]] —— 换用 `RFdiffusion` + `ProteinMPNN` + 本文的 `AF2 Initial Guess Filter` 后，湿实验命中率才进一步飙破 `10–30%+`！）。
2. **`AF2 Initial Guess` 在“诱导契合/柔性大靶标”上仍有偏刚性先验与假阳可能**：当引入刚性模板并初始化已知坐标时，模型虽然极其高效，但也可能对部分高疏水表面诱导构象微变不敏感，或对某些纯蛋白极性界面存在评价上限（这促使后来的 `BindCraft`、`BoltzGen` 与 `AlphaFold3` 等全原子/可微反传过滤策略持续演进）。
3. **仅支持纯粹蛋白结合体（纯二十种标准氨基酸）**：本文管线无法验证多肽糖链、金属催化中心或小分子药物界面（直到 [[@krishna2024Generalized]] 与 [[@dauparas2025Atomic]] `LigandMPNN` + `AlphaFold3` 补全全部拼图）。

## 跨代演进定位

| 文献 | 年份 | 角色与生态位 | 与 `Bennett 2023` 的黄金连接 |
| :--- | :---: | :--- | :--- |
| [[@cao2022Design]] | 2022 | 第一代纯物理结合蛋白设计极限 (`RifDock + FastDesign`) | 本文的 **核心出发基石与对比参照**：其开源的近百万组实验数据揭示了传统物理打分瓶颈 |
| **`bennett2023Improving`**（本篇） | **2023** | **深度学习正交质检过滤与 `MPNN-FR` 桥梁 (`dl_binder_design`)** | **连接一切前沿骨架生成模型与实体基因订单的黄金标准质检闸门（`pAE_interaction < 10`）** |
| [[@dauparas2022Robust]] | 2022 | 图神经网络逆向折叠核心 (`ProteinMPNN`) | 本文直接将其集成进 `ProteinMPNN-FastRelax` 循环，实证等算力下把合格产出率推高近 `8` 倍 |
| [[@watson2023Novo]] | 2023 | 扩散从零生成结合蛋白骨架 (`RFdiffusion`) | 将本文原本的“静态骨架 + `RifDock`”彻底替换成扩散直接塑形的新生骨架，再无缝接入本文 `ProteinMPNN` + `AF2 Filter`，实现命中率跃升至十位数百分比 |
| [[@pacesa2025Oneshot]] & [[@zambaldi2024Novo]] | 2024/2025 | 梯度直优化 `BindCraft` 与 `AlphaProteo` 等新一代工作 | 在本文“生成+滤波”启发下，或者用 `AF2/AF3` 梯度直反向传播（如 `BindCraft` 免采样过滤），或者结合 `AF3 ipTM` 持续进化筛选标准 |

---

# 五、核心术语表与自测思考题

## 核心专业术语表（Glossary）

- **Type 1 vs Type 2 Design Failure（结合设计两大失效模式）**：Type 1 指设计出的一维序列在单独折叠时并未折入预期目标单链构象；Type 2 指即使单链折对，该蛋白分子与目标靶点之间的界面结合热力学劣于各自水相解离态，未能实际成对组装。
- **`AF2 Initial Guess`**：通过修改 AlphaFold2 模型代码使首轮迭代不再从零原点启动，而是预先写入设计复合体三维初始坐标并挂入靶点结构模板，以此将 AF2 改造为免搜索、高通量的“局部构象界面热力学弛豫审查官”。
- **`pAE_interaction`（跨链成对对齐误差均值）**：取 AlphaFold2 预测的二维对齐误差矩阵（`PAE`）中专门跨越结合蛋白与靶标两条链的非对角交叉区域算术平均值；实验实证 **`< 10`** 为分离假阳性与真阳性结合体的最关键分水岭阈值。
- **`ProteinMPNN-FastRelax (ProteinMPNN-FR)`**：将极速图神经网络序列设计（`ProteinMPNN`）与物理力场全原子局部松弛（`Rosetta FastRelax`）交替迭代闭环的混合协议，兼顾极高吞吐与对紧密互作界面微骨架碰撞的协同消化能力。

## 自我检验与思考题（Active Recall Q&A）

> [!question] Q1：在《Cao 2022》的旧方案中明明早已用 `Rosetta ddG` 挑过了能量最低的前几万名，为什么在回顾 Fig. 1d–e 中 `AF2` 仅凭没怎么见过设计蛋白的参数就能再把阳性率骤拉近十倍？这说明深度学习看“好界面”究竟和传统物理打分有什么本质不同？
> [!success]- 点击查看解析
> 核心原因在于**“能量井局域深度 vs 全局构象风景面对比（Global Folding Landscape Check）”**！传统 `Rosetta ddG` 就像近视眼只站在设计师画死的那一个精确微构象点附近轻微抖动算力场差，一旦存在任何未埋藏孤立极性水桥遗漏或两体近似计算偏差，就会陷入“虚假能量低谷”；相反，AlphaFold2 在训练十万结构后内置了关于自然界稳定折叠与紧凑伴侣界面的全宇宙高维概率先验——它在推理中没有偏心地假设“这个设计是对的”，而是让蛋白自由重排折叠。若这设计存在一丝物理不协调，AF2 迭代就会顺势让它裂开或滑走（表现为高 `pAE_interaction`）；因此通过 AF2 的设计等价于**排除了万千种潜在竞争非结合伪构象**，一针见血剿灭了大量隐形的 **Type 2 假阳性**。

> [!question] Q2：既然原生 `AlphaFold2` 对 `Cao 2022` 已知的真实强效抗新冠结合体 `LCB1` / `LCB3` 都敢判出不结合，作者是怎么发现原因并用 `AF2 Initial Guess` 一招扭转 `5/5` 全部重现的？这里不会产生“泄题导致过拟合放水”的风险吗？
> [!success]- 点击查看解析
> 原生失效的直接原因是新冠刺突蛋白含有一个高度柔性长 Loop，缺少同源复合物约束的 `AF2` 先把靶标那段 Loop 折错了，进而彻底误伤挡住了原本正确的 `LCB1` 结合槽。作者首先**挂入靶标已知晶体模板**修稳靶标轮廓，但这居然造成除 `FGFR2` 外其他 4 个界面的对接全偏（因为单体模板压抑了默认采样搜索窗口，从原点启动找不到接口）；于是接着引入 **`Initial Guess` 直接在首轮 `prev_pos` 预填好预期对接坐标**。**它之所以没有产生“放水泄题”的作弊效果**，关键在于：**在随后的几轮深度表征演化和结构模块更新中，AF2 依然完全自由释放权重弛豫**——如若候选接口真实度不过关（其余 ~97.7% 设计），AF2 会干脆把预先摆好的设计从靶面上直接“踢飞”，照样打出 `pAE_interaction > 10–25` 无情淘汰，从而完好保留了严苛辨识力！

> [!question] Q3：为什么团队明明测出单用超高速的 `ProteinMPNN`（`2 CPU-s/个`）就能平替 `Rosetta`（`350 CPU-s/个`）达到近 `5` 倍效率提升，却还要多花几十倍算力去搭配看似古老慢吞吞的 `Rosetta FastRelax` 做成 `ProteinMPNN-FR`？
> [!success]- 点击查看解析
> 因为 **`ProteinMPNN` 是纯粹的刚性主链（Fixed-backbone）逆折叠网络**！当输入的初始骨架来自 `RifDock` 等尚未经过新界面精修的模版库（哪怕只有零点几埃的背骨微小偏移、略微挤到或离靶标侧链远了一丝），`ProteinMPNN` 为了保主链只能委屈求全填次优氨基酸（导致过检率偏低，约为 `2.3%` 上下）；但一旦用 `ProteinMPNN` 给出合理极性与空间拓扑雏形后介入一遍短暂 `Rosetta FastRelax`，靶点与结合体主侧链能微微退让半埃吃进完美氢键与紧密疏水堆叠，下一次迭代 `ProteinMPNN` 在这个贴合如丝的“已优化主链”上再重新填出最优解，**瞬间把 `AF2` 过检率从 `2.3%` 拉涨至 `6.6%`**！即使加上 `FastRelax` 的 `120 CPU-s`，最终产出每一枚合格候选的净单位算力成本仍然反超单轮 `ProteinMPNN` 冲到 **~8× 总提效**。

> [!question] Q4：本文验证发现 **`AF2 Filter`** 在 `IL2RA`、`LTK`、`ALK`、`IL10RA` 都斩获绝佳成功率跃迁，但为什么全篇所有阳性设计依然只在千分之一量级、而且 `IL-2Rα Site 2` 全军覆没？该漏洞在同课题组同年稍晚哪两项重磅技术里得到了实质突破？
> [!success]- 点击查看解析
> 最核心瓶口在于**“上游生成端依然死守天然迷你骨架库 + 刚体粗对接（`RifDock`）”**：天然库形体数量有限、往往难以在遇到凹陷极性强或者平缓疏水稀缺区（如 `IL-2Rα Site 2`）时恰好凑出高形状互补性核心几何体，即便下游滤波器火眼金睛也“巧妇难为无米之炊”。这一瓶颈很快就被同实验室的 **`RFdiffusion`**（[[@watson2023Novo]]）彻底解开：通过以靶点表面为中心直接全自由度扩散现造出完全度身定做的曲线螺旋互补骨架，再接上本文这套 **`ProteinMPNN-FR` + `AF2 Initial Guess`** 流水线后，把整体湿实验一次命中率推向了十几乃至三成以上！

---

## Zotero 原始标注与笔记同步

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
