---
title: Mitochondrial stress induced by continuous stimulation under hypoxia rapidly drives T cell exhaustion
tags:
- Literature/TumorMetabolism
- 肿瘤免疫代谢/T细胞耗竭
- 肿瘤微环境/低氧应激
- 线粒体生物学/活性氧信号
- 免疫治疗/检查点阻断增敏
authors:
- Nicole E Scharping
- Dayana B Rivadeneira
- Ashley V Menk
- Paolo D A Vignali
- B Rhodes Ford
- Natalie L Rittenhouse
- Ronal Peralta
- Yiyang Wang
- Yupeng Wang
- Kristin DePeaux
- Amanda C Poholek
- Greg M Delgoffe
journal: Nature Immunology
year: 2021
doi: 10.1038/s41590-020-00834-9
status: 精读完成
related: []
collections:
- 肿瘤代谢/4. 肿瘤微环境（TME）与肿瘤免疫代谢
citekey: scharping2021Mitochondrial
zotero-key: GBC3Z36T
zotero_uri: zotero://select/library/items/GBC3Z36T
published: 2021-02
---

# Mitochondrial stress induced by continuous stimulation under hypoxia rapidly drives T cell exhaustion

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/GBC3Z36T)
> - **PDF 附件**：[Scharping et al. - 2021 - Mitochondrial stress induced by continuous stimulation under hypoxia rapidly drives T cell exhaustio.pdf](zotero://open-pdf/library/items/2JGQICUB)
> - **Citekey**：`@scharping2021Mitochondrial`

---

> [!abstract] 一句话核心结论
> **Scharping et al. (2021)** 打破了“代谢衰退仅仅是 T 细胞耗竭伴随结果”的传统认知，首次通过极简体外 $2 \times 2$ 培养体系证明：**单一低氧（$1.5\%\,\text{O}_2$）或单一持续 [[T细胞受体|TCR]] 刺激均不足以诱发功能崩溃，唯有二者协同（Double-Hit）才能在 5 天内快速驱动不可逆的 [[T细胞耗竭|T cell exhaustion]]**。其核心因果链独立于经典 [[缺氧诱导因子1α|HIF-1α]] 通路：持续 TCR 刺激诱导转录抑制因子 [[Blimp-1|Prdm1]] 直接抑制 [[PGC-1α|Ppargc1a]] 启动子，阻断线粒体生物合成与抗氧化重编程；低氧叠加线粒体缺陷诱发不可耐受的 [[线粒体活性氧|mtROS]] 暴发，进而氧化抑制 [[蛋白酪氨酸磷酸酶|PTP]]、引发无抗原依赖的持续磷酸化酪氨酸（p-Tyr）信号与 [[活化T细胞核因子1|NFAT1]] 持续核滞留，最终锁定 [[TOX|TOX]]/PD-1/Tim-3 终末耗竭程序。通过过表达 [[谷胱甘肽过氧化物酶1|GPX1]]、补充 [[N-乙酰半胱氨酸|NAC]]、敲除肿瘤复合物 I 亚基 *Ndufs4* 或给予低剂量 [[阿昔替尼|Axitinib]] 正常化肿瘤血管，均可显著逆转耗竭并与抗 PD-1/CTLA-4 产生强烈协同。

## 1. 研究背景与核心科学问题

在慢性病毒感染与实体瘤微环境（[[肿瘤微环境|TME]]）中，抗原持续存在会促使 $\text{CD8}^+$ T 细胞偏离短寿命效应细胞（$\text{T}_{\text{eff}}$）与长寿命自我更新记忆细胞（$\text{T}_{\text{mem}}$）的正常分化轨迹，进入低功能、高表达共抑制受体（[[程序性死亡受体1|PD-1]]、[[Tim-3|Tim-3]]、[[Lag-3|Lag-3]]、[[TIGIT|TIGIT]]、[[CD39|CD39]]）且具有固化表观遗传景观的**终末耗竭（terminal exhaustion）**状态。

然而，该领域长期存在两大根本痛点与悖论：
1. **模型瓶颈**：真正的 T 细胞耗竭此前几乎只能在体内（*in vivo*）慢性感染或荷瘤模型中稳定诱导，缺乏可控的体外快速模型，导致难以剥离单一驱动因子并解析因果时序。
2. **代谢因果与低氧悖论**：作者团队（Delgoffe Lab）此前已报道肿瘤浸润淋巴细胞（[[肿瘤浸润淋巴细胞|TILs]]）存在严重葡萄糖摄取障碍与功能性线粒体质量丧失（Scharping et al., *Immunity* 2016），但**究竟是耗竭程序导致了代谢缺陷，还是代谢应激本身直接驱动了耗竭命运**，尚无定论。更反直觉的是，既往研究表明体外低氧扩增或激活 HIF-1α 反而可增强细胞毒性 T 细胞的溶细胞与抗肿瘤活性（Doedens et al., 2013；Gropper et al., 2017），但体内肿瘤低氧却明确预测抗 PD-1 免疫治疗耐药（Najjar et al., 2019）。

> [!info] 物理与生理直觉类比：为何“持续踩油门 + 缺氧进气”会烧毁发动机？
> 可以把 $\text{CD8}^+$ T 细胞的线粒体视作一台高转速涡轮增压发动机：
> - **单低氧（急性刺激 + $1.5\%\,\text{O}_2$）**：油门松开（抗原撤除），发动机进入低氧节能巡航模式，HIF-1α 迅速切换至糖酵解供能，细胞甚至更具杀伤弹性。
> - **单持续刺激（持续刺激 + $20\%\,\text{O}_2$）**：虽然持续踩油门导致 Blimp-1 上调并压低了新发动机装配（PGC-1α↓），但氧气充足，电子传递链（ETC）末端电子受体 $\text{O}_2$ 充裕，电子流顺畅，不会积压泄漏。
> - **持续刺激 + 低氧（双击崩溃）**：一方面持续刺激通过 Blimp-1 锁死了线粒体维修与抗氧化车间（PGC-1α 被抑制），另一方面低氧抽走了 ETC 末端受体 $\text{O}_2$，导致电子在复合物 I/III 拥堵并发生[[逆向电子传递|RET]]，喷出大量“高温火花”（mtROS）。这些火花直接焊死了 TCR 信号通路的“刹车片”（酪氨酸磷酸酶 PTP），让细胞即使在抗原消失后仍陷入虚假的持续激活幻觉，最终将自己锁定在终末耗竭状态。

## 2. 体外快速耗竭模型与双因素协同表型（Fig. 1–3）

### 2.1 体内肿瘤终末耗竭 TIL 承受最严峻的低氧压力（Fig. 1）

![scharping2021_fig1](../attachments/Zotero/scharping2021Mitochondrial/scharping2021_fig1.webp)

在接种 14 天（直径 8–10 mm）的 B16 黑色素瘤模型中，作者沿耗竭谱系将 $\text{CD8}^+$ T 细胞划分为引流淋巴结（tdLN）$\text{PD-1}^{\text{lo}}$（L）及肿瘤内 $\text{PD-1}^-$、$\text{PD-1}^{\text{int}}$、$\text{PD-1}^{\text{hi}}\text{Tim-3}^-$ 和终末耗竭 $\text{PD-1}^{\text{hi}}\text{Tim-3}^+$ 五个亚群：
- **Fig. 1a–e（耗竭表型阶梯验证）**：$\text{PD-1}^{\text{hi}}\text{Tim-3}^+$ 亚群（占 B16 TIL 约 31.7%）表现出最高的 Lag-3 阳性率（接近 100%，$n=9$）、最高的 TOX MFI（$n=5$）、最低的干性因子 [[TCF1|TCF1]] 表达（$n=5$），且在 PMA/离子霉素重刺激 16 h（末 5 h 加 GolgiPlug）后几乎完全丧失 IL-2 分泌能力（$n=7$）。
- **Fig. 1f（抗原特异性多功能性丧失）**：过继转移识别 gp100 的 Pmel-1 T 细胞至荷 B16 小鼠，经 gp100 肽重刺激 16 h 后，TIL 中 $\text{TNF}^+\text{IFN-}\gamma^+$ 双阳性多功能比例远低于淋巴结驻留 Pmel-1 细胞（代表性流式 13.9% vs. 46.9%，$n=10$，$P<0.001$）。
- **Fig. 1g–h（低氧暴露梯度定位）**：安乐死前 1 h 静脉注射低氧示踪剂 [[哌莫硝唑|Pimonidazole]]（80 mg/kg，Hypoxyprobe）并检测胞内 HIF-1α。结果显示，⭐ ==终末耗竭 $\text{PD-1}^{\text{hi}}\text{Tim-3}^+$ TIL 的 HIF-1α 表达与 Hypoxyprobe MFI 在所有亚群中最高==（$n=14$，$P<0.05$ 至 $P<0.01$），直接建立了“体内重度低氧微环境 ↔ 终末耗竭”的空间关联。

### 2.2 极简 $2 \times 2$ 体外模型：持续刺激与 $1.5\%\,\text{O}_2$ 协同诱发不可逆耗竭（Fig. 2）

![scharping2021_fig2](../attachments/Zotero/scharping2021Mitochondrial/scharping2021_fig2.webp)

为排除肿瘤细胞营养竞争（如葡萄糖耗竭）与分泌代谢毒物（如乳酸、腺苷）的混杂因素（Extended Data Fig. 1c–f 先在 OT-I + B16OVA 共培养中验证了低氧 + 抗原持续刺激的协同耗竭效应），作者构建了高度可控的无肿瘤极简体系：
- **实验设计（Fig. 2a & Methods）**：分选 C57BL/6 小鼠 $\text{CD8}^+\text{CD44}^{\text{hi}}$ T 细胞（$2 \times 10^4$/孔，96 孔圆底板），先在常氧（$20\%\,\text{O}_2$）下用 1:1 anti-CD3/CD28 Dynabeads + 25 U/mL IL-2 + 10 ng/mL IL-12 初始活化 24 h（D0→D1）；随后磁力去除磁珠并分为 4 组，在含 25 U/mL IL-2 的培养基中继续培养 5 天（D1→D6，D3 与 D5 均 1:2 传代并彻底换液以防止营养耗竭，持续刺激组每孔恒定维持 $2 \times 10^5$ 颗磁珠）：
  1. 急性刺激 + $20\%\,\text{O}_2$（Acute Normoxia, AN）
  2. 持续刺激 + $20\%\,\text{O}_2$（Continuous Normoxia, CN）
  3. 急性刺激 + $1.5\%\,\text{O}_2$（Acute Hypoxia, AH，BioSpherix ProOx C21 低氧箱）
  4. 持续刺激 + $1.5\%\,\text{O}_2$（Continuous Hypoxia, CH）

| 实验分组 | $\text{PD-1}^{\text{hi}}\text{Tim-3}^+$ 比例 | Lag-3 / TIGIT / CD39 / TOX | $\text{IFN-}\gamma^+\text{TNF}^+$ 多功能性 | Seahorse 备用呼吸能力（SRC） | 体内抗原再应答（$\text{VV}^{\text{OVA}}$） |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **急性 + $20\%\,\text{O}_2$ (AN)** | 极低（~2.5%） | 基线低表达 | 高（~20%） | 正常高水平（~21 pmol/min） | 强扩增（$\text{OT-I}^+\text{Thy1.1}^+$ 高） |
| **急性 + $1.5\%\,\text{O}_2$ (AH)** | 低（~12%） | 低表达 | **最高**（~26%–32%，低氧增强效应） | 轻度下降（~15 pmol/min） | 原文未报告 |
| **持续 + $20\%\,\text{O}_2$ (CN)** | 中等（~29%） | 中度升高 | 中度保留（~10%–13%） | **维持高水平**（~28 pmol/min） | 原文未报告 |
| **持续 + $1.5\%\,\text{O}_2$ (CH)** | **极高（~66%）** | **全部显著飙升** | **几乎丧失（~3%–6%）** | **严重崩溃（~7 pmol/min）** | **扩增完全失败**（$P<0.0001$） |

- **Fig. 2b–g（表型与功能崩溃）**：单低氧（AH）反而增强单细胞水平的 $\text{IFN-}\gamma^+\text{TNF}^+$ 产生；单持续刺激（CN）仅中度诱导共抑制受体；唯有 **CH 组**全面复现终末耗竭特征（$\text{PD-1}^{\text{hi}}\text{Tim-3}^+$、Lag-3、TIGIT、CD39、TOX 全面飙升，细胞因子多功能性骤降）。且撤除磁珠与低氧后继续扩增 5 天，功能障碍**仍无法逆转**（Extended Data Fig. 2a）。
- **Fig. 2h（代谢崩溃指标）**：Seahorse XFe96 检测显示，CH 组的线粒体**备用呼吸能力**（Spare Respiratory Capacity, $\text{SRC}$）发生断崖式衰减：
  $$\text{SRC} = \text{OCR}_{\max\text{ (FCCP }0.5\,\mu\text{M)}} - \text{OCR}_{\text{basal}}$$
- **Fig. 2i & Extended Data Fig. 2b–h（增殖解偶联与体内更新丧失）**：将体外诱导的 OT-I T 细胞过继转移至腹腔感染 $1 \times 10^6\,\text{PFU}$ $\text{VV}^{\text{OVA}}$ 的小鼠，CH 组几乎完全丧失体内二次扩增能力。CTV 稀释实验证明 CH 组细胞仍能正常启动分裂，但在后期分裂代数中细胞死亡加剧导致净累积（population doublings）下降，且耗竭表型在**同一分裂代数（如第 4 代）**即可观察到，与体内耗竭 T 细胞“$\text{Ki67}^+$ 却不累积”的经典特征完全吻合。

![scharping2021_illust1_dual_hit_model](../attachments/Zotero/scharping2021Mitochondrial/scharping2021_illust1_dual_hit_model.webp)

> [!tip] 原理插图导读
> 本图浓缩了 Fig. 2 与 Extended Data Fig. 2 的 $2 \times 2$ 矩阵核心发现：请重点对比左下（持续刺激 + $20\%\,\text{O}_2$）与右下（持续刺激 + $1.5\%\,\text{O}_2$）——常氧下持续刺激并未压垮线粒体 SRC，说明**单纯 TCR 持续信号不是线粒体崩溃的充分条件，低氧与持续刺激存在非线性协同（Double-Hit）**。

### 2.3 转录组重构并非线性叠加，而是涌现独立的终末耗竭程序（Fig. 3）

![scharping2021_fig3](../attachments/Zotero/scharping2021Mitochondrial/scharping2021_fig3.webp)

- **Fig. 3a（上游信号模块独立激活）**：Western blot 显示低氧靶蛋白 **BNIP3** 在 $1.5\%\,\text{O}_2$ 两组中均显著上调（BNIP3/Lck：AN 0.7 → AH 2.0；CN 0.6 → CH 2.6）；而 [[mTORC1|mTORC1]] 下游 **p-S6** 仅随持续刺激强烈激活（p-S6/Lck：AN/AH 0.03/0.07 → CN/CH 1.9/1.7），p-Akt (S473) 变化平缓。
- **Fig. 3b–c（非线性转录组涌现）**：PCA 分析（PC1 = 50.2%，PC2 = 19.1%）将 4 组细胞清晰分隔于四个象限。767 个差异表达基因（DEGs，$\log_2\text{FC}>2$，校正 $P<0.05$）的无监督聚类表明，⭐ ==CH 组的转录谱绝非“持续刺激基因 + 低氧基因”的简单叠加，而是特异涌现了 Cluster 1 与 Cluster 7==（富集抗病毒应答、抗增殖与细胞黏附负调控通路），并持续高表达 *Ccl3*、*Adora2b*、*Lag3*、*Tnfrsf9*、*Nr4a2*、*Prdm1*，同时深度抑制干性与存活基因 *Tcf7*、*Bcl2*、*Il2*（Extended Data Fig. 3a,b）。
- **Fig. 3d–e（与体内 B16 终末耗竭高度同源）**：与 Miller et al. (*Nat. Immunol.* 2019, `GSE122713`) 的 B16 TIL 基因集进行 GSEA 比对，CH vs. AN 显著负富集“前体耗竭（progenitor exhausted）”特征（$\text{NES} = -1.47$，$P=0.0$，$\text{FDR}=0.0$），而高度正富集“终末耗竭（terminally exhausted）”特征（$\text{NES} = +1.62$，$P=0.0$，$\text{FDR}=0.0$）。

## 3. 核心转录与代谢机制：HIF-1α 非依赖的 Blimp-1–PGC-1α 轴（Fig. 4）

### 3.1 颠覆认知：经典 VHL–HIF-1α 通路对该耗竭表型非必需

在 Extended Data Fig. 4a–d 中，作者检验了低氧最经典的感受器 HIF-1α：
- 来自 $Hif1a^{\text{f/f}}Cd4^{\text{Cre}}$ 小鼠的 HIF-1α 敲除 $\text{CD8}^+$ T 细胞，在持续刺激 + $1.5\%\,\text{O}_2$ 条件下**依然高表达 PD-1 与 Tim-3，且同样丧失细胞因子多功能性**。
- 尽管低氧下经典 HIF 靶基因（如葡萄糖转运体）与荧光葡萄糖示踪剂 2-NBDG 摄取显著升高，但 HIF-1α 本身**既不是低氧联合持续刺激诱发耗竭的必要条件，也不受 Blimp-1 调控**（Extended Data Fig. 5h,i 显示体内 *Hif1a* KO TIL 仍上调 Blimp-1，*Prdm1* KO TIL 仍保留 HIF-1α 表达）。

### 3.2 Blimp-1 直接转录抑制 PGC-1α，阻断线粒体适应性重编程（Fig. 4）

![scharping2021_fig4](../attachments/Zotero/scharping2021Mitochondrial/scharping2021_fig4.webp)

既然 HIF-1α 非必需，持续刺激究竟通过什么机制使 T 细胞在低氧下“失能”？作者锁定了耗竭相关转录抑制因子 **Blimp-1（*Prdm1*）** 与线粒体生物合成主调控因子 **PGC-1α（*Ppargc1a*）**：
- **Fig. 4a–c（表达负相关）**：Blimp-1 在体内 B16 $\text{PD-1}^{\text{hi}}\text{Tim-3}^+$ 终末耗竭 TIL（$n=14$）及体外 CH 组（$n=7$）中均达到峰值；相反，*Ppargc1a* mRNA 在持续刺激条件下（无论常氧或低氧）均被深度抑制（$n=3$）。
- **Fig. 4d（启动子直接抑制验证）**：在 293T 细胞中共转染小鼠 *Ppargc1a* 启动子-荧光素酶报告质粒与 *Prdm1* 表达质粒（比例 1:0 至 1:5），Blimp-1 呈剂量依赖性显著抑制 *Ppargc1a* 启动子活性（$n=3$，$P<0.01$ 至 $P<0.0001$），且不影响细胞活力（Extended Data Fig. 5a）。
- **Fig. 4e–g（遗传敲除阻断耗竭）**：$Prdm1^{\text{f/f}}Cd4^{\text{Cre}}$ T 细胞在 CH 条件下显著抵抗 $\text{PD-1}^{\text{hi}}\text{Tim-3}^+$ 比例上升（$n=5$）、完全保留 IFN-γ 产生（$n=3$），并且在持续刺激下**不再抑制 *Ppargc1a* mRNA 表达**（$n=5$）。过继转移至 B16OVA 荷瘤鼠后，Blimp-1 缺失的 OT-I TIL 维持了更高的线粒体质量（Extended Data Fig. 5b,c）。
- **Fig. 4h–i（终末耗竭后的诱导敲除证实持续压制可塑性）**：为避免发育期敲除 Blimp-1 导致细胞根本未进入耗竭态的干扰，作者巧妙使用 $\text{CD8}^+$ T 细胞特异性他莫昔芬诱导敲除模型 $Prdm1^{\text{f/f}}\,E8I\text{-CreERT2}\,Rosa26\text{-LSL-TdTomato}$（简称 $Prdm1^{\text{iKO}}$）。待 B16 肿瘤长至 5 mm（第 9 天，终末耗竭 TIL 已形成）后连续 5 天腹腔注射 1 mg 他莫昔芬。结果显示，尽管共抑制受体 $\text{PD-1}^{\text{hi}}\text{Tim-3}^+$ 比例未变（Extended Data Fig. 5e），⭐ ==在已终末耗竭的 TIL 中诱导敲除 Blimp-1 仍显著恢复了线粒体质量（MitoTracker Deep Red FM MFI ↑，$P<0.01$）与 $\text{IL-2}^+\text{TNF}^+$ 多功能性（$P<0.05$）==，证明 Blimp-1 在终末耗竭期仍持续锁定代谢抑制。

![scharping2021_illust2_blimp1_pgc1a_axis](../attachments/Zotero/scharping2021Mitochondrial/scharping2021_illust2_blimp1_pgc1a_axis.webp)

> [!tip] 原理插图导读
> 本图将“HIF-1α 非依赖性”与“Blimp-1 ⊣ *Ppargc1a* 启动子”两条支路并置对比，帮助快速厘清本研究与经典低氧免疫文献的分水岭：低氧本身提供电子传递链拥堵的物理底物，而持续 TCR 刺激诱导的 Blimp-1 才是切断 PGC-1α 线粒体更新与抗氧化防线的转录开关。

## 4. 分子效应机制：mtROS 暴发 → PTP 氧化失活 → NFAT1 持续核滞留（Fig. 5–6）

### 4.1 驱动耗竭的元凶是“线粒体应激产生的毒性 mtROS”，而非单纯 OXPHOS 能量缺失（Fig. 5）

![scharping2021_fig5](../attachments/Zotero/scharping2021Mitochondrial/scharping2021_fig5.webp)

作者通过过表达 PGC-1α（$\text{PGC-1}\alpha^{\text{OE}}$）的 Pmel-1 TIL 转录组发现，PGC-1α 不仅避免终末耗竭特征（且不滞留于前体耗竭态，说明其**改变了分化轨迹**而非单纯延缓分化，Extended Data Fig. 6a,b），Metascape 通路富集还高居第二位地富集了**“ROS 代谢调控”**通路（Extended Data Fig. 6c）。
- **Fig. 5a–c（mtROS 水平与耗竭严格偶联）**：$\text{PGC-1}\alpha^{\text{OE}}$ TIL 的线粒体超氧化物（[[MitoSOX|MitoSOX]] MFI）显著下降（$P<0.01$）；而内源性 B16 $\text{PD-1}^{\text{hi}}\text{Tim-3}^+$ TIL（$n=16$）以及体外 CH 组 T 细胞（$n=6$）均积累了最高水平的 mtROS。
- **Fig. 5d–g（精妙的药理学电子传递链“拆解”实验）**：在常氧无持续刺激条件下，仅用低剂量复合物 III 抑制剂[[抗霉素A|Antimycin A]]（AA，$0.04\,\mu\text{M}$）扩增 OT-I T 细胞，即可诱发高水平 MitoSOX 与胞内总 ROS（[[DCFDA|DCFDA]]），并**单独复现**高 $\text{PD-1}^{\text{hi}}\text{Tim-3}^+$ 与低 $\text{IFN-}\gamma^+\text{TNF}^+$ 的耗竭表型。⭐ ==最关键的转折在于：联合加入复合物 I 抑制剂[[鱼藤酮|Rotenone]]（Rot，$0.4\,\mu\text{M}$）彻底阻断上游电子进入复合物 III（使整条 ETC 瘫痪）后，mtROS 骤降，T 细胞功能障碍竟然被完全挽救！== 这以无可辩驳的药理学逻辑证明：**直接驱动耗竭的不是线粒体呼吸/ATP 产生能力的丧失，而是受损 ETC 持续泄漏产生的过量 mtROS**。
- **Fig. 5h–m（抗氧化剂 NAC 全面挽救）**：加入胞膜通透性抗氧化剂 **NAC（$10\,\text{mM}$）** 中和 ROS 后，无论是 AA 诱导模型（Fig. 5h–j）还是持续刺激 + $1.5\%\,\text{O}_2$ 模型（Fig. 5k–m），MitoSOX 均显著回落，$\text{PD-1}^{\text{hi}}\text{Tim-3}^+$ 比例显著下降，$\text{IFN-}\gamma^+\text{TNF}^+$ 多功能性恢复，且对细胞总扩增倍数影响甚微（Extended Data Fig. 6g,h），证实 NAC 改变的是**分化命运**而非单纯细胞存活。
- **Extended Data Fig. 7（$\rho^0$ 无 mtDNA 模型独立佐证）**：用低剂量溴化乙锭（$50\,\text{ng/mL}$）加尿苷（Methods 标为 $50\,\text{mg/mL}$）[注：文献常见为 $50\,\mu\text{g/mL}$，此处忠实按原文 Methods 记录]与丙酮酸培养 OT-I T 细胞 10–12 天构建缺乏 mtDNA（*ndufs4*、*mt-dloop1*、*mt-rnr2* 缺失）与 OXPHOS 活性的 $\rho^0$ T 细胞。该细胞虽扩增正常，却产生高 ROS、高表达 PD-1/Tim-3/TIGIT、丧失体内靶细胞杀伤力；同样地，培养期加入 $10\,\text{mM}$ NAC 可显著恢复 $\text{IFN-}\gamma^+\text{TNF}^+$ 并下调 TOX。

### 4.2 化学机制：mtROS 氧化抑制酪氨酸磷酸酶（PTP）→ 拟 TCR 持续信号 → NFAT1 核滞留（Fig. 6）

![scharping2021_fig6](../attachments/Zotero/scharping2021Mitochondrial/scharping2021_fig6.webp)

ROS 作为活性信号分子，可氧化蛋白酪氨酸磷酸酶（PTP）活性中心高度保守的催化半胱氨酸残基（$\text{Cys-SH} \to \text{Cys-SOH}$）[背景补充]，使其丧失去磷酸化能力，从而打破激酶/磷酸酶平衡：
$$\text{PTP-Cys-S}^- + \text{H}_2\text{O}_2 \longrightarrow \text{PTP-Cys-SOH} + \text{OH}^- \quad (\text{磷酸酶失活} \implies \text{p-Tyr 持续累积})$$

- **Fig. 6a–b（全局酪氨酸磷酸化升高）**：$0.04\,\mu\text{M}$ AA 处理 3 天显著升高 T 细胞胞内全局 p-Tyr100 MFI（$n=5$）及多条蛋白条带的酪氨酸磷酸化水平，而联用 $0.4\,\mu\text{M}$ Rot 或 $10\,\text{mM}$ NAC 均将其彻底抹平。
- **Fig. 6c（无抗原条件下模拟慢性 TCR 信号）**：使用 TCR 信号报告小鼠 **Nur77-GFP** 的 $\text{CD8}^+$ T 细胞，在**完全撤除抗原**的扩增期加入 AA 或广谱酪氨酸磷酸酶抑制剂[[正钒酸钠|Sodium orthovanadate]]（$\text{Na}_3\text{VO}_4$，$50\,\mu\text{M}$），均能显著诱导 Nur77-GFP 表达，证明高 mtROS 通过抑制 PTP 在胞内制造了“虚假的慢性 TCR 信号”。
- **Fig. 6d（NFAT1 持续核滞留）**：共聚焦显微镜（Olympus IX81，第 6 天）定量显示，AA 处理显著提高单细胞水平 **NFAT1 的核/全细胞 MFI 比值**（$n=55\text{–}75$ 个细胞/组，$P<0.0001$），且被 Rot 完全阻断。既往研究表明无伴侣（partner-less）NFAT1 持续入核是激活 TOX 与共抑制基因模块的核心开关（Martinez et al., 2015）。
- **Extended Data Fig. 8（正钒酸钠充分性验证）**：单独用 $50\,\mu\text{M}\,\text{Na}_3\text{VO}_4$ 培养 $\text{CD8}^+$ T 细胞 5 天，即可完整复现全局 p-Tyr↑、扩增受阻、$\text{PD-1}^+\text{Tim-3}^+$↑、IFN-γ↓ 以及 **Blimp-1↑ 和 TOX↑**。⭐ ==这也完美解释了为何终末耗竭 T 细胞即使脱离抗原刺激仍无法逆转：受损线粒体持续泄露的 mtROS 构成了一个自我维持的“正反馈（feed-forward）慢性信号环路”==。

![scharping2021_illust3_mtros_ptp_nfat](../attachments/Zotero/scharping2021Mitochondrial/scharping2021_illust3_mtros_ptp_nfat.webp)

> [!tip] 原理插图导读
> 本图完整呈现了从线粒体内膜 ETC 电子泄漏/RET 到细胞核内 NFAT1 持续滞留的跨区室级联反应。阅读时请特别关注左侧“抗霉素 A（致耗竭）vs. 抗霉素 A + 鱼藤酮（逆转耗竭）”的药理学悖论——这是证明“ROS 毒性信号 > ATP 能量不足”的最强证据。

```mermaid
flowchart TD
    A["持续 TCR 刺激 (慢性抗原暴露)"] --> B["诱导转录抑制因子 Blimp-1 (Prdm1)"]
    B -- "直接抑制启动子" --> C["下调 PGC-1α (Ppargc1a)"]
    C --> D["线粒体生物合成与抗氧化酶 (GPX1) 受阻"]
    E["肿瘤微环境重度低氧 (1.5% O2)"] --> F["ETC 电子拥堵与逆向电子传递 (RET)"]
    D --> F
    F --> G["线粒体活性氧 (mtROS) 剧烈暴发 (MitoSOX↑)"]
    G -- "氧化催化位点 Cys" --> H["蛋白酪氨酸磷酸酶 (PTP) 失活 (Na3VO4 可模拟)"]
    H --> I["胞内全局 p-Tyr 持续升高 & 拟 TCR 信号 (Nur77-GFP↑)"]
    I --> J["NFAT1 持续核转位与核滞留"]
    J --> K["锁定 TOX / Blimp-1 / PD-1 / Tim-3 终末耗竭程序"]
    K -- "脱离抗原后仍自我维持" --> G
    E -. "VHL-HIF-1α 经典通路 (非必需)" .-> L["糖酵解/2-NBDG↑ (Hif1a敲除不阻断耗竭)"]
```

## 5. 转化干预与因果挽救：清除 ROS 与缓解肿瘤低氧增敏 ICB（Fig. 7）

![scharping2021_fig7](../attachments/Zotero/scharping2021Mitochondrial/scharping2021_fig7.webp)

基于上述“低氧 + 线粒体应激 → mtROS → 耗竭”因果轴，作者从 **T 细胞内在抗氧化** 与 **重塑肿瘤微环境低氧** 两个维度开展了体内治疗验证：

### 5.1 策略一：T 细胞内在过表达 GPX1 清除 ROS（Fig. 7a–b）
将 PGC-1α 的经典下游抗氧化酶 **GPX1**（谷胱甘肽过氧化物酶 1，MSCV-IRES-amitrine 逆转录病毒载体）过表达于 Pmel-1 T 细胞并过继回输至荷 B16 小鼠。与 $\text{PGC-1}\alpha^{\text{OE}}$ 一致，$\text{GPX1}^{\text{OE}}$ TIL 胞内 ROS（DCFDA MFI）显著降低（$P<0.05$，$n=8$），经 gp100 重刺激后 IFN-γ 阳性比例显著提升（$P<0.05$，$n=8\text{–}9$），证明**单靠细胞内在清除 ROS 即足以部分抵御肿瘤诱导的耗竭**。

### 5.2 策略二：CRISPR 敲除肿瘤 *Ndufs4* 降低耗氧与微环境低氧（Fig. 7c–f & Extended Data Fig. 9）
利用 CRISPR-Cas9 敲除 B16-F10 黑色素瘤细胞线粒体复合物 I 关键结构亚基 *Ndufs4*（$Ndufs4^-$ / ND4）：
- **Fig. 7c–d**：ND4 肿瘤细胞体外 OCR 几乎归零（约 0 vs. WT ~145 pmol/min，$P<0.0001$），尽管体内肿瘤生长速率与 WT 无显著差异（Extended Data Fig. 9b），但其浸润 $\text{CD8}^+$ TIL 的 Hypoxyprobe 几何平均荧光强度显著下降（$P<0.001$，$n=7$）。
- **Fig. 7e–f & Extended Data Fig. 9d–f**：在低氧缓解的 ND4 肿瘤中，终末耗竭 $\text{PD-1}^{\text{hi}}\text{Tim-3}^+$ TIL 比例显著下降（代表性 47.1% vs. 71.5%，$P<0.01$），而前体耗竭样 $\text{PD-1}^{\text{int}}$ 亚群比例显著增加（$P<0.01$）；更惊人的是，**即便仍在 $\text{PD-1}^{\text{hi}}\text{Tim-3}^+$ 门控内，ND4 肿瘤的 TIL 也恢复了极强的 $\text{IFN-}\gamma^+\text{TNF}^+$ 多功能性**（代表性 34.8% vs. 6.12%，$P<0.01$），RNA-seq 证实其显著富集效应/记忆基因特征与 ROS 调控通路（`GO:2000377`）。

### 5.3 策略三：低剂量阿昔替尼（Axitinib）血管正常化联合双免阻断（Fig. 7g–k）
高剂量抗血管生成药旨在“饿死”肿瘤，反而可能加重缺氧；而低剂量 VEGFR1/2/3 酪氨酸激酶抑制剂 **Axitinib（$10\,\text{mg/kg}$，腹腔注射，每周 3 次）** 可修复畸形扭曲的肿瘤血管、改善灌注并降低组织低氧：
- **Fig. 7g–j**：给药 3 天即可见 B16 肿瘤切片低氧染色大幅减弱，TIL 的 Hypoxyprobe MFI 显著下降（$P<0.001$，$n=8$）；随之而来的是 $\text{PD-1}^{\text{hi}}\text{Tim-3}^+$ 比例显著降低（代表性 34.0% vs. 55.2%，$P<0.05$）以及 $\text{IFN-}\gamma^+\text{TNF}^+$ 多功能性剧增（代表性 43.6% vs. 1.15%，$P<0.01$）。
- **Fig. 7k**：从第 5 天肿瘤可触及起，将低剂量 Axitinib 与抗 PD-1（clone J43，$200\,\mu\text{g}$）+ 抗 CTLA-4（clone 9H10，$200\,\mu\text{g}$）联用（每周 3 次），原本对检查点阻断耐药的 B16 黑色素瘤生长受到显著抑制，生存期大幅延长，⭐ ==并实现了 **30% 的完全缓解（CR）**==（Log-rank 检验显著，$n=7\text{–}10$）。

![scharping2021_illust4_therapeutic_rescue](../attachments/Zotero/scharping2021Mitochondrial/scharping2021_illust4_therapeutic_rescue.webp)

> [!tip] 原理插图导读
> 本图归纳了 Fig. 7 的三大干预路径及其临床转化逻辑：无论是“给 T 细胞装盾牌（PGC-1α/GPX1/NAC）”，还是“给肿瘤微环境通氧气（敲除肿瘤 *Ndufs4* 或低剂量 Axitinib 血管正常化）”，最终都通过阻断终末耗竭分化、保留高响应性前体/效应池，使免疫检查点阻断重获疗效。

```mermaid
flowchart LR
    subgraph S1["内在抗氧化重编程"]
        A1["PGC-1α / GPX1 过表达或 NAC"] --> B1["清除 mtROS / DCFDA↓"]
    end
    subgraph S2["重塑肿瘤耗氧与血管"]
        A2["肿瘤 Ndufs4 敲除 (OCR≈0)"] --> B2["缓解 TME 低氧 (Pimonidazole↓)"]
        A3["低剂量 Axitinib (10 mg/kg)"] --> B2
    end
    B1 --> C["阻止 PD-1hiTim-3+ 终末耗竭锁定"]
    B2 --> C
    C --> D["保留 PD-1int 前体池与 IFN-γ/TNF 多功能性"]
    D --> E["联合 抗PD-1 + 抗CTLA-4 实现 30% CR"]
```

## 6. 批判性评估、局限性与领域演进坐标

> [!warning] 严谨局限性与审慎解读（源自原论文 Discussion 与方法学审视）
> 1. **体外模型与体内 TIL 转录组的边界**：作者坦承，虽然体外 CH 组在 767 个 DEGs 与 GSEA 层面高度匹配体内终末耗竭特征，但**全转录组整体**并未与体内 B16 TIL 完全重合，反映体内 TME 仍存在乳酸、腺苷、细胞因子及 Treg 等多重叠加信号。
> 2. **HIF-1α 在体内的复杂性尚未终结**：体外 $Hif1a$ 敲除不影响 CH 诱导的耗竭，但体内 VHL 缺失稳定 HIF-1α 可在慢性病毒感染中同时升高共抑制受体并增强效应功能（Doedens et al., 2013），因此 HIF-1α 在体内低氧与持续抗原交汇处的精细作用仍需进一步解剖。
> 3. **Axitinib 的多靶点混杂效应**：作为 VEGFR1/2/3 TKI，Axitinib 除作用于肿瘤血管内皮外，也可能直接作用于表达 VEGFR 的 T 细胞或其它基质靶点（Voron et al., 2015），因此其体内增敏机制可能包含血管正常化之外的直接免疫调节贡献。
> 4. **ROS 下游效应的多元性**：除氧化抑制 PTP 外，高水平 ROS 还可抑制表观遗传双加氧酶（如 TET/JMJD 去甲基化酶）、修饰代谢酶并造成 DNA 损伤，这些平行通路对表观遗传固化的贡献有待后续研究。
> 5. **同期背靠背互证**：审稿期间 Vardhana et al. (*Nat. Immunol.* 2020) 在 OT-I + B16OVA 体外持续刺激模型中也独立报道了线粒体 OXPHOS 损伤与 ROS 驱动耗竭、NAC 延缓终末分化的现象；Scharping et al. (2021) 的独特贡献在于**精准定位了 Blimp-1 ⊣ PGC-1α 转录轴、揭示低氧作为“核心加速器”的协同法则，并打通了 mtROS → PTP 失活 → NFAT1 核滞留与 Axitinib 血管正常化联合免疫治疗的完整闭环**。

## 7. 高阶学术自测题（点击折叠查看解析）

> [!example]- Q1：为什么“Antimycin A + Rotenone”联用反而比单独使用 Antimycin A 更能挽救 T 细胞功能？这一结果推翻了哪种直觉假设？
> > [!success]- 参考解析
> > - **被推翻的假设**：“线粒体呼吸（OXPHOS）与 ATP 产能丧失本身直接导致 T 细胞耗竭”。
> > - **核心机制**：低剂量 Antimycin A（$0.04\,\mu\text{M}$）阻断线粒体复合物 III 的电子向下游传递，但上游复合物 I 仍持续向泛醌池与复合物 III 泵入电子，导致严重电子泄漏并暴发大量 mtROS（MitoSOX↑），从而驱动 PD-1/Tim-3 升高与细胞因子丧失。联合加入复合物 I 抑制剂 Rotenone（$0.4\,\mu\text{M}$）后，虽然整条电子传递链（ETC）被彻底瘫痪（OXPHOS 进一步丧失），但上游电子流被切断，复合物 III 与逆向电子传递不再产生过量 mtROS，因此 T 细胞的表型与 $\text{IFN-}\gamma^+\text{TNF}^+$ 多功能性反而得到显著挽救（Fig. 5d–g）。这直接确立了**“毒性 mtROS 信号 > 单纯能量亏空”**的因果地位。

> [!example]- Q2：如何解释“体外低氧单独培养能增强 T 细胞杀伤，而体内低氧肿瘤却对 PD-1 阻断耐药”这一经典低氧悖论？
> > [!success]- 参考解析
> > - 关键变量在于**是否存在持续的 TCR 抗原刺激**（$2 \times 2$ 交互效应）。
> > - 在体外急性活化后撤除抗原（或磁珠）再置入 $1.5\%\,\text{O}_2$ 低氧时，T 细胞不会持续高表达 Blimp-1，PGC-1α 未被锁死，且 HIF-1α 介导的糖酵解与溶细胞程序占主导，因此单细胞水平的 $\text{IFN-}\gamma^+\text{TNF}^+$ 分泌反而增强（Fig. 2g）。
> > - 相反，在实体瘤微环境中，TIL 同时遭遇**持续抗原暴露**与**重度低氧**：持续 TCR 信号诱导 Blimp-1 抑制 *Ppargc1a* 启动子，剥夺了 T 细胞通过线粒体生物合成与抗氧化酶（如 GPX1）适应低氧的能力，导致低氧从“功能增强剂”反转为“mtROS 暴发与终末耗竭加速器”，消耗了响应抗 PD-1 所需的 $\text{PD-1}^{\text{int}}$ 前体耗竭池。

> [!example]- Q3：在验证 Blimp-1 的体内功能时，作者为何不满足于 $Prdm1^{\text{f/f}}Cd4^{\text{Cre}}$ 组成型敲除，而额外构建了 $Prdm1^{\text{iKO}}$（$E8I\text{-CreERT2}$）诱导敲除模型？得到了什么新洞见？
> > [!success]- 参考解析
> > - **方法学痛点**：在 $Prdm1^{\text{f/f}}Cd4^{\text{Cre}}$ 小鼠中，T 细胞在进入肿瘤前就已缺失 Blimp-1，既往研究已知此类细胞根本无法有效分化至终末耗竭态，因此无法区分“阻止进入耗竭”还是“逆转已耗竭细胞的代谢抑制”。
> > - **实验设计与洞见**：作者待 B16 肿瘤长至 5 mm（第 9 天，终末耗竭 TIL 已建立）后，再用他莫昔芬诱导 $\text{CD8}^+$ T 细胞特异敲除 *Prdm1* 并通过 *Rosa26*-LSL-TdTomato 追踪重组细胞。结果发现，即使在表面仍维持 $\text{PD-1}^{\text{hi}}\text{Tim-3}^+$ 的终末耗竭 TIL 中，敲除 Blimp-1 仍能显著恢复线粒体质量（MitoTracker MFI↑）与 $\text{IL-2}^+\text{TNF}^+$ 多功能性（Fig. 4h–i）。这证明 **Blimp-1 并非仅在分化起点发挥作用，而是在终末耗竭阶段持续主动压制 T 细胞的代谢与功能可塑性**。

> [!example]- Q4：本研究如何从生化层面解释“终末耗竭 T 细胞即使脱离肿瘤或撤除抗原，功能障碍仍难以逆转”？
> > [!success]- 参考解析
> > - 机制在于**线粒体损伤诱导的“无抗原依赖性拟 TCR 正反馈环路”**（Fig. 6 & Extended Data Fig. 8）。
> > - 一旦线粒体在低氧与持续刺激下受损，即使撤除外部抗原（磁珠）与低氧环境（Extended Data Fig. 2a），受损线粒体仍持续泄漏 mtROS；mtROS 氧化抑制蛋白酪氨酸磷酸酶（PTP），导致胞内全局 p-Tyr 水平居高不下，在无抗原情况下即可激活 Nur77-GFP 报告基因并驱动 NFAT1 持续核滞留，不断强化 TOX、Blimp-1 与共抑制受体转录程序（正钒酸钠 $\text{Na}_3\text{VO}_4$ 单独处理即可完整模拟该过程）。

> [!example]- Q5：为何在荷 B16 肿瘤小鼠中使用“低剂量（$10\,\text{mg/kg}$）”而非高剂量 Axitinib 来联合免疫检查点阻断？
> > [!success]- 参考解析
> > - 高剂量抗血管生成药物旨在彻底摧毁肿瘤血管以“饿死”肿瘤，但往往会加剧肿瘤内部的灌注不足与重度低氧，反而加速浸润 T 细胞向终末耗竭滑落。
> > - 低剂量 Axitinib（$10\,\text{mg/kg}$，每周 3 次）靶向 VEGFR1/2/3 实现**肿瘤血管正常化（vascular normalization）**，修复畸形渗漏血管、提高氧合水平并显著降低肿瘤与 TIL 的 pimonidazole 低氧暴露（Fig. 7g–h），从而减少 $\text{PD-1}^{\text{hi}}\text{Tim-3}^+$ 终末耗竭分化、保留高功能的 $\text{IFN-}\gamma^+\text{TNF}^+$ 效应/前体细胞池，最终使原本耐药的 B16 肿瘤对抗 PD-1 + 抗 CTLA-4 产生敏感性并实现 30% 完全缓解（Fig. 7i–k）。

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
