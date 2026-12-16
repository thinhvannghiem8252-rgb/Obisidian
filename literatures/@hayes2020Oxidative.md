---
title: Oxidative Stress in Cancer
tags:
- Literature/TumorMetabolism
- 肿瘤代谢/氧化还原稳态
- 肿瘤生物学/氧化应激
- 代谢重编程/NADPH再生
- 信号转导/硫醇开关
- 肿瘤治疗/促氧化策略
- 文献精读/CancerCell
authors:
- John D Hayes
- Albena T Dinkova-Kostova
- Kenneth D Tew
journal: Cancer Cell
year: 2020
doi: 10.1016/j.ccell.2020.06.001
status: 精读完成
related: []
collections:
- 肿瘤代谢/3. 线粒体功能重塑、氧化还原稳态与体内通量颠覆
citekey: hayes2020Oxidative
zotero-key: 9ZN3H7UX
zotero_uri: zotero://select/library/items/9ZN3H7UX
published: '2020-08-10'
---

# Oxidative Stress in Cancer

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/9ZN3H7UX)
> - **PDF 附件**：[Hayes et al. - 2020 - Oxidative Stress in Cancer.pdf](zotero://open-pdf/library/items/S33EVGYV)
> - **Citekey**：`@hayes2020Oxidative`

---

> [!abstract] 文献全景定位与核心范式颠覆
> **发表信息**：*Cancer Cell* 38(2): 167–197（2020 年 8 月 10 日），DOI: `10.1016/j.ccell.2020.06.001`。三位作者（John D. Hayes、Albena T. Dinkova-Kostova、Kenneth D. Tew）均为 [[NRF2|Nuclear Factor-Erythroid 2 p45-Related Factor 2]]、[[谷胱甘肽|Glutathione (GSH)]] 与 [[谷胱甘肽S-转移酶|Glutathione S-Transferase (GST)]] 领域的奠基级学者。
>
> **核心论点**：[[活性氧|Reactive Oxygen Species (ROS)]] 在肿瘤演进中并非单向的“促癌因子”或“杀伤因子”，而是受**胞内浓度、持续时间、亚细胞区室与肿瘤演进阶段**严格约束的动态阈值系统。肿瘤细胞因癌基因激活与高代谢负荷持续处于高 ROS 状态，必须通过**急性代谢分流**（如磷酸戊糖途径 [[PPP|Pentose Phosphate Pathway]]）与**慢性转录重编程**（以 [[NRF2-KEAP1通路|NRF2-KEAP1]] 为第一道闸门的抗氧化转录因子网络），将胞内 ROS 精确锁定在==“足以抑制磷酸酶促增殖、又不触及衰老/凋亡/铁死亡上限”==的狭窄适应窗口内。进入进展与转移阶段后，防御重心进一步由胞质转向**线粒体 [[NADPH|Nicotinamide Adenine Dinucleotide Phosphate]] 再生**（[[还原性谷氨酰胺代谢|Reductive Glutamine Metabolism]] 与 [[一碳叶酸代谢|One-Carbon Folate Metabolism]]）。这一动态机制彻底解释了为何外源性抗氧化剂（如 [[N-乙酰半胱氨酸|N-Acetylcysteine (NAC)]] 与维生素 E）在部分癌种中反而通过稳定 [[BACH1|BTB and CNC Homology 1]] 加速远处转移。

---

## 一、ROS/RNS 的化学特性、亚细胞来源与急性代谢应答

### 1.1 ROS/RNS 家族的氧化还原等级与亚细胞生成枢纽

[[氧化应激|Oxidative Stress]] 定义为细胞内 ROS/[[活性氮|Reactive Nitrogen Species (RNS)]] 相对于抗氧化防御能力的相对过剩。不同活性氧/氮物种在氧化电位、半衰期与扩散半径上存在数量级差异，决定了其充当**生理信号信使**还是**大分子破坏者**的功能分工（原文 Box 1）：

| 活性物种 | 化学式 | 氧化能力与化学特性 | 主要亚细胞/酶学来源 | 生物学效应与损伤机制 |
| :--- | :--- | :--- | :--- | :--- |
| **超氧阴离子自由基** | $\text{O}_2^{\bullet-}$ | 中等氧化性，高反应活性，难跨膜扩散 | 线粒体 [[电子传递链|ETC]] 复合物 I 逆向电子传递（RET）、复合物 III 辅酶 Q 半醌漏电子；质膜/内膜 [[NADPH氧化酶|NOX1–5 / DUOX1–2]] | 破坏 Fe-S 簇蛋白；经 [[超氧化物歧化酶|SOD]] 歧化为 $\text{H}_2\text{O}_2$；与 $\text{NO}^\bullet$ 反应生成 $\text{ONOO}^-$ |
| **过氧化氢** | $\text{H}_2\text{O}_2$ | **相对弱氧化剂**，半衰期较长，可跨膜扩散 | SOD 催化 $\text{O}_2^{\bullet-}$ 歧化；内质网（ER）蛋白折叠（`[背景补充]` [[ERO1/PDI|ERO1α/PDI]] 二硫键形成）；5-脂氧合酶；次要来源含 CYP、MAO、黄嘌呤氧化酶、COX 及过氧化物酶体氧化酶 | ⭐ **核心胞内氧化还原第二信使**（特异性氧化低 $\text{p}K_a$ 半胱氨酸）；经芬顿反应生成剧毒 $\text{HO}^\bullet$ |
| **羟自由基** | $\text{HO}^\bullet$ | **氧化性最强**，反应速率受扩散限制，无选择性 | $\text{H}_2\text{O}_2$ 与游离过渡金属离子（$\text{Fe}^{2+}$、$\text{Cu}^+$、$\text{Mn}^{2+}$）的 [[芬顿反应|Fenton Chemistry]] | 直接引发 DNA 氧化断裂、碱基修饰（COSMIC 氧化突变特征）与多不饱和脂肪酸（PUFA）脂质过氧化 |
| **一氧化氮** | $\text{NO}^\bullet$ | 脂溶性气体信号分子，血管舒张因子 | [[一氧化氮合酶|NOS]] 催化 L-精氨酸生成（炎症期以诱导型 **NOS2** 为主；肾小管内皮急性损伤涉及 **NOS3**） | 介导蛋白 [[S-亚硝基化|S-Nitrosylation]]（如经 SNO-CoA 修饰 PKM2）；与 $\text{O}_2^{\bullet-}$ 偶联生成 $\text{ONOO}^-$ |
| **过氧亚硝酸根** | $\text{ONOO}^-$ | 极强氧化剂与硝化剂 | $\text{NO}^\bullet + \text{O}_2^{\bullet-} \longrightarrow \text{ONOO}^-$ | 与 $\text{CO}_2$ 结合生成亚硝基过氧碳酸酯，分解为 $\text{CO}_3^{\bullet-}$ 与 $^{\bullet}\text{NO}_2$，选择性氧化/硝化鸟嘌呤形成鸟嘌呤-胸苷交联；硝化 TCR-CD8 与趋化因子 CCL2 致免疫逃逸 |

> [!info] 关键化学计量式：芬顿反应、脂质过氧化与过氧亚硝酸根生成
> 1. **芬顿反应（Fenton Reaction）与 $\text{HO}^\bullet$ 生成**：
> $$\text{Fe}^{2+} + \text{H}_2\text{O}_2 \longrightarrow \text{Fe}^{3+} + \text{HO}^\bullet + \text{OH}^-$$
> 2. **超氧阴离子与 $\text{NO}^\bullet$ 偶联生成 $\text{ONOO}^-$ 及 DNA 硝化路径**：
> $$\text{O}_2^{\bullet-} + \text{NO}^\bullet \longrightarrow \text{ONOO}^- \xrightarrow{+\,\text{CO}_2} [\text{ONOOCO}_2^-] \longrightarrow \text{CO}_3^{\bullet-} + {}^{\bullet}\text{NO}_2$$
> 3. **PUFA 脂质过氧化产物**：ROS 攻击膜磷脂多不饱和脂肪酸（PUFA）产生脂质氢过氧化物及其裂解产物 **4-羟基-2-壬烯醛（[[4-HNE|4-Hydroxy-2-Nonenal]]）**，作为强亲电信号分子触发炎症、凋亡或 [[铁死亡|Ferroptosis]]。

![hayes2020_illust1_ros_sources_and_thiol_switches](../attachments/Zotero/hayes2020Oxidative/hayes2020_illust1_ros_sources_and_thiol_switches.webp)

> [!tip] 原理插图导读：ROS 亚细胞来源与半胱氨酸硫醇氧化还原开关
> 本图将原文 Box 1、Box 6、Box 7 与 Figure 3 的核心生化逻辑整合为左右双面板：**左侧（A）**标定了肿瘤细胞内四大 ROS/RNS 生成区室（线粒体复合物 I/III、细胞膜 NOX1–5、内质网蛋白折叠与游离铁芬顿反应/NOS2），明确了 $\text{O}_2^{\bullet-}$ 局部滞留而 $\text{H}_2\text{O}_2$ 跨区室扩散的物理格局；**右侧（B）**展示了低 $\text{p}K_a$ 半胱氨酸硫醇盐（$\text{Cys-S}^-$）随 $\text{H}_2\text{O}_2$ 梯度升高依次发生可逆次磺酸化（$-\text{SOH}$）、亚磺酸化（$-\text{SO}_2\text{H}$）、S-谷胱甘肽化（$-\text{SSG}$）乃至不可逆磺酸化（$-\text{SO}_3\text{H}$）的完整级联，并阐明 [[PRDX|Peroxiredoxin]] “闸门假说”如何实现 $\text{H}_2\text{O}_2$ 信号的时空门控。

---

### 1.2 急性氧化应激的瞬时代谢重编程（原文 Figure 1 精讲）

在面对突发性、非致死剂量的 $\text{H}_2\text{O}_2$（例如持续 15 min）时，细胞来不及等待核内转录翻译（耗时数小时），而是通过**变构反馈解除 + 关键代谢酶半胱氨酸氧化开关**，在秒至分钟级将葡萄糖碳流由糖酵解/OXPHOS 紧急改道至氧化型 [[PPP|Pentose Phosphate Pathway]]，爆发式再生 [[NADPH]]。

从物理直觉上看，这一机制如同电力系统的**瞬时旁路泄洪开关**：一旦下游抗氧化系统消耗 NADPH 导致 $[\text{NADPH}]/[\text{NADP}^+]$ 比值骤降，不仅上游闸门（G6PD）自动弹开，下游主干道（GAPDH、PKM2、线粒体 ETC）还会被 ROS 直接氧化“锁死”，强迫所有上游葡萄糖-6-磷酸（G6P）溢流进入 PPP 生成还原当量。

![hayes2020_fig1](../attachments/Zotero/hayes2020Oxidative/hayes2020_fig1.webp)

**Figure 1 逐 Panel 深度拆解**：
- **Panel A（基础氧化还原稳态）**：正常生理条件下，胞内高水平 NADPH 对 [[G6PD|Glucose-6-Phosphate Dehydrogenase]] 施加持续的**负反馈抑制**，使 PPP 氧化支路通量维持极低水平；葡萄糖主要经糖酵解生成丙酮酸，进而转化为乙酰辅酶 A 进入三羧酸循环（TCA）与氧化磷酸化（OXPHOS），此时 ETC 复合物 I、III、IV 中含 Fe-S 簇蛋白的半胱氨酸残基保持还原态。
- **Panel B（急性氧化应激下的 5 重协同重塑）**：
  1. **解除 G6PD 负反馈抑制（节点 1）**：ROS 清除急速耗竭胞内 NADPH，解除其对 G6PD 的变构抑制，瞬间拉高 G6P $\to$ 6-磷酸葡萄糖酸-$\delta$-内酯的通量。
  2. **GAPDH 与 PKM2 硫醇开关阻断糖酵解（节点 2）**：$\text{H}_2\text{O}_2$ 氧化 [[GAPDH|Glyceraldehyde 3-Phosphate Dehydrogenase]] 的 **Cys-152** 以及 [[PKM2|Pyruvate Kinase M2]] 的 **Cys-358**，使二者催化失活，导致上游糖酵解中间产物堆积并向 PPP 溢流。此外，在急性肾损伤模型中，内皮细胞 NOS3 激活可积累 S-亚硝基辅酶 A（SNO-CoA），对 PKM2 的 **Cys-423** 和 **Cys-424** 进行 S-亚硝基化修饰，同样抑制其激酶活性并分流葡萄糖至 PPP 再生 NADPH。
  3. **ATM 二硫键激活磷酸化 G6PD（节点 3）**：ROS 诱导 [[ATM|Ataxia Telangiectasia Mutated]] 激酶在 **Cys-2991** 位点形成分子间二硫键而激活，磷酸化并进一步增强 G6PD（原文文本提及在应激条件下 ATM 磷酸化促进 PPP 通量，图 1B 标注 ATM 磷酸化激活 G6PD）。
  4. **ETC 复合物 Fe-S 簇亚基氧化降耗氧（节点 4）**：线粒体 ETC 复合物 I、III、IV 中至少 **6 个含 Fe-S 簇蛋白亚基**的半胱氨酸被氧化，直接降低耗氧率与 OXPHOS，从源头切断线粒体 ROS 继续泄漏。
  5. **PTEN 氧化失活激活生存信号（节点 5）**：ROS 氧化脂质磷酸酶 [[PTEN|Phosphatase and Tensin Homolog]] 活性中心 **Cys-124**，解除其对 PI3K 信号的抑制，激活 PKB/Akt 通路并上调抗氧化基因表达，提高细胞存活率。

---

## 二、半胱氨酸硫醇可逆氧化开关、PRDX 闸门与 ROS 信号转导

### 2.1 半胱氨酸硫醇的多态氧化还原化学（原文 Box 6 & Figure 3）

并非所有半胱氨酸都能充当“氧化还原开关”（Redox Switch）。决定其反应活性的核心物理化学参数是**巯基表观解离常数（$\text{p}K_a$）**：普通半胱氨酸巯基的 $\text{p}K_a \approx 8.3$（`[背景补充]`），在生理 pH 下呈质子化（$-\text{SH}$）而相对惰性；但在氧化还原敏感蛋白（如 PTPs、PTEN、PRDX、KEAP1）中，**邻近碱性氨基酸残基**的静电微环境显著降低目标半胱氨酸的 $\text{p}K_a$，使其在生理 pH 下以强亲核性的**硫醇盐阴离子（$-\text{S}^-$）**形式存在，对 $\text{H}_2\text{O}_2$ 高度敏感。

随着 $\text{H}_2\text{O}_2$ 浓度和暴露时间的递增，蛋白活性中心半胱氨酸经历**阶梯式氧化与可逆/不可逆分叉**：
- **次磺酸（Sulfenic acid, $-\text{SOH}$）**：初级可逆氧化产物，可由 [[TXN1|Thioredoxin 1]] / [[TXNRD1|Thioredoxin Reductase 1]] / NADPH 系统直接还原恢复活性。
- **分子内/分子间二硫键（$-\text{S}-\text{S}-$）与 S-谷胱甘肽化（$-\text{SSG}$）**：$-\text{SOH}$ 可与邻近巯基缩合形成二硫键，或在 **[[GST P1-1|GST Pi 1-1]]**（其底物通道表面半胱氨酸作为 $\text{GS}^-$ 供体）催化下与 GSH 结合形成 S-谷胱甘肽化修饰（$-\text{SSG}$）。S-谷胱甘肽化不仅构成与“激酶/磷酸酶循环”平行的信号调节循环，还能像**保护帽**一样防止半胱氨酸被进一步过度氧化。去谷胱甘肽化由 **[[GST O1-1|GST Omega 1-1]]**（催化半胱氨酸深埋底物通道内充当 $\text{GS}^-$ 受体）、[[谷氧还蛋白|Glutaredoxin (GRX)]] 或 [[亚磺还原酶1|Sulfiredoxin 1 (SRXN1)]] 催化完成。
- **亚磺酸（Sulfinic acid, $-\text{SO}_2\text{H}$）**：高浓度 $\text{H}_2\text{O}_2$ 下的深度氧化态，部分底物（如典型 2-Cys PRDX）可由 **SRXN1**（消耗 ATP，原文 Box 6 及 Figure 3 指出 SRXN1/GSH 系统参与还原）逆转回 $-\text{SOH}$。
- **磺酸（Sulfonic acid, $-\text{SO}_3\text{H}$）**：==本质上不可逆==的终末过度氧化态，无法被任何还原酶修复，只能通过蛋白降解途径清除。

![hayes2020_fig3](../attachments/Zotero/hayes2020Oxidative/hayes2020_fig3.webp)

**Figure 3 核心信号转导机制解析**：
在胰岛素与生长因子信号转导中，配体结合受体酪氨酸激酶（RTK）后迅速激活邻近的 **NOX** 酶系产生局部 $\text{O}_2^{\bullet-}$ 并歧化为 $\text{H}_2\text{O}_2$。$\text{H}_2\text{O}_2$ 可逆氧化蛋白酪氨酸磷酸酶（**PTP1B、PTPN2、PTPN11**）及脂质磷酸酶（**PTEN**）活性中心的低 $\text{p}K_a$ 半胱氨酸（$-\text{S}^- \to -\text{SOH} / -\text{SO}_2\text{H} / -\text{SSG} / -\text{S}-\text{S}-$），使其催化失活。磷酸酶“刹车”松开后，下游 **MAPK-ERK**、**PI3K-PKB/Akt** 与 **PKD-NF-$\kappa$B** 级联信号被去抑制而持续放大，驱动细胞增殖与存活。待应激消退，TXN1/TXNRD1、SRXN1 与 GRX/GSTO1-1 将磷酸酶还原回活性态，终止信号。

> [!info] 其他关键 ROS 敏感信号节点
> - **PRDX 过氧化物酶“闸门假说”（Floodgate Hypothesis，原文 Box 7）**：典型 2-Cys [[PRDX1-5|PRDX1–5]] 拥有极高亲和力的 $\text{H}_2\text{O}_2$ 结合口袋与低 $\text{p}K_a$ 过氧化半胱氨酸（$C_P$）。低浓度 $\text{H}_2\text{O}_2$ 下，$C_P$ 被氧化为 $-\text{SOH}$ 并与二聚体另一亚基的解析半胱氨酸（$C_R$）形成分子间二硫键，迅速清除 $\text{H}_2\text{O}_2$ 阻断背景噪声；但当生长因子受体附近局部 $\text{H}_2\text{O}_2$ 飙升（或 PRDX 被激酶磷酸化失活）时，$C_P$ 过度氧化为 $-\text{SO}_2\text{H}$ 导致 PRDX 暂时失活——如同“闸门打开”，允许 $\text{H}_2\text{O}_2$ 局部扩散并氧化邻近的 PTP/PTEN 完成信号传递。
> - **MAPK/ASK1 与 HIF-1$\alpha$/PHD2**：`[背景补充]` 在经典氧化应激 MAPK 调控中，还原态 TXN1 结合并抑制凋亡信号调节激酶 1（ASK1），ROS 氧化 TXN1 促使 ASK1 解离并激活下游 JNK/p38 通路。在缺氧与氧化应激交叉点上，ROS 直接氧化脯氨酰羟化酶 2（**PHD2**）的 **Cys-326**，抑制其对 [[HIF-1α|Hypoxia-Inducible Factor 1α]] 的羟化降解，稳定 HIF-1$\alpha$ 并驱动代谢从线粒体氧化转向糖酵解。
> - **TRP 阳离子通道与 $\text{Ca}^{2+}$ 信号偶联**：ROS/RNS 及 4-HNE、15d-PGJ2 通过修饰人 **TRPA1** 的 **Cys-414、Cys-421、Cys-621、Cys-641、Cys-665**（冷冻电镜证实 Cys-621/641/665 反应活性最高）开放 $\text{Ca}^{2+}$ 内流。乳腺癌细胞利用 TRPA1-$\text{Ca}^{2+}$ 轴激活 ERK 与 PI3K-Akt 并上调抗凋亡蛋白 **MCL-1**，赋予氧化应激耐受与化疗耐药；且 **NRF2 直接转录激活 TRPA1**，将氧化还原稳态与钙信号紧密锁死。

### 2.2 越过毒性阈值：ROS 驱动的凋亡与铁死亡

当胞内 ROS 突破抗氧化补偿上限时，细胞将启动受控细胞死亡（RCD）：
1. **细胞凋亡（Apoptosis）**：ROS 同时触发线粒体内源性途径、死亡受体外源性途径与内质网应激途径，核心汇聚于线粒体内膜通透性转换孔（mPTP）开放、膜电位崩溃、细胞色素 c 释放及 Caspase-3/-6/-7 级联激活。高 ROS 激活的 **TP53** 一方面诱导 **PIG3**（醌氧化还原酶，通过醌氧化还原循环产 ROS）、**PIG6**（线粒体脯氨酸脱氢酶）、**BAX、PUMA、p66Shc** 放大线粒体 ROS，另一方面反过来转录抑制 **SOD2** 及多个 **NRF2** 靶基因，形成正反馈死亡锁定。
2. **[[铁死亡|Ferroptosis]]**：一种铁依赖性、以膜磷脂 PUFA 过度过氧化为特征的非凋亡死亡形式。游离 $\text{Fe}^{2+}/\text{Fe}^{3+}$ 循环经芬顿反应及脂氧合酶催化脂质过氧化，破坏细胞膜完整性与曲率。肿瘤细胞依赖两条平行防线对抗铁死亡：
   - **xCT (SLC7A11) – GSH – GPX4 轴**：Erastin 抑制胱氨酸/谷氨酸逆向转运体 xCT（及 VDAC2/3）耗竭 GSH，RSL-3 直接抑制 [[GPX4|Glutathione Peroxidase 4]]，二者在携带癌基因 RAS 的肿瘤细胞中强效诱导铁死亡。抑癌蛋白 **p14$^{\text{ARF}}$** 被 ROS 激活后，既激活 TP53 又抑制 NRF2，下调 `SLC7A11` 从而敏化铁死亡。
   - **FSP1 – $\text{CoQH}_2$ – NADPH 轴**：铁死亡抑制蛋白 1（[[FSP1|Ferroptosis Suppressor Protein 1]]）利用 NADPH 将泛醌（$\text{CoQ}$）还原为泛醇（$\text{CoQH}_2$），后者直接在膜上捕获脂质过氧自由基，独立于 GPX4 阻断铁死亡。

---

## 三、四大抗氧化防御系统、间接防御与亚细胞 NADPH 再生枢纽

### 3.1 四大核心抗氧化酶与硫醇系统（原文 Box 2 & Box 4）

细胞内除了非催化小分子清除剂（内源性胆红素、$\alpha$-硫辛酸、褪黑素、黑色素、GSH、尿酸；外源性维生素 E/C、$\beta$-胡萝卜素、植物多酚）外，依赖四大催化/硫醇系统与多层间接防御维持稳态：

| 防御系统 | 核心亚型与亚细胞定位 | 催化机制与辅助因子 | 基因敲除致癌表型与肿瘤生物学意义 |
| :--- | :--- | :--- | :--- |
| **1. SOD 系统** | **SOD1**（胞质 CuZnSOD）<br>**SOD2**（线粒体 MnSOD）<br>**SOD3**（胞外 EC-SOD） | 催化 $\text{O}_2^{\bullet-}$ 歧化为 $\text{H}_2\text{O}_2$ 与 $\text{O}_2$；调控 RTK/GPCR 邻近的 NOX 信号 | `Sod1-/-` 纯合与 `Sod2+/-` 杂合小鼠均发生严重氧化损伤并**自发成瘤**；`Sod2-/-` 围产期致死。⭐ **SOD2 Lys-68 乙酰化**（GCN5L1 催化）使其反转为**促氧化酶**，激活 HIF-2$\alpha$ 诱导 Oct4/Nanog 干性表型；**SIRT3** 去乙酰化则恢复其抗氧化活性 |
| **2. CAT 系统** | **CAT**（过氧化物酶体为主） | 高效分解 $\text{H}_2\text{O}_2 \to \text{H}_2\text{O} + \text{O}_2$；结合 **NADPH** 防止被 $\text{H}_2\text{O}_2$ 灭活 | `Cat-/-` 小鼠仅表现对氧化剂与过氧化物酶体功能的差异敏感性，**并不增加自发肿瘤风险** |
| **3. GSH / GPX / GSR1 系统** | **GCL**（GCLC+GCLM，限速酶）、**GSS**；**GPX1–4**（含硒）；**GSR1**；**GRX1/2**；**xCT (SLC7A11)** | GPX 消耗 2 分子 GSH 还原 $\text{H}_2\text{O}_2$ 或脂质过氧化物生成 GSSG；GSR1 消耗 NADPH 再生 GSH；GGT 补救回收，CHAC1/2 降解 GSH | `Gclc`/`Gss` 敲除胚胎致死；`Gclm-/-` 小鼠组织 GSH 降至野生型 **~15%**，成纤维细胞 DNA 损伤升高并激活 TP53/p21 但不自发成瘤；`Gpx1/2` 双敲小鼠断奶后患回结肠炎，6 月龄在肠道共生菌依赖下长出回结肠肿瘤 |
| **4. TXN / TXNRD / PRDX 系统** | **TXN1 / TXNRD1**（胞质/核）<br>**TXN2 / TXNRD2**（线粒体）<br>**PRDX1–5**（2-Cys）、**PRDX6**（1-Cys） | PRDX 清除 **>90%** 胞内过氧化物；TXN1/2 通过 **Cys-Gly-Pro-Cys** 活性基序还原 PRDX1–5 及转录因子，自身形成二硫键 $\text{TXN-S}_2$，由含硒酶 TXNRD1/2 消耗 NADPH 再生（1-Cys PRDX6 改用 GSH+GST P1-1 还原） | `Prdx1-/-` 与 `Prdx1+/-` 小鼠氧化 DNA 损伤增加，老龄期肝癌、肉瘤、肺腺癌、乳腺癌自发率显著升高；`Prdx2/4/6` 敲除不自发成瘤。⭐ **GSH 与 TXN 系统存在交叉冗余**（GRX/GSH 可还原氧化态 TXN1，TXN 系统亦可还原 GSSG），导致单药抑制易耐药、**联合阻断呈合成致死** |

> [!info] 核心氧化还原化学计量方程（LaTeX）
> 1. **超氧化物歧化与过氧化氢酶清除**：
> $$2\text{O}_2^{\bullet-} + 2\text{H}^+ \xrightarrow{\text{SOD1/2/3}} \text{H}_2\text{O}_2 + \text{O}_2, \qquad 2\text{H}_2\text{O}_2 \xrightarrow{\text{CAT (NADPH-bound)}} 2\text{H}_2\text{O} + \text{O}_2$$
> 2. **谷胱甘肽过氧化物酶 / 还原酶循环（GSH-GPX-GSR1）**：
> $$\text{H}_2\text{O}_2 \text{ (or LOOH)} + 2\text{GSH} \xrightarrow{\text{GPX1–4}} 2\text{H}_2\text{O} \text{ (or LOH + H}_2\text{O)} + \text{GSSG}$$
> $$\text{GSSG} + \text{NADPH} + \text{H}^+ \xrightarrow{\text{GSR1}} 2\text{GSH} + \text{NADP}^+$$
> 3. **过氧化物氧还蛋白 / 硫氧还蛋白循环（PRDX-TXN-TXNRD）**：
> $$\text{H}_2\text{O}_2 + \text{PRDX-(SH)}_2 \longrightarrow 2\text{H}_2\text{O} + \text{PRDX-S}_2$$
> $$\text{PRDX-S}_2 + \text{TXN-(SH)}_2 \longrightarrow \text{PRDX-(SH)}_2 + \text{TXN-S}_2$$
> $$\text{TXN-S}_2 + \text{NADPH} + \text{H}^+ \xrightarrow{\text{TXNRD1/2}} \text{TXN-(SH)}_2 + \text{NADP}^+$$

**间接抗氧化防御体系（原文 Box 3）**：
- **血红素与铁稳态蛋白**：血红素加氧酶（**HO-1/2**，编码基因 `HMOX1/2`）降解游离血红素防止其产自由基并生成胆红素；铁蛋白（**FTH1/FTL1**）、膜铁转运蛋白（**FPN1/SLC40A1**）、金属硫蛋白（Metallothionein）和铜蓝蛋白（Ceruloplasmin）螯合或外排游离过渡金属，从源头阻断芬顿反应与铁死亡。
- **I/II 相药物代谢酶**：ALDH、AKR、CBR、NQO1/2（防止醌/氢醌氧化还原循环产 ROS）、GST 与 UGT 家族，负责解毒亲电外源物及 4-HNE 等脂质过氧化产物，避免 GSH 耗竭。
- **线粒体去乙酰化酶 SIRT3 与 Sestrins（SESN1–3）**：SIRT3 依赖 $\text{NAD}^+$ 去乙酰化激活 **SOD2** 与 **IDH2**（同步强化线粒体 $\text{O}_2^{\bullet-}$ 清除与 NADPH 生成）；SESN1–3 通过激活 NRF2 与抑制 mTORC1 发挥间接抗氧化作用。

---

### 3.2 亚细胞区室化的 NADPH 再生枢纽（原文 Box 5）

GSH 与 TXN 两大硫醇防御网的最终电子供体均为 **[[NADPH]]**，且 NADPH 还直接结合稳定 CAT。由于 NADPH 无法自由穿过线粒体内膜，肿瘤细胞在**细胞质**与**线粒体**两套区室中分别布设了高度冗余的 NADPH 再生引擎：

1. **磷酸戊糖途径氧化支路（胞质主力）**：**G6PD** 与 **6PGD**（编码基因 `PGD`）在生成核糖-5-磷酸的同时产出 2 分子 NADPH。值得注意的是，**苹果酸酶 ME1 可直接物理结合并变构激活 G6PD 与 6PGD**，实现不同 NADPH 产线间的协同放大。
2. **苹果酸酶家族（ME1/2/3）**：催化苹果酸氧化脱羧生成丙酮酸与 NADPH（ME1 位于胞质，ME2/3 位于线粒体）。
3. **丝氨酸驱动的一碳叶酸代谢（胞质 + 线粒体双引擎）**：线粒体 **SHMT2** 将丝氨酸甲基转移至四氢叶酸（THF）生成 5,10-亚甲基-THF，随后经 **MTHFD2**（MYC 转化肿瘤缺氧时借 SHMT2-MTHFD2 轴强力产 NADPH）转化为 10-甲酰-THF，最后由 **ALDH1L2** 脱羧释放 $\text{CO}_2$ 并生成线粒体 NADPH；胞质侧则由 **MTHFD1** 驱动可逆反应维持胞质一碳与 NADPH 平衡。
4. **异柠檬酸脱氢酶（IDH1 胞质 / IDH2 线粒体）与烟酰胺核苷酸转氢酶（NNT）**：野生型 IDH1/2 催化异柠檬酸可逆氧化脱羧生成 $\alpha$-酮戊二酸（$\alpha$-KG）与 NADPH；线粒体内膜 **NNT** 则利用呼吸链质子梯度将 NADH 的还原当量转移给 $\text{NADP}^+$ 生成 NADPH（缺氧下 IDH2 反向还原羧化消耗的 NADPH 正是由 $\alpha$-KG 氧化产 NADH 再经 NNT 补偿）。谷氨酸脱氢酶（GDH1/2）虽可用 $\text{NADP}^+$，但对氧化还原稳态贡献极小。
5. **新功能突变 IDH1/2 的代谢脆弱性**：实体瘤与血液肿瘤早期出现的杂合驱动突变 `IDH1/2` 丧失正向氧化脱羧活性，反而消耗 NADPH 将 $\alpha$-KG 还原为致癌代谢物 **2-羟基戊二酸（2-HG）**。2-HG 不仅竞争性抑制组蛋白去甲基化酶与 DNA 羟化酶扰乱表观遗传，还抑制支链氨基酸转氨酶 **BCAT1/2**，导致细胞内**谷氨酸与 GSH 储备大幅萎缩**，从而使 `IDH1` 突变肿瘤对谷氨酰胺酶（GLS1/2）抑制剂高度敏感。

![hayes2020_illust2_antioxidant_systems_and_nadph_hub](../attachments/Zotero/hayes2020Oxidative/hayes2020_illust2_antioxidant_systems_and_nadph_hub.webp)

> [!tip] 原理插图导读：四大抗氧化防御系统与亚细胞 NADPH 再生枢纽
> 本图以中央 **NADPH/NADP⁺ 还原力核心** 为枢纽，将原文 Box 2–Box 5 的生化反应网全景展开：上半部呈现 SOD/CAT 首道防线、GSH/GPX/GSR1 与 TXN/PRDX/TXNRD 两大硫醇循环，并用红色虚线标明 **GSH 与 TXN 的功能冗余与合成致死靶点（BSO + 金诺芬）**；下半部按**细胞质 vs 线粒体**严格分区，标明 PPP、ME1、IDH1/2 还原性穿梭、SHMT2-MTHFD2-ALDH1L2 一碳叶酸途径、NNT 与 SIRT3 去乙酰化调控的亚细胞拓扑关系。

```mermaid
flowchart TB
    subgraph CYT["细胞质 NADPH 再生与硫醇防御"]
        PPP["PPP 氧化支路 (G6PD / 6PGD)"] --> NADP_C["胞质 NADPH 池"]
        ME1["苹果酸酶 ME1 (物理激活 G6PD/6PGD)"] --> NADP_C
        MTHFD1["一碳代谢 MTHFD1"] --> NADP_C
        NADP_C -->|"GSR1"| GSH_C["2 GSH ⇌ GSSG (GPX1-4 / GRX)"]
        NADP_C -->|"TXNRD1"| TXN_C["TXN1-(SH)2 ⇌ TXN1-S2 (PRDX1-5)"]
        NADP_C -->|"保护防失活"| CAT["CAT (过氧化物酶体 H2O2 清除)"]
        GSH_C <-.->|"功能冗余 / 联合阻断合成致死"| TXN_C
    end

    subgraph MITO["线粒体 NADPH 再生与硫醇防御"]
        IDH_S["IDH1-柠檬酸-IDH2 还原性穿梭"] --> NADP_M["线粒体 NADPH 池"]
        ONE_C["SHMT2 → MTHFD2 → ALDH1L2"] --> NADP_M
        NNT["转氢酶 NNT (质子梯度 NADH→NADPH)"] --> NADP_M
        SIRT3["SIRT3 去乙酰化"] -->|"激活"| IDH_S
        SIRT3 -->|"激活"| SOD2["SOD2 (O2•- → H2O2)"]
        NADP_M -->|"GSR1 / TXNRD2"| MITO_DEF["线粒体 GSH-GPX & TXN2-PRDX3/5"]
    end

    NADP_C -.->|"IDH1 还原羧化转运还原当量"| IDH_S
```

---

## 四、抗氧化转录因子“闸门”网络与 NRF2-KEAP1-CUL3 调控

面对慢性氧化应激（数小时至数周），细胞启动由 **9 大转录因子/共激活因子**组成的基因表达重编程网络（NRF2、BACH1、AP-1、FOXO、PGC-1$\alpha$、HIF-1$\alpha$、HSF1、NF-$\kappa$B、TP53）。

### 4.1 NRF2-KEAP1-CUL3 降解逃逸与分层“闸门/变阻器”模型（原文 Figure 2）

**[[NRF2]]** 与小 MAF 蛋白（sMAF）形成异二聚体结合抗氧化反应元件（ARE），是细胞氧化还原稳态的**总控开关**。其蛋白丰度受双重泛素化降解刹车控制：
- **经典 KEAP1-CUL3 降解轴**：稳态下，E3 泛素连接酶底物接头 **[[KEAP1|Kelch-Like ECH-Associated Protein 1]]** 的 Kelch 重复结构域结合 NRF2 的 **Neh2 结构域**，介导 $\text{CRL}^{\text{KEAP1}}$ 对 NRF2 的持续泛素化与蛋白酶体降解。ROS 或软亲电体修饰 KEAP1 敏感半胱氨酸后，NRF2 逃逸降解并入核。在肿瘤演化中，高达 **~70%** 的大鼠 Solt-Farber 早期肝癌前结节与 **~60%** 的早期/晚期肝细胞癌存在 `NFE2L2` 热点获得性突变（破坏 Neh2 与 KEAP1 结合）；在 29 种人类癌症中，**膀胱癌、子宫内膜癌、食管癌、头颈癌、肝癌、肺癌**均存在 `NFE2L2`（癌基因）与 `KEAP1`（抑癌基因）的显著正向突变选择。
- **PI3K-Akt – GSK-3$\beta$ – $\beta$-TrCP 第二降解轴**：仅靠失活 KEAP1（如 `Keap1^{FA/-}` 低表达小鼠）或删除 NRF2 Neh2 结构域（MMTV-Her2 模型），**并不足以自发诱发肿瘤**，且无法最大化诱导 `G6pd`、`Pgd`、`Me1` 等 NADPH 合成基因。唯有同时激活 **PI3K-PKB/Akt 通路抑制 GSK-3**，阻断 NRF2 **Neh6 结构域**磷酸化降解子（Phosphodegron）被 $\beta$-TrCP 识别降解，才能全面释放 NRF2 的合成代谢与促瘤潜能。因此，**NRF2 持续激活本身并非肿瘤起始因子，而是慢性氧化应激筛选下的必然存活事件**。

![hayes2020_fig2](../attachments/Zotero/hayes2020Oxidative/hayes2020_fig2.webp)

**Figure 2“诱导型闸门（Floodgate）”分层响应模型逐 Panel 精讲**：
- **Panel A（基础稳态）**：组成型表达的基础抗氧化防御足以维持低 $[\text{H}_2\text{O}_2]$，包括 NRF2 在内的全部 8 类正向转录因子均处于低活性状态。
- **Panel B（中度氧化应激——第一道闸门）**：低至中度 ROS 率先触发 **NRF2** 激活，诱导解毒酶、GSH/TXN 系统及 NADPH 生成酶筑起“第一道防洪闸门”，将其他高阈值转录因子隔绝在激活线以下。此外，NRF2 还通过正调控 **ATF4** 激活丝氨酸从头合成途径（`PHGDH`、`PSAT1`、`PSPH`、`SHMT2`）供给 GSH 与核苷酸原料，并抑制 `NOX4` 及促炎因子 `IL-1β`/`IL-6`（诱导 `PPARγ`）降低炎症 ROS。但注意：**NRF2 并不调控 `SOD1` 或 `SOD2`**，故不直接淬灭 $\text{O}_2^{\bullet-}$ 信号。
- **Panel C（重度/持续氧化应激——闸门溃决与分级接管）**：当 ROS 负荷超过 NRF2 靶基因的饱和上限，或持续高 ROS 促使 NRF2 诱导转录抑制因子 **[[KLF9|Krüppel-Like Factor 9]]**（下调 `TXNRD2` 与 `PRDX6` 并反向关闭 NRF2 防御）时，溢出的 ROS 按分层阈值（Rheostat 模型）相继激活第二层级（**AP-1、NF-$\kappa$B、FOXO、PGC-1$\alpha$、HIF-1$\alpha$、HSF1**）与最终层级（**TP53**），触发代谢重编程、损伤修复直至衰老、凋亡或铁死亡。
- **转录因子间的拮抗串扰**：当应激达到促炎或 DNA 损伤级别时，**NF-$\kappa$B p65/RelA** 通过抢夺共激活因子 CBP 并招募 HDAC3 主动拮抗 NRF2；激活的 **TP53** 同样抑制 NRF2 靶基因表达，刻意推高胞内 ROS 以确保凋亡彻底执行。

![hayes2020_illust3_nrf2_floodgate_and_tf_network](../attachments/Zotero/hayes2020Oxidative/hayes2020_illust3_nrf2_floodgate_and_tf_network.webp)

> [!tip] 原理插图导读：NRF2-KEAP1-CUL3 降解逃逸与分层“闸门”网络
> 本图将原文正文的分子机制与 Figure 2 的概念模型深度耦合：**左侧（A）**拆解了 NRF2 受 KEAP1-CUL3-RBX1（Neh2 DLG/ETGE 基序）与 GSK-3$\beta$/$\beta$-TrCP（Neh6 磷酸化降解子）双重控制的分子细节，直观呈现 ROS 修饰、体细胞热点突变及 PI3K-AKT 信号协同稳定 NRF2 的路径；**右侧（B）**以 $[\text{H}_2\text{O}_2]$ 阶梯轴呈现第一道闸门（NRF2 与 KLF9 负反馈闭合）、第二层级多因子协同（AP-1/NF-$\kappa$B/HIF-1$\alpha$/FOXO/PGC-1$\alpha$/HSF1）与最终层级 TP53 生死抉择的逻辑链条。

### 4.2 九大氧化还原转录因子靶基因全景对比（基于原文 Table 1）

| 转录因子 | ROS 直接清除酶 | 辅助抗氧化 / 铁血红素代谢 | GSH 合成与还原 | TXN / 亚磺酸还原 | NADPH 再生与代谢 | 肿瘤演进中的双面性角色 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **NRF2** | `CAT`, `PRDX1`, `PRDX6`, `GPX2`（**不含 SOD1/2**） | `FTH1`, `FTL1`, `HMOX1`, `SLC40A1`; `AKR1B10/C1/C3`, `ALDH3A1`, `CBR1`, `EPHX1`, `GSTs`, `NQO1/2`, `PTGR1`, `UGT1A6` | `GCLC`, `GCLM`, `GSR1`, `SLC6A9`, `SLC7A11` | `TXN1`, `TXNRD1`, `SRXN1` | `G6PD`, `IDH1`, `ME1`, `PGD` | 化学预防阶段抑癌；肿瘤起始后及转移/休眠复发期核心促存活癌基因（维持上皮及混合 E/M 态） |
| **BACH1**（抑制为主） | — | **抑制** `FTH1`, `FTL1`, `HMOX1`（最强）, `SLC40A1`, `AKR1C3` | **抑制** `GCLC`, `GCLM`, `SLC7A11` | **抑制** `TXNRD1` | **正向激活** `HK2`, `GAPDH`, `PDK`；抑制线粒体 ETC 基因 | 血红素与促氧化剂诱导其降解；稳定后激活 `MMP1`/`CXCR4` 与糖酵解，是⭐**转移主控因子** |
| **AP-1** | `CAT`, `SOD1` | `FTH1`, `HMOX1`, `GSTP1`, `NQO1` | `GCLC`, `GCLM` | `SRXN1` | — | 亚基组合决定促增殖转化或抑癌，高度情境依赖 |
| **FOXO** | `CAT`, `PRDX3`, `PRDX5`, `SOD2` | `SESN3`；金属硫蛋白、铜蓝蛋白 | — | `TXN2` | — | 调控细胞周期阻滞（`GADD45`）与凋亡；诱导 `MMP-9`/`MMP-13` 辅助 EMT |
| **PGC-1$\alpha$** | `CAT`, `PRDX3`, `PRDX5`, `GPX1`, `SOD1`, `SOD2` | `SIRT3`；激活 UCP1/2 降线粒体 ROS | — | `TXN2`, `TXNRD2` | 促进线粒体生物合成与 OXPHOS | 增强肿瘤代谢灵活性与存活，同时通过抑制 EMT 发挥抗转移作用 |
| **HIF-1$\alpha$** | — | — | `GCLM`, `GLS1`, `SLC7A11` | — | 诱导 `LDHA`, `PDK1`（抑 PDH 降 mtROS）, `GLUT1`, `HK2`, `MCT4` | 缺氧适应与血管生成（`VEGF`），驱动糖酵解分流与 EMT |
| **HSF1** | `PRDX4` | `FTH1`, `HMOX1` | `GCLM`, `GLS1` | — | — | 经 **Cys-35/Cys-105** 感知 ROS；缓解蛋白折叠/ER 应激，支持 EMT（调控 `SNAIL`/`SLUG`）与 BSO 耐药 |
| **NF-$\kappa$B** | `CAT`, `GPX1`, `SOD1`, `SOD2` | `FTL1`, `HMOX1`, `AKR1C1`, `GSTP1`, `NQO1` | `GCLC`, `GCLM` | `TXN1`, `TXN2` | `G6PD`；同时诱导促氧化基因 `NOX2`, `NOS2`, `COX2`, `CYP2E1`, `ALOX5/12` | 持续激活促生存、增殖、血管生成、糖酵解及免疫抑制 TME，并拮抗 NRF2 |
| **TP53** | `CAT`, `GPX1`, `SOD2` | `SESN1`, `SESN2`; `AKR1B10`, `ALDH3B1`, `ALDH4` | `GLS2` | `TXN2` | `TIGAR`（果糖-2,6-二磷酸酶，抑糖酵解增 PPP 产 NADPH） | 轻度 ROS 抗氧化保护；重度 ROS 诱导 `PIG3`/`PIG6`/`p67phox`/`BAX`/`PUMA` 促凋亡并抑制 NRF2 |

```mermaid
flowchart LR
    ROS_L["低-中度 ROS / 软亲电体"] -->|"修饰 KEAP1 Cys"| ESC["NRF2 逃逸 KEAP1-CUL3 降解"]
    MUT["NFE2L2 / KEAP1 体细胞突变"] --> ESC
    PI3K["PI3K-AKT 信号"] -->|"抑 GSK-3β, 阻断 Neh6/β-TrCP"| ESC
    ESC -->|"第一道闸门"| NRF2_ON["NRF2-sMAF 激活 ARE 靶基因 (GSH/TXN/PPP)"]
    NRF2_ON -->|"持续极高 ROS"| KLF9["诱导 KLF9 (下调 TXNRD2/PRDX6 并关闭 NRF2)"]
    KLF9 --> BREACH["闸门饱和 / 溃决"]
    BREACH --> TIER2["第二层级: AP-1 / NF-κB / HIF-1α / FOXO / PGC-1α / HSF1"]
    BREACH --> TIER3["最终层级: TP53 (拮抗 NRF2, 诱导 PIG3/BAX/PUMA)"]
    TIER3 --> DEATH["衰老 / 凋亡 / 铁死亡"]
```

---

## 五、肿瘤演进四阶段的 ROS“双刃剑”阈值模型与亚细胞代谢重塑

肿瘤从癌前病变到远处定植与复发，每一阶段面临截然不同的氧化压力源，其生存策略呈现出从**胞质抗氧化（起始期）**向**线粒体 NADPH 强化（进展与转移期）**演变的鲜明轨迹（原文 Figure 4）。

![hayes2020_fig4](../attachments/Zotero/hayes2020Oxidative/hayes2020_fig4.webp)

### 5.1 起始期与促进期：癌基因 ROS 负荷与 GSH/NRF2 存活筛选（原文 Figure 5A）

1. **肿瘤 ROS 升高的四大源头与癌基因驱动**：与正常细胞相比，肿瘤细胞普遍维持高 ROS，源于：(1) 线粒体 ETC 组装异常、缺氧或失巢引起的 $\text{O}_2^{\bullet-}$；(2) 过度增殖与中心体扩增激活 NOX 产生的 $\text{O}_2^{\bullet-}$；(3) 5-脂氧合酶（细胞迁移）与 ER 蛋白折叠产生的 $\text{H}_2\text{O}_2$；(4) 浸润免疫细胞分泌的 TNF-$\alpha$ 与外源 ROS。典型癌基因驱动轴包括：**RAS**（扰乱线粒体膜电位、激活 NOX2/NOX4）、**RAC1**（激活 NOX1）、**STAT3**（改变线粒体代谢、激活 NOX4）、**BCL-2**（调控线粒体功能）及 **MYC**（下调 PGC-1$\alpha$ 抑制线粒体生物合成）；同时 `TP53` 失活会丢失 `SOD2`、`GPX1`、`SESN1/2` 表达。
2. **大鼠 Solt-Farber 肝癌模型的时间轴证据**：DEN 起始 4 周后的早期癌前病灶即显著诱导 `GCLC` 与 `GSTP1`；10–20 周持续性结节强力上调全套 NRF2 靶基因（`AKR7A1`、`GCLC/M`、`GGT`、`GPX2`、`GSR`、`GSS`、`NQO1`、`TXNRD1`、`UGT1A6`），并同步上调 `GLUT1`、`HK2`、`MCT4`、`G6PD`、`TIGAR` 强化糖酵解与 PPP，同时诱导线粒体伴侣 **TRAP1** 结合 ETC 复合物 II/IV 抑制琥珀酸脱氢酶（SDH）与 OXPHOS。`Nrf2` 敲除大鼠或小鼠在 DEN 模型中完全不形成癌前结节或肝癌，K-RAS$^{\text{G12D}}$ 胰腺癌与氨基甲酸乙酯肺癌发生率亦显著下降。
3. **NRF2 非依赖的早期适应路径**：并非所有癌种均依赖 NRF2（如苯并[a]芘胃癌、DMBA/TPA 或 UV 皮肤癌中 `Nrf2` 敲除不减少成瘤）。替代方案包括：
   - **HIF-1$\alpha$ / NF-$\kappa$B / TP53 协同重塑**：分别诱导 `GLUT1`/`HK2`/`MCT4` 与 `TIGAR`（敲除 `Tigar` 损害 NADPH 生成，显著减少 K-RAS$^{\text{G12D}}$ 胰腺癌前 PanIN 病变）。
   - **癌基因酪氨酸激酶磷酸化 PKM2**：促使 PKM2 从高活性四聚体解离为低活性**二聚体**，阻滞糖酵解末端——既迫使 G6P 溢流进 PPP 产 NADPH，又使甘油醛-3-磷酸分流进入**丝氨酸合成与转硫途径**提供甘氨酸与半胱氨酸；辅以癌基因 RAS 上调 **SLC7A11**、ASCT2（`SLC1A5`）/SNAT2（`SLC38A2`）与 **GLS1** 提供谷氨酸，全线保障 GSH 从头合成。
4. **MMTV-PyMT 乳腺癌模型的阶段转换与合成致死**：断奶后立即给予 GCL 抑制剂 **[[BSO|Buthionine-(S,R)-Sulfoximine]]** 显著推迟肿瘤发生，证明**起始期高度依赖 GSH 单一防线**；然而肿瘤一旦成型，单用 BSO 完全失效——因恶性转化上调了 **CD44**（稳定 xCT 促胱氨酸摄取）与 **TXNRD1** 形成代偿。此时将 **BSO + 柳氮磺吡啶（xCT 抑制剂）** 或 **BSO + 金诺芬（Auranofin，TXNRD1 抑制剂）** 联用，即产生剧烈的 ROS 依赖性合成致死。

![hayes2020_fig5](../attachments/Zotero/hayes2020Oxidative/hayes2020_fig5.webp)

### 5.2 进展期：肿瘤微环境（TME）氧化还原串扰与 EMT 可塑性（原文 Figure 5B）

**TME 细胞间的 ROS/RNS 互作网络**：
- **癌相关成纤维细胞（CAFs）**：间质 `JunD` 失活引起的慢性氧化应激激活 HIF-1$\alpha$ 与 CXCL12 驱动肌成纤维细胞分化；前列腺癌中 TGF-$\beta$ 通过诱导 **NOX4**、激活 JNK 并下调硒蛋白 **GPX3/TXNRD1** 促成纤维细胞转化（补硒可逆转）。肿瘤细胞释放的 $\text{H}_2\text{O}_2$ 还会诱发 CAFs 代谢重编程（葡萄糖摄取增加、线粒体活性下降、ROS 升高），反向促进邻近肿瘤细胞线粒体氧化代谢（外加 CAT 可完全阻断此效应）。
- **肿瘤相关巨噬细胞（TAMs）与髓系抑制细胞（MDSCs）**：黑色素瘤 TAMs 的线粒体 ROS 激活 MAPK/ERK 分泌 TNF-$\alpha$ 促侵袭；肿瘤液诱导 M1 向免疫抑制性 M2 极化；巨噬细胞 NOX2 产生的 $\text{O}_2^{\bullet-}$ 可刺激 $\text{T}_{\text{reg}}$ 细胞抑制抗肿瘤免疫。浸润的 **MDSCs** 通过精氨酸酶-1 与 NOS2 协同产生 **$\text{ONOO}^-$**，硝化 $\text{CD8}^+$ T 细胞的 **TCR-CD8 复合物**及肿瘤细胞 **MHC 分子**的酪氨酸残基，阻断 pMHC 识别，并硝化失活趋化因子 **CCL2** 阻断 T 细胞向瘤内迁移。
- **T 细胞与中性粒细胞的分化响应**：线粒体 ROS 是 T 细胞激活所必需的，但 TME 过量 ROS 致浸润 $\text{CD8}^+$ T 细胞线粒体功能衰竭（过表达 PGC-1$\alpha$ 促线粒体生成、使用线粒体 ROS 清除剂或过表达 CAT 可恢复抗肿瘤活性，且增强线粒体活性可与 PD-1 阻断协同）。相反，肿瘤相关中性粒细胞（TANs）耐受高氧化环境，并通过 NOX2 释放 $\text{O}_2^{\bullet-}$ 选择性杀伤 GSH 水平极低的促瘤性 **$\text{IL-17}^+ \gamma\delta$ T 细胞**（人类主要为 $\text{V}\delta1^+$ 亚群）。

**Figure 5B（ROS 驱动 EMT 的级联机制与表型可塑性）**：
1. **双重 ROS 放大环路**：TGF-$\beta$（节点 1）经受体磷酸化 SMAD2/3（节点 4）诱导内质网 **NOX4** 表达产 $\text{H}_2\text{O}_2$（节点 5–6）；生长因子信号（节点 2）激活质膜 **NOX1** 产 $\text{O}_2^{\bullet-}$（节点 7），叠加 TAMs 外源 ROS（节点 3）。升高的 ROS 反过来促进潜伏态 TGF-$\beta$ 的加工激活（节点 8），形成正反馈。此外，MMP-3 可诱导选择性剪接体 **Rac1b** 刺激线粒体 ROS，激活 NF-$\kappa$B 上调 SNAIL（可被 NAC 或过表达 SOD2 阻断，但 SOD1/CAT 无效）。
2. **转录因子汇聚激活 EMT-TFs**：ROS 激活的 **TP53**（协同 SMADs，节点 9）、**AP-1**（节点 10）与 **HIF-1$\alpha$**（节点 11）诱导 `SNAIL` 与 `TWIST`；**NF-$\kappa$B**（节点 12）诱导全套 `SNAIL`/`TWIST`/`SLUG`/`ZEB1`/`ZEB2`；**HSF1**（节点 13）亦支持 TGF-$\beta$ 介导的 `SNAIL`/`SLUG` 表达。
3. **E/M 异质性与乳腺癌干细胞（BCSCs）反转**：上皮态 **E-BCSCs** 具有高 ROS、代谢灵活性并高度依赖 **NRF2** 存活；间质态 **M-BCSCs** 反而呈现低 ROS、依赖糖酵解且不依赖 NRF2。使用糖酵解抑制剂 **2-脱氧葡萄糖（2-DG）** 升高 ROS，可通过 AMPK–HIF-1$\alpha$–NRF2 轴诱导 M-BCSCs 发生 **MET** 转化为 E-BCSCs（NAC 可拮抗），随后联用 2-DG + 金诺芬即可清除 E-BCSCs。表型稳定因子（`GRHL2`、`OVOL2`、`ΔNp63α`、`NUMB`）与 NRF2 共同维系最具转移潜能的**混合 E/M 态**。

---

### 5.3 失巢凋亡抵抗与远处转移：线粒体 NADPH 的两大生死穿梭（原文 Figure 6）

当肿瘤细胞脱离细胞外基质（ECM）失去整合素信号时，会遭遇灾难性代谢危机：葡萄糖摄取骤降、PPP 通量塌陷、ATP 耗竭与 ROS 暴涨，触发**[[失巢凋亡|Anoikis]]**。随后进入血液循环，循环肿瘤细胞（CTCs）又面临远高于原发灶的**高氧分压氧化屏障**。肿瘤细胞演化出四大核心代谢适应对策：

1. **癌基因恢复 PPP 与保护脂肪酸氧化（FAO）**：在 3D 腺泡模型中，过表达 **ERBB2** 维持 EGFR/PI3K 信号，恢复葡萄糖摄取并导入 PPP 经 G6PD 生成 NADPH 与 GSH，防止 ROS 抑制脂肪酸氧化（FAO），从而保住 ATP 供应逃逸失巢凋亡。
2. **AMPK 抑制 ACC 节约 NADPH**：基质脱离引发的能量应激激活 **[[AMPK|AMP-Activated Protein Kinase]]**，磷酸化抑制乙酰辅酶 A 羧化酶（**ACC1/ACC2**）。阻断极度消耗 NADPH 的脂肪酸从头合成（FAS），同时促进 FAO，将宝贵的胞质 NADPH 全部让渡给抗氧化防御（敲低 ACC1 即可降低失巢 A549 细胞的 $\text{NADP}^+/\text{NADPH}$ 比值与 $\text{H}_2\text{O}_2$）。
3. **还原性谷氨酰胺穿梭（Figure 6A）与 FASN 耦合**：在 H460 肺癌 3D 球体中，ROS 主要积聚于**线粒体**。细胞启动不依赖缺氧与 HIF-1$\alpha$ 的**跨区室还原当量穿梭**：
   - 谷氨酰胺经 GLS1 与 GDH 生成 $\alpha$-KG；
   - **胞质 IDH1（节点 1）** 消耗 PPP 产出的胞质 NADPH，催化 $\alpha$-KG 发生**还原性羧化**生成异柠檬酸与柠檬酸；
   - 柠檬酸经线粒体柠檬酸转运蛋白 **CTP（SLC25A1）** 泵入线粒体基质；
   - **线粒体 IDH2（节点 2）** 将异柠檬酸重新氧化脱羧为 $\alpha$-KG 并生成**线粒体 NADPH**，维持线粒体 GSH 清除 mtROS。
   - **精妙的 FASN 依赖陷阱**：在 2D 向 3D 克隆形成转化中，抑制脂肪酸合酶（FASN）会导致乙酰辅酶 A 堆积 $\to$ 抑制 ATP-柠檬酸裂解酶（ACLY） $\to$ 柠檬酸/异柠檬酸堆积 $\to$ 反馈抑制 IDH1 还原羧化 $\to$ 线粒体 ROS 暴增与复合物 I 超复合物解组装。此外，脱落肿瘤细胞成团聚集还能触发 HIF-1$\alpha$ 介导的**线粒体自噬（Mitophagy）**以削减 ROS 来源。
4. **丝氨酸-叶酸一碳代谢（Figure 6B）与 MCT1 乳酸摄取支持血行转移**：
   - 皮下移植黑色素瘤的成瘤效率远高于静脉注射，且血液循环与远处转移灶中的 ROS/GSSG 显著高于原发灶；补充 NAC 显著增加血中 CTCs 与转移负荷，证实**血流是强氧化屏障**。
   - 幸存的转移性黑色素瘤细胞大幅上调葡萄糖向丝氨酸/甘氨酸的转化，并高表达线粒体 **ALDH1L2（节点 1）** 与维持胞质 **MTHFD1（节点 2）**：丝氨酸入线粒体经 **SHMT2** $\to$ **MTHFD2** 生成 10-甲酰-THF，由 **ALDH1L2** 氧化生成线粒体 NADPH 维持 GSH；同时 MTHFD1L 将部分 10-甲酰-THF 转为甲酸输出至胞质供 MTHFD1 利用。
   - **MCT1（SLC16A1）乳酸转运偶联 pH-PPP 轴**：高表达 MCT1 的黑色素瘤亚群更具转移优势。抑制 MCT1（药物 **AZD3965** 或基因敲除）减少质子偶联的乳酸内流，导致胞内 **pH 升高** $\to$ 激活磷酸果糖激酶（PFK）加速糖酵解而抑制 G6PD $\to$ PPP 通量、NADPH 与 GSH 全面下降 $\to$ ROS 飙升阻断转移（可被 NAC 逆转）。

![hayes2020_fig6](../attachments/Zotero/hayes2020Oxidative/hayes2020_fig6.webp)

### 5.4 治疗后休眠残留细胞与复发

靶向治疗（如 RTK-RAS-MAPK 抑制剂）或撤除癌基因信号（MYC、RAS、Neu/Her2）后，残留的休眠肿瘤细胞无法再依赖糖酵解，被迫切换至**脂肪酸 $\beta$-氧化**供能，引发剧烈氧化应激。在 `MMTV-rtTA:TetO-Her2` 乳腺癌模型中，幸存的微小残留病灶细胞通过**强烈上调 NRF2** 渡过氧化危机；持续激活 NRF2 显著加速肿瘤复发，而敲低 NRF2 则有效遏制复发灶生长。

---

## 六、抗氧化剂临床悖论与氧化还原靶向治疗转化全景

### 6.1 为何外源性抗氧化剂（NAC/维生素 E）在部分肿瘤中反而促癌促转移？

多项大型临床化学预防试验（高危人群补充抗氧化剂）结果令人失望甚至增加发病率，Hayes 等人从分子机制层面揭示了这一**“抗氧化剂悖论”**的深层根源——高度依赖**瘤种、遗传背景与演进阶段**：

- **促瘤/促转移机制（肺癌与黑色素瘤）**：
  1. **早中期削弱 TP53 监视**：在 K-RAS$^{\text{G12D}}$ 或 B-RAF$^{\text{V600E}}$ 诱导的肺癌模型中，起始 1 周后给予 NAC 或维生素 E 降低胞内 ROS 与 DNA 损伤，钝化野生型 **TP53** 激活，反而大幅增加肿瘤负荷。
  2. **⭐ 稳定 BACH1 驱动转移的核心机制**：在 K-RAS$^{\text{G12D}}$ 肺癌与 B-RAF$^{\text{V600E}}$/`Pten` 缺失黑色素瘤模型中，NAC、维生素 E 或 Trolox 降低 ROS 与游离血红素水平，阻止血红素诱导的 **BACH1** 泛素化降解。稳定积累的 BACH1 转录激活 **HK2、GAPDH** 与 **MCT1**（强力拉高糖酵解与乳酸外排），诱导转移基因（`MMP1`、`MMP3`、`CXCR4`、`CTGF`、`PGK2`、`ROBO1`），同时抑制线粒体 ETC 基因（`ATP5D`、`COX15`、`UQCRC1`、`ATP5J`、`SLC25A22`、`TIMM8B`）并上调 PDK 抑制丙酮酸脱氢酶，最终剧烈加速肺、肝、肾、心及胸壁转移。
  3. **KEAP1 缺失殊途同归**：在 `Kras^{G12D/+};Trp53^{-/-}` 肺癌中，敲低 `Keap1` 激活 NRF2，通过强力诱导 **HMOX1** 降解游离血红素，同样稳定了 BACH1 从而加速转移（`N-RAS`/`IDH1` 突变 HT1080 肉瘤中 ATF4-HMOX1 轴机制类似）。
- **抑转移/还原应激反例（胰腺癌与特定乳腺癌）**：
  - 在 K-RAS$^{\text{G12D}}$ 胰腺癌中，敲除 `Nrf2` 或 `Tigar` 虽然延迟了早期 PanIN 发生，却因高 ROS 下调双特异性磷酸酶 **DUSP6** 导致 **ERK 信号过度激活**，诱导间质表型并大幅增加肺转移；此时给予 **NAC 或线粒体靶向抗氧化剂 mito-TEMPO**（或异位回补 DUSP6）反而显著抑制肺定植！同样，mito-TEMPO 抑制原位 MDA-MB-231 乳腺癌肺转移，线粒体靶向过表达 CAT 抑制 MMTV-PyMT 侵袭性乳腺癌。作者指出，在特定肿瘤细胞中，过量抗氧化剂可能诱发**还原应激（Reductive Stress）**。

![hayes2020_illust4_ros_double_edged_sword_and_therapy](../attachments/Zotero/hayes2020Oxidative/hayes2020_illust4_ros_double_edged_sword_and_therapy.webp)

> [!tip] 原理插图导读：肿瘤四阶段 ROS“双刃剑”动态阈值模型与氧化还原靶向策略
> 本图综合了原文 Figure 4–6 与 Table 2 的全貌：**上半部**以“正常基础稳态区—促瘤适应窗口—细胞毒性区”三带坐标系刻画了肿瘤细胞在起始、促进、进展/EMT、转移/复发四阶段如何借由不同适应机制将胞内 ROS 曲线稳控在适应窗口内（任一环节防御失效即向上突破红线致死）；**下半部**左右并置“抗氧化剂临床悖论（NAC/VitE $\to$ 降游离血红素 $\to$ 稳定 BACH1 $\to$ 促转移，对比 TIGAR 缺失胰腺癌反例）”与“四大促氧化及合成致死靶向策略”。

---

### 6.2 氧化还原平台靶向药物与临床转化全景（基于原文 Table 2）

绝大多数细胞毒化疗药物与放疗均直接或间接产生 ROS。专门基于氧化还原平台开发的药物共同瞄准**半胱氨酸巯基的亲核性**，分为五大经典类别及新一代代谢/铁死亡靶向药：

| 药物名称 | 作用机制与化学类别 | 临床进展与关键教训/生物标志物 |
| :--- | :--- | :--- |
| **Amifostine（氨磷汀）** | 氨硫醇类正常组织保护剂（联合放疗） | **FDA 批准**用于食管癌等放疗保护 |
| **MESNA（美司钠）** | 硫醇类佐剂（联合烷化剂保护膀胱） | 临床常规应用，显著降低出血性膀胱炎发生率 |
| **NOV-002** | GSSG 模拟物，干扰肿瘤 GSH 稳态同时保护骨髓 | **III 期临床试验阴性** |
| **BSO（丁硫氨酸亚砜胺）** | 抑制 GCL 阻断 GSH 从头合成 | I/II 期临床显示**剂量限制性肝毒性**；且单药易被 TXN 系统或 **HSF1 / 去泛素化酶（DUBs）** 上调缓解 ER 应激而耐药 |
| **Sulforaphane（萝卜硫素）** | 有机硫异硫氰酸酯（软亲电体），激活 ARE 化学预防 | 多项临床前与临床试验评估中（仅宜用于起始前预防） |
| **Arsenic trioxide（三氧化二砷）** | 硬亲电体，交联敏感蛋白邻位双巯基 | **FDA 批准**用于急性早幼粒细胞白血病（APL） |
| **Auranofin（金诺芬）** | 非特异性结合但有效抑制硫氧还蛋白还原酶（TXNRD） | 具卵巢癌应用潜力；与 BSO 或 2-DG 联用呈强效合成致死 |
| **PX-12** | 不可逆 TXN1 抑制剂 | 患者出现严重的**剂量限制性硫磺异味** |
| **Telcyta** | 由 GST P1-1 激活的烷化前药 | **III 期临床试验阴性** |
| **Telintra** | 小分子 GST P1-1 抑制剂 | 在骨髓增生异常综合征（MDS）患者中展现临床获益 |
| **Ethacrynic acid（依他尼酸）** | 迈克尔加成（Michael addition）修饰巯基 | FDA 批准利尿剂；联用烷化剂时存在剂量限制性体液失衡 |
| **PRIMA-1 / APR-246** | 迈克尔加成靶向突变 TP53 巯基，恢复野生型功能 | 临床测试推进中 |
| **Erastin / PRLX 93936** | 调控 VDAC2/3 并抑制 xCT，耗竭 GSH 失活 GPX4 诱导**铁死亡** | Erastin 成药性不佳，类似物 **PRLX 93936** 进入 I 期临床 |
| **高剂量静脉维生素 C（Ascorbate）** | 超生理剂量产生高 $\text{H}_2\text{O}_2$，耗竭 GSH 与 NADPH | 多项 I/II 期试验尚无一致疗效共识；但联合吉西他滨+放疗的 I 期试验耐受良好，且免疫健全小鼠中呈 **T 细胞依赖性抗瘤效应并协同免疫检查点抑制剂** |
| **CB-839（Telaglenastat）** | 抑制 **GLS1**，限制谷氨酰胺 $\to$ 谷氨酸 $\to$ 胱氨酸/GSH 供应 | 在 **`KEAP1` 突变 / NRF2 激活肺癌**中具精准合成致死潜力，多项联合 I/II 期临床进行中 |
| **Ivosidenib（AG-120）** | 选择性抑制突变型 **IDH1**，伴随耗竭 NADPH 与 GSH 池 | 多项 I/II 期试验；联合阿扎胞苷治疗 AML 进入 **III 期临床** |

> [!warning] 临床转化核心警示与间接靶向新方向
> - **单药红海与联合破局**：由于正常组织同样高度依赖氧化还原稳态，且肿瘤具备 **GSH/TXN 双系统冗余**与 **HSF1/去泛素化酶**蛋白稳态代偿，单一氧化还原靶向药临床成功率偏低。未来核心在于**精准基因分型 + 联合阻断**：如 `KEAP1` 突变型用 **CB-839**、确立期实体瘤用 **xCT 抑制剂（柳氮磺吡啶/Erastin 类似物）+ TXNRD 抑制剂（金诺芬）**、高转移负荷肿瘤用**甲氨蝶呤（阻断一碳叶酸 NADPH）**或 **MCT1 抑制剂（AZD3965）**。
> - **放疗氧化应激转化标志物**：放疗剂量-时间阈值由 **TP53/APE1/NRF2** 轴协同调控；检测前列腺癌患者外周血中 **S-谷胱甘肽化丝氨酸蛋白酶抑制剂（Serpin）** 水平，已可作为定量滴定放疗诱导 ROS 暴露的转化生物标志物。

```mermaid
flowchart TD
    START["肿瘤氧化还原治疗决策起点"] --> Q1{"是否处于肿瘤起始前高危预防?"}
    Q1 -->|"是"| PREV["ARE 诱导剂化学预防 (如萝卜硫素) 降突变风险"]
    Q1 -->|"否: 已确立肿瘤 / 转移期"| AVOID["禁忌盲目补充外源抗氧化剂 (NAC/VitE 易稳定 BACH1 促转移)"]
    AVOID --> Q2{"分子分型与演进阶段"}
    Q2 -->|"KEAP1/NFE2L2 突变"| S1["GLS1 抑制剂 CB-839 (利用谷氨酰胺成瘾耗竭 GSH)"]
    Q2 -->|"IDH1 突变"| S2["突变 IDH1 抑制剂 Ivosidenib (AG-120) 联合化疗"]
    Q2 -->|"高 GSH+TXN 冗余实体瘤"| S3["合成致死联用: xCT/GCL 抑制剂 + 金诺芬 (TXNRD 抑) 或诱导铁死亡"]
    Q2 -->|"高转移潜能 / 血行 CTCs"| S4["间接靶向线粒体 NADPH: 甲氨蝶呤 (一碳) / AZD3965 (MCT1)"]
    Q2 -->|"联合放疗 / 免疫检查点抑制剂"| S5["高剂量静脉维生素 C (增敏放疗与 T 细胞免疫) + 监测血浆 Serpin-SSG"]
```

---

## 七、尚未解决的核心科学问题与领域前沿（Concluding Comments）

Hayes 等人在文末精准指出了肿瘤氧化还原生物学亟待攻克的五大空白：
1. **抗氧化转录因子网络的精确阈值图谱**：各转录因子被激活的定量 ROS 阈值尚未测明，且在 NRF2/AP-1 持续激活或 TP53 失活后，以及合并代谢应激、缺氧、炎症时，这些阈值与因子间串扰如何动态偏移仍不清楚（原文未报告各转录因子的精确胞内 $\text{H}_2\text{O}_2$ 摩尔阈值，并呼吁推广 BAC-GFP 高通量活细胞共聚焦显微技术进行定量测定）。
2. **阶段性适应策略的可塑性与历史依赖性**：高起始期 ROS 负荷往往迫使细胞选择不可逆的 `NFE2L2`/`KEAP1` 遗传突变，而低负荷仅需可逆代谢/转录适应；起始期采纳的策略如何深远决定后期 EMT/MET 振荡与治疗后复发耐药尚待阐明。
3. **线粒体氧化还原防御的后期主导地位**：为何肿瘤进展与转移阶段特别依赖强化**线粒体内部**的 NADPH 防御（IDH1/2 穿梭、ALDH1L2），而起始期相对不依赖，提示线粒体功能状态可能限定了晚期肿瘤可调用的适应工具箱。
4. **SOD2 乙酰化反转的调控机制**：何种上游微环境与代谢信号控制 SOD2 Lys-68 乙酰化使其从抑癌抗氧化酶变节为促癌/促干性产 ROS 酶，仍需深入解析。
5. **抗氧化剂在转移期截然相反效应的根因**：厘清不同瘤种中 EMT/TME 振荡、DUSP6-ERK 信号以及**还原应激**的边界条件，是避免临床误用抗氧化剂并精准设计促氧化疗法的前提。

---

## 八、高阶深度自测题（含解析）

> [!question] 问题 1：急性氧化应激与慢性氧化应激在代谢与分子调控上的时间尺度与核心机制有何本质差异？请写出至少 4 个急性期（分钟级）不依赖转录即可重塑葡萄糖流向的半胱氨酸氧化还原开关。
> > [!success]- 点击展开参考答案与机制解析
> > - **本质差异**：**急性氧化应激**（秒至数十分钟）依赖现存蛋白的**变构反馈解除**与**翻译后半胱氨酸可逆氧化修饰**，瞬间将糖酵解碳流改道至 PPP 再生 NADPH；**慢性氧化应激**（数小时至数周）则依赖以 **NRF2** 为第一道闸门的**抗氧化转录因子网络**，从头转录合成抗氧化酶、GSH/TXN 系统及 NADPH 再生酶（在肿瘤起始期甚至通过 `NFE2L2`/`KEAP1` 热点体细胞突变实现永久锁定）。
> > - **急性期关键开关**：
> >   1. **G6PD 负反馈解除**（非半胱氨酸氧化，由 NADPH 骤降直接解除变构抑制）；
> >   2. **GAPDH Cys-152** 氧化失活，阻断糖酵解中段；
> >   3. **PKM2 Cys-358** 氧化失活（或 NOS3/SNO-CoA 介导的 **Cys-423/Cys-424** S-亚硝基化），阻断糖酵解末端，迫使 G6P 溢流至 PPP；
> >   4. **ATM Cys-2991** 形成分子间二硫键激活激酶活性，磷酸化激活 G6PD；
> >   5. **线粒体 ETC 复合物 I、III、IV** 中至少 6 个含 Fe-S 簇蛋白亚基的半胱氨酸氧化，下调 OXPHOS 减少 ROS 泄漏；
> >   6. **PTEN Cys-124** 氧化失活，激活 PI3K-PKB/Akt 促存活通路。

> [!question] 问题 2：为何在 `Keap1^{FA/-}` 低表达小鼠中持续激活 NRF2 并不足以诱发自发肿瘤，且无法最大化上调 `G6pd`、`Pgd`、`Me1`？这说明 NRF2 在肿瘤发生中扮演何种角色？
> > [!success]- 点击展开参考答案与机制解析
> > - **双降解子协同机制**：NRF2 蛋白稳定性不仅受 **KEAP1-CUL3**（结合 Neh2 结构域）控制，还受 **GSK-3$\beta$ – $\beta$-TrCP**（识别 Neh6 结构域磷酸化降解子）的独立约束。仅削弱 KEAP1 只能部分抬高 NRF2，必须同时存在 **PI3K-PKB/Akt 信号激活**以磷酸化抑制 GSK-3$\beta$、阻断 Neh6/$\beta$-TrCP 降解，才能使 NRF2 达到最大化转录激活 `G6pd`、`Pgd`、`Me1` 等 NADPH 合成基因的阈值。
> > - **生物学定位**：同样，在 MMTV-Her2 模型中直接敲除 NRF2 的 Neh2 结构域也不加快原发瘤形成。这证明 **NRF2 本身并非肿瘤起始因子（Initiator），而是在癌基因驱动产生持续高 ROS 压力后，被达尔文选择富集的“生存赋能者（Selective Survival Factor）”**。

> [!question] 问题 3：在 3D 脱离基质生长（失巢凋亡抵抗）与血行远处转移过程中，肿瘤细胞如何绕过“NADPH 不能自由穿过线粒体内膜”的物理限制来清除线粒体 ROS？请对比 Figure 6A 与 Figure 6B 两条路径。
> > [!success]- 点击展开参考答案与机制解析
> > - **路径 A（还原性谷氨酰胺穿梭，H460 3D 球体，Figure 6A）**：利用 **胞质 IDH1** 与 **线粒体 IDH2** 的双向可逆性构建跨膜电子穿梭泵。胞质 IDH1 消耗 PPP 产出的胞质 NADPH，将谷氨酰胺来源的 $\alpha$-KG 还原羧化为异柠檬酸/柠檬酸；柠檬酸经 **CTP（SLC25A1）** 进入线粒体后，由线粒体 IDH2 氧化脱羧回 $\alpha$-KG，同步释放**线粒体 NADPH** 还原 GSSG 维持线粒体 GSH。本质上是把胞质 PPP 的还原当量“搬运”进了线粒体。
> > - **路径 B（丝氨酸驱动的线粒体一碳叶酸代谢，黑色素瘤血行转移，Figure 6B）**：转移性黑色素瘤上调葡萄糖 $\to$ 3-磷酸甘油酸 $\to$ 丝氨酸合成；丝氨酸转运入线粒体后，经 **SHMT2** 生成 5,10-亚甲基-THF，经 **MTHFD2** 氧化为 10-甲酰-THF，最后由显著高表达的线粒体 **ALDH1L2** 脱羧直接原位生成**线粒体 NADPH**，对抗高氧血流造成的氧化屏障（胞质 MTHFD1 辅助维持一碳循环）。

> [!question] 问题 4：同样是给予外源性抗氧化剂 NAC 或维生素 E，为何在 K-RAS$^{\text{G12D}}$ 肺癌和 B-RAF$^{\text{V600E}}$ 黑色素瘤中会显著**促进**远处转移，而在 K-RAS$^{\text{G12D}}$; `Tigar^{-/-}` 胰腺癌中却**抑制**肺转移？
> > [!success]- 点击展开参考答案与机制解析
> > - **肺癌/黑色素瘤促转移机制（BACH1 轴）**：外源性 NAC 与维生素 E 降低胞内 ROS 及**游离血红素**浓度，抑制了血红素介导的转录因子 **BACH1** 降解。稳定积聚的 BACH1 一方面激活 `HK2`、`GAPDH` 与 `MCT1` 驱动强糖酵解与乳酸分泌，并抑制 ETC 基因与激活 PDK 压低线粒体氧化；另一方面直接诱导 `MMP1`、`MMP3`、`CXCR4` 等转移基因，大幅提升侵袭与血行定植能力（`Keap1` 缺失则借 NRF2 $\to$ HMOX1 降解血红素殊途同归地稳定 BACH1）。
> > - **胰腺癌 `Tigar^{-/-}` 抑转移机制（DUSP6-ERK 轴）**：`Tigar` 敲除削弱了 PPP 来源的 NADPH，导致肿瘤细胞内 ROS 异常升高，进而下调双特异性磷酸酶 **DUSP6**，解除对 **ERK** 信号的抑制并驱动强烈的间质表型与肺转移。在此情境下，NAC 或 mito-TEMPO 清除过量 ROS 可恢复/抵消 DUSP6 缺失引发的异常 ERK 激活，从而阻断肺定植。这一对比深刻揭示了抗氧化干预的高度**瘤种、基因型与阶段特异性**。

> [!question] 问题 5：为什么 GCL 抑制剂 BSO 在 MMTV-PyMT 乳腺癌模型中“早期给药有效、成瘤后给药失效”，且在人类临床试验中单药疗效受限？基于 Hayes et al. (2020) 提出两种可行的联合治疗策略。
> > [!success]- 点击展开参考答案与机制解析
> > - **早期有效、后期失效原因**：肿瘤起始阶段细胞主要依赖 **GSH 单一系统**对抗癌基因诱导的 ROS，故断奶后用 BSO 阻断 GSH 合成可有效触发癌前细胞凋亡并延迟成瘤。但肿瘤确立后，恶性转化促使肿瘤高表达 **CD44**（稳定 xCT 增强胱氨酸摄取）与 **TXNRD1**，启动 **TXN 系统**代偿 GSH 耗竭；此外，部分肿瘤还通过上调 **HSF1** 与**去泛素化酶（DUBs）**缓解蛋白错误折叠与 ER 应激而耐受 BSO。同时，临床 I/II 期试验显示 BSO 具有剂量限制性肝毒性。
> > - **联合破局策略**：
> >   1. **GSH + TXN 双系统合成致死**：联用 **BSO（或 xCT 抑制剂柳氮磺吡啶 / Erastin 类似物）+ TXNRD 抑制剂金诺芬（Auranofin）**，同时封死两条互为冗余的硫醇防线；
> >   2. **精准代谢合成致死或免疫联合**：针对 `KEAP1` 突变/NRF2 激活肿瘤使用 **GLS1 抑制剂 CB-839** 切断谷氨酰胺-谷氨酸-胱氨酸/GSH 供应链；或将**高剂量静脉维生素 C** 与放化疗/免疫检查点抑制剂联用，兼顾肿瘤选择性高 $\text{H}_2\text{O}_2$ 杀伤与 T 细胞抗肿瘤免疫增强。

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
