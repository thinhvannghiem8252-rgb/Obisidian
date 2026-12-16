---
title: Programmable enzymes for targeted gene insertion
tags:
- Literature/GeneEditing
- gene-editing/gene-insertion
- gene-editing/review
- gene-editing/cast
- gene-editing/bridge-rna
- gene-editing/retrotransposon
- gene-editing/recombinase
- gene-editing/prime-editing
authors:
- George D. Lampe
- Rebeca T. King
- Samuel H. Sternberg
journal: Nature Reviews Genetics
year: 2026
published: '2026-09-07'
doi: 10.1038/s41576-026-01002-9
status: 精读完成
related: []
collections:
- 基因编辑/3. CRISPR 编辑拓展与先导编辑
citekey: lampeProgrammableEnzymesTargeted2026
zotero-key: 2PN7HZNB
zotero_uri: zotero://select/library/items/2PN7HZNB
---

# Programmable enzymes for targeted gene insertion

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/2PN7HZNB)
> - **PDF 附件**：[Lampe 等 - 2026 - Programmable enzymes for targeted gene insertion.pdf](file:///C:/Users/yang/Zotero/storage/CVEWAVTB/Lampe%20%E7%AD%89%20-%202026%20-%20Programmable%20enzymes%20for%20targeted%20gene%20insertion.pdf)
> - **Citekey**：`@lampeProgrammableEnzymesTargeted2026`

---

> [!abstract] 文献核心摘要与定位
> - **文献出处**：Lampe, G. D., King, R. T. & Sternberg, S. H. *Programmable enzymes for targeted gene insertion*. **Nature Reviews Genetics** (2026). DOI: `10.1038/s41576-026-01002-9`（通讯作者：Samuel H. Sternberg，哥伦比亚大学 / HHMI）。
> - **核心科学问题**：现有 [[双链断裂|DSB]] 非依赖型精准编辑工具（[[碱基编辑|base editing]] 与 [[先导编辑|prime editing]]）仅能高效修改约 100 bp 以内的短序列，难以应对具有高度等位基因异质性的遗传病。如何在**不产生暴露 DSB** 的前提下，将千碱基（kb）级全长功能基因或 [[超级外显子|super-exon]] 高效、高纯度、可编程地写入人类基因组目标位点？
> - **全文主线**：本文按“**靶向可编程性递增**”的演化脉络，系统横向评述五大类天然及工程化大片段基因插入酶体系——**非特异性转座酶**（piggyBac / Sleeping Beauty）、**经典位点特异性重组酶**（[[位点特异性重组酶|SSR]] 及 PASSIGE/PASTE）、**RNA 引导桥接重组酶**（IS110/IS1111 [[桥接RNA|bridge RNA]]）、**位点特异性非 LTR 逆转录转座子**（R2 / STITCHR）以及重点聚焦的 **[[CRISPR相关转座酶|CAST]]**（Type I-F `evoCAST` 与 Type V-K `HELIX`/`MG64-1`），并深入剖析“可编程性—脱靶风险权衡”及 DNA 供体递送瓶颈（如 INSTALL 环状 ssDNA 策略）。

## 1. 临床动机：为何必须突破千碱基级“突变无关”基因插入

> [!info] 背景痛点：DSB 的基因组毒性与遗传病的等位基因异质性
> 经典 CRISPR–Cas9 核酸酶依赖产生 DNA [[双链断裂|DSB]]，进而由内源 [[非同源末端连接|NHEJ]]（高效但易引入 Indel 突变）或 [[同源定向修复|HDR]]（精准但效率低下）通路修复。无论依赖何种通路，DSB 均会在靶点与脱靶位点诱发大片段染色体缺失、复杂重排、p53 介导的 DNA 损伤应答，以及参考基因组难以预测的患者个体特异性脱靶。虽然 nCas9 融合脱氨酶或逆转录酶催生了无 DSB 的碱基编辑与先导编辑，但其精准写入上限仍局限在 **~100 bp**。

从临床遗传学视角看，绝大多数单基因遗传病并非由单一热点突变引起（如镰状细胞病属于少见的低异质性单突变疾病），而是呈现高度的等位基因异质性。若采用传统“一突变一疗法”的定制化策略，研发、监管与临床转化成本极高。因此，在致病基因内源位点或基因组安全港（safe harbour）定点插入全长 cDNA 或 [[超级外显子|super-exon]]，实现**突变无关（mutation-agnostic）的普适性基因矫正**，成为基因治疗的终极范式之一。早期病毒载体（如慢病毒、AAV）虽能递送功能基因，却面临插入致突变、需重复给药、免疫原性、包装容量受限以及非内源调控元件导致表达波动等固有障碍。

![c3p05_lampe2026_fig1](../attachments/Zotero/lampeProgrammableEnzymesTargeted2026/c3p05_lampe2026_fig1.webp)

> [!example]- Fig. 1 逐 Panel 深度拆解（大片段 DNA 插入技术的临床需求）
> - **Panel a（ClinVar 致病突变分布环图）**：基于 ClinVar 数据库对 **6,451 个致病基因**的统计显示，仅 **22.49%** 的基因仅含 1 种独特致病突变；**41.98%** 含 2–10 种突变；**30.85%** 含 10–100 种突变；另有 **4.68%** 的基因存在超过 100 种不同致病突变。合计超过 **77.5%** 的遗传病基因具有多突变异质性。
> - **Panel b（单一突变传统编辑模式）**：针对由单一外显子突变引起的遗传病，传统碱基编辑或先导编辑可直接原位修正该突变。
> - **Panel c（多突变异质性疾病的两种应对策略对比）**：上半路径显示，面对同一基因内数百种分散突变，逐一开发数百种定制编辑策略在临床上不可行（红叉标注）；下半路径展示“突变无关基因矫正”——通过将完整功能编码序列（含终止信号）定点插入**基因组安全港**（由外源/特定启动子驱动）或直接插入**致病基因上游内源位点**（利用内源启动子生理调控，并使下游携带各类致病突变的外显子不再表达），以单一药物覆盖全人群基因型。

## 2. 全景演化图谱与核心工程参数速查表

自然界中的 [[可移动遗传元件|MGE]]（mobile genetic elements）横跨生命三域，演化出了无需暴露 DSB 即可催化 kb 级 DNA 插入、切除或重排的多样化酶家族。结合计算基因组挖掘、同源物筛选、理性结构改造与定向进化，该领域正沿着“**蛋白-DNA 固定识别 → 两步级联适配 → 天然 RNA 引导单步写入**”的轨迹快速演进。

![c3p05_lampe2026_mech1](../attachments/Zotero/lampeProgrammableEnzymesTargeted2026/c3p05_lampe2026_mech1.webp)

> [!tip] 原理插图导读（图 mech1）
> 本图将综述涵盖的五大类无 DSB 大片段插入平台按“靶向可编程性递增”排列为五个演进阶段，并同步呈现其分子机制简图、ORF 尺寸、供体/序列约束及核心瓶颈。底部的工程权衡轴直观揭示了全文的核心规律：**靶向可编程性的提升往往伴随多亚基复杂度上升与“活性—特异性”动力学再平衡挑战**，例如从 1.0–1.8 kb 的单酶非特异性转座酶演进至 8.5 kb 的多亚基 Type I-F CAST（`evoCAST`），虽然实现了 RNA 引导与极高产物纯度，但同时引入了递送载量与进化后 gRNA 非依赖脱靶的新课题。

### 核心工程参数横向速查表

下表严格依据原文 Table 1 及正文披露的全部实验参数整理；原文未给出具体数值的条目均标注为“原文未报告”，必要的领域共识标注为 `[背景补充]`。

| 平台体系 | 核心酶架构与催化域 | ORF 尺寸 | 供体底物 | 可编程性 | 靶向与序列约束 | 插入片段上限与人源效率 | 脱靶与副产物特征 | 递送瓶颈与临床转化挑战 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **piggyBac** | 真核 DDE 转座酶（源自粉纹夜蛾 *Trichoplusia ni*） | 1.8 kb | DNA | 否 | 需 300 bp 末端反向重复（TIR）；识别 `TTAA` 位点 | kb 级（精确上限原文未报告）；人源活性高 | 全基因组随机插入（基因间区、UTR、基因内）；无 DSB | CAR-T 临床试验中出现 **2 例 T 细胞淋巴瘤**，导致试验主动暂停 |
| **Sleeping Beauty** | Tc1/mariner 家族 DDE 转座酶 | 1.0 kb | DNA | 否 | 需 250 bp TIR；识别 `TA` 位点 | kb 级（精确上限原文未报告）；人源活性高 | 全基因组随机插入，存在插入致突变风险 | CARAMBA CAR-T 临床试验进行中；随机整合安全性隐忧 |
| **dCas9–TP 融合体** | dCas9 / nCas9 / ZFP / TALE 融合 piggyBac 或 Sleeping Beauty | >5 kb | DNA | 是 | 依赖所融合的转座酶末端与 DBD/sgRNA | kb 级（精确上限原文未报告）；效率原文未报告 | 靶向富集有限，**广泛脱靶插入持续存在**；若用活性 Cas9 则引入 DSB | 转座酶自身强 DNA 结合力难以屏蔽；削弱 DNA 结合域 + TALE 融合初现降脱靶潜力（尚缺全基因组测序验证） |
| **Cre / LoxP** | 噬菌体/酵母 [[酪氨酸重组酶|Y-SSR]] | 1.0 kb | DNA | 需工程化 | 34 bp `loxP` 位点；动力学偏向切除 | kb 级（精确上限原文未报告）；常用于条件性敲除 | 高度位点特异；无暴露 DSB，经共价蛋白-DNA 中间体 | 需预装 `loxP` 位点；定向进化（如 SLiDE）耗时且受限于天然序列同源性 |
| **大丝氨酸重组酶（S-SSR）** | 噬菌体 [[大丝氨酸重组酶|S-SSR]]（如 Bxb1、PhiC31、Dn29） | ~1.5 kb | DNA | 需工程化 | 40 bp 附着位点（`attP`/`attB` → `attL`/`attR` 单向整合） | kb 级（精确上限原文未报告）；野生型人源效率有限，新挖掘同源物在伪位点可达 **~50%**；ZFP-SSR 内源伪位点 <1% | 高度位点特异；无暴露 DSB；但天然伪位点稀少且多点分布 | 传统需借助 DSB-HDR 预装 [[着陆垫|landing pad]]；dCas9-Dn29 已在 hESC 和 T 细胞实现靶向整合 |
| **PASSIGE / PASTE** | 先导编辑器（nCas9-RT）+ 进化型 S-SSR（Bxb1） | ~8.0 kb | DNA | 是 | 40 bp 附着位点（可截短至 **20 bp**）；由 pegRNA 编程 | kb 级（已演示人 FIX、vWF 表达及 **40 kb** 倒位）；早期受 Bxb1 限制约 **10%**，进化后显著提升（具体终值原文未报告） | 高度特异，但多步酶反应产生 **Indels 与空着陆垫**；进化型 Bxb1 在脱靶伪位点具活性；易整合整个质粒骨架 | 多组分尺寸庞大（~8 kb）；质粒骨架易诱发不良免疫应答（需改用微环 DNA）；已验证小鼠肝细胞体内编辑 |
| **Bridge Recombinases（IS110 / IS1111）** | DEDD RuvC 样结构域 + 丝氨酸 Tnp 结构域 + [[桥接RNA|bridge RNA]]（或 seekRNA） | 1.0 kb | DNA | 是 | 14 bp 靶点与 14 bp 供体位点（分别由 TBL / DBL 碱基配对识别） | 人类细胞已验证 **134 kb 缺失**与近 **1 Mb 倒位**（插入上限与精确效率原文未报告） | 近无痕重组；14 bp 识别区在大基因组中特异性不足，存在 bridge RNA 依赖性脱靶 | 极紧凑（1 kb）极利递送；链入侵机制未明（或依赖瞬时 ssDNA）；需延长 TBL 序列以压低脱靶 |
| **R2 逆转录转座子** | 真核 [[非长末端重复逆转录转座子|non-LTR retrotransposon]]（如斑胸草雀 `R2Tg`） | ~3.8 kb | **RNA** | 否 | 系统特异性 ~1 kb UTR；靶向多拷贝 **28S rRNA** 基因位点 | kb 级（原文未报告上限）；植物水稻中优化变体达 **17%**（人源精确效率原文未报告） | 特异性高，但频繁产生**不完整截短插入**；高水平破坏 rDNA 位点导致细胞适应度下降与拷贝数丢失 | 纯 RNA 模态规避 DNA 毒性；内源 28S rDNA 破坏存在细胞毒性（减弱内切酶活性可缓解） |
| **STITCHR** | `SpCas9 H840A` 切口酶融合工程化 `R2ToccΔ1-169` + sgRNA + 工程化 R2 RNA | ~8.0 kb | **RNA** | 是 | **无痕**，50 bp 同源臂（sgRNA 决定靶点） | **1 bp 至 12.7 kb**；HEK 细胞 DNA 递送 **5–10%**，纯 RNA 递送 **<1%** | 高度特异、无痕插入；机制类似先导编辑（利用暴露 3′ DNA 瓣） | 展示全 RNA 靶向大片段写入可行性，但当前效率偏低且蛋白融合体较大（~8 kb） |
| **Type I-F CAST（含 evoCAST）** | QCascade（TniQ-Cas8-Cas7-Cas6-crRNA）+ TnsAB + TnsC（剪切-粘贴） | ~8.5 kb | DNA | 是 | 60 nt crRNA（32 nt 引导序列）；`5'-CN` PAM（部分同源物近无 PAM）；75–300 bp 转座子末端；下游 ~50 bp 插入（偏向 T-RL） | kb 级（原文未报告上限）；细菌原生在靶率近 **100%**；野生型 PseCAST 人源 <0.1%（+ClpX 达 ~1%）；**evoCAST 人源达 10–30%**（提升 >200 倍） | 细菌单纯插入、产物纯度极高、**无 Indel**；但 PACE 进化后的 `evoCAST` 出现 gRNA 非依赖脱靶（约 **35% 在靶**，其余散落于开放染色质） | 多组分（~8.5 kb）递送瓶颈明显（HuH7/HeLa/K562 效率显著低于 HEK293T 与原代成纤维细胞）；野生型依赖具蛋白质组毒性的 ClpX（`evoCAST` 已摆脱） |
| **Type V-K CAST（含 HELIX / MG64-1）** | 单效应蛋白 Cas12k + TniQ + 宿主因子 S15 + sgRNA + TnsB + TnsC（复制-粘贴） | ~5.5 kb | DNA | 是 | 17–23 nt 靶序列；`5'-GTN` PAM；75–300 bp 转座子末端；3′ 下游 ~30 bp 插入（偏向 T-LR） | kb 级（原文未报告上限）；N7HELIX 人类游离体 **~0.05%**；MG64-1（融合 DBD + ClpX）人类单拷贝位点达 **2%** | 缺失 TnsA 导致**共整合体**（质粒骨架 + 双拷贝转座子）；细菌原生在靶率 ~50%（降 TnsC 可至 >97%；HELIX 融合切口酶可消除共整合体并将细菌在靶率提至 88–96%）；MG64-1 人源在靶与脱靶事件量级相当 | 架构较 Type I-F 更紧凑，但需强制共递送细菌核糖体蛋白 **S15** 以形成 R-loop，且仍依赖 ClpX；TnsC 易非特异成丝 |

## 3. 非特异性转座酶：高活性与重编程困局

> [!tip] 机制直觉类比：装了 GPS 却刹不住车的“货运卡车”
> 天然非特异性转座酶（如 piggyBac 与 Sleeping Beauty）好比动力充沛、货厢巨大的自动驾驶卡车，只要路边出现 `TTAA` 或 `TA` 这种随处可见的简短路标就会立刻卸货。科学家尝试将它与 Cas9、锌指蛋白（ZFP）或 TALE 等“高精度 GPS 导航模块”拴在一起，希望它只在指定地址卸货；然而卡车自身的随机卸货开关并未彻底切断，在驶向目的地的沿途依然会频繁触发随机卸载，导致全基因组范围内的脱靶插入。

天然真核转座子结构极为紧凑，仅包含定义两端的末端反向重复序列（TIR）及负责催化“剪切-粘贴”的 DDE 转座酶。尽管基因组挖掘与蛋白质语言模型（PLM）正在持续发掘在人类细胞中高活性的新型转座酶，但其在治疗应用中的致命短板在于**随机整合引发的插入致突变风险**——最典型的警示案例是 piggyBac 介导的 CAR-T 临床试验因诱发 2 例 T 细胞淋巴瘤而被主动暂停。

将 piggyBac 或 Sleeping Beauty 与 Gal4、ZFP、TALE 或 dCas9 融合虽能适度提高靶位点插入频率，但广泛脱靶始终难以根除；若改为融合具有切割活性的 Cas9，则会重新引入 DSB，丧失转座酶的核心安全优势。最新的破局思路是**同步引入削弱转座酶自身 DNA 结合能力的突变，再融合 TALE 蛋白**，在表型筛选中已将脱靶降低至接近本底水平（但仍亟待全基因组无偏测序验证）。

![c3p05_lampe2026_fig2](../attachments/Zotero/lampeProgrammableEnzymesTargeted2026/c3p05_lampe2026_fig2.webp)

> [!example]- Fig. 2 逐 Panel 深度拆解（非特异性转座酶用于 DNA 插入）
> - **Panel a（piggyBac 天然元件结构）**：展示源自节肢动物粉纹夜蛾（*Trichoplusia ni*）的自主可移动遗传元件，由两侧蓝色三角所示的末端反向重复序列（TIR）及中间编码的 piggyBac 转座酶组成。
> - **Panel b（转座生命周期与随机落点）**：转座酶将转座子从供体位点切除形成环状中间体，随后仅需极短基序（piggyBac 为 `TTAA`，Sleeping Beauty 为 `TA`）即可整合至基因组，落点随机分布于基因间区（Intergenic）、非翻译区（UTRs）乃至蛋白质编码区内部（Intragenic）。
> - **Panel c（DBD 融合重编程的局限性）**：上方全基因组插入峰图显示野生型转座酶的均匀随机分布；下方将其融合至 Cas9、ZF 或 TALE 等 DNA 结合域（DBDs）后，紫色三角标注的靶位点出现显著富集峰，但全基因组背景仍残留大量不可忽视的脱靶插入信号。

## 4. 位点特异性重组酶（SSR）与两步级联策略（PASSIGE / PASTE）

> [!tip] 机制直觉类比：精密铁路道岔与“先铺站台再停车”的两步施工
> 经典 [[位点特异性重组酶|SSR]] 如同精密的铁路道岔切换装置：酶蛋白通过形成共价蛋白-DNA 中间体完成轨道无缝切换，全程绝不让铁轨悬空断裂（无暴露 DSB）。但道岔只能安装在出厂时焊死规格的专用轨枕（如 `attB`/`attP`）上。为了把火车停在任意城市，**PASSIGE/PASTE** 采取了巧妙的“两步施工”：先派灵活的小型工程队（[[先导编辑|prime editing]]）在任意目标地址原位铺设一块 20–40 bp 的微型站台（着陆垫），再由大丝氨酸整合酶（Bxb1）将千碱基级重型列车一次性精准停靠。

### 4.1 酪氨酸重组酶 vs 大丝氨酸重组酶

SSR 主要源自噬菌体溶原周期或酵母，依据催化活性残基分为两大进化独立家族：
- **[[酪氨酸重组酶|Y-SSR]]**（如 Cre、Flp、$\lambda$ 整合酶）：同时催化插入与切除，且动力学上倾向于切除（广泛用于 `lox-stop-lox` 条件性基因表达开关）。
- **[[大丝氨酸重组酶|S-SSR]]**（如 Bxb1、PhiC31）：识别两条不同的附着位点 `attP` 与 `attB`，重组后生成杂合的 `attL` 与 `attR`。由于逆向切除需要额外的重组方向性因子（RDF），S-SSR 在异源真核宿主中无需辅助因子即可实现**单向、不可逆的大片段插入**。

### 4.2 突破固定位点限制的四条工程路线

1. **预装着陆垫（Pre-installed landing pad）**：传统上需先借助 DSB 依赖的同源重组将 `attB`/`attP` 导入安全港，虽在 ESC/iPSC 细胞系构建中极为高效（重组酶介导的盒式交换，RMCE），但抵消了无 DSB 优势，限制了体内治疗。
2. **靶向天然伪位点与同源物挖掘**：哺乳动物基因组中存在与天然识别位点部分同源的 [[伪位点|pseudosites]]。近期宏基因组挖掘发现了多类新型 Y-SSR 与 S-SSR，部分酶在人类伪位点上的整合效率已接近 **50%**。
3. **[[底物连锁定向进化|SLiDE]] 与 DBD 融合**：SLiDE 将重组酶突变体与其目标位点物理偶联在同一 DNA 分子上，逐轮将识别序列向目标伪位点漂移；然而该过程费时费力、每个新靶点都需重新进化，且仍受限于与原生序列的部分同源性。将模块化小丝氨酸重组酶（如 Gin）或新型重组酶（如 **Dn29**）与 ZFP、TALE 或 dCas9 融合，可增强在特定伪位点的选择性——dCas9-Dn29 已在人类胚胎干细胞和 T 细胞中实现靶向插入。
4. **先导编辑联用整合酶（PASSIGE 与 PASTE）**：利用 nCas9-逆转录酶（PE）以无 DSB 方式在任意用户定义位点写入 `attB` 着陆垫，随即由进化型 Bxb1 整合 kb 级货物。该策略已成功实现人凝血因子 IX（FIX）与血管性血友病因子（vWF）的靶向插入表达、与亨特综合征（Hunter syndrome）相关的 **40 kb** 基因组倒位，以及小鼠肝细胞的体内编辑。但其多步级联架构也带来了**Indel 形成、空着陆垫残留、进化型 Bxb1 的伪位点脱靶以及全质粒骨架共整合**（需使用微环 DNA 供体规避）等工程瓶颈。

![c3p05_lampe2026_fig3](../attachments/Zotero/lampeProgrammableEnzymesTargeted2026/c3p05_lampe2026_fig3.png)

> [!example]- Fig. 3 逐 Panel 深度拆解（SSR 实现精准 DNA 插入的六大范式）
> - **Panel a（噬菌体溶原化起源）**：展示噬菌体编码的 SSR（Bxb1、PhiC31、Cre）识别噬菌体 `attP` 与宿主细菌 `attB`，催化溶原整合并在插入序列两侧形成杂合 `attL` 与 `attR` 位点。
> - **Panel b（Cre-loxP 条件性表达开关）**：上游 `lox-stop-lox` 终止盒阻断报告基因转录；在细胞状态特异性或 4-OHT 诱导型启动子驱动 Cre 表达后，终止盒被环化切除，激活下游报告基因表达。
> - **Panel c（安全港预装着陆垫策略）**：先在安全港预设 `attB` 着陆垫，共递送携带 `attP` 的供体质粒（pDonor）与 Bxb1 实现精准丝氨酸重组整合。
> - **Panel d（天然伪位点与 DBD 融合增效）**：利用基因组中部分同源的天然伪位点免去预装着陆垫步骤；将重组酶融合 Cas9 或 ZF 可显著提升对特定伪位点的选择性。
> - **Panel e（定向进化重编程）**：通过多轮定向进化（如 SLiDE）驱动重组酶识别与原生位点同源性有限的新型附着位点。
> - **Panel f（PASSIGE / PASTE 两步级联）**：先导编辑器先在用户自定义位点写入着陆垫，随后由 Bxb1 介导 pDonor 大片段货物的丝氨酸重组整合。

## 5. 新一代 RNA 引导体系：IS110 桥接重组酶与非 LTR 逆转录转座子

> [!tip] 机制直觉类比：双臂分子魔术贴（IS110）与“边读蓝图边现浇”（STITCHR）
> - **IS110 [[桥接重组酶|bridge recombinase]]** 宛如一把由单条折叠 RNA 充当“双面魔术贴”的分子钳：左臂（靶标结合环 TBL）通过碱基配对抓住基因组靶点，右臂（供体结合环 DBL）同步抓住环状供体 DNA，紧凑的 1 kb 酶核将两条 DNA 拉近并完成无缝切接，不仅能插入，还能一键实现大片段缺失与倒位。
> - **R2 / STITCHR** 则像一台“现场 3D 打印机”：传统工具必须先运来沉重的预制混凝土构件（双链 DNA 供体，易触发细胞免疫警报），而 STITCHR 只需用 nCas9 在靶点划开一道单链切口，直接以暴露的 3′ DNA 末端作引物，照着轻便的 **RNA 蓝图**（纯 RNA 供体）现场逆转录现浇出长达 12.7 kb 的 DNA 新链，实现真正意义上的无痕写入。

![c3p05_lampe2026_mech2](../attachments/Zotero/lampeProgrammableEnzymesTargeted2026/c3p05_lampe2026_mech2.webp)

> [!tip] 原理插图导读（图 mech2）
> 本图采用双栏对照结构精细解析了两类无需预装着陆垫的新兴 RNA 引导写入机制。左栏（A）突出 **IS110 突触复合物**中 DEDD RuvC 样结构域与丝氨酸 Tnp 结构域的协同，以及 Bridge RNA 通过 TBL 与 DBL 同步配对 14 bp 靶点与供体的双环拓扑，直接导出插入、缺失（134 kb）与倒位（~1 Mb）三种重排结局；右栏（B）按四步反应流完整呈现 **STITCHR** 如何将 SpCas9 H840A 切口酶与截短体 `R2ToccΔ1-169` 偶联，通过 TPRT 实现纯 RNA 供体介导的无痕大片段整合。

### 5.1 RNA 引导桥接重组酶（IS110 / IS1111 家族）

两个研究团队独立在细菌 IS110 与 IS1111 家族转座子中发现了编码非编码 RNA——**[[桥接RNA|bridge RNA]]**（或称 **seekRNA**）——的天然 RNA 引导位点特异性重组酶。这是自然界首次被发现的、完全由 RNA–DNA 碱基配对而非蛋白–DNA 互作决定重组特异性的 SSR 系统：
- **天然生活史**：IS110 元件嵌入细菌基因间重复回文序列（REP）中，切除环化后在连接处自发拼接出一个启动子，驱动 bridge RNA 表达，进而引导再次插入空置的 REP 位点。
- **结构与催化特色**：冷冻电镜结构揭示，IS110 蛋白同时包含保守的 **DEDD RuvC 样结构域**与**丝氨酸 Tnp 结构域**，二者存在直接功能互作；其靶点识别机制完全不同于 CRISPR–Cas 系统，但具体的 DNA 链入侵机制尚未完全阐明（推测依赖瞬时 ssDNA 暴露）。
- **人类细胞里程碑与核心瓶颈**：最新研究已证实桥接重组酶在人类细胞中具有活性，成功催化高达 **134 kb 的染色体大片段缺失**和接近 **1 Mb 的染色体倒位**。由于其编码区仅 **~1 kb**，在载体包装上具备压倒性优势；但天然 **14 bp** 的靶标与供体结合区在 3 Gb 人类基因组中远不足以保证唯一性，未来必须通过延长 TBL 结合区与精细设计 bridge RNA 来压制脱靶重排。

![c3p05_lampe2026_fig4](../attachments/Zotero/lampeProgrammableEnzymesTargeted2026/c3p05_lampe2026_fig4.png)

> [!example]- Fig. 4 逐 Panel 深度拆解（RNA 引导位点特异性重组）
> - **Panel a（细菌 REP 元件与环化激活）**：IS110 从细菌 REP 元件切离形成环状中间体，环化连接处形成启动子表达 bridge RNA，随后重新整合至空置 REP 位点。
> - **Panel b（Bridge RNA 双重识别）**：单条 bridge RNA 同时识别基因组靶位点与环状供体 DNA，驱动 IS110 催化丝氨酸重组。
> - **Panel c（IS110 突触复合物示意图）**：清晰标示 bridge RNA 的两个核心功能环——**靶标结合环（TBL）**与基因组 Target DNA 配对，**供体结合环（DBL）**与 Donor DNA 配对。
> - **Panel d（三种可编程基因组重排）**：仅通过修改 bridge RNA 序列，即可灵活实现近无痕的 RNA 引导基因组插入、基因组缺失与基因组倒位。

### 5.2 位点特异性非 LTR 逆转录转座子（R2 与 STITCHR）

与 DNA 转座子不同，[[非长末端重复逆转录转座子|non-LTR retrotransposon]] 以 **RNA 为中间体**，经由**[[靶标引物逆转录|TPRT]]**机制完成整合。尽管 LINE-1 等成员高度随机，但真核生物中广泛存在的 **R2 元件**能够高度特异地靶向多拷贝 **28S rRNA** 基因阵列。

- **R2Tg 的跨物种应用与局限**：四个研究组独立鉴定出源自斑胸草雀（*Taeniopygia guttata*）的高活性元件 `R2Tg`，在人类细胞 rDNA 位点实现了靶向基因插入；优化后的 `R2Tg` 变体还在烟草和水稻中实现了靶向整合（水稻效率高达 **17%**）。然而，原生 R2 系统存在两大痛点：（1）频繁产生**不完整截短货物插入**，破坏靶位点却无法形成功能基因；（2）高水平破坏 28S rDNA 位点会带来显著的细胞适应度代价与长期拷贝数丢失（降低内切酶活性可缓解）。
- **STITCHR（无痕重编程突破）**：为摆脱对 28S rDNA 的束缚，研究者系统表征了 `R2Tg` 与来自哺乳动物伊比利亚鼹鼠（*Talpa occidentalis*）污染支架的 `R2Tocc`，通过改造 UTR 序列与 **50 bp 同源臂**，并将截短体 `R2ToccΔ1-169` 融合至 **`SpCas9 H840A` 切口酶**，构建出 **STITCHR** 平台。它在机制上与先导编辑异曲同工——借助 Cas9 单链切口暴露的 3′ DNA 瓣启动 TPRT，实现了从 **单碱基至 12.7 kb** 的任意位点无痕插入。尽管当前效率尚属温和（HEK 细胞 DNA 递送 **5–10%**；纯 RNA 递送 **<1%**），但其验证了“**全 RNA 递送大片段精准写入**”的可行性，为彻底规避双链 DNA 供体毒性指明了方向。

![c3p05_lampe2026_fig5](../attachments/Zotero/lampeProgrammableEnzymesTargeted2026/c3p05_lampe2026_fig5.png)

> [!example]- Fig. 5 逐 Panel 深度拆解（非 LTR 逆转录转座子介导 RNA 模板大片段插入）
> - **Panel a（斑胸草雀 R2Tg 天然生活史）**：展示 `R2Tg` 靶向多拷贝 28S rRNA 基因阵列，经转录翻译组装为 RNP 复合物，识别空置 28S rRNA 位点并完成逆转录转座。
> - **Panel b（TPRT 分子步骤）**：R2 逆转录酶结合并切开靶点底链（1° 链切口）→ 供体 RNA 退火至切口处，以暴露的 DNA 末端为引物进行第一链 cDNA 合成 → 链交换与第二链切口（2° 链切口）→ 由宿主聚合酶或 R2 自身完成第二链合成（图中以 `?` 标示尚未完全解析的酶学细节）→ 宿主 DNA 修复因子解析中间体，完成靶向插入。
> - **Panel c（STITCHR 组分设计）**：由工程化 R2 RNA（含同源臂）、Cas9 sgRNA 以及 `SpCas9 H840A–R2ToccΔ1-169` 融合蛋白构成。
> - **Panel d（STITCHR 重靶向无痕插入）**：Cas9 切口酶在重靶向位点产生单链切口并招募融合的 R2 酶，经 TPRT 在自定义位点实现无痕大片段整合。

## 6. 重点聚焦：CRISPR 相关转座酶（CAST）的机制与人源化突破

> [!tip] 机制直觉类比：模块化双体吊装系统（Type I-F 精密切割 vs Type V-K 连托盘焊死）
> [[CRISPR相关转座酶|CAST]] 是自然界将“CRISPR 精准导航仪”与“Tn7 样重型转座起重机”直接耦合的天然杰作。
> - **Type I-F CAST** 配备了完整的双剪刀（TnsA + TnsB），能将货物从运输托盘（供体质粒）上干脆利落地彻底剪下并单一、定向地安放在靶点下游 ~50 bp 处（**剪切-粘贴 → 单纯插入**）；缺点是整套起重机由多个大部件拼装而成（~8.5 kb），运输极为费力。
> - **Type V-K CAST** 将导航仪精简为紧凑单机（Cas12k，总长 ~5.5 kb），却丢掉了剪断另一条链的 TnsA 剪刀，结果每次吊装都会把整块运输托盘连带双份货物一起焊进基因组（**复制-粘贴 → 共整合体**），且桥接零件 TnsC 容易在铁轨上到处乱搭积木（非特异成丝），引发脱靶。

### 6.1 亚型多样性与两大主力体系机制对比

生物信息学挖掘发现，缺乏切割活性的 CRISPR–Cas 系统被 Tn7 样转座子“征用”以实现 RNA 引导转座。目前已有 **5 种 CAST 亚型**（I-B1、I-B2、I-D、I-F、V-K）在 *E. coli* 中获功能验证，但 I-B 与 I-D 即使在细菌中效率亦较低，故哺乳动物转化主要聚焦于 **Type I-F** 与 **Type V-K**。

```mermaid
flowchart TB
    A["天然 CAST 两大主力亚型"] --> B["Type I-F CAST (~8.5 kb)<br/>QCascade(TniQ-Cas8-Cas7-Cas6-crRNA) + TnsAB + TnsC"]
    A --> C["Type V-K CAST (~5.5 kb)<br/>Cas12k + TniQ + 宿主因子S15 + sgRNA + TnsB + TnsC"]
    B --> B1["含 TnsA 核酸内切酶: 剪切-粘贴 (Cut-and-Paste)"]
    B1 --> B2["产物纯度极高: 单纯插入 (T-RL偏向) · 下游~50 bp · 细菌在靶>99%"]
    B2 --> B3["人源化路径: 筛选PseCAST → QCascade结构改造 → PACE连续进化"]
    B3 --> B4["evoCAST 突破: 人源效率10-30% (>200倍提升) · 摆脱ClpX · 无Indel"]
    B4 --> B5["遗留挑战: ~35%在靶率 (gRNA非依赖开放染色质脱靶) · 多组分递送"]
    C --> C1["缺失 TnsA: 复制-粘贴 (Copy-and-Paste)"]
    C1 --> C2["副产物与脱靶: 共整合体 (双拷贝+质粒骨架) · 下游~30 bp · 细菌在靶<50%"]
    C2 --> C3["工程改造: 降TnsC提特异性(>97%) · HELIX(TnsB-切口酶)消共整合体"]
    C3 --> C4["MG64-1 突破: 融合DBD(Sso7d/H1/HMGN1) + ClpX → 人源单拷贝达2%"]
    C4 --> C5["遗留挑战: 仍依赖S15与ClpX · 人源在靶与脱靶事件量级相当"]
```

- **Type I-F CAST 分子细节**：由 60 nt crRNA（含 32 nt 引导序列、5′ 手柄与 3′ 茎环）引导，通常识别 `5'-CN` PAM（部分同源物近乎无 PAM 限制）。整合发生在靶点下游 **~50 bp** 处；通过对转座子末端进行选择性截短，可将插入方向强烈偏向 **T-RL 构型**，大幅提升产物均一性。细菌整合宿主因子（IHF）可增强部分 I-F 同源物活性。
- **Type V-K CAST 分子细节**：使用单效应蛋白 Cas12k，天然依赖 crRNA + tracrRNA（已工程化为单条 sgRNA），识别 17–23 nt 靶点与 `5'-GTN` PAM，在 3′ 端下游 **~30 bp** 处以 **T-LR 方向**为主插入。结构生物学揭示其三大独特机制约束：（1）在靶与非靶整合共用蛋白组分；（2）必须依赖细菌核糖体蛋白 **S15** 辅因子才能正确形成 R-loop；（3）TnsC 在非特异性 DNA 上易发生乱序成丝（filamentation），下调 TnsC 表达水平即可将细菌在靶率从 <50% 提升至 **>97%**。

### 6.2 从 0 到 30%：CAST 人源化工程的四阶段跃迁

迄今全球仅有三个 CAST 系统在人类基因组中实现了可检测的靶向整合——**VchCAST（I-F）、PseCAST（I-F）与 MG64-1（V-K）**。其攻关历程勾勒出一条清晰的工程化路线图：

1. **亚基分步质检与 ClpX 依赖性发现**：早期筛选出先导 I-F 系统 `PseCAST`，但在人类细胞中初始效率未超过 **0.1%**。共表达细菌解折叠酶 **ClpX**（推测用于解离转座后复合物）将效率推升至 **~1%**，却因 ClpX 招募序列要求宽松而对人类宿主蛋白质组造成严重毒性破坏。
2. **Type V-K 的精准修补（HELIX 与 MG64-1）**：
   - **HELIX**：在 TnsB 上融合归巢切口酶（nicking homing endonuclease），在细菌中几乎彻底消除共整合体并将特异性由 ~55% 提升至 **88–96%**；将其与高活性同源物 `N7CAST` 结合构建的 `N7HELIX` 在人类细胞中实现约 **0.05%** 的游离体（episomal）整合且共整合体同步骤降。
   - **MG64-1**：通过挖掘 SRA 及专有数据库获得；为解决其在人类细胞中的弱 DNA 结合与溶解度难题，研究者在 Cas12k 与 TniQ 上融合小型 DNA 结合域（**Sso7d、人 H1 或人 HMGN1**），配合 ClpX 终于在人类单拷贝基因组位点取得高达 **2%** 的靶向整合效率（但脱靶与在靶事件数量级相当，尚待深入表征）。
3. **噬菌体辅助连续进化（[[噬菌体辅助连续进化|PACE]]）催生 `evoCAST`**：针对转座酶高度动态、难以纯理性设计的痛点，研究者在细菌中将“靶向插入启动子”与噬菌体必需蛋白 `gIII` 的表达直接偶联，历经**数百小时连续进化**优化 TnsA、TnsB、TnsC 全部三个组分，再叠加经结构工程优化的 QCascade，诞生了里程碑系统 **`evoCAST`**。
   - **核心突破**：在 HEK293T 细胞与人类原代成纤维细胞中实现 **10–30%** 的整合效率（较起点提升 **>200 倍**），覆盖 **14 个不同基因组位点**并兼容多种治疗性货物；完整保留了 Type I-F CAST 的强方向性偏向与**零可检出 Indel** 优势，且**彻底摆脱了有毒因子 ClpX 的依赖**。
   - **两大遗留瓶颈**：其一，在 HuH7、HeLa 和 K562 细胞中效率显著偏低，提示**多组分递送**而非内在酶活成为主要制约；其二，PACE 赋予 TnsAB 更快的结合/解离动力学反而诱发了 **gRNA 非依赖性脱靶**——仅约 **35%** 的整合事件发生在靶位点，其余随机散落于开放染色质区域。

![c3p05_lampe2026_fig6](../attachments/Zotero/lampeProgrammableEnzymesTargeted2026/c3p05_lampe2026_fig6.png)

> [!example]- Fig. 6 逐 Panel 深度拆解（CAST 介导的 RNA 引导 DNA 整合与工程化）
> - **Panel a（天然 CAST 工作流）**：细菌安全港空置靶位点经 CRISPR 复合物识别 → 招募转座体与供体质粒 → 定点插入完成编辑。
> - **Panel b（Type I-F CAST 架构与特异性）**：展示 ~8.5 kb 操纵子（靶向模块 TniQ-Cas8-Cas7-Cas6-crRNA 与整合模块 TnsAB-TnsC），执行剪切-粘贴生成单纯插入；下方 *E. coli* 全基因组测序图显示野生型在靶率 **>99%**。
> - **Panel c（Type V-K CAST 架构与 TnsC 调控）**：展示 ~5.5 kb 操纵子（Cas12k-TniQ-S15-sgRNA 与 TnsB-TnsC），执行复制-粘贴生成含双拷贝转座子与质粒骨架的共整合体；野生型在靶率 **<50%**，下调 TnsC 表达后跃升至 **>97%**。
> - **Panel d（系统发育多样性）**：展示 Type I-F（含 Tn7、VchCAST、AcaCAST 与加粗标注的人源活性标杆 **PseCAST**）与 Type V-K（含 Tn5053、AcCAST、N7CAST、ShCAST 与加粗标注的 **MG64-1**）进化树。
> - **Panel e（四大理性工程策略）**：理性突变增强 DNA 结合、嵌合 CAST 拓展模块化、亚基融合精简组分并降脱靶、合成融合 DBD（提升活性）与切口酶（消除共整合体）。
> - **Panel f（PACE 连续进化原理与收益）**：靶向插入启动子激活 `gIII`（OFF → ON）驱动噬菌体在宿主 *E. coli* 中增殖，进化后的 `evoCAST` 在人类细胞中实现 **>200 倍**整合效率跃升。

![c3p05_lampe2026_mech3](../attachments/Zotero/lampeProgrammableEnzymesTargeted2026/c3p05_lampe2026_mech3.webp)

> [!tip] 原理插图导读（图 mech3）
> 本图上半部分将 Type I-F 与 Type V-K 两类 CAST 的操纵子基因排布、PAM 与下游插入距离（~50 bp vs ~30 bp）、产物拓扑结构（单纯插入 vs 共整合体）及细菌原生特异性进行了 1:1 并排对比；下半部分则将综述后半段分散的工程化进展提炼为**同源物挖掘、理性融合改造（HELIX/DBD）、PACE 连续进化（evoCAST）与低免疫原性供体递送（INSTALL）**四大支柱，完整勾勒出 CAST 迈向临床转化的技术路径。

## 7. 全局反思：核心权衡、递送突破与未来展望

> [!warning] 贯穿全领域的核心定律：可编程性 vs 脱靶风险权衡
> 综述作者在结论中一针见血地指出，迄今几乎所有大片段 DNA 插入技术均受制于**“可编程性—脱靶风险”的内在张力**：
> 1. **刚性重组酶（经典 SSR）**：特异性极佳、脱靶极低，却极难重编程；
> 2. **高活性非特异性转座酶（piggyBac / Sleeping Beauty）**：效率与载量出色，却因随机插入带来严重基因毒性；
> 3. **RNA 引导系统（IS110 桥接重组酶与 CAST）**：实现了革命性的可编程性，但如何从分子动力学层面解耦“哺乳动物细胞内的高催化活性”与“gRNA 非依赖/短识别区脱靶”，仍是下一阶段成败的决胜点。

### 递送瓶颈与 INSTALL 供体创新

除 R2/STITCHR 外，PASSIGE/PASTE、IS110 与 CAST 均依赖外源 **DNA 供体**。在原代人类细胞及体内环境中，双链 DNA 供体极易激活先天免疫通路（如 cGAS–STING `[背景补充]`）并诱发显著细胞毒性。综述特别强调了一项近期突破——**INSTALL（integration through nucleus-synthesized template addition of large lengths）**：该策略以**环状单链 DNA（circular ssDNA）**递送大片段货物，仅在重组酶识别位点处退火结合一条经化学修饰的短寡核苷酸形成局部双链。实验表明，INSTALL 在人类原代细胞与小鼠体内均大幅降低了细胞毒性与先天免疫反应，显著拓宽了各类 DNA 供体依赖型重组酶与转座酶的体内治疗安全窗。

展望未来，正如 CRISPR–Cas9 从基础发现到成功治愈首位镰状细胞病患者 Victoria Gray 仅走过极短历程，新一代可编程大片段基因插入酶在完成“活性—特异性再平衡”与“非病毒/低毒供体递送”双轮驱动后，有望将基因编辑的临床版图从低异质性单点突变疾病全面拓展至高度异质性的广大复杂遗传病群体。

## 8. 批判性思考与高阶自测题

### Q1：为何 `evoCAST` 在 PACE 进化后摆脱了 ClpX 依赖且人源效率提升 >200 倍，却意外出现了约 65% 的 gRNA 非依赖脱靶？从分子动力学角度如何解释并设计下一代优化方案？

> [!success]- 点击展开深度解析
> - **动力学机制解释**：野生型 Type I-F CAST 在细菌中之所以具备 >99% 的极高特异性，依赖于 QCascade 结合靶点后对 TnsC/TnsAB 招募的严格门控（allosteric gating），且转座后复合物高度稳定，需要宿主解折叠酶 ClpX 辅助解离。在数百小时的细菌 PACE 连续进化中，筛选压力强力富集了能显著提升 TnsABC 催化周转率与结合/解离动力学（on/off kinetics）的突变。这种“过度活跃”的 TnsAB 变体降低了激活阈值，使其在未受 QCascade–crRNA 引导、仅瞬时非特异接触人类开放染色质 DNA 时也能触发转座催化，导致约 65% 的事件变为 gRNA 非依赖脱靶。
> - **下一代优化策略**：（1）在 PACE 进化体系中引入**负向筛选压力（negative selection）**，将非靶位点（无 crRNA 匹配序列）的整合与毒性基因表达偶联，同步筛选“高在靶活性 + 严格 QCascade 依赖门控”的变体；（2）阐明 ClpX 解离转座后复合物的精确分子界面，通过理性突变精准削弱转座后复合物稳定性而非盲目提高 TnsAB 的基础催化活性，从而在维持 ClpX 非依赖的同时恢复原生高特异性；（3）调控 TnsC/TnsAB 亚基化学计量比或采用瞬时 RNP/mRNA 递送缩短酶暴露窗口。

### Q2：假设你需要为一种由同一基因内 >150 种不同外显子点突变引起的肝脏单基因遗传病设计体内基因治疗方案（全长 cDNA 为 4.2 kb），请比较 PASSIGE/PASTE、STITCHR 与 `evoCAST` 三套方案的工程可行性与核心风险。

> [!success]- 点击展开深度解析
> - **策略共性**：由于致病突变高度分散（>150 种），均应采用“突变无关”策略，将 4.2 kb 全长 cDNA（或超级外显子）定点插入该基因第一内含子或肝脏安全港。
> - **PASSIGE / PASTE 方案**：**当前体内转化成熟度最高**（已在小鼠肝细胞验证体内编辑）。优势在于高度特异且 4.2 kb 远在 Bxb1 载量范围内；核心风险在于多组分（~8 kb + pegRNA + DNA 供体）需拆分递送（如 LNP 递送 mRNA + 供体载体），易产生空着陆垫与 Indel，且必须采用微环 DNA 或结合 **INSTALL 环状 ssDNA** 避免质粒骨架共整合与肝细胞先天免疫毒性。
> - **`evoCAST` 方案**：**单步无 Indel 整合优势突出**，且在人类细胞效率可达 10–30%。核心风险在于：（1）目前 ~65% 的开放染色质 gRNA 非依赖脱靶在体内肝脏长期应用中存在不可接受的插入致突变风险；（2）~8.5 kb 多亚基系统在肝癌细胞系 HuH7 中效率显著下降，说明肝脏体内递送仍是严峻瓶颈。
> - **STITCHR 方案**：**递送与免疫安全性最具颠覆潜力**——4.2 kb 远低于其已验证的 12.7 kb 无痕上限，且支持全 RNA 递送，彻底免除 DNA 供体毒性与 AAV 载体依赖。核心瓶颈在于当前纯 RNA 递送效率 **<1%**，短期内难以达到多数肝脏代谢病的临床治疗阈值，亟待通过定向进化提升 R2 逆转录酶进程性与 TPRT 效率。

### Q3：IS110 桥接重组酶编码区仅 ~1 kb，为何综述指出其虽已实现人类细胞 134 kb 缺失与近 1 Mb 倒位，却尚未能直接作为通用人类精准插入工具替代 CAST 或 PASSIGE？

> [!success]- 点击展开深度解析
> 1. **识别序列长度的数学信息量不足**：天然 IS110 bridge RNA 的靶标结合环（TBL）与供体结合环（DBL）仅分别识别约 **14 bp** 序列。在约 $3 \times 10^9\ \text{bp}$ 的人类二倍体基因组中，14 bp 序列随机出现的期望次数约为 $3 \times 10^9 / 4^{14} \approx 11$ 次，若再计入 RNA–DNA 错配容忍度，全基因组范围内将存在大量潜在脱靶位点，极易诱发意外的染色体缺失、易位或倒位。
> 2. **分子机制尚未完全透明**：IS110 复合物不具备经典 CRISPR–Cas 的解旋/R-loop 主动形成机制，其双链 DNA 链入侵（strand invasion）机制尚不明确，可能依赖细胞复制或转录过程中瞬时暴露的单链 DNA（ssDNA），这会制约其在非分裂体细胞或异染色质区域的普遍编辑效率。
> 3. **工程化路径**：需通过延长 TBL 碱基配对长度（原文指出扩展靶标结合设计具备可行性）、结合结构导向突变提高错配敏感性，并阐明链入侵机制以解除对瞬时 ssDNA 的依赖。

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
