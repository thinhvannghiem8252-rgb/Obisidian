---
title: Macropinocytosis of protein is an amino acid supply route in Ras-transformed cells
tags:
- Literature/TumorMetabolism
- 肿瘤代谢/营养摄取
- 肿瘤代谢/氨基酸代谢
- 信号通路/Ras致癌通路
- 实验技术/稳定同位素示踪
- 肿瘤类型/胰腺导管腺癌
authors:
- Cosimo Commisso
- Shawn M Davidson
- Rengin G Soydaner-Azeloglu
- Seth J Parker
- Jurre J Kamphorst
- Sean Hackett
- Elda Grabocka
- Michel Nofal
- Jeffrey A Drebin
- Craig B Thompson
- Joshua D Rabinowitz
- Christian M Metallo
- Matthew G Vander Heiden
- Dafna Bar-Sagi
journal: Nature
year: 2013
doi: 10.1038/nature12138
status: 精读完成
related: []
collections:
- 肿瘤代谢/2. 核心代谢通路重构：营养摄取、氨基酸、脂质与核苷酸
citekey: commisso2013Macropinocytosis
zotero-key: K8CFPBJA
zotero_uri: zotero://select/library/items/K8CFPBJA
published: '2013-05-30'
---

# Macropinocytosis of protein is an amino acid supply route in Ras-transformed cells

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/K8CFPBJA)
> - **PDF 附件**：[Commisso et al. - 2013 - Macropinocytosis of protein is an amino acid supply route in Ras-transformed cells.pdf](zotero://open-pdf/library/items/8PI7B52W)
> - **Citekey**：`@commisso2013Macropinocytosis`

---

> [!abstract] 核心科学突破与历史定位
> 本文由纽约大学医学院 Dafna Bar-Sagi 团队联合 MIT（Matthew G. Vander Heiden）、UCSD（Christian M. Metallo）、普林斯顿大学（Joshua D. Rabinowitz）及 MSKCC（Craig B. Thompson）发表于 *Nature*（2013 年 5 月 30 日，Vol. 497, pp. 633–637）。研究首次确立了==致癌 Ras 激活的[[巨胞饮作用|Macropinocytosis]]并非伴随细胞转化的被动形态学副产物，而是肿瘤细胞在游离氨基酸贫瘠微环境中摄取胞外蛋白质（以血清白蛋白为主）、经溶酶体蛋白水解生成游离氨基酸（特别是[[谷氨酰胺|Glutamine]]）并汇入中心碳代谢的专属性营养供给通路== ⭐。这一发现将传统以单分子跨膜转运蛋白为核心的“小分子营养摄取范式”，拓展至“大分子胞吞—溶酶体分解—中心碳代谢回补”的全新代谢维度，为靶向 $KRAS$ 突变型[[胰腺导管腺癌|Pancreatic Ductal Adenocarcinoma (PDAC)]]奠定了代谢干预的药理学基础。

---

## 一、研究背景、核心科学问题与实验体系全景

### 1.1 历史悬案：从“膜皱褶现象”到“大分子营养生态位”

早在 1986 年，Dafna Bar-Sagi 与 James R. Feramisco 即在 *Science* 报道显微注射致癌 Ras 蛋白可在静止期成纤维细胞中迅速诱导质膜皱褶（membrane ruffling）与液相胞饮（fluid-phase pinocytosis）。然而此后近三十年间，该现象的生物学功能始终悬而未决：既有研究几乎全部局限于外源过表达系统，既未证实内源性致癌 *RAS* 突变肿瘤细胞在体外与体内是否维持高水平巨胞饮，更未阐明这种耗能的细胞骨架重塑过程究竟如何赋予肿瘤细胞增殖或存活优势。

从生理流体成分视角审视，哺乳动物细胞外液（extracellular fluid）中约 **70%** 的可溶性溶质为蛋白质，其中含量最丰富的是[[血清白蛋白|Serum Albumin]]（生理浓度约 $2\ \text{g}/100\ \text{mL}$，即 $2\%$）。与此同时，致癌 *RAS* 驱动的肿瘤（尤其 PDAC）高度依赖外源谷氨酰胺进行[[三羧酸循环回补|TCA Cycle Anaplerosis]]与大分子生物合成，但实体瘤内部血供匮乏且代谢消耗剧烈，游离谷氨酰胺极度枯竭。

如果把传统依赖 [[SLC1A5|ASCT2]] 等氨基酸转运蛋白的小分子摄取比作“高并发但受限于槽位与胞外浓度的单分子检票口”，那么巨胞饮则构成了一种**非选择性、大口径的液相批量吞咽管道**：当游离氨基酸在肿瘤间质中枯竭时，细胞直接将高浓度的胞外白蛋白整体吞入[[巨胞饮体|Macropinosome]]，借道溶酶体蛋白水解机器将其拆解为完整的游离氨基酸库，从而绕过游离氨基酸的浓度瓶颈。

### 1.2 全文实验模型、关键试剂与质谱参数总表（零幻觉核对）

为便于横向追踪每一项机制结论的实验边界，下表汇总了本文正文、Methods Summary 与 Full Methods 中的全部核心模型、浓度剂量与分析参数（凡原文未提及之细节均严格标注“原文未报告”）：

| 维度 | 模型 / 试剂 / 仪器 | 具体基因型 / 规格与精确工作参数 | 主要用途与对应图表 |
| :--- | :--- | :--- | :--- |
| **人源胰腺癌细胞** | MIA PaCa-2 vs BxPC-3 | MIA PaCa-2：纯合 $KRAS^{\text{G12C}}$（DMEM + $10\%$ FBS）；BxPC-3：野生型 $KRAS$（RPMI + $1\ \text{mM}$ 丙酮酸钠 + $10\%$ FBS） | 内源 $KRAS$ 巨胞饮对比、低 Gln 白蛋白救援、皮下移植瘤 EIPA 药效（Fig. 1, 4） |
| **人源膀胱癌细胞** | T24 vs 5637 | T24：纯合 $HRAS^{\text{G12V}}$（DMEM + $10\%$ FBS）；5637：野生型 $HRAS$（RPMI + $1\ \text{mM}$ 丙酮酸钠 + $10\%$ FBS） | 验证非胰腺癌谱系及 $HRAS$ 突变驱动的巨胞饮与白蛋白救援（Fig. 4a–b, Supp. Fig. 2, 4–5） |
| **鼠源转化成纤维细胞** | NIH 3T3（CTL / $Kras^{\text{V12}}$ / $Src^{\text{Y527F}}$） | DMEM + $1\times$ MEM 非必需氨基酸 + $10\%$ FBS；稳转致癌 $Kras^{\text{V12}}$ 或组成型激活 $Src^{\text{Y527F}}$ | 充分性验证、FITC-BSA/DQ-BSA 降解、U-$^{13}\text{C}$ 示踪、非 Ras 驱动验证（Fig. 2, 3, 4, Supp. Fig. 13） |
| **基因敲低系统** | pTRIPZ 多西环素诱导 shRNA 慢病毒 | Scramble shRNA (`5'-GGAAGTGCAATTATTCTATTA-3'`)；KRAS shRNA 1 (`5'-TAGTTGGAGCTTGTGGCGTAG-3'`)；KRAS shRNA 2（Open Biosystems）；$2\ \mu\text{g}\cdot\text{mL}^{-1}$ 嘌呤霉素筛选 3 天，$1\ \mu\text{g}\cdot\text{mL}^{-1}$ 多西环素诱导，抗 KRAS 抗体（sc-30）验证 | 证明 MIA PaCa-2 巨胞饮及白蛋白救援严格依赖内源 $KRAS$（Supp. Fig. 1, 12） |
| **巨胞饮液相示踪剂** | TMR-dextran / FITC-dextran | 体外：无血清饥饿 18 h 后，$1\ \text{mg}\cdot\text{mL}^{-1}$ 高分子量 TMR-dextran，$37\ ^\circ\text{C}$ 孵育 30 min（冷 PBS 洗 5 次，$3.7\%$ 甲醛固定）；体内：异位移植瘤 $1\ \text{mg}/100\ \mu\text{L}$ PBS 瘤内注射；KPC 胰腺注射 $2\ \text{mg}$ | 体外及体内巨胞饮体荧光定量（ImageJ `Analyze Particles`，每实验 $\ge 300$ 细胞）（Fig. 1, 2, 4） |
| **白蛋白内吞与降解探针** | BSA / FITC-BSA / DQ-BSA | 生理浓度 $2\%$ BSA（Calbiochem Fraction V，无脂肪酸/核酸酶/蛋白酶；补足完全培养基固有 $0.2\%$ 至终浓度 $2\%$）；DQ-BSA 与 TMR-dextran 共孵育 30 min 后即刻固定（$t=0$）或追逐 $1\ \text{h}$（$t=1\ \text{h}$）（具体荧光探针浓度原文未报告） | 证实白蛋白经巨胞饮内吞并进入酸性溶酶体水解去淬灭（Fig. 2c–e, 4a–b） |
| **药理学抑制剂** | EIPA / Bafilomycin A1 | 体外 EIPA（溶于 DMSO）：成像实验 $0, 25, 75\ \mu\text{M}$；6 天增殖实验 $25\ \mu\text{M}$。体内 EIPA：Alzet Model 1004 渗透泵，$20\ \text{mg}\cdot\text{mL}^{-1}$（1:4 DMSO/PBS），泵速 $0.11\ \mu\text{L}\cdot\text{h}^{-1}$。Bafilomycin A1：具体工作浓度与处理时长原文未报告 | 阻断巨胞饮体形成（EIPA）及溶酶体酸化水解（Bafilomycin A1）（Fig. 1, 2, 4, Supp. Fig. 6） |
| **动物模型** | NCr 裸鼠异位移植瘤 & KPC 自发模型 | 8 周龄雌性纯合 NCr 裸鼠（Taconic），双侧皮下接种 $1\times 10^6$ 细胞（1:1 BD Matrigel，总体积 $100\ \mu\text{L}$）；KPC 基因型 $P48\text{-cre};\ lsl\text{-}Kras^{\text{G12D}};\ Trp53^{-/+}$（12 周龄检测，KPC 样本量与取材间隔原文未报告） | 体内巨胞饮定量（抗 CK8 / 抗 CK19 标记）及 7 天 EIPA 抑瘤瀑布图（Fig. 1e, 4c–e, Supp. Fig. 3） |
| **同位素示踪与 GC/MS** | U-$^{13}\text{C}$ 酿酒酵母（SK1）全细胞蛋白 | 无氨基酸合成培养基 + $2\%$ U-$^{13}\text{C}$-葡萄糖培养至 attenuance 4.0；冷冻研磨，DNase/RNaseH 处理，PBS 透析，FBS 中 $56\ ^\circ\text{C}$ 热灭活 30 min；低 Gln（$0.2\ \text{mM}$）+ $2\%$ 标记蛋白培养 24 h；内标 $1\ \mu\text{g}$ 正缬氨酸；$20\ \mu\text{L}$ 甲氧胺 + $30\ \mu\text{L}$ MTBSTFA/1% TBDMCS 衍生化；Agilent 6890 GC + 5975B MS（注：Methods Summary 记为 5975C，Full Methods 记为 5975B），70 eV EI 源，扫描 100–605 $m/z$ | 追踪蛋白来源氨基酸进入丙氨酸/丙酮酸/乳酸及 TCA 循环的 MID 分布（Fig. 3） |
| **低 Gln 增殖与补救** | MTT / Syto 60 & 代谢物补救 | 96 孔板 1,000–1,500 细胞/孔，32 h 后换含 $10\%$ 透析 FBS + $25\ \text{mM}$ HEPES 的 $0.2\ \text{mM}$ Gln DMEM，每 24 h 换液，培养 6 天；补救剂：外源游离 Gln（$0.5\ \text{mM}$ 用于 MIA PaCa-2/T24，$1\ \text{mM}$ 用于 NIH 3T3 $Kras^{\text{V12}}$）或 $7\ \text{mM}$ DM-$\alpha$-KG | 验证巨胞饮白蛋白救援的功能必要性及代谢上位性特异性（Fig. 4a–b） |

---

## 二、机制逐层拆解与原文献主图精讲

### 2.1 内源性致癌 *RAS* 在体外与体内持续激活巨胞饮（Figure 1）

研究团队首先摒弃人工过表达体系，在同源组织来源的人类癌细胞配对中评估内源性致癌 *RAS* 突变与巨胞饮活性的因果关系。在无血清饥饿 18 h 以消除外源生长因子干扰后，向培养基加入高分子量四甲基罗丹明标记葡聚糖（[[TMR-dextran|Tetramethylrhodamine-dextran]]，$1\ \text{mg}\cdot\text{mL}^{-1}$，30 min），由于高分子量葡聚糖无法通过膜通道或受体介导的内吞进入细胞，其在胞内形成的大颗粒荧光斑点成为巨胞饮液相摄取的金标准定量指标。

![commisso2013_fig1](../attachments/Zotero/commisso2013Macropinocytosis/commisso2013_fig1.webp)

**Figure 1 逐 Panel 深度精讲**：
- **Panel a & b（胰腺癌细胞系对比）**：纯合携带 $KRAS^{\text{G12C}}$ 的 **MIA PaCa-2** 细胞胞质内呈现密集的红色 TMR-dextran 巨胞饮体斑点，而表达野生型 $KRAS$ 的 **BxPC-3** 细胞几乎无摄取信号；定量分析（以 BxPC-3 为基准 1.0）显示 MIA PaCa-2 的相对巨胞饮摄取量高达约 **8 倍**（$n=3$ 独立实验，每次统计 $\ge 300$ 个细胞，Student's $t$-test，**$P < 0.01$**）。在人膀胱癌细胞系配对中，纯合 $HRAS^{\text{G12V}}$ 的 **T24** 细胞相较野生型 $HRAS$ 的 **5637** 细胞同样呈现显著升高的巨胞饮活性（Supplementary Fig. 2a–c）；而在 MIA PaCa-2 中利用多西环素诱导表达两条独立 $KRAS$ shRNA 敲低内源 $KRAS$ 后，巨胞饮摄取显著衰减（Supplementary Fig. 1a–d），确立了内源致癌 *RAS* 对巨胞饮的必要性。
- **Panel c & d（EIPA 剂量依赖性抑制）**：使用巨胞饮特异性药理学抑制剂 **EIPA**（5-($N$-ethyl-$N$-isopropyl)amiloride，一种 $\text{Na}^+/\text{H}^+$ 交换体抑制剂，可在不干扰网格蛋白或小窝蛋白介导内吞的前提下特异性阻断质膜下 pH 稳态与巨胞饮体闭合 `[背景补充]`）处理 MIA PaCa-2 细胞。在 $0\ \mu\text{M}$、$25\ \mu\text{M}$ 与 $75\ \mu\text{M}$ 梯度下，相对巨胞饮摄取呈现严格的剂量依赖性下降：$25\ \mu\text{M}$ EIPA 使摄取降至约一半（$P < 0.05$），而 $75\ \mu\text{M}$ EIPA 几乎将其完全清除至基线水平（$P < 0.01$，Panel d 以 $75\ \mu\text{M}$ 组归一化为 1.0）。
- **Panel e（裸鼠皮下移植瘤体内成像）**：当 MIA PaCa-2 与 BxPC-3 异位皮下移植瘤生长至平均体积 $500\ \text{mm}^3$ 时，瘤内注射可固定型 **FITC-dextran**（$1\ \text{mg}/100\ \mu\text{L}$ PBS），2 h 后取材冰冻切片。为排除宿主巨噬细胞或基质成纤维细胞的非特异性吞噬干扰，作者用特异性识别人源上皮细胞的抗 **CK8** 抗体（Troma I，红色）精确勾勒肿瘤细胞边界（白色轮廓线）。定量结果表明，MIA PaCa-2 移植瘤人源上皮细胞内的 FITC-dextran 巨胞饮活性约为 BxPC-3 移植瘤的 **3 倍**（$P < 0.05$）。
- **自发 KPC 模型延伸验证（Supplementary Fig. 3）**：在 $P48\text{-cre};\ lsl\text{-}Kras^{\text{G12D}};\ Trp53^{-/+}$（KPC）自发胰腺癌小鼠中，小鼠在 4 周龄出现胰腺上皮内瘤变（PanIN），9–13 周龄进展为浸润性 PDAC。12 周龄时向胰腺注射 $2\ \text{mg}$ FITC-dextran，可在中晚期 PanIN 病变的 **CK19 阳性**腺泡导管化生细胞中清晰检出 FITC 阳性巨胞饮体，而野生型小鼠正常胰腺中未见类似信号，证实巨胞饮在肿瘤演进早期（癌前病变阶段）即已被致癌 $Kras^{\text{G12D}}$ 激活。

---

### 2.2 巨胞饮内吞胞外白蛋白并递送至溶酶体蛋白水解（Figure 2）

确认致癌 Ras 在体内外驱动巨胞饮后，核心问题随之转为：巨胞饮是否真正搬运了胞外蛋白质？内吞的蛋白质究竟是被胞吐排出，还是在胞内被拆解为可供代谢利用的游离氨基酸？

![commisso2013_fig2](../attachments/Zotero/commisso2013Macropinocytosis/commisso2013_fig2.webp)

**Figure 2 逐 Panel 深度精讲**：
- **Panel a & b（$Kras^{\text{V12}}$ 的充分性与 EIPA 敏感性）**：以经典谷氨酰胺依赖型鼠源成纤维细胞 **NIH 3T3** 为模型，引入单一癌基因 $Kras^{\text{V12}}$ 足以使 TMR-dextran 巨胞饮摄取较未转化对照（CTL）激增约 **4 倍**（$P < 0.001$），且 $75\ \mu\text{M}$ EIPA 可将其彻底回落至对照组基线（$P < 0.01$）。这证明致癌 *KRAS* 既是巨胞饮的必要条件，也是充分条件。
- **Panel c & d（FITC-BSA 共定位内吞）**：将 NIH 3T3 $Kras^{\text{V12}}$ 细胞与荧光标记牛血清白蛋白（**FITC-BSA**，绿色）及 TMR-dextran（红色）共孵育，高倍荧光显微成像显示 FITC-BSA 富集于离散的胞内囊泡中，并与 TMR-dextran 高度共定位（白色箭头所指）；$75\ \mu\text{M}$ EIPA 处理完全消除 FITC-BSA 的胞内信号（Panel d）。该现象在 MIA PaCa-2 和 T24 细胞中完全重现（Supplementary Fig. 4）。
- **Panel e（DQ-BSA 脉冲-追逐降解实验）**：为在活细胞原位直击蛋白水解事件，作者采用高密度 BODIPY 染料偶联的自淬灭白蛋白探针 **DQ-BSA**——完整蛋白状态下因染料分子空间邻近发生荧光共振自淬灭（暗态），唯有当肽链被蛋白酶切割成短肽或氨基酸片段、解除自淬灭后才释放明亮绿色荧光。
  - 在 **$t = 0$**（与 DQ-BSA 及 TMR-dextran 共孵育 30 min 后立即固定）时，胞内已可见大量红色 TMR-dextran 巨胞饮体，但几乎无绿色 DQ-BSA 信号，表明内吞瞬间白蛋白仍保持完整未降解；
  - 在 **$t = 1\ \text{h}$**（洗去胞外探针后在无探针培养基中追逐培养 1 h）时，原本呈红色的 TMR-dextran 囊泡内涌现出强烈的绿色 DQ-BSA 荧光，Merge 图呈显著黄色共定位（放大框所示）。
  - 机制验证：MIA PaCa-2 与 T24 细胞同样呈现 1 h 追逐后 DQ-BSA 激活（Supplementary Fig. 5）；更重要的是，溶酶体 V-ATPase 质子泵抑制剂 **Bafilomycin A1** 处理完全阻断了 MIA PaCa-2 和 NIH 3T3 $Kras^{\text{V12}}$ 细胞中的 DQ-BSA 荧光产生（Supplementary Fig. 6），确证==巨胞饮体与酸性溶酶体融合并依赖溶酶体酸性水解酶完成胞外蛋白降解== ⭐。
- **胞内谷氨酸与 $\alpha$-酮戊二酸池扩增（Supplementary Fig. 7）**：将 NIH 3T3 $Kras^{\text{V12}}$ 细胞置于添加生理浓度白蛋白（$2\%$ BSA）的完全培养基中培养 24 h，比色法定量显示胞内**谷氨酸（Glu）**与**$\alpha$-酮戊二酸（$\alpha$-KG）**浓度显著升高，且该升高完全被 EIPA 取消，首次将白蛋白摄取与 TCA 循环关键中间体浓度直接挂钩。

![commisso2013_illust1_macropinocytosis_cascade](../attachments/Zotero/commisso2013Macropinocytosis/commisso2013_illust1_macropinocytosis_cascade.webp)

> [!tip] 原理插图导读
> 上图浓缩了 Figure 1–2 与 Supplementary Fig. 1–7 的完整细胞生物学级联：（1）质膜内侧致癌 KRAS（G12C/G12D/V12）、HRAS（G12V）或组成型激活 Src（Y527F）诱导肌动蛋白重塑与巨胞饮杯形成，**EIPA**（$25\text{–}75\ \mu\text{M}$）通过抑制质膜 $\text{Na}^+/\text{H}^+$ 交换体（NHE）阻断巨胞饮体闭合；（2）巨胞饮杯非选择性吞入富含可溶性蛋白（约占胞外可溶溶质 $70\%$，以 $2\%$ 血清白蛋白为主）的胞外液；（3）新生巨胞饮体（$t=0$，DQ-BSA 呈自淬灭暗态）成熟转运并于 $t=1\ \text{h}$ 与酸性溶酶体融合，**Bafilomycin A1** 抑制 V-ATPase 酸化可阻断蛋白酶切割；（4）白蛋白水解产生的游离氨基酸（Gln、Ala、Ser、Gly、Val、Leu、Pro 等）经溶酶体膜转运输出至胞质，汇入中心碳代谢与生物大分子合成。

```mermaid
flowchart LR
    A["致癌信号激活<br/>KRAS(G12C/G12D/V12) / HRAS(G12V) / Src(Y527F)"] --> B["肌动蛋白细胞骨架重塑<br/>质膜皱褶与巨胞饮杯形成"]
    E1["EIPA (25-75 uM)<br/>抑制 NHE 阻断囊泡闭合"] -.->|"药理学阻断"| B
    B --> C["非选择性液相吞咽<br/>胞外白蛋白 (2% BSA) / TMR-dextran"]
    C --> D["早期巨胞饮体 (t = 0)<br/>DQ-BSA 完整自淬灭 (无荧光)"]
    D --> E["与酸性溶酶体融合 (t = 1 h)<br/>V-ATPase 酸化 + 蛋白酶水解"]
    E2["Bafilomycin A1<br/>抑制 V-ATPase 酸化"] -.->|"阻断水解"| E
    E --> F["DQ-BSA 荧光去淬灭<br/>释放游离氨基酸池 (Gln / Ala / Ser / Gly 等)"]
    F --> G["汇入中心碳代谢 (Glu -> a-KG -> TCA)<br/>与大分子生物合成"]
```

---

### 2.3 U-$^{13}\text{C}$ 酵母蛋白同位素示踪：确证蛋白来源碳原子进入中心碳代谢（Figure 3）

比色法测得的 Glu 与 $\alpha$-KG 浓度升高仍存在替代解释（例如白蛋白作为信号分子或渗透压调节剂间接减少消耗）。为提供无可辩驳的原子级直接证据，研究团队与 Vander Heiden 及 Metallo 实验室合作，设计了一套极具巧思的**全标记蛋白质稳定同位素示踪（U-$^{13}\text{C}$ Protein Isotope Tracing）**实验：利用原养型酿酒酵母（*Saccharomyces cerevisiae* SK1）在仅含 $2\%$ U-$^{13}\text{C}$-葡萄糖的无氨基酸培养基中从头合成全 $^{13}\text{C}$ 标记蛋白，经 DNase/RNaseH 去除核酸、透析去除游离小分子，并在 FBS 中 $56\ ^\circ\text{C}$ 热灭活 30 min 以彻底消除酵母内源蛋白酶与谷氨酰胺酶活性，确保培养基中不会在胞外自发产生游离 $^{13}\text{C}$-氨基酸。

![commisso2013_fig3](../attachments/Zotero/commisso2013Macropinocytosis/commisso2013_fig3.webp)

**Figure 3 逐 Panel 深度精讲**：
- **Panel a（酵母蛋白的巨胞饮内吞验证）**：将部分酵母蛋白经 NHS-罗丹明（红色）共价标记后与 FITC-dextran（绿色）共孵育 NIH 3T3 $Kras^{\text{V12}}$ 细胞，共聚焦成像显示二者在胞内离散囊泡中严格共定位（白色箭头），确认热灭活可溶性酵母蛋白同样经由巨胞饮途径进入细胞。
- **Panel b（14 种胞内 U-$^{13}\text{C}$ 氨基酸池的普遍标记）**：将 NIH 3T3 $Kras^{\text{V12}}$ 细胞置于低谷氨酰胺（$0.2\ \text{mM}$）+ $2\%$ U-$^{13}\text{C}$ 酵母蛋白培养基中培养 24 h，经 GC/MS 检测并校正自然同位素丰度后，胞内全部 **14 种可测氨基酸**（Gly、Val、Leu、Ile/Iso、Pro、Ser、Ala、Gln、Glu、Lys、Tyr、Thr、Met、Phe）均检出显著比例的全 $^{13}\text{C}$ 标记组分（相对丰度集中在约 $7\%\text{–}13\%$，其中 **Pro 高达约 $23\%$**，**Gln 约 $13\%$**，**Gly/Ser 约 $11\%\text{–}12\%$**）。关键阴性对照（Supplementary Fig. 8）显示，在无细胞条件下孵育 24 h 的培养基中几乎检测不到游离 $^{13}\text{C}$-氨基酸，彻底排除了“胞外自发蛋白水解后经氨基酸转运体摄取”的伪影。
- **Panel c（丙氨酸 $\rightarrow$ 丙酮酸 $\rightarrow$ 乳酸的 M3 碳骨架完整传递）**：全标记的蛋白来源**丙氨酸（M3，相对丰度约 $0.09\text{–}0.10$）**经可逆转氨基作用直接生成全标记**丙酮酸（M3，约 $0.025$）**，后者再经乳酸脱氢酶（LDH）还原为全标记**乳酸（M3，约 $0.017$）**，而 M1/M2 部分标记物种极少。这证明胞外蛋白降解产物不仅用于合成新蛋白，还能直接跨界汇入糖酵解末端碳池。
- **Panel d（TCA 循环原子转移图谱与多分支代谢分流）**：通过解析柠檬酸、$\alpha$-KG、延胡索酸、苹果酸、谷氨酰胺与谷氨酸的[[质量同位素体分布|Mass Isotopomer Distribution (MID)]]，作者揭示了蛋白来源氨基酸碳原子进入 TCA 循环的三条并行主干路径：
  1. **谷氨酰胺正向氧化分解（Glutaminolysis，红色碳球）**：蛋白来源 U-$^{13}\text{C}$ 谷氨酰胺（**M5**）脱氨为谷氨酸（**M5**）与 $\alpha$-KG（**M5**），经 $\alpha$-酮戊二酸脱氢酶脱去一分子 $^{13}\text{CO}_2$ 后，顺次生成 **延胡索酸（M4）$\rightarrow$ 苹果酸（M4）$\rightarrow$ 草酰乙酸（M4）**，再与未标记乙酰辅酶 A 缩合生成 **柠檬酸（M4）**；
  2. **逆向 IDH 还原性羧化（Reductive IDH metabolism，绿色碳球）**：$\alpha$-KG（**M5**）在异柠檬酸脱氢酶（IDH）催化下逆向结合一分子未标记 $\text{CO}_2$，直接生成 **柠檬酸（M5）**（为缺氧或 Ras 激活肿瘤的从头脂质合成提供胞质乙酰辅酶 A 前体 `[背景补充]`）；
  3. **生酮氨基酸乙酰辅酶 A 分支（Acetyl-CoA metabolism，天蓝色碳球）**：蛋白水解产生的生酮氨基酸（如 Leu、Lys、Phe、Tyr 等）裂解生成 **乙酰辅酶 A（M2）**，与未标记草酰乙酸缩合形成 **柠檬酸（M2）**（在柠檬酸 MID 中，M2 是丰度最高的标记同位素体，约 $0.06$）。此外，丝氨酸/甘氨酸循环（Supplementary Fig. 9）亦呈现部分标记特征。

上述核心碳骨架同位素守恒关系可用以下生化计量式精确表征：

$$\text{U-}^{13}\text{C}\text{-Ala (M3)} + \alpha\text{-KG (M0)} \xrightleftharpoons{\text{ALT}} \text{Pyruvate (M3)} + \text{Glu (M0)} \xrightarrow{\text{LDH},\ \text{NADH}} \text{Lactate (M3)}$$

$$\text{U-}^{13}\text{C}\text{-Gln (M5)} \xrightarrow{\text{GLS}} \text{Glu (M5)} \xrightarrow{\text{GDH/TA}} \alpha\text{-KG (M5)} \begin{cases} \xrightarrow{-\,^{13}\text{CO}_2,\ \text{氧化 TCA}} \text{Fumarate (M4)} \rightarrow \text{Malate (M4)} \rightarrow \text{Citrate (M4)} \\[6pt] \xrightarrow{+\,\text{CO}_2,\ \text{逆向 IDH}} \text{Citrate (M5)} \end{cases}$$

$$\text{Ketogenic AAs (U-}^{13}\text{C)} \longrightarrow \text{Acetyl-CoA (M2)} + \text{OAA (M0)} \xrightarrow{\text{CS}} \text{Citrate (M2)}$$

![commisso2013_illust2_13c_isotope_tracing](../attachments/Zotero/commisso2013Macropinocytosis/commisso2013_illust2_13c_isotope_tracing.webp)

> [!tip] 原理插图导读
> 上图系统还原了 Figure 3 的稳定同位素示踪架构：左上模块展示 $2\%$ 热灭活 U-$^{13}\text{C}$ 酵母蛋白经巨胞饮进入溶酶体水解，释放 14 种全标记氨基酸；右上模块呈现丙氨酸（M3）经可逆转氨生成丙酮酸（M3）与乳酸（M3）的碳骨架完整传递；底部主图以三色碳球编码区分三条 TCA 汇入通路——**红色**代表谷氨酰胺正向氧化分解（产生 M4 延胡索酸/苹果酸/柠檬酸），**绿色**代表逆向 IDH 还原性羧化（产生 M5 柠檬酸），**天蓝色**代表生酮氨基酸经乙酰辅酶 A（M2）生成 M2 柠檬酸。三类同位素体的共存确证胞外蛋白质水解产物全方位融入肿瘤中心碳代谢网络。

---

### 2.4 低谷氨酰胺救援、代谢上位性补救与体内选择性抑瘤（Figure 4）

尽管同位素示踪证明蛋白碳进入了 TCA 循环，但这些“外援氨基酸”在定量上是否足以支撑细胞在营养匮乏条件下的存活与增殖？药理学阻断巨胞饮又能否转化为真实的体内抗肿瘤疗效？Figure 4 以极其严密的体外上位性（epistasis）逻辑与体内移植瘤瀑布图给出了决定性答案。

![commisso2013_fig4](../attachments/Zotero/commisso2013Macropinocytosis/commisso2013_fig4.webp)

**Figure 4 逐 Panel 深度精讲**：
- **Panel a（生理浓度白蛋白逆转低 Gln 增殖停滞，且被 EIPA 取消）**：在亚生理浓度谷氨酰胺（$0.2\ \text{mM}$，即 `0.2Q`）培养基中培养 6 天（每 24 h 换液以防代谢物累积），MIA PaCa-2、T24 及 NIH 3T3 $Kras^{\text{V12}}$ 细胞增殖均严重受抑（Supplementary Fig. 10–11）。向 `0.2Q` 培养基补充生理浓度白蛋白（$2\%$ BSA，`0.2Q+Alb`）后，三株致癌 *RAS* 细胞系的相对活细胞数均实现大幅跃升（MIA PaCa-2 提升约 **4.7 倍**，T24 提升约 **1.8 倍**，NIH 3T3 $Kras^{\text{V12}}$ 提升约 **1.45 倍**，均 $P < 0.01$）。然而，加入 **$25\ \mu\text{M}$ EIPA**（`0.2Q+Alb+EIPA`）几乎完全抹除了白蛋白的促增殖救援效应，而单用 $25\ \mu\text{M}$ EIPA 在无白蛋白条件下（`0.2Q+EIPA`）对细胞基础活力无明显影响。此外，在 MIA PaCa-2 中敲低 $KRAS$ 同样削弱了白蛋白的救援能力（Supplementary Fig. 12）。
- **Panel b（遗传药理学上位性补救：排除 EIPA 非特异性毒性）**：为回应审稿人最核心的质疑——“EIPA 抑制增殖是否仅仅源于药物本身对细胞离子稳态的非特异性毒杀？”——作者在 `0.2Q+Alb+EIPA`（$25\ \mu\text{M}$）基础上，分别额外补充**游离谷氨酰胺**（MIA PaCa-2 与 T24 补至 $0.5\ \text{mM}$，NIH 3T3 $Kras^{\text{V12}}$ 补至 $1\ \text{mM}$）或细胞通透性下游回补代谢物 **二甲酯 $\alpha$-酮戊二酸（DM-$\alpha$-KG，$7\ \text{mM}$）**。结果显示，两类下游小分子均能显著甚至完全逆转 EIPA 的抗增殖效应（$P < 0.05$ 或 $P < 0.01$）。这一经典上位性实验铁板钉钉地证明：==EIPA 抑制增殖的唯一限速瓶颈在于切断了巨胞饮白蛋白供给 Gln/$\alpha$-KG 的上游通道，而非非特异性细胞毒性== ⭐。
- **非 Ras 驱动的普适性验证（Supplementary Fig. 13）**：在表达组成型激活激酶 $Src^{\text{Y527F}}$ 的 NIH 3T3 细胞中，作者同样观察到高水平巨胞饮、白蛋白内吞降解以及 $2\%$ BSA 对低 Gln 增殖受抑的救援，表明“巨胞饮摄取蛋白供给氨基酸”是多种巨胞饮激活癌基因共享的代谢生存策略，而非 Ras 独享。
- **Panel c–e（Alzet 渗透泵体内 EIPA 选择性抑瘤）**：在裸鼠皮下移植瘤体积达 $50\text{–}100\ \text{mm}^3$（约接种后 2 周）时随机分组，植入 Alzet Model 1004 渗透泵持续输注 EIPA（$20\ \text{mg}\cdot\text{mL}^{-1}$，泵速 $0.11\ \mu\text{L}\cdot\text{h}^{-1}$）或 DMSO/PBS 溶剂对照：
  - **Panel c（靶点结合验证）**：治疗 4–7 天后瘤内注射 FITC-dextran（1 h 后取材），EIPA 治疗组 MIA PaCa-2 肿瘤中 CK8 阳性细胞的 FITC-dextran 巨胞饮斑点显著锐减，确证体内成功实现靶点抑制（target engagement）。
  - **Panel d & e（7 天肿瘤体积变化瀑布图）**：以治疗第 0 天为基线，溶剂对照组 MIA PaCa-2 肿瘤在 7 天内暴涨 **+130% 至 +440%**；而 EIPA 治疗组 MIA PaCa-2 肿瘤生长被强力遏制，不仅增幅压缩至 +115% 以下，其中 **4 例肿瘤更出现实质性体积消退（$-10\%$ 至 $-50\%$）**。形成鲜明对比的是，巨胞饮基线极低的野生型 $KRAS$ **BxPC-3** 移植瘤对 EIPA 治疗几乎完全不敏感（溶剂组约 +155% 至 +440%，EIPA 组约 +90% 至 +380%）。这种基于基因型与巨胞饮表型的精准治疗选择性，排除了 EIPA 导致小鼠全身恶病质或非特异性抗血管生成的可能性。

![commisso2013_illust3_gln_rescue_epistasis](../attachments/Zotero/commisso2013Macropinocytosis/commisso2013_illust3_gln_rescue_epistasis.webp)

> [!tip] 原理插图导读
> 上图以四条平行条件泳道拆解了 Figure 4a–b 的代谢上位性（epistasis）证明逻辑：条件 1（$0.2\ \text{mM}$ Gln）确立低谷氨酰胺饥饿导致的增殖停滞基准（$1.0\times$）；条件 2（$+2\%$ BSA）展示 Ras 驱动的巨胞饮与溶酶体降解如何恢复 TCA 回补并拉升活细胞数（$1.4\times\text{–}4.7\times$）；条件 3（$+25\ \mu\text{M}$ EIPA 或 $KRAS$ shRNA）证明阻断巨胞饮可完全废除白蛋白救援；条件 4（$+0.5\text{–}1.0\ \text{mM}$ 游离 Gln 或 $+7\ \text{mM}$ DM-$\alpha$-KG）直接绕过上游阻断回补 TCA 循环，完全逆转 EIPA 效应，构成严谨的因果闭环。

```mermaid
flowchart TD
    S["低谷氨酰胺微环境 (0.2 mM Gln)<br/>游离 Gln 耗竭 -> TCA 回补停滞 -> 增殖受抑"] --> R["补充生理浓度白蛋白 (+2% BSA)<br/>Ras 驱动巨胞饮 -> 溶酶体水解 -> 增殖恢复 1.4x-4.7x"]
    R --> B["药理/遗传阻断 (+25 uM EIPA 或 KRAS shRNA)<br/>白蛋白摄取中止 -> 救援完全取消"]
    B --> E1["外源游离 Gln 补救<br/>(+0.5 mM MIA PaCa-2/T24; +1 mM 3T3 KrasV12)"]
    B --> E2["细胞通透性下游代谢物补救<br/>(+7 mM DM-a-KG)"]
    E1 --> P["绕过巨胞饮直接回补 TCA 循环<br/>增殖完全恢复 (确证 EIPA 代谢特异性)"]
    E2 --> P
```

---

### 2.5 临床转化语境：人类 PDAC 代谢组学耗竭特征与历史氮平衡谜题

在讨论部分，作者将小鼠与细胞实验提升至人类临床病理生理学高度，串联起两项极具洞察力的临床观察：
1. **人类 PDAC 标本的游离氨基酸耗竭图谱**：在未发表的初步代谢组学分析中（检测 123 种已知水溶性代谢物，原文标 data not shown），与配对癌旁良性胰腺组织相比，**人类 PDAC 肿瘤组织中耗竭最显著的代谢物正是谷氨酰胺（Gln）**，同时**丝氨酸（Ser）与甘氨酸（Gly）**水平亦同步下降。这三类氨基酸的共同特征在于均是[[核苷酸从头合成|De Novo Nucleotide Synthesis]]的核心底物。这一发现说明，体外 $0.2\ \text{mM}$ 低 Gln 条件绝非人为构造的极端假象，而是人类 PDAC 致密促结缔组织增生基质（desmoplasia）与低灌注微环境的真实写照。
2. **解开经典结直肠癌“氮平衡悖论”**：早在 1995 年，Holm 等人（*Cancer Res.* 55, 1373–1378）通过动静脉差测定人类结直肠癌组织代谢平衡时，发现部分肿瘤排出的含氮代谢废物竟高达其摄取游离氨基酸总量的 **10 倍**。彼时学界无法解释这额外 90% 的氮源从何而来；Commisso 等人的工作一举揭示，==致癌 Ras 诱导的血浆白蛋白巨胞饮摄取与分解代谢，恰恰是填补游离氨基酸摄取缺口、解释临床肿瘤超额氮输出的隐藏大分子氮库== ⭐。

![commisso2013_illust4_in_vivo_pdac_model](../attachments/Zotero/commisso2013Macropinocytosis/commisso2013_illust4_in_vivo_pdac_model.webp)

> [!tip] 原理插图导读
> 上图从转化医学视角整合了本文的临床代谢组学依据与体内双模型验证（Figure 1e, 4c–e 及 Supplementary Fig. 3）。左栏对比癌旁正常胰腺与 PDAC 肿瘤微环境：PDAC 中游离 Gln、Ser、Gly 因核苷酸合成高消耗而严重耗竭，而胞外液富含白蛋白（占可溶溶质 $\sim 70\%$），迫使肿瘤激活适应性蛋白清除；中栏并列呈现 KPC 自发模型（12 周龄，注：原文 Methods 为直接向胰腺注射 $2\ \text{mg}$ FITC-dextran，未报告分子量与静脉给药）与裸鼠皮下移植瘤（$500\ \text{mm}^3$ 瘤内注射 FITC-dextran，CK8 界定人源细胞）的体内巨胞饮定量；右栏展示 Alzet 渗透泵持续输注 EIPA 7 天后，高巨胞饮 MIA PaCa-2 移植瘤显著受抑甚至消退（$-10\%$ 至 $-50\%$），而低巨胞饮 BxPC-3 移植瘤无显著响应的精准选择性。

---

## 三、机制对比、技术局限与后续演进（红队审视）

### 3.1 肿瘤细胞三大氨基酸获取路径多维对比

| 比较维度 | 质膜游离氨基酸转运（如 SLC1A5/SLC7A5） `[背景补充]` | 胞外蛋白巨胞饮（Commisso et al., 2013） | 巨自噬胞内蛋白回收（Autophagy） `[背景补充]` |
| :--- | :--- | :--- | :--- |
| **营养底物来源** | 胞外游离单分子氨基酸（外源净增量） | 胞外大分子可溶性蛋白，以血清白蛋白为主（外源净增量） | 细胞自身受损细胞器与长寿命蛋白（胞内循环，无净质量增量） |
| **主要驱动信号** | MYC、ATF4、mTORC1 营养感知网络 | 致癌 $KRAS$/$HRAS$ 突变、组成型激活 $Src$、生长因子信号 | 能量/氨基酸饥饿（AMPK 激活、mTORC1 抑制） |
| **微环境适应性** | 在血管灌注良好、游离氨基酸充足时效率最高；在 PDAC 低灌注核心区受浓度严重限速 | 在游离 Gln/Ser/Gly 耗竭但间质白蛋白仍丰富的 PDAC 微环境中具有决定性生存优势 | 短期饥饿存活的应急缓冲区，但无法单靠自身净增殖 |
| **溶酶体依赖性** | 无（直接跨质膜进入胞质） | **绝对依赖**（需巨胞饮体与酸性溶酶体融合，对 Bafilomycin A1 敏感） | **绝对依赖**（需自噬体与酸性溶酶体融合，对氯喹/Bafilomycin A1 敏感） |
| **特异性药理探针** | V-9302（ASCT2 抑制剂）等 | EIPA（阻断质膜 NHE 与巨胞饮体闭合） | ULK1/VPS34 抑制剂（早期阻断）；羟氯喹（溶酶体阻断，同时抑制巨胞饮） |

### 3.2 原文方法学局限与临床转化瓶颈审视

> [!warning] 严谨批判：本文证据链的边界与未解问题
> 1. **EIPA 的临床成药性瓶颈**：EIPA 作为阿米洛利（amiloride）衍生物，体外有效浓度达 $25\text{–}75\ \mu\text{M}$，体内需借助 Alzet 渗透泵高浓度持续给药（$20\ \text{mg}\cdot\text{mL}^{-1}$）且仅报告了 **7 天**短期窗口，并未提供长期生存曲线、系统毒性（如肾小管钠钾电解质紊乱）及药代动力学数据（均原文未报告）。因此 EIPA 仅是概念验证型（proof-of-concept）工具化合物，而非临床候选药物。
> 2. **异位皮下移植瘤与原位微环境的差异**：Figure 4c–e 的抑瘤药效是在裸鼠皮下异位模型中完成的，皮下血管架构与胰腺原位致密基质及免疫微环境存在显著差异；后续研究（如 Kamphorst et al., 2015 *Cancer Res.*；Palm et al., 2015 *Cell* `[背景补充]`）进一步在原位 KPC 模型中验证了 mTORC1 抑制反常增强巨胞饮蛋白分解利用的耐药机制。
> 3. **蛋白水解后氨基酸输出与 mTORC1 调控细节未展开**：本文确立了“巨胞饮 $\rightarrow$ 溶酶体水解 $\rightarrow$ 中心碳代谢”主线，但尚未解析负责将溶酶体腔内游离氨基酸泵出至胞质的特异性溶酶体膜转运蛋白（如 SLC38A9 等 `[背景补充]`），亦未区分细胞对白蛋白来源必需氨基酸与非必需氨基酸在蛋白质合成 vs 能量回补中的定量分配比例。
> 4. **人类 PDAC 代谢组学数据呈“data not shown”**：文中引用的人类 PDAC 123 种代谢物耗竭数据未在正文或附图给出完整队列信息与统计检验细节，属于引导性的临床关联支撑，其完整数据集在后续合作论文（Kamphorst et al., 2015 *Cancer Res.* `[背景补充]`）中才正式发表。

---

## 四、高阶自测题（进阶理解与机制推演）

1. **为什么 Commisso et al. 在 U-$^{13}\text{C}$ 酵母蛋白制备流程中，必须将蛋白提取物置于 FBS 中进行 $56\ ^\circ\text{C}$、30 min 的热灭活处理，并同步设置“无细胞培养基孵育 24 h”对照（Supplementary Fig. 8）？若省略该步骤会导致何种假阳性结论？**

> [!success]- 参考答案与深度解析
> 酿酒酵母全细胞提取物中残存大量内源性蛋白酶与谷氨酰胺酶。如果不经 $56\ ^\circ\text{C}$ 热灭活，这些酶会在 24 h 培养期间于细胞外直接将 U-$^{13}\text{C}$ 酵母蛋白水解为游离的 U-$^{13}\text{C}$ 氨基酸（甚至进一步将 Gln 水解为 Glu）。随后细胞便可通过常规质膜氨基酸转运蛋白（如 SLC1A5）直接摄取这些胞外游离 $^{13}\text{C}$-氨基酸，从而在 GC/MS 中制造出“胞内出现 $^{13}\text{C}$ 氨基酸与 TCA 中间体”的假阳性信号，彻底混淆“巨胞饮大分子摄取”与“转运蛋白小分子摄取”的因果归因。无细胞培养基对照中仅检出极低水平游离 $^{13}\text{C}$-氨基酸，正是排除胞外预降解伪影的关键质量控制。

2. **在 Figure 3d 的柠檬酸（Citrate）MID 柱状图中，同时观测到了 M2、M4 和 M5 三种主要 $^{13}\text{C}$ 标记同位素体。请分别说明这三种同位素体的精确碳原子来源及所对应的核心代谢酶/通路。**

> [!success]- 参考答案与深度解析
> - **柠檬酸 M2（2 个 $^{13}\text{C}$ + 4 个 $^{12}\text{C}$）**：由蛋白水解产生的生酮氨基酸（如 Leu、Lys、Phe、Tyr 等）分解生成 **U-$^{13}\text{C}$ 乙酰辅酶 A（M2）**，在柠檬酸合酶（CS）催化下与未标记（M0）草酰乙酸缩合生成，代表生酮氨基酸向乙酰辅酶 A 池的碳输入。
> - **柠檬酸 M4（4 个 $^{13}\text{C}$ + 2 个 $^{12}\text{C}$）**：由蛋白来源 **U-$^{13}\text{C}$ 谷氨酰胺（M5）**经正向氧化谷氨酰胺分解（Gln M5 $\rightarrow$ Glu M5 $\rightarrow$ $\alpha$-KG M5 $\xrightarrow{-^{13}\text{CO}_2}$ 延胡索酸 M4 $\rightarrow$ 苹果酸 M4 $\rightarrow$ 草酰乙酸 M4）生成 M4 草酰乙酸，再与未标记乙酰辅酶 A（M0）缩合而成，代表经典的氧化性 TCA 循环回补。
> - **柠檬酸 M5（5 个 $^{13}\text{C}$ + 1 个 $^{12}\text{C}$）**：由 **$\alpha$-KG（M5）**在异柠檬酸脱氢酶（IDH1/IDH2）催化下发生**逆向还原性羧化**，结合一分子未标记 $\text{CO}_2$ 生成异柠檬酸（M5）并异构化为柠檬酸（M5）。该通路在 Ras 转化或缺氧肿瘤细胞中是支撑从头脂肪酸合成的重要碳源。

3. **在 Figure 4b 中，作者发现 $7\ \text{mM}$ DM-$\alpha$-KG 能够完全逆转 $25\ \mu\text{M}$ EIPA 在低 Gln（$0.2\ \text{mM}$）+ $2\%$ BSA 条件下对 MIA PaCa-2、T24 和 NIH 3T3 $Kras^{\text{V12}}$ 细胞的增殖抑制。这一实验在药理学与代谢逻辑上同时证明了哪两个核心命题？**

> [!success]- 参考答案与深度解析
> 1. **药理学靶点特异性命题**：排除了 $25\ \mu\text{M}$ EIPA 通过非特异性细胞毒性（例如破坏胞内 pH 稳态、膜电位或线粒体功能）杀伤细胞的可能性——如果 EIPA 引起的是不可逆的通用毒性，外源补充下游 TCA 中间体 DM-$\alpha$-KG 绝不可能恢复细胞增殖。
> 2. **代谢限速瓶颈命题**：尽管白蛋白水解会同时释放全部 20 种氨基酸，但在 $0.2\ \text{mM}$ 低谷氨酰胺条件下，限制 Ras 转化细胞增殖的首要瓶颈正是**谷氨酰胺驱动的 $\alpha$-KG / TCA 循环碳骨架回补**（同时 $0.2\ \text{mM}$ 基础游离 Gln 仍保留了少量酰胺氮供给）。外源 DM-$\alpha$-KG 直接跨越质膜并绕过巨胞饮体与溶酶体，在下游重新接通 TCA 回补，构成了标准的代谢上位性（metabolic epistasis）救援。

4. **为什么在体内异位移植瘤巨胞饮成像（Figure 1e & 4c）中必须叠加抗 CK8 免疫荧光染色？而在 7 天体内 EIPA 药效实验（Figure 4e）中纳入 BxPC-3 移植瘤作为对照具有怎样的不可替代价值？**

> [!success]- 参考答案与深度解析
> 1. **抗 CK8 染色的必要性**：实体瘤微环境中浸润着大量宿主来源的巨噬细胞、树突状细胞和成纤维细胞，其中巨噬细胞天然具有极高的液相胞饮/吞噬活性。若仅观察冰冻切片中的 FITC-dextran 绿色斑点，极易将宿主髓系细胞的摄取误判为肿瘤细胞活性。抗 CK8 抗体（Troma I）特异性识别移植的人源上皮肿瘤细胞，借此勾勒细胞轮廓，才能确保定量的 FITC-dextran 颗粒确属人类癌细胞自身的巨胞饮行为。
> 2. **BxPC-3 对照组的不可替代价值**：BxPC-3 同样来源于人类胰腺癌，但携带野生型 $KRAS$ 且巨胞饮活性极低。若仅观测到 EIPA 抑制 MIA PaCa-2 移植瘤生长，无法排除药物通过抑制宿主血管生成、诱导全身毒性或非特异性抑制肿瘤增殖起效。EIPA 对 MIA PaCa-2 强效抑瘤甚至诱导消退（$-10\%$ 至 $-50\%$），却对同为胰腺癌的 BxPC-3 毫无影响，直接确立了“高巨胞饮依赖性”作为体内治疗响应的精准生物标志物。

5. **结合 Commisso et al. (2013) 的结论与肿瘤代谢后续研究 `[背景补充]`，在临床上尝试将“mTORC1 抑制剂（如雷帕霉素/依维莫司）”用于治疗营养贫瘠的 $KRAS$ 突变型 PDAC 时，为何往往疗效不佳甚至可能适得其反？应如何设计联合靶向策略？**

> [!success]- 参考答案与深度解析
> `[背景补充]` mTORC1 在营养充足时促进合成代谢，同时**抑制**溶酶体生物发生及胞吞蛋白质的溶酶体分解利用。在游离氨基酸极度匮乏但间质白蛋白丰富的 PDAC 实体瘤核心区，单用 mTORC1 抑制剂反而会解除对溶酶体蛋白水解的抑制，**加速巨胞饮内吞白蛋白的降解与氨基酸释放**，帮助 $KRAS$ 突变肿瘤细胞在恶劣微环境中更好地存活甚至加快增殖（Palm et al., 2015 *Cell*）。因此，合理的联合策略不应单打 mTORC1，而应将**靶向溶酶体酸化/功能抑制剂（如羟氯喹或新型 V-ATPase/PIKfyve 抑制剂）或特异性巨胞饮抑制剂**与 **KRAS 抑制剂（如 G12C/G12D 抑制剂）或 mTOR/代谢通路抑制剂**联用，同步封堵小分子摄取与大分子蛋白清除两条供给生命线。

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
