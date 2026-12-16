---
title: Cell-programmed nutrient partitioning in the tumour microenvironment
tags:
- Literature/TumorMetabolism
- 肿瘤代谢/免疫代谢
- 肿瘤微环境/营养分配
- 文献精读/Nature2021
- 实验技术/PET示踪
- 信号通路/mTORC1
authors:
- Bradley I Reinfeld
- Matthew Z Madden
- Melissa M Wolf
- Anna Chytil
- Jackie E Bader
- Andrew R Patterson
- Ayaka Sugiura
- Allison S Cohen
- Ahmed Ali
- Brian T Do
- Alexander Muir
- Caroline A Lewis
- Rachel A Hongo
- Kirsten L Young
- Rachel E Brown
- Vera M Todd
- Tessa Huffstater
- Abin Abraham
- Richard T O'Neil
- Matthew H Wilson
- Fuxue Xin
- M Noor Tantawy
- W David Merryman
- Rachelle W Johnson
- Christopher S Williams
- Emily F Mason
- Frank M Mason
- Katherine E Beckermann
- Matthew G Vander Heiden
- H Charles Manning
- Jeffrey C Rathmell
- W Kimryn Rathmell
journal: Nature
year: 2021
doi: 10.1038/s41586-021-03442-1
status: 精读完成
related: []
collections:
- 肿瘤代谢/4. 肿瘤微环境（TME）与肿瘤免疫代谢
citekey: reinfeld2021Cellprogrammed
zotero-key: CQB6DCH8
zotero_uri: zotero://select/library/items/CQB6DCH8
published: 2021-05
---

