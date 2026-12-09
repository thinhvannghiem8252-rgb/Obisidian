---
title: "Computational design of soluble and functional membrane protein analogues"
tags:
  - Literature/ProteinDesign
authors:
  - "Casper A Goverde"
  - "Martin Pacesa"
  - "Nicolas Goldbach"
  - "Lars J Dornfeld"
  - "Petra E M Balbi"
  - "Sandrine Georgeon"
  - "Stéphane Rosset"
  - "Srajan Kapoor"
  - "Jagrity Choudhury"
  - "Justas Dauparas"
  - "Christian Schellhaas"
  - "Simon Kozlov"
  - "David Baker"
  - "Sergey Ovchinnikov"
  - "Alex J Vecchio"
  - "Bruno E Correia"
journal: "Nature"
year: 2024
published: "2024-06-19"
doi: "10.1038/s41586-024-07601-y"
status: "精读完成"
related: []
collections:
  - "从头蛋白设计/4. 逆向折叠、序列设计与理化性质优化"
citekey: goverde2024Computational
zotero-key: YK7PF6VE
zotero_uri: zotero://select/library/items/YK7PF6VE
---

# Computational design of soluble and functional membrane protein analogues

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/YK7PF6VE)
> - **PDF 附件**：[YK7PF6VE.pdf](file:///C:/Users/yang/Zotero/storage/X6HV3HWD/YK7PF6VE.pdf)
> - **Citekey**：`@goverde2024Computational`
> - **发表信息**：*Nature* 631, 449–457（Received: 2023-05-03; Accepted: 2024-05-23; Published online: 2024-06-19; DOI: `10.1038/s41586-024-07601-y`）
> - **所属专题**：`从头蛋白设计 / 4. 逆向折叠、序列设计与理化性质优化`
> - **核心代码与权重点**：`AF2seq` 序列设计流水线（[github.com/bene837/af2seq](https://github.com/bene837/af2seq)）、可溶性重训练版逆向折叠权重 **`MPNNsol`**（[github.com/dauparas/ProteinMPNN/tree/main/soluble_model_weights](https://github.com/dauparas/ProteinMPNN/tree/main/soluble_model_weights)）

---

# 1. 研究背景与核心痛点：膜蛋白折叠宇宙的“可溶性壁垒”

天然膜蛋白（例如 G 蛋白偶联受体 GPCR、紧密连接蛋白 Claudin 与菱形蛋白酶 Rhomboid protease）占据人类基因组编码产物的很大比例，也是现代药物最核心的靶点家族，但其体外表达纯化高度依赖去垢剂（detergent）或脂质纳米盘重构，极易发生聚集失活。长期以来，“将膜蛋白可溶化（solubilization）”一直是结构生物学与蛋白质工程的梦想，但**天然可溶性蛋白折叠宇宙与膜蛋白折叠宇宙几乎完全割裂**：

1. **SCOP 结构分类学上的拓扑鸿沟**：作者借助 Foldseek 对 SCOP 数据库（2023 年 3 月版）中所有单域结构（包含约 31,502 个可溶性结构域与 1,075 个膜蛋白拓扑）进行分析后发现，**同时出现在膜环境与水溶环境中的共有折叠（overlapping folds）仅有 189 个**，绝大部分膜蛋白拓扑在天然可溶性蛋白库中根本没有同源可溶支架。
2. **仅做固定骨架表面极性突变为何失效**：直接用原版 [[@dauparas2022Robust|ProteinMPNN]] 或传统物理力场对天然膜蛋白晶体骨架重设序列，虽然可以降低表面疏水比例，但天然跨膜螺旋束中普遍存在跨膜序列特异的扭结（kink，如脯氨酸/甘氨酸诱发的螺旋弯曲）、保守活化基序（如 GPCR 中的 `DRY` 与 `NPxxY`）以及针对脂双分子层低介电环境演化出的松散/几何耦合骨架。一旦强行剥离膜环境并将表面全部替换为极性侧链，固定原始晶体骨架就无法满足水相折叠的氢键饱和与紧密疏水核心堆积需求，在单序列结构预测（AlphaFold2）或实验中往往坍塌聚集。
3. **传统骨架微扰策略的局限**：利用 Rosetta Backrub 或分子动力学（MD）模拟对参考晶体结构施加小幅骨架微扰，只能产生局限于天然序列近邻（低 BLAST e-value、高原生序列恢复率）的骨架变体，依旧无法摆脱膜蛋白的进化局部极小值。

为此，EPFL 的 Bruno E. Correia 团队联合 David Baker、Sergey Ovchinnikov 与 Justas Dauparas 等，提出了一种**将反演 AlphaFold2 梯度优化（`AF2seq`）与剔除跨膜蛋白数据重训练的可溶性逆向折叠模型（`MPNNsol`）串联**的全新策略：**先在序列空间内通过梯度反向传播让目标拓扑骨架“主动弛豫到可溶蛋白能量谷”，再用仅在可溶性蛋白上训练的 `MPNNsol` 重新填充高效水溶折叠序列，最后在需要时精准回插天然功能基序或激活态构象几何约束**，首次系统性地把原本不溶于水的经典跨膜拓扑（Claudin 4-TM、Rhomboid protease 6-TM、GPCR 7-TM）乃至特定信号传导构象，转变为高表达、高热稳定（部分 $T_m > 90\,^\circ\mathrm{C}$）、原子级精度可解析结晶的可溶性蛋白类似物（soluble analogues）。

---

# 2. 方法论体系：`AF2seq-MPNNsol-AF2` 三段式可溶性重构流水线

整个计算框架围绕“**骨架拓扑解耦（backbone-level relaxation）→ 可溶性序列重采样（soluble sequence redesign）→ 单序列结构自洽筛选（single-sequence refolding）**”三个模块展开，完全不依赖多序列比对（MSA）或人工编写拓扑设计规则（rules of folding）。

![Fig1_Fold_Space_Soluble_Pipeline](../attachments/Zotero/goverde2024Computational/Fig1_Fold_Space_Soluble_Pipeline.png)

> [!note] Figure 1 深度解析：折叠宇宙分布特征与 `AF2seq-MPNN` 骨架重塑设计流水线
> - **Panel a（SCOP 结构域拓扑重叠全景）**：对比了 SCOP 中天然可溶性结构域（31,502 个）与膜拓扑（1,075 个）在结构聚类空间中的分布，揭示二者交集极小（仅 189 个共有折叠），表明自然进化极少跨界复用同一折叠拓扑。
> - **Panel b（三段式可溶性蛋白设计流程）**：
>   1. **Stage 1（`AF2seq` 反演优化）**：给定目标折叠的参考 3D 骨架（target fold）与随机初始化的氨基酸概率矩阵（序列位置长度 $L$），使用禁用模板与 MSA、关闭循环（0 recycles）的单序列 `AlphaFold2`（`model_5_ptm`）作为可微物理代理模型，通过反向传播迭代优化序列特征，使预测结构不断逼近目标拓扑，同时引入 **soft start** 策略前移脱离初始伪局部极小值。这一阶段产出的不仅是序列，更关键的是**发生微小但关键水相构象弛豫的新骨干骨架（designed backbone）**。
>   2. **Stage 2（`ProteinMPNN` / `MPNNsol` 序列重新设计）**：丢弃 `AF2seq` 的中间序列，仅提取 Stage 1 后经 AF2 3 recycles + AMBER 弛豫后的平滑新骨架，交由基于消息传递图神经网络的逆向折叠模型重新生成氨基酸序列。若目标是天然难溶拓扑，则启用剔除跨膜蛋白重训练的 **`MPNNsol`**（高斯噪声 $0.1\text{ Å}$ 与 $0.2\text{ Å}$，屏蔽半胱氨酸 Cys）。
>   3. **Stage 3（`AF2` 单序列交叉验证筛选）**：将 `MPNNsol` 输出序列在无 MSA 的单序列 3-recycle 模式（`model_1/2/3/4/5_ptm`）下用 [[@jumper2021Highly|AlphaFold2]] 重折叠，设置严格的原子精度与序列新颖度三重过滤器。
> - **Panel c–d（`AF2seq` 与常规物理微扰的性能对照）**：以复杂对称/非对称测试拓扑评估不同骨干生成策略。相比 X-ray 原构象、Rosetta Backrub 或短程 MD 采样，`AF2seq-MPNN` 在**核心（core）与表面（surface）序列恢复率均显著压低至 $\sim 10\%\text{–}30\%$** 的同时，与 RefSeq 数据库同源序列的 BLAST e-value 推高至 $10^{-4}\text{–}10^{3}$ 区间（接近完全人工新序列），但依然保留最高的单序列重折叠一致性。

## 关键超参数与设计细则

1. **`AF2seq` 复合损失函数（Loss Function）**：
   $$\mathcal{L}_{\text{AF2seq}} = 1.0 \cdot \mathcal{L}_{\text{FAPE}} + 0.5 \cdot \mathcal{L}_{\text{dist}} + 0.2 \cdot \mathcal{L}_{\text{pLDDT}} + 0.2 \cdot \mathcal{L}_{\text{pTM}}$$
   共运行 500 步 Adam 优化，并在早期采用 `W_dist = 0` 的“soft start”降低初始距离图陷入硬截断的风险；全程屏蔽半胱氨酸（Cys）以避免二硫键错配导致包涵体聚集。
2. **`MPNNsol` 数据清洗与重训练**：
   在原版 ProteinMPNN 训练集（2021-08-02 之前 PDB，分辨率 $< 3.5\text{ Å}$，总长度 $< 10,000\text{ aa}$）基础上，显式过滤剔除所有被标注为跨膜（transmembrane）的 PDB 结构，分别采用 $0.1\text{ Å}$ 与 $0.2\text{ Å}$ 骨干坐标高斯噪声训练权重（同时屏蔽 Cys 残基）。
3. **单序列重折叠与新颖性滤波阈值**：
   常规折叠采用 `TM-score > 0.80` 且 `pLDDT > 80`；结构极度复杂且表面凹槽较深的菱形蛋白酶拓扑（`RPF`）适度放宽至 `TM-score > 0.75` 且 `pLDDT > 75`。所有最终入选序列均需通过针对 NCBI RefSeq 的 BLAST 检索，确保最低同源命中满足 `e-value > 0.1`。

![ExtFig1_TIM_Barrel_Computational](../attachments/Zotero/goverde2024Computational/ExtFig1_TIM_Barrel_Computational.png)

> [!note] Extended Data Fig. 1 深度解析：TIM 桶（PDB 5BVL）骨架微扰与高斯噪声对比基准
> - **Panel a–b（输入骨架偏离 vs 重折叠保真度）**：在输入侧，Rosetta Backrub 与原生 X-ray 骨架偏离极小（$\text{RMSD}_{\text{C}\alpha} < 0.5\text{ Å}$），MD 模拟偏离高达 $\sim 4.1\text{ Å}$；而 `AF2seq-MPNN` 将输入骨架恰当地弛豫出 $1.0\text{–}3.0\text{ Å}$ 的自由度。经过 `AF2` 单序列预测检验后（Panel b），MD 骨架彻底失真（$\sim 4.0\text{ Å}$），`AF2seq-MPNN` 绝大多数样本重折叠至 $\le 1.0\text{ Å}$。
> - **Panel c–f（与人工高斯坐标加噪的量化对比）**：为验证 `AF2seq` 是否仅仅等价于“给骨架加高强度随机噪声”，作者扫描了 $0.0\text{–}1.0\text{ Å}$ 高斯坐标噪声下的 ProteinMPNN 表现。结果显示，当噪声增大到 $0.7\text{ Å}$ 以上时，虽然核心/表面序列恢复率下降、BLAST e-value 上升到 $10^{-4}\text{–}10^{3}$（看似具有高序列新颖性，Panel c–d），但序列**可设计性与折叠保真度断崖式崩塌**（`RMSD_Cα` 飙升至 $10\text{–}45\text{ Å}$，`pLDDT` 暴跌至 $40\text{–}65$，Panel e–f）。唯有 **`AF2seq` 能在压低原生恢复率与高 e-value 的同时，将 `pLDDT` 稳定保持在 $80\text{–}95$ 的可折叠高地**，证明其学到的是物理自洽的水相构象微调，而非简单噪声扰动。

![ExtFig2_GPCR_Backbone_Diversification](../attachments/Zotero/goverde2024Computational/ExtFig2_GPCR_Backbone_Diversification.png)

> [!note] Extended Data Fig. 2 深度解析：GPCR（PDB 6FFI）骨架多样化策略计算基准对比
> - **Panel a–b（构象迁移幅度与序列新颖度）**：在 7 次跨膜 GPCR 拓扑上，直接使用 X-ray、Backrub 或 MD 骨架的序列恢复率居高不下（均值 $\sim 0.18\text{–}0.25$），而 `AF2seq-MPNN` 对天然跨膜 GPCR 骨架实施了 $2.0\text{–}4.0\text{ Å}$ 的全局螺旋调整（Panel a），并将原生序列恢复率压低至极致的 **$\sim 0.10$（约 10%）**（Panel b）。
> - **Panel c–d（跨膜蛋白无解悖论的破局点）**：如果把基于 X-ray、Backrub 或 MD 骨架设计的 GPCR 序列送入无模板/无 MSA 的 AF2 单序列预测，**几乎 100% 失败**（`RMSD_Cα` 分散在 $10\text{–}28\text{ Å}$，`pLDDT` 全部处于不可信的 $40\text{–}65$ 区间）；反之，唯有经过 `AF2seq` 重新弛豫的新骨架配合后续序列设计，才能让 AF2 置信度集中于 **$\text{pLDDT} \approx 80\text{–}97$** 且预测 $\text{RMSD}_{\text{C}\alpha} \approx 3\text{ Å}$ 的可行区域，从而解释了传统仅做“表面极性替换”为何极难跨过 GPCR 可溶化门槛。

![ExtFig3_RCO_Sequence_Identity](../attachments/Zotero/goverde2024Computational/ExtFig3_RCO_Sequence_Identity.png)

> [!note] Extended Data Fig. 3 深度解析：相对接触序（RCO）与拓扑复杂度定位
> - **Panel a（与既往人工从头设计蛋白对比）**：以相对接触序（Relative Contact Order, RCO，定量衡量折叠中远程长程接触的密度）为纵轴、序列长度为横轴，将 Verkuil 等（ESMFold 语言模型设计）及 Woolfson 汇总的经典人工折叠（纯 $\alpha$、纯 $\beta$ 与 $\alpha/\beta$ 混合）绘制为参考背景。此前成功的人工从头设计绝大部分停留在 $\text{RCO} < 45$、长度 $< 160\text{ aa}$ 的低复杂度区；而本研究选定的五大目标跨越了从 **IGF（L~80, RCO~25）、BBF（L~110, RCO~35）、RPF（L~180, RCO~34）、TBF（L~185, RCO~48）、CLF（L~185, RCO~49）直到 GPCR 类拓扑 GLF（L~230, RCO~80）**，显著拓展了人工设计的高复杂度边界。
> - **Panel b（与天然蛋白宇宙对比）**：在涵盖数千个天然蛋白的大图谱中，`GLF` 等设计已经稳步迈入高接触序、长链协同折叠天然蛋白的主体腹地，挑战了“自动化深度学习设计只能生成简单短螺旋束”的刻板印象。

---

# 3. 复杂可溶性天然折叠的完全从头重构（`IGF`、`BBF` 与 `TBF`）

作者首先用上述完全自动化的免规则流水线，挑战了三个拓扑逐步升级且均缺乏经典简单“从头设计手册”引导的可溶性天然复杂折叠家族：全 $\beta$ 免疫球蛋白样折叠 **Ig-like fold（`IGF`，模板 `3SD2`）**、天然糖苷配基结合 $\beta$ 桶 **$\beta$-barrel fold（`BBF`，模板 `6D0T`）** 以及非对称对称破缺 **TIM-barrel fold（`TBF`，模板 `5BVL`）**（此前经典 TIM 桶设计几乎全部依赖四重重复对称约束 [[@huang2016Coming]]）。

![Fig2_Complex_Folds_TIM_BetaBarrel](../attachments/Zotero/goverde2024Computational/Fig2_Complex_Folds_TIM_BetaBarrel.png)

> [!note] Figure 2 深度解析：免规则自动化设计的高复杂可溶性折叠（IGF、BBF、TBF）实验表征
> - **Panel a–c（三类复杂天然折叠的设计精度与计算叠加）**：自上而下依次展示 `IGF_10`（8.8 kDa，TM = 0.90，$\text{RMSD}_{\text{C}\alpha} = 1.23\text{ Å}$）、`BBF_16`（12.0 kDa，TM = 0.77，$\text{RMSD}_{\text{C}\alpha} = 2.88\text{ Å}$）与 `TBF_24`（19.2 kDa，TM = 0.88，$\text{RMSD}_{\text{C}\alpha} = 2.06\text{ Å}$）的 AF2 设计模型（彩色）与目标天然折叠（灰色）对比及代表性圆二色谱/SEC-MALS 行为。
> - **Panel d–h（各家族实验成功率与热力学稳定性）**：
>   - **IGF 家族**：19 个大肠杆菌表达构建体中 **7 个可溶、4 个为单分散单体**，典型代表 `IGF_10` 实测分子量 8.8 kDa，呈现典型全 $\beta$ CD 光谱特征并保持至 $90\,^\circ\mathrm{C}$ 稳定不解折叠。
>   - **BBF 家族**：在不施加任何人工 $\beta$ 扭结编码规则的条件下，25 个构建体中收获 **6 个稳定单分散单体**（如 `BBF_16` 12.0 kDa，$T_m > 90\,^\circ\mathrm{C}$）。
>   - **TBF 非对称 TIM 桶家族**：25 个设计产出 **5 个单分散单体**，`TBF_24` 在 SEC-MALS 中实测单体分子量 19.2 kDa，展现典型的混合 $\alpha/\beta$ CD 信号且高温耐受性优异（$T_m > 90\,^\circ\mathrm{C}$）。
> - **Panel i–j（`TBF_24` 高分辨率晶体结构解析 `PDB 8OYS`）**：作者成功解析了 **`TBF_24` 的 $1.34\text{ Å}$ 高分辨 X 射线晶体结构**！晶体实测骨架与 `AF2seq-MPNN` 设计模型的原子级对齐达到 **$\text{RMSD}_{\text{C}\alpha} = 0.80\text{ Å}$**（全原子 $\text{RMSD}_{\text{fa}} = 2.12\text{ Å}$），与原始天然参考晶体 `5BVL` 保持 $2.06\text{ Å}$ 的整体拓扑一致但表面核心与环区完全自主重排（Panel i）；放大视图展示内部核心脂肪族/芳香族侧链（Val、Leu、Ile、Tyr 等）紧密互锁填充（Panel j），证实了纯数据驱动方法在非对称高 RCO 折叠上的亚埃级主链精度。

![ExtFig4_Claudin_Conservation_Surface](../attachments/Zotero/goverde2024Computational/ExtFig4_Claudin_Conservation_Surface.png)

> [!note] Extended Data Fig. 4 深度解析：BBF 与 TBF 的序列保守性收敛及残基级结构精度（注：原图文件命名含误标，内容实为 BBF 与 TBF 分析）
> - **Panel a–c（BBF 家族折叠几何与自发甘氨酸保守律）**：在实验验证成功折叠的 BBF 设计序列比对中（平均残基多样性约 0.62，Panel b），多个扭折位点的残基多样性骤降至接近 0（深红色条带，Panel a）。序列 Logo（Panel c）揭示模型**完全自发重新发现了经典 $\beta$ 桶弯曲转角的关键保守甘氨酸位点（`G10, G21, G44, G49, G75, G80, G99`）**——特别是 `G49` 几乎 100% 保守，说明逆向折叠网络通过海量晶体学数据内化了 $\beta$ 桶释放立体空间位阻（$\phi/\psi$ 二面角禁忌区）的基本物理法则，而无需人工硬编码。
> - **Panel d–e（`TBF_24` 晶体与目标 vs 设计模型的逐残基 RMSD）**：晶体结构相对原始天然模板 `5BVL` 的偏差集中在 $\alpha$ 螺旋外周环（峰值达 $4\text{–}5.5\text{ Å}$，整体均值 $2.06\text{ Å}$），证实了 `AF2seq` 进行的合理骨架重组；而相比设计模型自身，全长约 185 个残基的逐位点偏差几乎全程紧贴 **$0.80\text{ Å}$ 均值虚线**，仅个别溶剂暴露 Loop 有约 $1.5\text{ Å}$ 的轻微柔性摆动。

---

# 4. 跨膜拓扑向可溶性单体蛋白的范式转换（`CLF`、`RPF` 与 `GLF`）

跨膜蛋白转水溶的核心矛盾在于：**原版 ProteinMPNN 在跨膜圆柱骨架表面仍频繁给出约 $60\%$ 以上的疏水残基（如 Leu、Ile、Val、Phe），导致蛋白无法逃离疏水聚集倾向**。为此，作者正式评估了剔除跨膜数据重训练模型 **`MPNNsol`** 对三种代表性跨膜架构的可溶化改造效果：4 次跨膜四螺旋束+胞外 $\beta$ 折叠的 **Claudin 样折叠（`CLF`，模板 `4P79`）**、6 次跨膜 **Rhomboid 蛋白酶折叠（`RPF`，模板 `3ZEB`）** 以及最经典的 7 次跨膜 **GPCR 样折叠（`GLF`，模板 `6FFI`）**。

![Fig3_Soluble_Membrane_Analogues](../attachments/Zotero/goverde2024Computational/Fig3_Soluble_Membrane_Analogues.png)

> [!note] Figure 3 深度解析：去跨膜重训练模型 `MPNNsol` 实现难溶膜蛋白拓扑向高稳定可溶性单体的转换
> - **Panel a（跨膜表面亲疏水性逆转机制与表观比较）**：对比原版 ProteinMPNN（`MPNN`）与去跨膜版 **`MPNNsol`**（右侧三维表面按疏水金色 vs 亲水青色着色）。`MPNN` 设计的表面非极性残基比例（fraction of surface apolar residues）与天然膜蛋白基本齐平（高达 $\sim 0.61$）；而 **`MPNNsol` 将跨膜螺旋外侧的大片脂质接触疏水带（金色）彻底重塑为富含极性带电残基的亲水表面（青色）**，表面疏水比例显著骤降。
> - **Panel b–g（三大跨膜拓扑家族的理化表现 `CLF`、`RPF`、`GLF`）**：
>   - **Claudin 4-TM 拓扑（`CLF`）**：表达测试 13 个构建体中有 **10 个高可溶表达**；尽管全序列相似度低至 **$<13\%$**（如 `CLF_4` 序列一致度低于 $13\%$），SEC-MALS 确认为精准单分散单体（`22.8 kDa`，TM = 0.82），CD 光谱呈清晰螺旋特征，热熔解曲线平直稳定。
>   - **Rhomboid 6-TM 蛋白酶拓扑（`RPF`）**：15 个构建体中 **13 个可溶**，精挑 5 个纯化后 **3 个为单分散单体且均展现 $T_m > 90\,^\circ\mathrm{C}$ 的超强热稳定性**（如 `RPF_9` 21.3 kDa，TM = 0.78，CD 在 $90\,^\circ\mathrm{C}$ 几乎不退火变性）。
>   - **GPCR 7-TM 拓扑（`GLF`）**：面对最复杂的 7 螺旋束体系，作者测试了 56 个设计构建体，其中 **36 个可溶表达（64%）**；挑选 10 个重点纯化分析，**9 个（9/10）呈标准单分散单体峰，且全部 10 个的 $T_m$ 均突破 $90\,^\circ\mathrm{C}$**（如 `GLF_18` 实测 26.9 kDa，TM = 0.86，极高热耐受性）。反观不经 `MPNNsol` 改造的纯 `AF2seq` 序列（vanilla AF2seq），在大肠杆菌中几乎全军覆没、完全不可溶，充分证实 **`AF2seq` 提供水相适应型骨干 + `MPNNsol` 重写亲水外衣** 缺一不可。

![Fig4_Crystal_Structures_Soluble_Analogues](../attachments/Zotero/goverde2024Computational/Fig4_Crystal_Structures_Soluble_Analogues.png)

> [!note] Figure 4 深度解析：可溶性膜蛋白类似物（`CLF_4`、`RPF_9`、`GLF_18` 与 `GLF_32`）的原子级晶体学验证
> - **Panel a–c（4-TM 可溶 Claudin `CLF_4` `PDB 8OYV`）**：成功解析晶体结构，相对设计模型的骨架精度高达 **$\text{RMSD}_{\text{C}\alpha} = 0.73\text{ Å}$**、全原子 **$\text{RMSD}_{\text{fa}} = 1.28\text{ Å}$**（Panel a 与表面放大图 b 展现核心侧链精准啮合、表面亲水残基舒展暴露）；对比原始天然膜蛋白晶体 `4P79`（Panel c），整体骨架偏离 $3.63\text{ Å}$，偏差主要源自非必需柔性 Loop 重构，而四螺旋跨膜核心与标志性 W-GLW 胞外 $\beta$ 片层骨架保存完好。
> - **Panel d–f（6-TM 可溶 Rhomboid `RPF_9` `PDB 8OYW`）**：晶体结构相对设计模型 **$\text{RMSD}_{\text{C}\alpha} = 0.97\text{ Å}$**、**$\text{RMSD}_{\text{fa}} = 1.83\text{ Å}$**（Panel d–e），而对比天然模板 `3ZEB` 为 $5.67\text{ Å}$（主由残基 35–42 之间一条长柔性酶活性盖子环改构所致，Panel f）。
> - **Panel g–i（7-TM 可溶 GPCR `GLF_32` `PDB 8OYY` 等）**：GPCR 类似物晶体解析同样达到亚埃级精度——**`GLF_32` 两套不对称拷贝相对设计模型的 $\text{RMSD}_{\text{C}\alpha} = 0.88\text{ Å}$、$\text{RMSD}_{\text{fa}} = 1.39/1.40\text{ Å}$**（与原始天然靶标 `6FFI` 偏离 $3.51\text{ Å}$），另一 GPCR 设计 **`GLF_18`（`PDB 8OYX`）亦获 $\text{RMSD}_{\text{C}\alpha} = 1.05\text{ Å}$、$\text{RMSD}_{\text{fa}} = 1.54\text{ Å}$**（与 `6FFI` 偏离 $3.08\text{ Å}$）。**这是人类首次对从零设计的纯水溶 GPCR 拓扑与 6-TM 跨膜蛋白酶拓扑解析出亚埃级 X 射线晶体结构**，打破了膜蛋白依赖脂环境成型的固有认知。

![ExtFig5_GLF18_Crystal_Structure](../attachments/Zotero/goverde2024Computational/ExtFig5_GLF18_Crystal_Structure.png)

> [!note] Extended Data Fig. 5 深度解析：`GLF_18` 晶体结构与跨膜表面亲脂性势能翻转可视化
> - **Panel a–b（结构精修细节 `PDB 8OYX`）**：`GLF_18` 晶体与设计模型的全局与核心/外表面放大叠加（$\text{RMSD}_{\text{C}\alpha} = 1.05\text{ Å}$，$\text{RMSD}_{\text{fa}} = 1.54\text{ Å}$），可见螺旋束内部疏水核侧链取向及表面盐桥/氢键与预测高度一致；相比原始 GPCR `6FFI`（Panel b，$\text{RMSD}_{\text{C}\alpha} = 3.08\text{ Å}$），7 条螺旋束整体排列完整保留但各螺旋扭角发生了有利于水相紧包的正交微调。
> - **Panel c（分子亲脂性势 MLP 表面对照）**：原生 GPCR（左）腰部呈现一片连续刺眼的疏水金色跨膜带，驱动其在无去垢剂环境中立即聚集沉淀；而 **`GLF_18`（右）表面彻底转化为均匀弥散的亲水性青色极性表面**，完美解释了其单分散、高达 $>90\,^\circ\mathrm{C}$ 热稳定且无需去垢剂即可高浓度结晶的理化本源。

![ExtFig6_CLF4_RPF9_RMSD_PerResidue](../attachments/Zotero/goverde2024Computational/ExtFig6_CLF4_RPF9_RMSD_PerResidue.png)

> [!note] Extended Data Fig. 6 深度解析：`CLF_4` 与 `RPF_9` 晶体逐残基偏离谱
> - **Panel a–b（`CLF_4` 偏差分布）**：`CLF_4` 晶体 vs 靶标模板 `4P79`（均值 $3.63\text{ Å}$，蓝色曲线）的高峰值分别出现在约 38、70 和 150 位（胞外 $\beta$-sheet 环区与末端，峰值可达 $7\text{–}11\text{ Å}$），而晶体 vs 设计模型自身（均值 $0.73\text{ Å}$，橙色曲线）除约 38 位轻微环区偏移（$\sim 4\text{ Å}$）外，其余 4 条核心跨膜螺旋区全部紧贴 $\sim 0.4\text{–}0.6\text{ Å}$。
> - **Panel c–d（`RPF_9` 偏差分布）**：`RPF_9` 晶体 vs 靶标模板 `3ZEB`（均值 $5.67\text{ Å}$）在残基 35–42 处出现高达 **$>14\text{ Å}$** 的局部峰——该位置在天然蛋白中对应朝向脂双层且柔性的 L1 门控环，经 `AF2seq` 自动“削平稳定化”改造为更紧致的短连接；相比设计模型自身，全长整体偏差维持在极低的 $0.97\text{ Å}$。

![ExtFig7_GPCR_Conservation_Surface](../attachments/Zotero/goverde2024Computational/ExtFig7_GPCR_Conservation_Surface.png)

> [!note] Extended Data Fig. 7 深度解析：可溶 GPCR 类似物（`GLF`）去天然信号基序化与精度验证
> - **Panel a–c（`GLF` 序列保守性演化特征对比）**：汇总所有体外确认正确折叠的 `GLF` 序列，全长平均多样性约 $0.50$（Panel b），保守区域主要位于螺旋束紧邻的核心接口及关键转角甘氨酸/脯氨酸（Logo 显示如 `1, 3, 27–31, 62, 78, 107, 148, 170, 176, 195, 225, 228`）。至关重要的一点是：**天然 Class A GPCR 绝对保守且通常诱发构象失稳/变构激活的细胞内 `DRY` 基序（天然参考位点 26–28）与第 7 螺旋 `PXXY` 基序（位点 225–227）在成功折叠的设计序列中均被剔除或重编码**，代之以支持刚性可溶折叠的稳定静电或疏水封端残基。
> - **Panel d–g（`GLF_18` vs `GLF_32` 逐残基检验）**：两株独立解析的晶体（`GLF_18` $\text{RMSD}_{\text{C}\alpha} = 1.05\text{ Å}$ vs 设计/$3.08\text{ Å}$ vs 靶标；`GLF_32` $\text{RMSD}_{\text{C}\alpha} = 0.88\text{ Å}$ vs 设计/$3.51\text{ Å}$ vs 靶标）展现高度一致的误差轮廓——唯一偏离靶标的高峰都发生在人工重构的 ICL3 长环位置（约 100 号残基附近），说明螺旋核心框架高度可靠。

---

# 5. 功能化移植：将受体/配体与 G 蛋白激活态界面的功能装入可溶性膜蛋白骨架

可溶化的膜蛋白若只保留“空壳拓扑”，其应用仅限于结构生物学支架；作者进一步在三大生物医学关键体系中证明，通过在 `AF2seq` 与 `MPNNsol` 阶段施加精确的空间基序与复合物伴侣约束，可将**天然生物分子识别界面甚至高度敏感的构象变构结合功能**原位复活于水溶性类似物中：

![Fig5_Functionalization_Claudins](../attachments/Zotero/goverde2024Computational/Fig5_Functionalization_Claudins.png)

> [!note] Figure 5 深度解析：可溶性人源 Claudin-1/4 毒素识别界面功能化设计及 `CLN4_20` 电镜结构
> - **Panel a–b（Claudin 毒素结合界面“功能补丁”设计原理与亲和力测定）**：在血脑屏障与上皮紧密连接调控中，天然人源 Claudin-1 与 Claudin-4 是产气荚膜梭菌肠毒素羧基端结合域（`cCpE`）的高亲和力受体。作者在设计和序列化阶段直接将天然胞外域毒素结合界面环区（ECL1/ECL2，蓝色）固定为刚性模板约束，其余跨膜螺旋主体继续进行水溶改构，从而获得高表达可溶版本 `CLN1_14`、`CLN1_18` 与 `CLN4_20`。生物膜干涉技术（BLI）传感器图证实它们能够浓度依赖性结合天然 `cCpE` 毒素（含负对照非结合突变），测得解离常数：**`CLN1_14` 为 $K_d = 8.1\,\mu\text{M}$、`CLN1_18` 为 $3.2\,\mu\text{M}$、`CLN4_20` 达 $0.3\,\mu\text{M}$**，与去垢剂增溶提取的天然膜蛋白尺度接近。
> - **Panel c（质谱光度计 Mass Photometry 证实毒素结合解聚寡聚体）**：有趣的是，未结合毒素的 **`CLN4_20` 在溶液中因残留胞外疏水交互倾向形成了高达 $4.86\text{ MDa}$ 的巨型可溶纳米颗粒状寡聚体**（见 ExtFig 8b）；而当加入 $1\times$ 或 $4\times$ 化学计量比 `cCpE` 后，原本庞大的寡聚散射峰迅速解离为均一的 **$48.4\text{–}48.9\text{ kDa}$ 异源复合物单体峰**（与理论 1:1 复合物分子量高度契合，对照非结合对照组 COP2 无法引发解聚）。
> - **Panel d（`CLN4_20–cCpE–COP2 纳米抗体` 三元复合物 `4.1 Å` Cryo-EM 结构解析 `PDB 9BEI / EMD-44479`）**：通过加入识别 `cCpE` 的 COP2 纳米抗体增大复合物分子量用于单颗粒冷冻电镜解析，在总体 GSFSC $4.16\text{ Å}$ 密度图（`4.1 Å` 标称分辨率）中清晰辨识出 4 次跨膜可溶 Claudin、ECL 结合环与 `cCpE` 的精准咬合接口。**整个 `CLN4_20` 单体骨架与设计模型/靶标参考保持 $\text{RMSD}_{\text{C}\alpha} = 2.14\text{ Å}$ 的高度一致性**，正面证实可溶性膜蛋白类似物能够以天然构象识别天然细菌毒素靶标。

![Fig6_Functionalization_GPCR_Analogues](../attachments/Zotero/goverde2024Computational/Fig6_Functionalization_GPCR_Analogues.png)

> [!note] Figure 6 深度解析：可溶性 GPCR 胞内抗体识别嵌合体与激活态/非激活态构象选择性 G 蛋白耦合
> - **Panel a–c（策略一：固定靶标支架上的原生抗体结合界面移植 — 生长素释放肽受体 Ghrelin receptor `GGC`）**：先将抗 Ghrelin 受体的构象特异性抗体（`6KO5` Fab）在体内所识别的第三胞内环（ICL3，紫色）作为可溶性环嫁接进水溶骨架，同时在 `AF2seq` 优化过程中显式保持抗体界面残基不突变。在 16 个测试设计中 **9 个在体外下拉实验（pull-down）与 Fab 成功共沉淀**；表面等离子体共振（SPR）测得精纯设计的稳态亲和力达 **$K_d = 145\text{ nM}$（`GGC_4`）、$415\text{ nM}$（`GGC_5`）、$789\text{ nM}$（`GGC_6`）与 $406\text{ nM}$（`GGC_13`）**（Panel b）。在关键结合环引入单点突变 `R174A` 或 `D176A` 后，亲和力彻底归零（Panel c），排除了非特异性粘附。
> - **Panel d–h（策略二：构象态锁定设计 — 激活态 `aGLF` vs 非激活态 `iGLF` 人腺苷 $\text{A}_{2\text{A}}$ 受体）**：天然 GPCR 发挥药理功能的本质在于在“非激活态（inactive，`3VGA`）”与“激活态（active，`5G53`）”之间切换——二者最核心的区别在于**胞内侧第 6 跨膜螺旋（`TM6`）向外大幅摆动 $3.7\text{ Å}$** 以打开 G 蛋白结合口袋（Panel d）。作者分别以非激活态 (`iGLF`) 和**在 `AF2seq` 优化全程同步共折叠存在 `mini-Gs` 结合伴侣的激活态 (`aGLF`)** 作为目标进行设计：
>   - **关键机制发现**：若在优化激活态 `aGLF` 时**不把下游结合伙伴 `mini-Gs` 放进输入复合物里，`AF2seq` 无法稳住向外张开的 `TM6` 构象**（因为水相单体会自发闭合螺旋束趋向非激活态）。唯有将 `mini-Gs` 一同放入 `AF2seq` 损失函数联合优化，才获得锁定激活构象的 `aGLF` 类似物。
>   - **SPR 构象选择性结合验证（Panel e–h）**：在各挑出 3 个可溶高热稳定单分散单体（`iGLF_2/12/13` 与 `aGLF_3/6/9`）后，针对改造后增强结合力的工程化 `mini-Gs-414` 探针开展 SPR 检测：**所有非激活态设计（如 `iGLF_12`）呈现完全平坦的零响应曲线（无结合，Panel f）**；相反，**激活态设计 `aGLF_3, aGLF_6, aGLF_9` 均展现显著、快速的浓度依赖性 `mini-Gs` 结合与解离动力学特征**（Panel g）。而一旦在核心 `DRY` 对接界面或邻近接口引入精准点突变（例如 `aGLF_3_R102A`、`aGLF_9_A205E` 彻底消除信号，`aGLF_6_Q181R` 显著削弱约 3 倍，Panel h），结合效应立竿见影地丧失或骤减，雄辩地验证了可溶性 GPCR 类似物不仅形似，而且可以携带原子级保真的构象特异性蛋白–蛋白相互作用界面。

![ExtFig8_Solubilized_Claudin1_Binding](../attachments/Zotero/goverde2024Computational/ExtFig8_Solubilized_Claudin1_Binding.png)

> [!note] Extended Data Fig. 8 深度解析：可溶化 `CLN1` 与 `CLN4` 表达寡聚特征、热稳定性及冷冻电镜重建质量评估
> - **Panel a–d（`CLN1_14`、`CLN1_18` 与 `CLN4_20` 生化性质全景）**：三个保留 `cCpE` 结合界面的设计相对靶标晶体骨架保持 $1.36\text{–}2.50\text{ Å}$ 的骨架偏差和 $54\%\text{–}62\%$ 的序列相似性（Panel a）。SEC-MALS（Panel b）揭示 `CLN1_14`（主要单体 `22.5 kDa` + 微量二聚体 `46.0 kDa`）和 `CLN1_18`（单体 `22.8 kDa` + 微量二聚体 `41.3 kDa`）以单分散单体为主；而 `CLN4_20` 游离态则呈高达 $4.86\text{ MDa}$ 的大分子量组装体，且 CD 熔解实验表明 `CLN1_14` 较温和（$T_m = 44\,^\circ\mathrm{C}$）、`CLN1_18` 显著提升（$T_m = 77\,^\circ\mathrm{C}$），`CLN4_20` 则在 $20\text{–}90\,^\circ\mathrm{C}$ 加热区间内几乎维持二级结构不坍塌（极耐热，Panel c–d）。
> - **Panel e（`CLN4_20–cCpE–COP2` 冷冻电镜分辨率与取向分布校验）**：局部分辨率着色图显示三元核心对接区域达最高精度（深蓝至浅蓝约 $3.0\text{–}4.5\text{ Å}$），GSFSC 金标准（0.143 截断线）报告总体分辨率为 $4.16\text{ Å}$（Tight mask $4.2\text{ Å}$、Corrected $4.2\text{ Å}$），方位角与俯仰角分布（Azimuth vs Elevation）覆盖充分均匀，不存在严重优势取向伪影，保障了模型停靠的可靠性。

![ExtFig9_Inactive_GLF_Biophysical](../attachments/Zotero/goverde2024Computational/ExtFig9_Inactive_GLF_Biophysical.png)

> [!note] Extended Data Fig. 9 深度解析：非激活态 GPCR 类似物 `iGLF_2`、`iGLF_12`、`iGLF_13` 生物物理及阴性对照验证
> - **Panel a–c**：三个针对腺苷 $\text{A}_{2\text{A}}$ 受体非激活态设计出的可溶类似物（序列相似性仅 $25\%\text{–}26\%$，相对靶标 AF2 模型偏差 $3.38\text{–}3.60\text{ Å}$）在 SEC-MALS 上全部表现为完美单一锐利对称的单体峰，实测分子量分别为 **$32.2\text{ kDa}$、`34.9 kDa` 与 `32.3 kDa`**（理论单体约 `33.3–33.7 kDa`），且 CD 曲线在 $20\text{–}90\,^\circ\mathrm{C}$ 全域维持典型高热稳定全 $\alpha$ 螺旋双极小值特征。
> - **Panel d**：在注入高达 $25\,\mu\text{M}$ 的 `mini-Gs` 溶液中，三株非激活态蛋白的 SPR 响应值全程在零基线附近（仅缓冲液折射微小负偏移），为构象特异性对照提供了毫无歧义的基线证明。

![ExtFig10_Active_GLF_GProtein_Binding](../attachments/Zotero/goverde2024Computational/ExtFig10_Active_GLF_GProtein_Binding.png)

> [!note] Extended Data Fig. 10 深度解析：激活态 GPCR 类似物 `aGLF_3`、`aGLF_6`、`aGLF_9` 及界面点突变体的 SPR 严谨对照
> - **Panel a–c（单体纯度与突变体折叠完好性控制）**：三株保留 `mini-Gs` 对接界面的激活态设计（`aGLF_3/6/9`，序列相似度 $24\%\text{–}25\%$）及其分别引入的点突变对照（`aGLF_3_R102A`、`aGLF_6_Q181R`、`aGLF_9_A205E`），在 SEC-MALS 中均呈现高度一致的 **$31.9\text{–}34.4\text{ kDa}$ 单体峰**（Panel b），CD 热稳定光谱与野生参考完全重叠（Panel c）——这一步极为严谨地排除了“点突变破坏蛋白整体折叠从而造成结合假阴性”的可能性。
> - **Panel d（精确 SPR 剂量滴定与基因突变消融效应）**：在 $0\text{–}25\,\mu\text{M}$ `mini-Gs` 浓度梯度下，`aGLF_3`（$\sim 22\text{ RU}$）、`aGLF_6`（$\sim 58\text{ RU}$）和 `aGLF_9`（$\sim 38\text{ RU}$）均呈现快速上结合与标准剂量梯度递增；而将保守交互接触残基替换为破坏结合的点突变后，`aGLF_3_R102A`（`DRY` 位点精氨酸突变为丙氨酸）与 `aGLF_9_A205E`（引入电荷空间位阻）均使结合信号**彻底清零**，`aGLF_6_Q181R` 也令响应幅度暴跌逾两倍（至 $\sim 19\text{ RU}$）。

---

# 6. 核心实验数据与结构测定全景汇总表

| 设计拓扑 / 家族 | 参考模板 PDB | 序列同源 / 复杂度指标 | 可溶表达 / 单体表现 | 热稳定性 ($T_m$) | 功能结合常数 ($K_d$) | 实验解析结构与核心精度 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Ig-like (`IGF`)** | `3SD2` | RCO $\sim 25$，`L` ~80 aa | $7/19$ 可溶；$4$ 个确认单体（`IGF_10` $8.8\text{ kDa}$） | 典型热稳，$\sim 90\,^\circ\mathrm{C}$ 稳定 | 结构支架概念验证 | 全 $\beta$ CD 一致，AF2 预测 TM 0.90，$\text{RMSD}_{\text{C}\alpha} = 1.23\text{ Å}$ |
| **$\beta$-Barrel (`BBF`)** | `6D0T` | RCO $\sim 35$，无人工扭结规则 | $6/25$ 单分散单体（`BBF_16` $12.0\text{ kDa}$） | $>90\,^\circ\mathrm{C}$ | 结构支架概念验证 | 自发恢复 7 个关键转角甘氨酸（`G10/21/44/49/75/80/99`） |
| **TIM-barrel (`TBF`)** | `5BVL` | RCO $\sim 48$，完全非对称 | $5/25$ 单分散单体（`TBF_24` $19.2\text{ kDa}$） | $>90\,^\circ\mathrm{C}$ | 结构支架概念验证 | **X-ray `8OYS`（$1.34\text{ Å}$）**：vs 设计 $\text{RMSD}_{\text{C}\alpha} = 0.80\text{ Å}$，vs 靶标 $2.06\text{ Å}$ |
| **Claudin (`CLF`)** | `4P79` (4-TM) | RCO $\sim 49$，`CLF_4` 序列一致度 $<13\%$ | $10/13$ 可溶（`CLF_4` $22.8\text{ kDa}$） | 高热稳定 | 结构框架可溶化重构 | **X-ray `8OYV`**：vs 设计 $\text{RMSD}_{\text{C}\alpha} = 0.73\text{ Å}$ / $\text{fa } 1.28\text{ Å}$，vs 靶标 $3.63\text{ Å}$ |
| **Rhomboid (`RPF`)** | `3ZEB` (6-TM) | RCO $\sim 34$，去膜蛋白酶折叠 | $13/15$ 可溶；$3/5$ 单分散单体（`RPF_9` $21.3\text{ kDa}$） | $3/3$ 均 $>90\,^\circ\mathrm{C}$ | 结构框架可溶化重构 | **X-ray `8OYW`**：vs 设计 $\text{RMSD}_{\text{C}\alpha} = 0.97\text{ Å}$ / $\text{fa } 1.83\text{ Å}$，vs 靶标 $5.67\text{ Å}$ |
| **GPCR 支架 (`GLF`)** | `6FFI` (7-TM) | RCO $\sim 80$，剔除 `DRY` 与 `PxxY` 基序 | $36/56$ 可溶；$9/10$ 单体（`GLF_18` $26.9\text{ kDa}$） | $10/10$ 均 $>90\,^\circ\mathrm{C}$ | 结构框架可溶化重构 | **`8OYX`（`GLF_18`）**：$\text{C}\alpha\,1.05\text{ Å}$ / $\text{fa } 1.54\text{ Å}$；**`8OYY`（`GLF_32`）**：$\text{C}\alpha\,0.88\text{ Å}$ |
| **Claudin + 毒素 (`CLN1/4`)** | Claudin-1/4 ECL | 相似性 $54\%\text{–}62\%$ | `CLN1_14/18` 单体 $\sim 23\text{ kDa}$；`CLN4_20` $4.86\text{ MDa}$ 寡聚体加毒素解聚为 $48.4\text{ kDa}$ | `CLN1_14` $44\,^\circ\mathrm{C}$；`CLN1_18` $77\,^\circ\mathrm{C}$；`CLN4_20` $>90\,^\circ\mathrm{C}$ | BLI 结合 `cCpE`：$8.1\,\mu\text{M}$ (`CLN1_14`), $3.2\,\mu\text{M}$ (`CLN1_18`), **$0.3\,\mu\text{M}$ (`CLN4_20`)** | **Cryo-EM `9BEI / EMD-44479`（GSFSC $4.16\text{ Å}$）**：与 `CLN4_20` 模型 $\text{RMSD}_{\text{C}\alpha} = 2.14\text{ Å}$ |
| **Ghrelin GPCR (`GGC`)** | Ghrelin R ICL3 | 保留原生抗体识别环 ICL3 | $9/16$ 与 `6KO5` Fab 免疫共沉淀阳性 | 稳定可溶 | SPR 结合 `6KO5` Fab：**$145\text{ nM}$ (`GGC_4`), $415\text{ nM}$ (`GGC_5`), $789\text{ nM}$ (`GGC_6`), $406\text{ nM}$ (`GGC_13`)** | 点突变 `R174A` / `D176A` 彻底敲除结合 |
| **腺苷受体双态 (`iGLF`/`aGLF`)** | `3VGA` vs `5G53` | 序列相似度 $24\%\text{–}26\%$，`TM6` 相差 $3.7\text{ Å}$ | $3+3$ 全单分散单体（$31.9\text{–}34.9\text{ kDa}$） | $>90\,^\circ\mathrm{C}$ 全螺旋维持 | **`iGLF` 不结合 `mini-Gs-414`；`aGLF_3/6/9` 特异性浓度依赖结合** | 界面点突变 `R102A` / `A205E` 完全废除、`Q181R` 显著削弱激活态耦合 |

---

# 7. 学术价值评估：优势、局限性与领域定位

## 主要科学贡献与核心优势

1. **打破结构生物学“去垢剂依赖”的方法论分水岭**：在此之前，GPCR、Claudin 与跨膜蛋白酶只能依赖表面工程突变试错（通常需十余轮定向进化或数十个热稳定扫描突变，如 StaR 技术）才能勉强稳定于胶束中，而本文用完全自动化的无监督 AI 管道直接在普通大肠杆菌细胞质中大批量产出了高达 $T_m > 90\,^\circ\mathrm{C}$、可高密度结晶与冷冻电镜的“纯水溶性膜蛋白等价物”，将大大加速疫苗免疫原展示、抗体筛选（无需囊泡/纳米盘背景噪声）与高通量小分子/伴侣互作筛选。
2. **揭示“协同微调骨架（AF2seq）+ 数据去偏逆向折叠（MPNNsol）”的双重必要性**：本研究通过严谨的消融与噪声控制实验（ExtFig 1–2, Fig 3）证明，单纯对固定膜骨架做极性表面突变或常规 Backrub/MD 优化难以跨过能量谷壁垒；必须先借由结构预测模型反演梯度将跨膜螺旋束弛豫到一个水相兼容的可设计骨架近邻，再配合仅在可溶晶体结构训练的 `MPNNsol` 重构序列，这一思想随后成为可溶化蛋白改造的标准范式（后续常被 RFdiffusion 部分去噪+SolubleMPNN 所沿用）。
3. **跨构象功能控制的前瞻示范**：在腺苷受体 `aGLF` 设计中，首次验证了“必须在计算优化环中纳入结合伙伴（`mini-Gs`）以诱导出胞内侧激活态 `TM6` 张开构象”，否则极性求解倾向会自发使模型滑回能量更低的非激活闭环状态——这为未来从头设计可调控的动态变构体提供了关键几何范式。

## 局限性与未决科学问题

1. **内部空腔（Ligand-binding pocket）重构与小分子正向激动功能的缺失**：虽然本文在胞外 `cCpE` 毒素界面及胞内 `ICL3 / mini-Gs` 蛋白结合界面取得突破，但目前尚未证明**将原生膜蛋白疏水深处的正构小分子配体（如肾上腺素、视黄醛、咖啡因）结合口袋与水溶稳定性兼得并实现跨膜构象别构传递（allosteric transduction）**。当整个跨膜疏水腔被重新密实填充为稳定可溶性疏水核心后，如何在水相体系保留内部配体驱动的局部开关重排，仍是极高难度的挑战。
2. **局部环区与表面残留聚集倾向仍未彻底消弭**：例如未加毒素时的 `CLN4_20` 自发组装成 $4.86\text{ MDa}$ 的巨型超分子聚合物（ExtFig 8b），直到加入 `cCpE` 遮蔽相应界面才解离为单体；且部分设计在胞外长环上（如 `CLF_4`、`RPF_9`）较原晶体参考骨架偏离 $3.6\text{–}5.7\text{ Å}$，说明若表位刚巧横跨高度柔性的天然大环，仅固定序列的 `AF2seq` 可能会微调或折叠该环区拓扑。
3. **计算开销与扩散模型的效率差异**：单条序列依靠 500 步 AlphaFold2 梯度反演进行 `AF2seq` 采样相对耗费算力，在后来 [[@watson2023Novo|RFdiffusion]] 与 [[@dauparas2025Atomic|LigandMPNN]] / `SolubleMPNN` 大行其道的时代，直接以扩散局部去噪（partial diffusion）替代 `AF2seq` 成为更具吞吐效率的骨架微调路线，但 **`MPNNsol`（后集成入 `ProteinMPNN/SolubleMPNN`）至今仍是所有涉及蛋白水溶性优化流程的基石级权重组件**。

---

# 8. 专题梳理、术语表与思考练习

## 在“从头蛋白设计”体系中的演化坐标

- **上承**：[[@dauparas2022Robust|ProteinMPNN（2022）]] 确立了基于图神经网络的高效逆向折叠骨干序列重构范式，[[@anishchenko2021Novo|trRosetta Hallucination（2021）]] 奠定了通过反转结构预测网络生成新骨架的梯度/MCMC 思想，而 [[@jumper2021Highly|AlphaFold2（2021）]] 提供了极其精准的高维单序列能量地貌表征。
- **本篇定位**：精确瞄准 [[@dauparas2022Robust|ProteinMPNN]] 默认权重因含膜蛋白训练集而“自带表面亲脂倾向”的隐蔽盲区，创造性地用 **`AF2seq`（反演梯度微调骨架）+ `MPNNsol`（剔除跨膜结构重训序列模型）**，打通了从“天然不可溶跨膜折叠”到“可溶功能蛋白类似物”的高精度设计闭环。
- **下启**：直接奠定了后续针对可溶抗体/结合体表面脱敏以及与配体/辅因子结合的 [[@dauparas2025Atomic|LigandMPNN / SolubleMPNN（2025）]]、跨膜孔道/感应器从头工程（如 [[@an2024Binding|2024 假循环结合蛋白与纳米孔传感器]]）及基于 [[@watson2023Novo|RFdiffusion]] 的一步到位可溶性膜受体支架生成。

## 核心双语术语对照表

| 英文术语 | 中文译名与核心含义解析 |
| :--- | :--- |
| **Soluble protein analogue** | **可溶性蛋白类似物**：保留原跨膜蛋白拓扑折叠甚至局部生物学界面，但无需去垢剂即可在纯水相中呈单分散折叠的人工重构蛋白。 |
| **`AF2seq`** | 基于反向传播优化单序列在 `AlphaFold2` 中的预测结构误差与置信度（FAPE/dist/pLDDT/pTM），实现对参考拓扑微调弛豫的序列反演算法。 |
| **`MPNNsol`** | 在训练集剔除所有跨膜蛋白晶体结构后重新训练的 `ProteinMPNN` 权重，能自动为螺旋外露表面分配高亲水性极性/带电氨基酸。 |
| **Relative Contact Order (RCO)** | **相对接触序**：折叠拓扑中非局域（长程）残基间接触在序列间隔上的平均比重，用以度量折叠动力学与从头设计的拓扑难度。 |
| **Surface apolar fraction** | **表面非极性残基比例**：定量评估蛋白溶剂可及表面（SASA）上疏水侧链的占比，是判定跨膜特征向水溶特征成功逆转的核心理化指标。 |
| **Conformational state locking** | **构象态锁定设计**：利用特定下游结合伴侣（如激活态 G 蛋白亚基 `mini-Gs`）作为刚体优化伴侣参与设计，将动态膜蛋白强行固定于单一功能状态。 |

## 精读思考与练习题（点击展开解答）

> [!question] 问题 1：为什么在已有 ProteinMPNN 的前提下，直接把天然跨膜 GPCR 晶体结构（如 `6FFI`）喂给重训练的 `MPNNsol` 进行纯表面突变，依然往往失败，而非引入 `AF2seq` 骨架重排阶段不可？
> [!success]- 点击查看解析
> 天然膜蛋白进化自低介电常数的磷脂双分子层疏水环境：内部螺旋填充密度偏松，含有许多服务于跨膜别构摆动的特征螺旋扭结（kink）、极性核心键及保守失稳基序（如 `DRY`、`NPxxY`）。如果死死锁死原始膜蛋白 X-ray 骨架，仅仅把表面换为极性残基，水分子会沿着这些微小的跨膜松散堆积缝隙渗入，且骨架二面角并没能优化到水相紧凑折叠最稳定的能量最低点（如 Extended Data Fig. 2 所示，基于 X-ray/Backrub/MD 骨架设计的序列在单序列 AlphaFold2 测试中几乎 100% 坍塌，`pLDDT < 65`）。`AF2seq` 阶段允许骨干产生 $2.0\text{–}3.5\text{ Å}$ 级别的结构自发弛豫——本质上是通过折叠预测网络对“水溶性天然全局极小值空间”的知识反演，提前替后续 `MPNNsol` 扫清骨架层面的不兼容几何陷阱。

> [!question] 问题 2：对比 Extended Data Fig. 1 中“给原生骨架直接施加 $0.7\text{–}1.0\text{ Å}$ 高斯随机坐标噪声再跑 MPNN”和“`AF2seq` 产出的骨架再跑 MPNN”，二者都可以显著压低原生序列恢复率、提高 BLAST e-value（提升新颖性），它们的本质区别是什么？
> [!success]- 点击查看解析
> 对原生骨架施加超过 $0.7\text{ Å}$ 的各向同性随机高斯噪声虽然同样能“破坏模型对天然局部骨架指纹的记忆”从而降低序列恢复率、拉高 BLAST e-value，但这种无物理约束的位移会直接破坏主链氢键间距（C$\alpha$-C$\alpha$ / N-H···O=C）与 $\beta$-片层扭转互补几何，导致生成的序列虽然新颖却**丧失了物理可折叠性**（Extended Data Fig. 1e–f 显示重折叠 `RMSD` 飙升到 $15\text{–}40\text{ Å}$，`pLDDT` 跌破 60）。相比之下，`AF2seq` 是沿着 `FAPE`（局部刚体框架对齐误差）和距离图损失梯度的结构流形（manifold）移动，因此能够在产出 $1\text{–}3\text{ Å}$ 全局拓扑迁移的同时严格保全所有化学键与局部氢键网络合理性，实现“**新序列、新骨架但高折叠保真度（`pLDDT ~80–95`）**”。

> [!question] 问题 3：在测试激活态可溶性 GPCR（`aGLF`）与 `mini-Gs` 结合（Figure 6d–h）时，为什么作者专门强调在 `AF2seq` 阶段要把 `mini-Gs` 作为输入复合物的一部分同时放进网络，并额外对 `R102A`、`Q181R`、`A205E` 突变体测量了 SEC-MALS 和 CD？
> [!success]- 点击查看解析
> 1. **为何在设计期纳入 `mini-Gs`**：相比非激活态（`3VGA`），GPCR 激活态（`5G53`）的核心特征是细胞内侧 `TM6` 螺旋向外张开约 $3.7\text{ Å}$，在单体水溶条件下这相当于暴露出一段原本受G蛋白保护的次级凹槽、降低了局域紧致堆积稳定性；若仅孤立优化单体序列，`AF2seq` 会趋于“修复这个不稳定的敞开构象”，自行将 `TM6` 缩回更稳定的闭合（非激活）态。唯有将 `mini-Gs` 一同输入双链/复合物界面损失函数计算，才能像“分子楔子”一样把激活态外翻构象锁定下来。
> 2. **为何必测突变体的 SEC-MALS 与 CD**：评估界面点突变敲除结合（如 `R102A` 使 SPR 信号归零）时，科研界最常见的质疑是“突变是否仅仅破坏了整体蛋白三维折叠（导致聚沉或解折叠），而非精确打断了界面交互作用？”通过 Extended Data Fig. 10b–c 确认 `R102A`、`Q181R` 与 `A205E` 均依然保持完全单体态（$\sim 32\text{–}34\text{ kDa}$）和与野生相似的 $\alpha$-螺旋 CD 谱及耐热性，作者严谨证伪了折叠坍塌假说，确凿证明结合是由设计出的天然样特定原子间接触界面驱动的。

> [!question] 问题 4：Extended Data Fig. 4 分析 $\beta$ 桶设计（`BBF`）时，模型为何能在没有任何手工拓扑编码规则的条件下，“凭空自发”把接近 $100\%$ 保守的甘氨酸（如 `G49`、`G10`、`G21`、`G75`）安插在特定位点？这一发现对“物理设计规则 vs 深度学习先验”有何启示？
> [!success]- 点击查看解析
> 在闭环 8 链 $\beta$ 桶拓扑中，为了使原本平直伸展的 $\beta$ 折叠带围合卷曲成一个紧致闭合圆筒而不发生立体交叉碰撞或中心空洞，折叠链条必须在特定拐角位点采纳左旋或甘氨酸专属 Ramachandran $\phi/\psi$ 区间（若放置带有 $\text{C}_\beta$ 的任何其他 19 种侧链都会引发无法通过微调缓解的严重空间位阻）。传统 Rosetta 设计范式必须由生物物理专家像 Koga 等（2012）与 Dou 等（2018）那样手动推导、总结成条文般的“$\beta$ 桶甘氨酸扭结设计法则”。而本文证明，只要结构预测/逆向折叠神经网络在全 PDB 高分辨率晶体数据上经过充分训练，它们已在海量高维权重空间中隐式内化并重现了这些严苛的立体化学规律——深度学习并没有“无视物理”，而是用连续可微统计分布替代了人类专家手工总结的离散启发式规则。

---

## 9. PDF 高亮批注同步区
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