# Cell-programmed nutrient partitioning in the tumour microenvironment

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/CQB6DCH8)
> - **PDF 附件**：[Reinfeld et al. - 2021 - Cell-programmed nutrient partitioning in the tumour microenvironment.pdf](zotero://open-pdf/library/items/5MQIYWUH)
> - **Citekey**：`@reinfeld2021Cellprogrammed`

---

> [!abstract] 一句话核心颠覆（TL;DR）
> 过去十余年，肿瘤免疫代谢领域的主流教条认为“癌细胞通过 [[瓦伯格效应|Warburg effect]] 掠夺并耗竭 [[肿瘤微环境|tumour microenvironment (TME)]] 中的葡萄糖，从而饿死浸润 T 细胞”。Reinfeld 等人通过**体内放射性 [[正电子发射断层扫描|PET]] 示踪剂（$^{18}\text{F}$-FDG 与 $^{18}\text{F}$-Gln）联合肿瘤逐级磁珠分选与单细胞 $\gamma$ 计数**，在 6 种小鼠实体瘤模型及人 [[透明细胞肾细胞癌|ccRCC]] 标本中彻底颠覆了这一认知：⭐ **TME 间质液中的葡萄糖与谷氨酰胺并未耗竭，且在单细胞水平上，摄取葡萄糖最多的并非癌细胞，而是髓系免疫细胞（尤其是 [[肿瘤相关巨噬细胞|TAM]] 与 [[单核型髓源性抑制细胞|M-MDSC]]），其次为浸润 T 细胞与癌细胞；相反，癌细胞占据了最高的谷氨酰胺与长链脂肪酸摄取。** 这种代谢分工并非源于被动“抢饭”，而是由 ==[[雷帕霉素靶蛋白复合物1|mTORC1]] 信号与谱系特异性代谢转录程序== 驱动的**细胞内在程序化营养分配（cell-programmed nutrient partitioning）**。

---

## 一、研究背景、范式冲突与核心科学问题

### 1.1 经典教条的裂缝：营养竞争耗竭假说 vs. 细胞内在编程

自 Otto Warburg 发现肿瘤在富氧条件下仍优先进行 [[有氧糖酵解|aerobic glycolysis]] 以来，临床肿瘤学广泛利用 $^{18}\text{F}$-氟代脱氧葡萄糖（[[氟代脱氧葡萄糖|FDG]]）PET 显像检测肿瘤并评估疗效。2015 年，Ho 等人（*Cell* 2015）与 Chang 等人（*Cell* 2015）提出经典的**营养竞争假说（nutrient competition hypothesis）**：高糖酵解的癌细胞大量消耗细胞外葡萄糖，造成 TME 局部葡萄糖枯竭，进而抑制肿瘤浸润 [[效应T细胞|effector T cells]] 的糖酵解、降低磷酸烯醇式丙酮酸（PEP）水平与 $\text{Ca}^{2+}$-NFAT 信号，最终导致抗肿瘤免疫失能。

然而，后续多项独立观察对该假说的普适性提出了尖锐质疑：
1. **间质液直测数据矛盾**：质谱定量显示，人和小鼠实体瘤 [[肿瘤间质液|tumour interstitial fluid (TIF)]] 中仍可检测到 **$0.2\text{–}2\text{ mM}$ 乃至更高浓度的葡萄糖**（Siska et al., 2017; Sullivan et al., 2019; Cortese et al., 2020），远未达到物理意义上的“零耗竭”。
2. **表型记忆效应**：将人类 ccRCC 或小鼠肿瘤浸润 T 细胞从 TME 中分离，置于营养完全充足的体外培养基中，其糖酵解障碍与线粒体失调表型仍持续存在（Siska et al., 2017; Gemta et al., 2019），提示免疫细胞代谢缺陷可能源于**细胞内在表观/转录/信号重编程**，而非单纯的急性底物饥饿。
3. **方法学盲区**：既往研究大多依赖体外共培养或荧光葡萄糖类似物 [[2-NBDG|2-NBDG]] 评估单细胞摄取，缺乏在**真实活体生理微环境**中直接定量不同细胞谱系底物摄取通量的金标准技术。

> [!info] 核心科学问题
> 1. 在生理完整的活体 TME 中，葡萄糖与谷氨酰胺究竟处于“底物受限”还是“底物可及”状态？
> 2. 癌细胞、髓系免疫细胞与淋巴细胞在单细胞水平及全瘤水平上，对葡萄糖、谷氨酰胺及脂质的真实摄取排序究竟如何？
> 3. 决定这种营养分配格局的上游分子开关是什么？药理学干预（mTORC1 抑制或谷氨酰胺转运阻断）如何重塑 TME 营养流向？

![reinfeld2021_illust1_paradigm_shift](../attachments/Zotero/reinfeld2021Cellprogrammed/reinfeld2021_illust1_paradigm_shift.webp)

> [!tip] 原理插图导读：范式颠覆——从“营养竞争耗竭”到“细胞程序化营养分配”
> - **左侧（传统教条）**：将 TME 视为封闭的“零和博弈餐桌”，假设癌细胞凭借高糖酵解表型抽干 TIF 葡萄糖，迫使 T 细胞因底物饥饿进入耗竭（PD-1/TIM-3 上调）。
> - **右侧（Reinfeld 2021 新范式）**：TIF 中葡萄糖与谷氨酰胺均维持可及浓度，不同细胞谱系依据各自固有的“代谢菜单”各取所需——髓系细胞（TAM/M-MDSC）是单细胞水平最贪婪的葡萄糖消费者，浸润 T 细胞摄取量与癌细胞相当且高于脾脏静息 T 细胞，而癌细胞则专攻谷氨酰胺与长链脂肪酸。
> - **尺度区分（单细胞 vs. 全瘤）**：切勿混淆“单细胞摄取能力”与“全瘤总消耗占比”。由于癌细胞在 MC38 肿瘤中数量占绝对优势（约 69%），其全瘤葡萄糖总贡献仍约占 **2/3**，但占比仅约四分之一的髓系细胞却贡献了惊人的 **~1/3（约 30%）** 全瘤 FDG 信号；而在谷氨酰胺维度，癌细胞在单细胞与全瘤（**>85%**）两个尺度上均占据绝对统治地位。

**物理/生理直觉类比**：传统的营养竞争模型把 TME 想象成“一群饿汉抢夺最后一块面包”；而 Reinfeld 等人揭示的真实 TME 更像一座**共享公共水源与粮仓的精细分工工厂**——水库（TIF）里既有面粉（葡萄糖）也有蛋白原料（谷氨酰胺），但巨噬细胞车间的流水线（高 mTORC1 + 高 HK2/HK3）天生被设定为高速加工葡萄糖，而癌细胞车间的流水线（高 MYCN/ATF4 + 高 CD98/GLS2）则优先拉取谷氨酰胺与脂肪酸；当人为锁死谷氨酰胺阀门（V9302）时，所有车间立刻能从公共粮仓里多抽出更多葡萄糖，直接证明粮仓本身并未见底。

---

## 二、核心方法学创新与严格质控体系

### 2.1 体内 $^{18}\text{F}$-PET 示踪联合逐级磁珠分选定量（In Vivo PET Tracer + MACS + $\gamma$-Counting）

本研究最核心的技术突破在于将临床核医学的**正电子核素代谢示踪**与免疫学的**快速低温磁珠分选（MACS）**无缝衔接，实现了活体生理状态下、无离体培养伪影的单细胞水平营养摄取定量：

1. **体内生理摄取**：向清醒、自由进食饮水的荷瘤小鼠球后静脉丛注射 **$1\text{ mCi}$**（约 $37\text{ MBq}$）由 VUMC 放射化学中心合成的 $^{18}\text{F}$-FDG 或 $^{18}\text{F}$-(2S,4R)-4-氟谷氨酰胺（[[氟谷氨酰胺|18F-Gln]]），自由活动摄取 **$40\text{ min}$**。
2. **快速低温解离与逐级磁珠分选**：安乐死后取肿瘤与脾脏，使用 Miltenyi gentleMACS Octo Dissociator 机械解离联合 **$435\text{ U/mL}$ DNase I + $218\text{ U/mL}$ 胶原酶**（$37\,^\circ\text{C}$ 消化 $30\text{ min}$），过 $70\text{ }\mu\text{m}$ 滤网并裂红；随后全程在冰上/$4\,^\circ\text{C}$ 下使用 Miltenyi 磁珠（`CD45`、`EPCAM`、`THY1.1`、`CD4/CD8`、`CD11B`、`F4/80`、`GR1`、`CD11C`）进行阳性/阴性分选。
3. **$\gamma$ 计数与单细胞归一化**：取 $900\text{ }\mu\text{L}$ 细胞悬液置 Hidex 自动 $\gamma$ 计数器测定 $1\text{ min}$ 计数，经 $^{18}\text{F}$ 衰变时间校正后，除以台盼蓝计数测得的活细胞数，得到单细胞水平营养亲和力（avidity）：

$$\text{Avidity}_i = \frac{\text{CPM}_{\text{decay-corrected}, i}}{N_{\text{viable}, i} / 10^6} \quad \left(\text{单位：CPM per } 10^6 \text{ live cells}\right)$$

4. **全瘤总营养贡献度计算**：结合流式细胞术测得的各细胞亚群占比 $p_i$ 与单细胞摄取率 $u_i$，计算亚群 $i$ 对全瘤总放射性摄取信号的贡献比例：

$$f_{i,\text{nutrient}} = \frac{p_i \cdot u_i}{\sum_{j} p_j \cdot u_j} \times 100\%$$

5. **$^{18}\text{F}$-FDG 代谢捕获的生化基础**：FDG 经葡萄糖转运体（GLUT1/GLUT3）进入胞内后，由 [[己糖激酶|hexokinase (HK)]] 催化发生限速磷酸化生成 $\text{FDG-6-P}$；因 C2 位氟原子取代羟基，$\text{FDG-6-P}$ 无法进入糖酵解下游异构化反应且带负电荷无法跨膜外排，从而在胞内稳定滞留（metabolic trapping），其放射性强度忠实反映**转运 + 己糖激酶磷酸化**的净葡萄糖摄取通量：

$$\text{FDG}_{\text{out}} \xrightarrow{\text{GLUT1 / GLUT3}} \text{FDG}_{\text{in}} + \text{ATP} \xrightarrow{\text{HK1 / HK2 / HK3}} \text{FDG-6-P}_{\text{trapped}} + \text{ADP}$$

```mermaid
flowchart LR
    A["荷瘤小鼠清醒状态下<br/>球后注射 1 mCi 18F-FDG / 18F-Gln"] --> B["体内自由摄取 40 min<br/>(保留完整生理 TME)"]
    B --> C["肿瘤 gentleMACS 解离<br/>DNase I 435 U/mL + 胶原酶 218 U/mL"]
    C --> D["冰上/4°C 逐级 MACS 磁珠分选<br/>CD45 / CD11B / F4/80 / GR1 / CD4+CD8 / EPCAM / THY1.1"]
    D --> E["分液三路同步质控与定量"]
    E --> F["10 μL: 台盼蓝活细胞计数 (TC20)"]
    E --> G["50 μL: 流式细胞术验证分选纯度"]
    E --> H["900 μL: Hidex γ计数器测定时间校正 CPM"]
    F & H --> I["单细胞摄取率 = CPM / 10^6 活细胞"]
    G & I --> J["乘以亚群比例 → 全瘤总信号贡献占比 (%)"]
```

### 2.2 四重排伪质控与对 2-NBDG 荧光探针的方法学“平反”

为排除任何技术伪影，作者在 Extended Data Fig. 2 与 Extended Data Fig. 3 中构建了极其严密的四重质控体系：
- **排除血管内循环白细胞污染（Extended Data Fig. 2a）**：尾静脉注射 $5\text{ }\mu\text{g}$ 荧光抗 CD45-PE 抗体并在 $5\text{ min}$ 后安乐死；血液与脾脏免疫细胞几乎完全被标记，而 MC38 肿瘤分离的 CD45⁺ 细胞标记极微，证实其为真正的**组织浸润免疫细胞**。
- **线性动态范围与独立性验证（Extended Data Fig. 2b, c）**：梯度稀释体内标记的脾细胞显示 $^{18}\text{F}$ 计数在多个数量级内呈完美线性；FDG 摄取率与细胞活力、细胞得率无相关性，且跨生物学重复稳定。
- **排除离体消化过程中的二次摄取伪影（Extended Data Fig. 2d, e）**：将未注射 FDG 的肿瘤单细胞悬液与 FDG 标记肿瘤的消化上清共孵育，测得离体背景摄取信号微乎其微，证明最终 CPM 信号 100% 源自**活体 40 分钟内的真实摄取**。
- **THY1.1⁺ 阳性分选确证真实癌细胞（Extended Data Fig. 2f–h）**：由于 CD45⁻ 组分混有少量内皮细胞和成纤维细胞（CAF），作者用转座子系统构建表达 THY1.1 的 MC38-EL-THY1.1 细胞系植入 THY1.1⁻ 宿主，利用抗 THY1.1 磁珠直接阳性富集纯癌细胞，结果 THY1.1⁻ 免疫细胞的单细胞 FDG 摄取仍显著高于 THY1.1⁺ 癌细胞。
- ⭐ **彻底揭露 2-NBDG 的体内失真陷阱（Extended Data Fig. 3）**：作者向小鼠同时共注射荧光葡萄糖类似物 [[2-NBDG|2-NBDG]]（$5\text{ mM}$，$100\text{ }\mu\text{L} = 500\text{ ng}$）与 $^{18}\text{F}$-FDG，随后流式分选出 $\text{2-NBDG}^{\text{hi}}$ 与 $\text{2-NBDG}^{\text{lo}}$ 脾脏 T 细胞进行 $\gamma$ 计数。结果令人震惊：**$\text{2-NBDG}^{\text{hi}}$ 与 $\text{2-NBDG}^{\text{lo}}$ 细胞的真实 FDG 放射性摄取毫无统计学差异**（与 Sinclair et al., *Immunometabolism* 2020 的体外警示完全一致）。这意味着既往大量仅依赖 2-NBDG 荧光强度得出“TME 癌细胞比免疫细胞更能抢糖”的结论存在严重的探针非特异性偏差！

![reinfeld2021_illust2_pet_macs_workflow](../attachments/Zotero/reinfeld2021Cellprogrammed/reinfeld2021_illust2_pet_macs_workflow.webp)

> [!tip] 原理插图导读：体内 PET 示踪联合 MACS 定量流程与 2-NBDG 陷阱拆解
> - **上半部分**展示了从 $1\text{ mCi}$ 球后注射、$40\text{ min}$ 清醒自由摄取到 gentleMACS 解离、逐级磁珠分选与 $\gamma$ 计数单细胞归一化的 4 步核心管线，以及覆盖皮下移植瘤（MC38、CT26、Renca）、原位肾癌（Intrarenal Renca）、炎症诱导结直肠癌（AOM/DSS）和基因工程自发乳腺癌（PyMT GEMM）的 6 大模型矩阵。
> - **左下质控框**概括了排除血管内污染、离体消化摄取及非癌间质细胞干扰的三道防线；**右下警示框**点明了为何 2-NBDG（分子量较大、非 GLUT 特异性转运、易受膜电位与微环境 pH 干扰 `[背景补充]`）无法替代 $^{18}\text{F}$-FDG 反映真实活体葡萄糖摄取。

---

## 三、逐图与逐 Panel 深度解析

### 3.1 Figure 1：TIF 营养可及性及浸润免疫细胞的跨模型高葡萄糖摄取

![reinfeld2021_fig1](../attachments/Zotero/reinfeld2021Cellprogrammed/reinfeld2021_fig1.webp)

**核心结论**：人和小鼠实体瘤 TIF 中葡萄糖与谷氨酰胺均未耗竭；跨 6 种不同起源与解剖部位的小鼠实体瘤模型，CD45⁺ 浸润免疫细胞的单细胞 FDG 摄取均显著高于 CD45⁻ / EPCAM⁺ 癌细胞。

- **Panel a（人 ccRCC 间质液 LC-MS 定量，$n=14$ 患者）**：与配对癌旁正常肾组织相比，人 ccRCC 肿瘤间质液中的**葡萄糖（$**P<0.01$）与谷氨酰胺（$***P<0.001$）浓度不仅未耗竭，反而显著高于正常肾组织间质液**；乳酸浓度在肿瘤与正常肾之间无显著整体升高（但个体间波动达 $2\text{–}23\text{ mM}$）。
- **Panel b（小鼠 MC38 皮下瘤 TIF vs. 配对血浆，$n=5$）**：MC38 TIF 葡萄糖浓度略低于血浆（约 $3\text{–}8\text{ mM}$ vs. 血浆 $5.5\text{–}8.5\text{ mM}$，$*P<0.05$），但仍维持在毫摩尔级充足水平；TIF 乳酸显著升高至约 $12\text{–}17\text{ mM}$（$**P<0.01$）；TIF 谷氨酰胺维持在约 $0.25\text{–}0.8\text{ mM}$，与血浆（约 $0.55\text{–}0.65\text{ mM}$）无统计学差异。
- **Panel c–e（FDG PET 显像、实验流程图与 MC38 磁珠分选纯度）**：microPET-CT 显示皮下 MC38 肿瘤呈高度 FDG 浓聚（c）；流式验证显示全瘤中 CD45⁻ 占 $69\%$、CD45⁺ 占 $31\%$，经 CD45 磁珠分选后，CD45⁻ 组分富集至 $88\%$，CD45⁺ 免疫细胞组分纯度高达 **$99\%$**（e）。
- **Panel f（MC38 单细胞 FDG 摄取，$n=5$）**：全瘤细胞的单细胞 FDG 亲和力显著高于脾细胞（$***P<0.001$）；关键发现是 **CD45⁺ 免疫细胞（约 $1,050\text{ CPM}/10^6$ cells）的单细胞 FDG 摄取约为 CD45⁻ 癌细胞（约 $550\text{ CPM}/10^6$ cells）的近 2 倍（$*P<0.05$）**。
- **Panel g–h（FDG 放射自显影与 CD45 IHC 空间验证）**：$10\text{ }\mu\text{m}$ 冰冻切片放射自显影（g，比例尺 $800\text{ }\mu\text{m}$）与 CD45 免疫组化（h，比例尺 $200\text{ }\mu\text{m}$）显示，FDG 信号与 CD45⁺ 免疫细胞在肿瘤实质内均呈**均匀弥散分布**，排除了“免疫细胞因更靠近血管边缘而优先抢到 FDG”的空间定位假象（Extended Data Fig. 4 进一步证实 CD3⁺、CD11B⁺、F4/80⁺ 细胞与 CD31⁺ 血管内皮的空间距离无显著偏倚）。
- **Panel i–m（跨 5 种额外模型的普适性验证）**：无论是同基因皮下瘤 **CT26**（i，$n=4$，$*P<0.05$）与 **Renca**（j，$n=4$，$**P<0.01$），还是解剖微环境更接近临床的**肾包膜下原位 Renca**（k，$n=3$，$**P<0.01$，CD45⁺ 高达约 $1,800$ vs. CD45⁻ 约 $500\text{ CPM}/10^6$ cells），抑或是**AOM/DSS 炎症诱发结直肠癌**（l，$n=6$，使用 EPCAM⁺ 磁珠直接阳性分选癌细胞，CD45⁺ 仍显著高于 EPCAM⁺，$*P<0.05$）与 **PyMT GEMM 自发乳腺癌**（m，$n=3$，CD45⁺ 约 $3,300$ vs. EPCAM⁺ 约 $1,200\text{ CPM}/10^6$ cells，$P=0.08$），**免疫细胞单细胞葡萄糖摄取高于癌细胞**的现象展现出惊人的跨癌种与跨模型普适性。

---

### 3.2 Figure 2：锁定 TME 头号“吃糖大户”——髓系细胞（TAM 与 M-MDSC）

![reinfeld2021_fig2](../attachments/Zotero/reinfeld2021Cellprogrammed/reinfeld2021_fig2.webp)

**核心结论**：在浸润免疫细胞内部，T 细胞的单细胞葡萄糖摄取与癌细胞相当（且高于脾脏静息 T 细胞），真正主导超高葡萄糖摄取与高基础能量代谢的是 **CD11B⁺ 髓系细胞（包括 F4/80⁺ TAM 与 GR1⁺ M-MDSC）**。

- **Panel a–b（CD4⁺/CD8⁺ T 细胞磁珠分选与 FDG 摄取，$n=3\text{–}4$）**：经 CD4/CD8 磁珠分选获得纯度 $85\%$ 的肿瘤浸润 T 细胞（a）。令人意外的是，肿瘤浸润 T 细胞的 FDG 摄取不仅**显著高于脾脏静息 T 细胞（$*P<0.05$）**，而且与 CD45⁻ 癌细胞水平相当（约 $450$ vs. $350\text{ CPM}/10^6$ cells），说明浸润 T 细胞并未被剥夺葡萄糖；而真正的“巨额 FDG 黑洞”位于剩余的 **Other CD45⁺ 非 T 免疫细胞**中（高达约 $1,250\text{ CPM}/10^6$ cells，$*P<0.05$）。
- **Panel c–d（CD11B⁺ 髓系细胞分选与 FDG 摄取，$n=4$）**：利用 CD11B 磁珠富集出纯度 $83\%$ 的髓系细胞（c），其单细胞 FDG 亲和力（约 $560\text{ CPM}/10^6$ cells）**显著高于 CD45⁻ 癌细胞（约 $95$）和 Other CD45⁺ 非髓系免疫细胞（约 $200$，$*P<0.05$）**（d）。CT26 模型完全复现此结果（Extended Data Fig. 6c, d）。
- **Panel e–f（MC38 髓系细胞精细亚群鉴定）**：流式圈门显示 MC38 的 CD45⁺CD11B⁺ 群体主要由两大亚群构成：① $\text{LY6G}^-\text{LY6C}^{\text{hi}}$（占 $30\%$），表型符合 **M-MDSC**；② $\text{LY6G}^-\text{LY6C}^{\text{lo}}$（占 $64\%$），其中 $82\%$ 为 $\text{CD68}^+\text{F4/80}^{\text{hi}}\text{CD206}^{\text{hi}}$ 的典型 **TAM**（e）。H&E 染色显微照片显示 F4/80⁺ 分选细胞呈现典型的组织细胞/巨噬细胞空泡状胞质形态（f，比例尺 $5\text{ }\mu\text{m}$）。
- **Panel g–h（GR1⁺ M-MDSC 与 F4/80⁺ TAM 的单细胞 FDG 定量，$n=4$）**：分别用 GR1 磁珠（g）和 F4/80 磁珠（h）精细分选，证实 **M-MDSC（GR1⁺）与 TAM（F4/80⁺）均具有极高且彼此相当的 FDG 摄取能力**（约 $950\text{–}1,350\text{ CPM}/10^6$ cells），均显著高于癌细胞与非髓系免疫细胞。
  - **补充亚群验证（Extended Data Fig. 6g–j）**：在缺乏 T/B 细胞的 $Rag1^{-/-}$ 小鼠中，CD11B⁺ 髓系细胞依然保持最高 FDG 摄取，证明髓系高糖摄取**不依赖适应性免疫信号**；此外，$\text{CD11B}^-\text{CD11C}^+\text{MHCII}^+\text{CD103}^+\text{LY6C}^-$ 的 **cDC1 树突状细胞** FDG 摄取介于 CD11B⁺ 髓系细胞之下、癌细胞与非髓系免疫细胞之上。
- **Panel i–k（Seahorse XFe96 胞外通量验证，$n=5$）**：将刚从体内分选出的细胞以 $2\times 10^5$ 活细胞/孔接种于含 $10\text{ mM}$ 葡萄糖、$1\text{ mM}$ 丙酮酸钠、$2\text{ mM}$ 谷氨酰胺的 Seahorse 培养基中进行线粒体压力测试（寡霉素 O $1\text{ }\mu\text{M}$、FCCP $2\text{ }\mu\text{M}$、鱼藤酮/抗霉素 A $0.5\text{ }\mu\text{M}$）。结果显示，**F4/80⁺ TAM 的基础线粒体耗氧率（OCR，约 $95\text{ pmol/min}$）与基础糖酵解酸化率（ECAR，约 $20\text{ mpH/min}$）均显著高于 CD45⁻ 癌细胞与 CD4⁺/CD8⁺ T 细胞**（$*P<0.05$，$**P<0.01$），从功能通量层面直接确证 TAM 在离体瞬间仍保持着最旺盛的**双引擎（糖酵解 + 氧化磷酸化）代谢活性**。

---

### 3.3 Figure 3：mTORC1 信号与细胞内在代谢转录程序驱动葡萄糖摄取分化

![reinfeld2021_fig3](../attachments/Zotero/reinfeld2021Cellprogrammed/reinfeld2021_fig3.webp)

**核心结论**：髓系细胞（尤其是 TAM）在人 ccRCC 与小鼠肿瘤中具有最高的 mTORC1（pS6）活性及独特的葡萄糖代谢转录程序（高表达 `Slc2a1`、`Hk2`、`Hk3`）；雷帕霉素抑制 mTORC1 可显著下调 TAM 的 HK1/HK2 蛋白水平、降低髓系与癌细胞的 FDG 摄取及髓系 OCR/ECAR。

- **Panel a–c（人 ccRCC 与小鼠 MC38 的 mTORC1 活性图谱）**：以核糖体蛋白 S6 磷酸化（$\text{pS6}^{\text{Ser235/236}}$）作为 mTORC1 活性读出。在配对人 PBMC 与 ccRCC 标本（$n=4$ 患者，a–b）中，肿瘤浸润 $\text{CD11B}^+\text{CD14}^+$ 髓系细胞与 $\text{CD45}^-\text{CA9}^+$ 癌细胞的 pS6 水平均显著高于外周血 PBMC 对应亚群及肿瘤内 $\text{CD3}^+$ T 细胞；在小鼠 MC38 肿瘤（$n=4$，c）中，**TAM 的 pS6 MFI（约 41）高居榜首**，约为 CD45⁻ 癌细胞与 $\text{F4/80}^{\text{lo}}$ 髓系细胞（约 12）的 **3.4 倍**，约为 CD8⁺/CD4⁺ T 细胞（约 5）的 **8 倍**（CT26 模型见 Extended Data Fig. 7a）。
- **Panel d–e（体内雷帕霉素处理对 pS6 与 FDG 摄取的影响）**：连续 4 天腹腔注射雷帕霉素（$2\text{ mg/kg/day}$）在不改变肿瘤重量及 TIF 葡萄糖/谷氨酰胺/乳酸浓度的前提下（Extended Data Fig. 7b, c），强力抑制各群细胞 pS6（d），并**显著降低 CD11B⁺ 髓系细胞（$*P<0.05$）与 CD45⁻ 癌细胞（$**P<0.01$）的体内 FDG 摄取**（e，整合 3 次独立实验，$n=8\text{–}15$）。同时，雷帕霉素降低了总 CD45⁺ 与 T 细胞浸润、癌细胞与 T 细胞的 Ki67 增殖率及 TAM 细胞体积（FSC），并削弱了 CD8⁺ T 细胞的功能活化，但未改变髓系细胞对 OT-I T 细胞的体外抑制能力（Extended Data Fig. 7d–n）。
- **Panel f–h（雷帕霉素处理后的 Seahorse 代谢通量，$n=3\text{–}5$）**：体内雷帕霉素预处理后，唯有 **CD11B⁺ 髓系细胞的离体基础 ECAR 与 OCR 均显著下降（$*P<0.05$）**，而癌细胞与 T 细胞未见显著变化，进一步凸显髓系代谢对 mTORC1 信号的高度依赖性。
- **Panel i（768 代谢基因 NanoString 转录组 PCA 分析，$n=3$，GEO: GSE165223）**：流式分选 MC38 中的 5 大亚群（CD45⁻、TAM、M-MDSC、CD8⁺、CD4⁺）进行 768 个代谢通路基因的 NanoString 定量。仅基于代谢基因表达的 PCA（Dim1 解释 $30\%$，Dim2 解释 $27\%$）与无监督层次聚类便将样本完美按**细胞谱系身份**彻底分离，证明各谱系拥有截然不同的**细胞内在代谢转录程序**（Extended Data Fig. 8）：
  - **TAM / M-MDSC**：富集葡萄糖代谢通路，高表达 `Slc2a1`（GLUT1）以及糖酵解限速酶基因 **`Hk2` 与 `Hk3`**；
  - **CD45⁻ 癌细胞**：富集氨基酸、脂质代谢及信号通路，高表达 `Slc2a1`、`Mycn`、`Atf4`、`Slc7a5`、`Gls2`、`Asns`、`Aspa`、`Pycr1`；
  - **CD8⁺ / CD4⁺ T 细胞**：特异性高表达高亲和力葡萄糖转运体 **`Slc2a3`（GLUT3）**，CD8⁺ T 细胞同时富集核苷酸代谢基因。
- **Panel j–m（雷帕霉素对关键代谢酶与营养转运体蛋白水平的调控，$n=4\text{–}5$）**：流式蛋白定量精准揭示了 mTORC1 调控糖/氨基酸摄取的分子执行器：
  - **HK1（j）**：广泛表达，雷帕霉素普遍下调各群（尤其是 TAM、CD8⁺、CD4⁺）的 HK1；
  - ⭐ **HK2（k）**：基线水平在 **TAM 中最高（MFI 约 68）**，且**雷帕霉素几乎特异性地大幅下调 TAM 的 HK2（降至约 42，$***P<0.001$）**，而对 GLUT1 蛋白表达无影响（Extended Data Fig. 9f）——这完美解释了为何 TAM 具有最高 FDG 磷酸化捕获能力且对雷帕霉素最敏感；
  - **CD71（转铁蛋白受体，l）与 CD98（氨基酸转运体 SLC3A2 重链，m）**：基线在 **CD45⁻ 癌细胞中最高**，雷帕霉素大幅下调癌细胞（及 TAM）的 CD71 与 CD98 蛋白表达，为后续解析谷氨酰胺摄取调控埋下伏笔。

![reinfeld2021_illust3_mtorc1_transcriptional_program](../attachments/Zotero/reinfeld2021Cellprogrammed/reinfeld2021_illust3_mtorc1_transcriptional_program.webp)

> [!tip] 原理插图导读：mTORC1 信号驱动 TME 三大细胞群的内在代谢程序分化
> - 该图横向对比了 TME 中三大主力细胞群的跨膜转运体配置、胞内信号中枢与转录效应器：
>   - **髓系细胞（左）**以 `GLUT1` + 极高 `mTORC1/pS6` + 高 `HK2/HK3` 构建出全 TME 最强的葡萄糖磷酸化捕获与双引擎产能系统，雷帕霉素通过精准打击 HK1/HK2 削弱其 FDG 摄取与 OCR/ECAR。
>   - **癌细胞（中）**在中等 mTORC1 驱动下高表达 `MYCN`/`ATF4` 及 `CD98`/`CD71`/`Gls2`/`Asns`/`Aspa`/`Pycr1`，专精谷氨酰胺回补与长链脂肪酸摄取；有趣的是，雷帕霉素虽然下调了癌细胞的 CD71/CD98 和氨基酸相关转录，却**代偿性上调了癌细胞的糖酵解 mRNA 转录**（Extended Data Fig. 9a–e），揭示了谷氨酰胺/mTORC1 与糖酵解之间的交叉负反馈。
>   - **浸润 T 细胞（右）**凭借高亲和力 `GLUT3`（$K_m$ 低于 GLUT1 `[背景补充]`）维持着超越静息脾 T 细胞的葡萄糖摄取与核苷酸合成程序。

```mermaid
flowchart TD
    subgraph Myeloid["髓系细胞 (TAM / M-MDSC)"]
        M1["高 mTORC1 活性 (pS6 最高)"] --> M2["高表达 Slc2a1 (GLUT1) + Hk2 / Hk3"]
        M2 --> M3["单细胞 FDG 摄取最高<br/>基础 OCR & ECAR 最高"]
    end
    subgraph Cancer["癌细胞 (CD45-)"]
        C1["中等 mTORC1 活性 + 高 MYCN / ATF4"] --> C2["高表达 CD98 (Slc7a5) / CD71 / Gls2 / Asns / Aspa / Pycr1"]
        C2 --> C3["单细胞 & 全瘤 18F-Gln 与棕榈酸摄取最高"]
        C3 -.->|"代谢制动: 抑制糖酵解基因与葡萄糖摄取"| C4["基础葡萄糖摄取低于髓系细胞"]
    end
    subgraph Tcell["浸润 T 细胞 (CD8+ / CD4+)"]
        T1["较低 pS6 + 高表达 Slc2a3 (GLUT3)"] --> T2["富集核苷酸合成基因"]
        T2 --> T3["FDG 摄取 > 脾 T 细胞, ≈ 癌细胞"]
    end
    R["雷帕霉素 (Rapamycin 2 mg/kg × 4d)"] -->|"抑制 HK1/HK2"| M1
    R -->|"下调 CD71/CD98, 锐减 18F-Gln"| C1
    V["V9302 (谷氨酰胺转运抑制剂)"] -->|"阻断谷氨酰胺摄取, 解除代谢制动"| C3
    V ==>|"全 TME 细胞 FDG 摄取全面跃升"| M3 & C4 & T3
```

---

### 3.4 Figure 4：谷氨酰胺与脂质定向分配至癌细胞，V9302 解除谷氨酰胺对葡萄糖摄取的制动

![reinfeld2021_fig4](../attachments/Zotero/reinfeld2021Cellprogrammed/reinfeld2021_fig4.webp)

**核心结论**：与葡萄糖相反，谷氨酰胺（$^{18}\text{F}$-Gln）与长链脂肪酸（C16 BODIPY）在单细胞与全瘤水平上均高度定向分配至癌细胞；用 **V9302** 阻断谷氨酰胺摄取后，全 TME 所有细胞群的葡萄糖摄取反而全面飙升，一锤定音地证伪了“TME 葡萄糖物理耗竭假说”。

- **Panel a–b（谷氨酰胺代谢主控转录因子 `Mycn` 与 `Atf4` 定量，$n=3$）**：MC38 的 CD45⁻ 癌细胞高表达驱动谷氨酰胺分解代谢的核心转录因子 **`Mycn`**（约 600 normalized counts，免疫细胞几乎不表达）与 **`Atf4`**（约 7,000 vs. 免疫细胞约 2,800–4,000），同时伴随 `Gls2`、`Asns`、`Aspa`、`Pycr1`、`Slc7a5` 的特异性高表达。
- **Panel c–e（$^{18}\text{F}$-Gln PET 显像、放射自显影与单细胞定量，$n=4$）**：皮下 MC38 肿瘤呈强烈 $^{18}\text{F}$-Gln 浓聚（c, d）。分选计数结果与 FDG 截然反转：**CD45⁻ 癌细胞的单细胞 $^{18}\text{F}$-Gln 亲和力（约 $620\text{ CPM}/10^6$ cells）显著高于 CD45⁺ 免疫细胞（约 $260\text{ CPM}/10^6$ cells，$**P<0.01$）**（e）。该格局在 CT26、Renca 与 AOM/DSS 自发结直肠癌中完全一致（Extended Data Fig. 10d–f）。此外，离体荧光棕榈酸（C16 BODIPY，$1\text{ }\mu\text{M}$）摄取同样由 CD45⁻ 癌细胞独占鳌头（Extended Data Fig. 10a–c）。
  - 谷氨酰胺进入癌细胞后的核心回补（anaplerosis）生化路径 `[背景补充]`：
    $$\text{L-Glutamine} + \text{H}_2\text{O} \xrightarrow{\text{GLS / GLS2}} \text{L-Glutamate} + \text{NH}_4^+ \xrightarrow{\text{GLUD1 / 转氨酶}} \alpha\text{-KG} \longrightarrow \text{TCA 循环}$$
- **Panel f（雷帕霉素对 $^{18}\text{F}$-Gln 摄取的打击，$n=5$）**：雷帕霉素（$2\text{ mg/kg}$ × 4 天）使 CD45⁻ 癌细胞的 $^{18}\text{F}$-Gln 摄取暴跌约 **75%**（从约 $1,350$ 降至约 $310\text{ CPM}/10^6$ cells，$***P<0.001$），同时显著降低 CD11B⁺ 髓系细胞的 $^{18}\text{F}$-Gln 摄取（$**P<0.01$），与 Fig. 3m 中 CD98 下调高度吻合。
- **Panel g–h（V9302 阻断谷氨酰胺转运后的“跷跷板”反转效应）**：
  - 单次高剂量 V9302（$75\text{ mg/kg}$，$^{18}\text{F}$-Gln 注射前 $3\text{ h}$ 腹腔给药，$n=5$，g）广泛且剧烈地阻断了全瘤、CD45⁻ 癌细胞（降幅超 70%，$**P<0.01$）及 CD45⁺ 免疫细胞（$**P<0.01$）的 $^{18}\text{F}$-Gln 摄取；
  - ⭐ **决定性证伪实验（h）**：连续 5 天每日两次给予 V9302（$25\text{ mg/kg}$ b.i.d.，$n=4\text{–}8$）后测定 FDG 摄取，发现**脾细胞、CD45⁻ 癌细胞（$**P<0.01$）、CD11B⁺ 髓系细胞（$P=0.08$，呈大幅上升趋势）、CD4⁺/CD8⁺ T 细胞（$*P<0.05$）以及 Other CD45⁺ 免疫细胞（$*P<0.05$）的葡萄糖摄取竟然全面跃升！** 这证明：(1) 谷氨酰胺摄取/代谢在活体 TME 中**主动抑制（restrain）**了葡萄糖摄取；(2) TME 间质液中的葡萄糖绝非物理限制因素——只要解除谷氨酰胺代谢的细胞内在制动，所有细胞都能立刻大幅提高葡萄糖消耗。
  - **V9302 的免疫微环境双面性（Extended Data Fig. 10g–j）**：V9302 虽显著缩小了 MC38 肿瘤质量，但也同时减少了 T 细胞浸润并**增加了 M2 样（$\text{CD11C}^{\text{lo}}\text{CD206}^{\text{hi}}$）TAM 的比例**，提示单纯阻断谷氨酰胺转运可能引发免疫微环境的复杂重塑，需谨慎联合免疫策略。
- **Panel i–j（全瘤总营养贡献度核算）**：
  - **全瘤 FDG 总信号（i，$n=10$）**：CD45⁻ 癌细胞占约 **65%（约 2/3）**，CD11B⁺ 髓系细胞占约 **30%（约 1/3）**，CD3⁺ T 细胞与其他 CD45⁺ 免疫细胞合计不足 5%；
  - **全瘤 $^{18}\text{F}$-Gln 总信号（j，$n=5$）**：CD45⁻ 癌细胞独占超过 **85%**，髓系与其他免疫细胞合计不足 15%。
- **Panel k（整合机制模型）**：精炼总结了 Baseline、mTORC1 inhibition（Rapamycin）与 Glutamine uptake inhibition（V9302）三种状态下，癌细胞与髓系细胞之间的营养分配切换。

![reinfeld2021_illust4_v9302_therapeutic_reprogramming](../attachments/Zotero/reinfeld2021Cellprogrammed/reinfeld2021_illust4_v9302_therapeutic_reprogramming.webp)

> [!tip] 原理插图导读：谷氨酰胺阻断（V9302）重塑 TME 营养分配与临床 PET/治疗启示
> - **上排三态演化**：清晰对比了基线稳态（癌细胞高耗 Gln + 髓系细胞高耗 Glc）、雷帕霉素双抑（mTORC1 阻断使两类细胞营养摄取普遍下调）以及 V9302 解除代谢制动（阻断 Gln 摄取后，癌细胞、髓系细胞与 T 细胞葡萄糖摄取全面反弹）三大状态。
> - **下排转化警示**：左侧提醒 V9302 虽能抑瘤但伴随 T 细胞减少与 M2 样 TAM 升高；右侧点明本研究对临床核医学的直接冲击——**髓系免疫细胞贡献了约 30% 的肿瘤 FDG-PET 信号**，这不仅解释了为何肿瘤内部存在 FDG 显像异质性，更合理解释了炎症细胞远多于恶性 Reed-Sternberg 细胞的**霍奇金淋巴瘤（Hodgkin's lymphoma）为何呈现极高的临床 FDG-PET 浓聚**。

---

## 四、TME 核心细胞亚群代谢表型与干预响应全景对比表

| 评估维度 | 髓系细胞：TAM（$\text{F4/80}^{\text{hi}}\text{CD68}^+\text{CD206}^{\text{hi}}$） | 髓系细胞：M-MDSC（$\text{LY6G}^-\text{LY6C}^{\text{hi}}$ / $\text{GR1}^+$） | 树突状细胞：cDC1（$\text{CD11B}^-\text{CD11C}^+\text{CD103}^+$） | 浸润 T 细胞（$\text{CD4}^+/\text{CD8}^+$） | 癌细胞（$\text{CD45}^-$ / $\text{EPCAM}^+$ / $\text{THY1.1}^+$） |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **单细胞 FDG 摄取排序** | **第 1 梯队（最高）** | **第 1 梯队（极高，与 TAM 相当）** | **第 2 梯队**（低于 $\text{CD11B}^+$，高于癌细胞） | **第 3 梯队**（显著高于脾 T 细胞，$\approx$ 癌细胞） | **第 3 梯队**（显著低于免疫细胞，约 TAM 的 1/2–1/5） |
| **全瘤 FDG 总贡献（MC38）** | 与 M-MDSC 等 $\text{CD11B}^+$ 合计 **~30%（约 1/3）** | 计入 $\text{CD11B}^+$（~30%） | 原文未单独拆分（计入 Other $\text{CD45}^+$，<5%） | **< 5%**（极低，因数量占比小） | **~65%（约 2/3）**（依赖细胞数量优势） |
| **单细胞 $^{18}\text{F}$-Gln 摄取** | 低（$\text{CD45}^+$ 整体低于癌细胞） | 低（计入 $\text{CD11B}^+$） | 原文未报告 | 低（显著低于癌细胞） | **绝对最高**（约为 $\text{CD45}^+$ 的 2.4 倍） |
| **全瘤 $^{18}\text{F}$-Gln 总贡献** | $\text{CD11B}^+$ 整体 **< 10%** | 计入 $\text{CD11B}^+$ | 原文未单独拆分 | **< 3%** | **> 85%**（单细胞与全瘤双重垄断） |
| **离体棕榈酸（C16 BODIPY）** | 低于癌细胞 | 低于癌细胞 | 原文未报告 | 最低 | **单细胞与全瘤均最高** |
| **mTORC1 活性（pS6 MFI）** | **最高**（MC38 ~41；人 ccRCC $\text{CD11B}^+\text{CD14}^+$ 最高） | 中等（MC38 $\text{F4/80}^{\text{lo}}$ ~12） | 原文未报告 | 较低（MC38 ~5；人 ccRCC $\text{CD3}^+$ 低） | 中等（MC38 ~12；人 ccRCC $\text{CA9}^+$ 高） |
| **基础 OCR / ECAR（Seahorse）** | **最高**（OCR ~95 pmol/min；ECAR ~20 mpH/min） | 原文未单独测（包含于 $\text{CD11B}^+$ 高通量群） | 原文未报告 | 较低（OCR ~30；ECAR ~10） | 较低（OCR ~27；ECAR ~8） |
| **核心转录与蛋白特征** | 高 `Slc2a1`(GLUT1)、**`Hk2`/`Hk3`**、HK2 蛋白最高 | 富集葡萄糖通路、高 `Slc2a1`/`Hk2`/`Hk3` | 原文未报告转录组 | 高 **`Slc2a3`(GLUT3)**；$\text{CD8}^+$ 富集核苷酸基因 | 高 **`Mycn`/`Atf4`**、`Gls2`/`Asns`/`Aspa`/`Pycr1`、**CD98/CD71 最高** |
| **Rapamycin 响应**（$2\text{ mg/kg}$ × 4d） | pS6↓、体积↓、**HK1/HK2↓↓**、FDG↓、OCR/ECAR↓、$^{18}\text{F}$-Gln↓ | pS6↓、$\text{CD11B}^+$ 整体 FDG↓、OCR/ECAR↓ | 原文未报告 | 浸润↓、Ki67↓、HK1↓、功能活化↓；FDG/OCR/ECAR 无显著变化 | pS6↓、Ki67↓、**CD71/CD98↓↓**、**$^{18}\text{F}$-Gln 暴跌 ~75%**、FDG↓、糖酵解 mRNA 代偿↑ |
| **V9302 响应**（$25\text{ mg/kg}$ b.i.d. × 5d / $75\text{ mg/kg}$） | $^{18}\text{F}$-Gln↓、**FDG 上升趋势（$P=0.08$）**、**M2 样 TAM 比例↑** | 计入 $\text{CD11B}^+$ | 原文未报告 | **FDG 显著↑（$*P<0.05$）**，但肿瘤 T 细胞浸润↓ | $^{18}\text{F}$-Gln 暴跌 >70%、**FDG 显著↑（$**P<0.01$）**、肿瘤质量↓ |

> [!warning] 严格参数核查提示：V9302 vs. CB-839
> **本文仅使用了谷氨酰胺转运体（ASCT2 等）小分子抑制剂 V9302，并未在实验中使用谷氨酰胺酶（GLS1）抑制剂 CB-839（原文未报告 CB-839 实验数据）。**
> `[背景补充]` 在肿瘤免疫代谢转化研究中，三类谷氨酰胺靶向药物的机制与免疫结局存在重要差异：
> 1. **V9302**（本文，Schulte et al., *Nat. Med.* 2018）：阻断谷氨酰胺跨膜转运（最初报道靶向 ASCT2/SLC1A5，后续研究提示亦涉及 SLC38A2/LAT1 抑制），本文显示其可缩瘤并解除全 TME 葡萄糖摄取制动，但伴随 T 细胞浸润下降与 M2 样 TAM 增加；
> 2. **CB-839（Telaglenastat）**（Zhou et al., 2017，原文 Ref. 21）：选择性抑制线粒体谷氨酰胺酶 GLS1，导致胞内谷氨酰胺池扩大（因此 $^{18}\text{F}$-Gln PET 信号上升而非下降），抑制肿瘤增殖；
> 3. **JHU083（DON 肿瘤微环境激活前药）**（Leone et al., *Science* 2019，原文 Ref. 9）：广谱抑制谷氨酰胺利用酶，在抑制癌细胞糖酵解与氧化代谢的同时，促使 CD8⁺ T 细胞上调乙酸代谢与氧化磷酸化、向长寿高活性表型分化，并重编程 TAM/MDSC，在免疫治疗联合中展现出更强的正向免疫协同。

---

## 五、深度机制思考、临床转化意义与研究局限

### 5.1 为何“高糖酵解肿瘤”仍与免疫抑制密切相关？

既然 Reinfeld 等人证明 TME 中的葡萄糖并未耗竭，那么如何解释临床上广泛存在的“高糖酵解肿瘤（如高 FDG-PET 摄取、高 LDHA 表达）往往对免疫检查点阻断（ICB）或过继性 T 细胞治疗（ACT）耐药”这一现象？作者在讨论部分给出了极具深度的替代性机制框架：
1. **微环境酸化与代谢副产物毒害**：高糖酵解产生高达 $12\text{–}23\text{ mM}$ 的乳酸与质子（Fig. 1a, b），乳酸积聚、微环境酸化与缺氧直接重编程免疫细胞的内在表观与转录状态，而非靠“抢光葡萄糖”起作用。
2. **糖酵解癌细胞主动招募并极化免疫抑制性髓系细胞**：癌细胞糖酵解转录程序（如通过 CEBPB 异构体、G-CSF/GM-CSF 分泌，Li et al., *Cell Metab.* 2018，原文 Ref. 25）直接驱动 MDSC 与 TAM 招募；而高糖酵解的 TAM 反过来诱导肿瘤血管异常化与组织缺氧（Wenes et al., *Cell Metab.* 2016；Jeong et al., *Cancer Res.* 2019，原文 Ref. 27–28），形成“癌细胞糖酵解 → 招募高糖耗 TAM → 加剧缺氧与免疫抑制”的正反馈恶循环。

### 5.2 临床 PET 影像与精准代谢治疗的范式重构

```mermaid
flowchart LR
    A["临床 FDG-PET 高摄取信号"] --> B["传统误读: 100% 反映癌细胞恶性增殖"]
    A --> C["Reinfeld 2021 修正解码"]
    C --> D["~65% 来自癌细胞<br/>~30% 来自浸润髓系细胞 (TAM/M-MDSC)"]
    D --> E["解释霍奇金淋巴瘤极高 FDG 摄取<br/>(大量炎症细胞 vs 极少恶性细胞)"]
    D --> F["解释免疫治疗后的假性进展 (Pseudoprogression)<br/>髓系炎症浸润导致 FDG 暂时升高"]
    G["18F-Gln PET 显像"] --> H["超过 85% 特异性定位于癌细胞<br/>有望成为比 FDG 更纯粹的肿瘤负荷与靶向药效探针"]
```

- **影像诊断革新**：FDG-PET 信号混杂了约 30% 的髓系免疫贡献，因此在评估免疫治疗早期疗效时，髓系细胞大量浸润可能导致 FDG 摄取不降反升（假性进展）；而 **$^{18}\text{F}$-Gln PET** 超过 85% 的信号源自癌细胞本身，具备成为**更纯粹的肿瘤细胞特异性代谢成像探针**的潜力。
- **治疗策略启示**：
  - 靶向 **mTORC1（雷帕霉素及其类似物）** 虽然可同步削弱 TAM 糖代谢与癌细胞谷氨酰胺摄取，但也会抑制 T 细胞增殖与功能活化，单药用于免疫联合需精确优化给药窗口与剂量；
  - 靶向 **谷氨酰胺代谢** 可选择性打击高度依赖谷氨酰胺的癌细胞，同时释放 TME 中所有细胞（包括 T 细胞）利用葡萄糖的潜能；但鉴于 V9302 会升高 M2 样 TAM 比例，未来可将**谷氨酰胺阻断与抗髓系/CSF1R 抑制剂或 ICB 联用**，实现“断癌细胞粮道 + 解除髓系抑制 + 赋能 T 细胞”的协同增效 `[背景补充]`。

### 5.3 方法学局限与批判性审视

1. **未覆盖完整间质生态位**：CD45⁻ 组分除癌细胞外还包含少量肿瘤相关成纤维细胞（CAF）与血管内皮细胞（尽管作者通过 THY1.1⁺ 和 EPCAM⁺ 阳性分选排除了其对癌细胞主结论的干扰，但 CAF 与内皮细胞自身的体内 FDG/$^{18}\text{F}$-Gln 摄取未被单独定量，原文未报告）。
2. **解离时间窗口的潜在外排效应**：虽然作者排除了离体消化期间的二次摄取，但 $30\text{ min}$ 的 $37\,^\circ\text{C}$ 胶原酶消化对于非共价滞留型探针（如 $^{18}\text{F}$-Gln，其主要反映胞内游离谷氨酰胺池而非像 FDG-6-P 那样的不可逆磷酸化捕获）是否存在不同细胞间差异化的外排速率，仍值得在未来结合原位空间质谱成像（MALDI-MSI）加以交叉验证 `[背景补充]`。
3. **人源肿瘤体内放射性示踪的直接验证缺失**：出于伦理与临床操作限制，人 ccRCC 仅测定了 TIF 代谢物浓度（Fig. 1a）与 pS6 水平（Fig. 3a, b），并未直接进行人体术前 $^{18}\text{F}$-FDG/$^{18}\text{F}$-Gln 注射后分选 $\gamma$ 计数（原文未报告）。

---

## 六、高阶自测题（含折叠深度解析）

### 题目 1：单细胞尺度与全瘤尺度的“辛普森式”认知陷阱
在 MC38 肿瘤中，单细胞水平上 CD11B⁺ 髓系细胞的 FDG 摄取率显著高于 CD45⁻ 癌细胞，但为何全瘤总 FDG 信号中癌细胞仍占约 65%（2/3），而髓系细胞仅占约 30%（1/3）？如果某患者患的是霍奇金淋巴瘤（恶性细胞占比 <5%，炎症/髓系浸润细胞占比 >90%），这一比例会发生怎样的反转？

> [!success]- 参考答案与深度解析
> 1. **数学本质**：全瘤某亚群的总信号贡献等于**“单细胞平均摄取率 $u_i$ × 该亚群在全瘤中的细胞数量占比 $p_i$”**。在 MC38 肿瘤中，CD45⁻ 癌细胞占总细胞数的约 $69\%$（Fig. 1e），而 CD11B⁺ 髓系细胞约占 $25\%$（Fig. 2c）。虽然髓系细胞的单细胞摄取率显著高于癌细胞，但癌细胞凭借近 3 倍的数量优势，在乘积 $p_i \cdot u_i$ 上仍占据全瘤总 FDG 信号的约 $65\%$，而数量仅占四分之一的髓系细胞则以极高的单细胞效率贡献了不成比例的约 $30\%$。
> 2. **霍奇金淋巴瘤外推**：在经典型霍奇金淋巴瘤中，肿瘤组织绝大部分由炎症与髓系/免疫浸润细胞构成，恶性 Reed-Sternberg 细胞仅占极小比例（常 $<1\text{–}5\%$）。根据本研究公式 $f_i = \frac{p_i u_i}{\sum p_j u_j}$，此时免疫/髓系浸润细胞既拥有高 $u_i$ 又拥有极高 $p_i$，必然主导全瘤 FDG-PET 浓聚信号——这正是临床上霍奇金淋巴瘤 FDG-PET 呈强阳性且早期炎症消退即可见 PET 快速转阴的细胞代谢学解释。

### 题目 2：为何 V9302 实验被视为证伪“TME 葡萄糖物理耗竭假说”的决定性证据？
仅凭 Fig. 1a–b 的 TIF 质谱数据（测得葡萄糖 $0.2\text{–}8\text{ mM}$）能否完全排除“局部微区域（micro-niche）葡萄糖耗竭”的可能？Fig. 4h 的 V9302 实验是如何从因果逻辑上补上最后一块拼图的？

> [!success]- 参考答案与深度解析
> 1. **TIF 质谱的局限**：离心提取的 TIF 是全瘤间质液的空间平均值。批评者完全可以辩称：“尽管全瘤平均葡萄糖为 $1\text{–}5\text{ mM}$，但在远离血管的微米级微生态位中，葡萄糖可能已被癌细胞局部耗竭，导致其中的 T 细胞处于饥饿状态。”
> 2. **V9302 的决定性因果证伪**：如果 TME 葡萄糖真的处于“供应上限已被吃满”的物理受限状态，那么无论施加何种药物，全瘤细胞整体的葡萄糖摄取总额都不可能进一步大幅跃升（顶多是一群细胞少吃、另一群细胞多吃的零和转移）。然而，Fig. 4h 清晰表明：用 V9302 阻断谷氨酰胺转运后，**癌细胞、髓系细胞、CD4⁺/CD8⁺ T 细胞及其他 CD45⁺ 免疫细胞的单细胞 FDG 摄取同步全面上升**！这种“全员齐涨”的非零和现象直接证明，TME 葡萄糖池原本存在充足的未动用余量，基线状态下各细胞之所以没有摄取更多葡萄糖，并非因为“没糖可吃”，而是因为**谷氨酰胺代谢在细胞内部主动抑制了葡萄糖摄取程序**。

### 题目 3：方法学排伪——为何 2-NBDG 不能替代 $^{18}\text{F}$-FDG？
许多经典免疫代谢论文使用荧光探针 2-NBDG 在流式细胞术中评估单细胞葡萄糖摄取。请结合 Reinfeld et al. (2021) Extended Data Fig. 3 与生化原理，说明 2-NBDG 的核心缺陷以及本研究如何用共注射实验证实这一缺陷。

> [!success]- 参考答案与深度解析
> 1. **共注射直接证伪（Extended Data Fig. 3f–h）**：作者将 2-NBDG（$500\text{ ng}$）与 $^{18}\text{F}$-FDG 同时球后共注射入同一只小鼠体内，40 分钟后流式分选出 2-NBDG 荧光最亮（$\text{2-NBDG}^{\text{hi}}$）与最暗（$\text{2-NBDG}^{\text{lo}}$）的脾脏 T 细胞进行 $\gamma$ 计数。结果显示，两群细胞的真实 $^{18}\text{F}$-FDG 放射性计数毫无统计学差异，证明 2-NBDG 荧光信号与真实活体葡萄糖摄取完全脱钩。
> 2. **生化机制缺陷 `[背景补充]`**：与仅在 C2 位以极小氟原子取代羟基的 $^{18}\text{F}$-FDG 不同，2-NBDG 携带庞大的 NBD 荧光发色团（分子量几乎是葡萄糖的两倍），不仅难以被经典 GLUT 转运体以生理亲和力正常转运，且在胞内难以被己糖激酶有效磷酸化滞留，其荧光信号易受非特异性跨膜渗透、胞吞、胞内 pH 淬灭及自发荧光干扰，因而在复杂 TME 中极易产生系统性误判。

### 题目 4：mTORC1 抑制（Rapamycin）对糖酵解调控的“转录-蛋白-功能”解偶联现象
在雷帕霉素处理 MC38 小鼠后，CD45⁻ 癌细胞的糖酵解相关 mRNA 转录本反而**上调**（Extended Data Fig. 9），GLUT1 蛋白水平未变（Extended Data Fig. 9f），但癌细胞的体内 FDG 摄取却显著**下降**（Fig. 3e）；而 TAM 的 FDG 摄取、ECAR 与 OCR 均显著下降。请从酶学限速步骤与代谢互作角度解析这一现象。

> [!success]- 参考答案与深度解析
> 1. **FDG 捕获的限速酶瓶颈**：FDG 在胞内的放射性滞留不仅依赖 GLUT1 跨膜转运，更高度依赖**己糖激酶（HK1/HK2）的磷酸化捕获**。流式蛋白定量（Fig. 3j, k）显示，尽管雷帕霉素未下调 GLUT1 蛋白，却降低了多群细胞的 HK1 蛋白，并**特异性大幅下调了 TAM 的 HK2 蛋白**，直接卡住了葡萄糖/FDG 进入糖酵解的第一道不可逆磷酸化阀门。
> 2. **转录上调的代偿本质**：雷帕霉素强力抑制了癌细胞的 CD98（Fig. 3m）及谷氨酰胺摄取（Fig. 4f，暴跌 ~75%），同时下调氨基酸代谢基因；癌细胞因谷氨酰胺断供而触发了类似 V9302 效应的**糖酵解 mRNA 代偿性转录上调**（Extended Data Fig. 9）。但由于雷帕霉素同时抑制了 mTORC1 下游的蛋白翻译（pS6↓）与 HK1 蛋白水平，这种转录层面的代偿未能转化为实际的 FDG 磷酸化捕获增量，最终仍表现为体内 FDG 摄取下降。

### 题目 5：从肿瘤免疫治疗转化角度设计基于 Reinfeld 2021 的联合用药方案
如果你是一名肿瘤免疫代谢转化医学研究员，基于本研究揭示的“髓系高糖耗 + 癌细胞高谷氨酰胺耗 + V9302 诱导 M2 样 TAM 上升且减少 T 细胞浸润”的发现，你会如何设计更优的代谢-免疫联合治疗方案，并选择何种无创影像生物标志物监测疗效？

> [!success]- 参考答案与深度解析
> 1. **精准联合治疗设计 `[背景补充]`**：
>    - **第一轴（选择性打击癌细胞营养命门）**：采用谷氨酰胺代谢阻断剂（优先考虑能改善而非削弱 T 细胞功能的策略，如肿瘤微环境激活的谷氨酰胺拮抗剂前药 JHU083，或在短期脉冲式 V9302 给药窗口内解除 TME 葡萄糖摄取制动）。
>    - **第二轴（逆转髓系免疫抑制与 M2 极化）**：鉴于 V9302 会升高 M2 样 TAM 比例，且 TAM 本身是 TME 最高 mTORC1 与最高葡萄糖消耗群，可联合 **CSF1R 抑制剂**（清除或重极化 M2 样 TAM）、**PI3K$\gamma$ 抑制剂**（选择性靶向髓系细胞而非 T 细胞的 PI3K-mTOR 轴）或 **抗 PD-1/PD-L1 免疫检查点阻断**，防止髓系免疫抑制抵消谷氨酰胺阻断带来的抗肿瘤收益。
> 2. **双探针无创 PET 伴随诊断**：
>    - 使用 **$^{18}\text{F}$-Gln PET** 监测**癌细胞本身**的靶点结合与早期代谢杀伤（>85% 癌细胞特异性，避免免疫细胞干扰）；
>    - 将 **$^{18}\text{F}$-FDG PET** 的变化结合肿瘤活检髓系浸润比例共同解读，避免将免疫/髓系细胞活化导致的 FDG 信号反弹误判为肿瘤进展（假性进展）。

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
