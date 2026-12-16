---
title: 'PE-STAR: prime editing with SOS-triggered and RecJ-augmented repair enables high-efficiency editing in <i>Escherichia coli</i>'
tags:
- Literature/GeneEditing
- gene-editing/prime-editing
- gene-editing/dna-repair
- gene-editing/bacterial-engineering
- gene-editing/integrase
- synthetic-biology/counter-selection
authors:
- Xiaoyan Duan
- Haonan Zhang
- Jiugong Lv
- Xiangrui Fan
- Xiaohang Liu
- Qingqing Wang
- Fa Zhang
- Qiang Zhang
- Lin Liu
- Liya Liang
- Rongming Liu
journal: Nucleic Acids Research
year: 2026
published: '2026-03-19'
doi: 10.1093/nar/gkag285
status: 精读完成
related: []
collections:
- 基因编辑/3. CRISPR 编辑拓展与先导编辑
citekey: duanPESTARPrimeEditing2026
zotero-key: 45QDAZUQ
zotero_uri: zotero://select/library/items/45QDAZUQ
---

# PE-STAR: prime editing with SOS-triggered and RecJ-augmented repair enables high-efficiency editing in <i>Escherichia coli</i>

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/45QDAZUQ)
> - **PDF 附件**：[Duan 等 - 2026 - PE-STAR prime editing with SOS-triggered and RecJ-augmented repair enables high-efficiency editing.pdf](file:///C:/Users/yang/Zotero/storage/LBR97NER/Duan%20%E7%AD%89%20-%202026%20-%20PE-STAR%20prime%20editing%20with%20SOS-triggered%20and%20RecJ-augmented%20repair%20enables%20high-efficiency%20editing.pdf)
> - **Citekey**：`@duanPESTARPrimeEditing2026`

---

> [!abstract] 文献核心元数据与一句话总览
> - **英文标题**：PE-STAR: prime editing with SOS-triggered and RecJ-augmented repair enables high-efficiency editing in *Escherichia coli*
> - **第一作者 / 通讯作者**：段晓燕（Xiaoyan Duan） / 梁丽亚（Liya Liang\*）、刘荣明（Rongming Liu\*）（大连理工大学生物工程学院生物智能制造教育部重点实验室）
> - **发表期刊与时间**：*Nucleic Acids Research*（Synthetic Biology and Bioengineering 专栏），2026, 54(6), gkag285（收稿：2026-01-13；修回：2026-03-06；接收：2026-03-10）
> - **DOI**：`10.1093/nar/gkag285`｜**数据与代码**：NCBI SRA `PRJNA1398424`；GitHub `Liurmlab/NGS`；Zenodo `10.5281/zenodo.18993788`
> - **核心突破**：针对原核生物[[先导编辑|Prime Editing]]效率偏低与可编辑片段过短（通常 $\le 4\text{ bp}$）的双重瓶颈，作者在大肠杆菌（*E. coli*）中构建了 **PE-STAR**（Prime Editing with SOS-Triggered and RecJ-Augmented Repair）平台。该系统通过“**三重 $3' \to 5'$ 外切酶敲除（$\Delta sbcB\;\Delta exoX\;\Delta xseA$）保护编辑链** + **$5' \to 3'$ 外切酶 [[RecJ外切酶|RecJ]] 过表达切除竞争链并扩展单链缺口** + **PE3 双切口触发 [[SOS应答|SOS Response]]-LexA-MAD7-CcdB 负筛选回路淘汰未编辑细胞**”的三维协同策略，将短片段编辑效率推升至 **80%–90%**（跨位点最高提升 **16 倍**），实现高达 **46 bp** 的高效插入、缺失与替换，并联合 [[Bxb1丝氨酸整合酶|Bxb1 Serine Integrase]] 完成 **3.2 kb** GFP 与 **8.0 kb** 核黄素合成通路的无双链断裂（DSB-free）精准染色体整合（筛选菌落重组率 **100%**）。

![c3p01_duan2026_ga](../attachments/Zotero/duanPESTARPrimeEditing2026/c3p01_duan2026_ga.png)

## 1. 研究背景与核心科学问题

在微生物基因组工程中，经典的 CRISPR-Cas 核酸酶依赖染色体[[双链断裂|Double-Strand Break, DSB]]与外源同源重组模板（如 $\lambda$-Red 重组体系），在缺乏高效内源非同源末端连接（NHEJ）通路的原核生物中极易引发高致死率与转化效率骤降；而[[碱基编辑器|Base Editor]]（CBE/ABE）虽不产生 DSB，却受限于狭窄的编辑窗口与单一的碱基转换类型。先导编辑（PE）将 [[Cas9切口酶|Cas9 Nickase]]（SpCas9 H840A）与工程化逆转录酶（M-MLV RT）融合，在[[先导编辑引导RNA|pegRNA]]的[[引物结合位点|Primer Binding Site, PBS]]与[[逆转录模板|Reverse Transcription Template, RTT]]引导下，无需 DSB 或供体 DNA 即可编程实现任意碱基替换及小片段插入/缺失。

尽管先导编辑已在 *E. coli*、*Mycobacterium smegmatis*、*Klebsiella pneumoniae*、*Acinetobacter baumannii* 与 *Streptococcus pneumoniae* 中实现概念验证，原核 PE 仍面临三大深层机理障碍：

1. **编辑中间体极不稳定（$3'$-flap 降解）**：前期对 *E. coli* 129 株转座子突变体的筛选（BacPE, Zhang et al., *Nat. Commun.* 2024）表明，三种内源 $3' \to 5'$ [[外切核酸酶|Exonuclease]]（**SbcB**、**ExoX**、**XseA**）会优先降解逆转录新合成的编辑型 $3'$-flap，迫使异源双链恢复为野生型。即便通过敲除或 CRISPRi 抑制这三种酶，BacPE 的单碱基编辑效率仍停留在 50%–60%，且一旦编辑长度超过数个碱基（$> 4\text{ bp}$），效率即断崖式下跌。
2. **链竞争失衡与异源双链偏向性不足**：仅仅“防降解（保护 $3'$-flap）”不足以解决与未编辑原生 $5'$-flap 的竞争。在真核细胞中，内源 FEN1 核酸酶高效切除 $5'$-flap 促进编辑整合 `[背景补充]`；但在大肠杆菌中，缺乏足够的 $5' \to 3'$ 单链切除与缺口扩展（gap expansion）驱动力，导致较长 RTT 模板逆转录产物难以稳定整合。
3. **缺乏无 DSB 依赖的编辑细胞富集机制**：近期在肺炎链球菌中报道的“make-or-break”PE 依赖野生型 Cas9 制造 DSB 进行存活筛选，但这种策略重新引入了 DSB 致死性与宿主特异性修复背景依赖，难以推广至大肠杆菌等工业底盘菌。

**核心科学问题**：能否在不引入染色体 DSB 的前提下，将**宿主 DNA 修复通路的双向重编程**（抑制 $3'$ 降解 + 强化 $5'$ 切除）与**损伤响应型合成基因回路**（SOS 触发负筛选）耦合，突破细菌先导编辑的效率与片段长度天花板，并进一步拓展至千碱基（kb）级代谢通路整合？

## 2. PE-STAR 核心工程参数速查表

> [!info] 工程参数提取说明
> 下表所有数据均严格核对自正文、Materials and Methods 与 Figures 1–4。原文未披露的参数均标注“原文未报告”，必要分子生物学背景标注 `[背景补充]`。

| 维度 | 核心工程参数 / 指标 | 具体数值与配置 |
| :--- | :--- | :--- |
| **宿主底盘菌株** | `ES95` 基因型与构建方式 | *E. coli* MG1655 $\Delta sbcB\;\Delta exoX\;\Delta xseA$；利用 `EP86-rha`（温敏 `pSC101` + SpCas9 + $\lambda$-Red + 鼠李糖诱导消除 `pUC19` 的 gRNA）顺序敲除各基因编码区前 500 bp |
| **编辑器架构与质粒** | `SpPE-recJ` 元件构成 | `p15A` 低拷贝复制子，`AmpR`（100 μg/mL）；`pBAD` 阿拉伯糖诱导启动子（0.2% w/v L-阿拉伯糖）驱动 `SpCas9(H840A)`–工程化 M-MLV RT 及 *E. coli* 内源 `recJ` 基因；具体融合蛋白氨基酸长度与分子量：原文未报告（`[背景补充]` SpCas9-RT 融合体约 210–240 kDa，*E. coli* RecJ 为 577 aa / ~63 kDa） |
| **负筛选质粒** | `pB-MAD7-CcdB` / `pS-MAD7-CcdB` | 复制子分别为 `pBR322`（`pB`）或 `pSC101`（`pS`），`ChlR`（34 μg/mL）；含 `pBAD` 驱动的 [[MAD7核酸酶|MAD7 (ErCas12a)]] 与 `pTet` 驱动的密码子优化毒素基因 `ccdB`（40 μg/L 无水四环素 aTc 诱导；Methods 中亦合成了点突变体 `ccdB_L96P`，正文主实验使用 `ccdB`） |
| **引导 RNA 质粒** | `pegRNA` 系列载体 | `pUC19` 复制子，`KanR`（50 μg/mL）；含 `P_J23119` 组成型驱动的 epegRNA、PE3 切口 sgRNA（`xylB` 位点测试 `-59 nick` 与 `+80 nick`）及 `P_lexA` SOS 诱导启动子驱动的 `LexA_gRNA_Chl`（靶向负筛选质粒上的 `Chl` 抗性基因） |
| **pegRNA 设计约束** | 插入 / 缺失 / 替换模板规则 | **插入**（10/30/46 bp）：PBS 与 RTT 固定，插入序列置于 RTT 与 PBS 之间；长插入（46 bp）将 RTT 从 **15 nt 延长至 26 nt** 可将效率从 12.97% 提升至 24.56%；**缺失**（1–46 bp）：仅修改 RTT；**替换**（1–46 bp）：替换序列同时编入 RTT 与 PBS |
| **培养与筛选参数** | 电转、复苏、扩增与负筛选 | 30 °C 培养至 $\text{OD}_{600} = 0.5\text{--}0.6$ 制备感受态；1.8 kV（0.1 cm 电转杯）电转；SOB 30 °C 复苏 **2 h**；转接含 Amp+Kan+0.2% L-arabinose（**不含 Chl**）的 LB 30 °C 扩增 **16 h**；涂布含 Amp+Kan+**40 μg/L aTc** 平板 30 °C 培养 **28 h** |
| **短片段在靶编辑效率** | `xylB` (+6T) 及多长度编辑 | `xylB` +6T 插入：**82.41%**（`pB`）/ **80.61%**（`pS`）；1 bp 替换：**84.60%**；5 bp / 10 bp 缺失：**近 90%**；30 bp 缺失：**~80%**；46 bp 缺失：**近 55%**；46 bp 替换：**近 50%**；10/30/46 bp 插入：**6.78% / 27.40% / 24.56%**（26 nt RTT） |
| **跨位点验证与增益** | `galK` 与 `lacZ` 位点（红白斑筛选） | `galK` 10 bp 缺失：2.53% $\to$ **39.64%**（~15.7 倍，最高达 **16 倍**）；`galK` 30 bp 插入：未检出 $\to$ **9.78%**；`lacZ` 10 bp 缺失：9.95% $\to$ **24.06%**（~2.4 倍）；`lacZ` 30 bp 插入：0.66% $\to$ **7.90%**（~12.0 倍） |
| **编辑保真度与脱靶** | 靶点副产物谱与全基因组脱靶 | `xylB` -59 nick NGS 深度测序（Fig. 2E）：预期编辑 **287,008 reads**，野生型 **64,944 reads**，前 5 种副产物各仅 91–200 reads（单一副产物低于预期编辑约 **3 个数量级**，总副产物低 **> 2 个数量级**）；全基因组非靶点脱靶（WGS/GUIDE-seq）：原文未报告 |
| **大片段整合表现** | PASTE-like 两步法（PE-STAR + Bxb1） | Phase I 安装 46 bp `attB`（`ES95-attB`）；Phase II 借助 `pS-Bxb1-Cre-Chl`（`pSC101`/`ChlR`/`pTet-Bxb1`）与不可复制自杀供体 `R6Kγ-attP`（`GentR` 25 μg/mL）整合 **3.2 kb GFP** 与 **8.0 kb 核黄素通路**；筛选菌落重组率 **100%**，转化效率高达 **$10^6\text{ CFU}/\mu\text{g}$ DNA**，96 h 核黄素产量 **3.23 mg/L** |

## 3. 核心分子机理深度拆解

### 3.1 双向外切酶重编程：阻断 $3'$ 降解与 RecJ 驱动的 $5'$ 切除协同

> [!tip] 机制直觉类比：双车道交通路障的“一护一拆”
> 将先导编辑的[[瓣状结构竞争|Flap Equilibrium]]想象成一场新旧轨道的接轨工程：逆转录酶刚刚铺好一段带有编辑序列的新轨（$3'$-flap），但原核细胞内有三支“拆除队”（SbcB、ExoX、XseA，沿 $3' \to 5'$ 方向吞噬单链）随时准备把新轨拆毁，迫使轨道退回旧线。仅仅解散这三支拆除队（构建 `ES95` 菌株）虽然保住了新轨，但原有的旧轨（未编辑的 $5'$-flap）仍然占据着路基，双方僵持不下。此时引入 RecJ（沿 $5' \to 3'$ 方向专一清除单链的“定向推土机”），主动铲除竞争性的旧 $5'$-flap 并扩大单链缺口（ssDNA gap），让新轨毫无阻力地退火落位，彻底将修复天平推向编辑链。

在分子动力学层面，先导编辑在靶位点产生切口并完成逆转录后，形成包含**编辑型 $3'$-flap**与**未编辑原生 $5'$-flap**的动态分支平衡（Fig. 1A）：

1. **抑制 $3' \to 5'$ 降解（`ES95` 底盘）**：在野生型 MG1655 中，SbcB（ExoI）、ExoX 与 XseA（ExoVII 大亚基）三大 $3' \to 5'$ 单链外切酶快速截短裸露的编辑型 $3'$-flap，导致 PE2 在野生型中几乎无检出活性（$\approx 0\%$）。敲除三基因获得 `ES95` 后，编辑链得以稳定留存，PE2 在 0 h 即跃升至 **30.41%**；将转化后液培扩增时间延长至 **16 h** 后，细胞多轮复制与持续编辑进一步将 PE2 效率提升至 **52.98%**（Fig. 1C）。
2. **强化 $5' \to 3'$ 切除与缺口扩展（RecJ 过表达）**：RecJ 是大肠杆菌 [[RecF修复通路|RecF Pathway]] 中的核心 $5' \to 3'$ 单链 DNA（ssDNA）外切酶，与单链结合蛋白（SSB）互作，负责切除 $5'$-flap 并向 $3'$ 方向扩展单链缺口 `[背景补充]`。将 `recJ` 克隆入 `SpPE`（构成 `SpPE-recJ`）后：
   - 在野生型 MG1655 中，RecJ 使 PE3（`-59 nick` 与 `+80 nick`）效率从 ~4% 提升至 ~7%（Fig. 1E），表明在 $3'$-flap 保护缺失时，RecJ 单独增益有限。
   - 在 `ES95` 背景下，RecJ 与 PE3 `-59 nick` 产生强烈协同，16 h 编辑效率高达 **74.4%**（Fig. 1F）；而 `+80 nick` 构型效率显著偏低（仅约 12%），凸显了 PE3 辅助切口位置（相对主切口上游 59 nt vs 下游 80 nt）对局部 ssDNA 缺口拓扑与修复偏向性的决定性影响。

```mermaid
flowchart LR
    A["PE3 复合体结合靶位点<br/>SpCas9(H840A) + M-MLV RT + epegRNA"] --> B["产生主切口与逆转录合成<br/>形成编辑型 3'-flap 与原生 5'-flap 竞争"]
    B --> C{"宿主外切酶背景"}
    C -->|"WT MG1655<br/>SbcB / ExoX / XseA 活性高"| D["3'-flap 被 3'→5' 快速降解<br/>恢复野生型 (PE2 ≈ 0%)"]
    C -->|"ES95 (ΔsbcB ΔexoX ΔxseA)"| E["编辑型 3'-flap 稳定保留<br/>PE2 (16 h) = 52.98%"]
    E --> F["RecJ (5'→3' ssDNA 外切酶) 过表达<br/>切除未编辑 5'-flap + 扩展 ssDNA 缺口"]
    F --> G["联合 PE3 -59 nick 辅助切口<br/>异源双链强烈偏向编辑链修复 (74.4%)"]
```

### 3.2 SOS 触发的 LexA-MAD7-CcdB 负筛选回路：精妙的“反相存活”逻辑门

> [!tip] 机制直觉类比：以施工震动自动拆除“自毁炸弹”的门禁系统
> 传统负筛选往往试图直接识别“是否已编辑”的序列差异，但这要求针对每个不同编辑位点重新设计筛选探针。PE-STAR 巧妙地换了一个维度——它给所有细胞预先安装了一颗受外部遥控开关（aTc）控制的“定时自毁炸弹”（`pB/pS-MAD7-CcdB` 毒素胞质粒）。只有当细胞内真正发生了高效的 PE3 双切口与 RecJ 缺口扩展时，这种剧烈的“施工震动”（伪双链断裂与 ssDNA 累积）才会触发细胞内的警报系统（RecA 激活 LexA 自切割），自动启动拆弹程序（表达 `gRNA-Chl` 引导 MAD7 剪碎毒素胞质粒）。随后涂布含 aTc 的平板按下引爆按钮：成功“拆弹”的已编辑细胞安然存活并大幅富集，而未发生有效编辑、仍携带着炸弹的野生型细胞则被 CcdB 毒素精准清除。

这一负筛选回路源自通讯作者课题组前期开发的 SELECT 策略（Liu et al., *NAR* 2025），但在 PE-STAR 中与 RecJ 形成了深度耦合的分子逻辑（Fig. 2C）：

1. **损伤信号产生与阈值门控（为什么 PE2 不行而 PE3 `-59 nick` + RecJ 行？）**：
   - 在 `ES95/SpPE` 中，PE2 仅引入一条单链切口（nick），产生的 ssDNA 暴露量不足以有效激活 RecA-ssDNA 核蛋白丝，因此耦合 `pegRNA2_6Tins_lexA` 后编辑效率无任何提升（维持 ~50%，Fig. 2A）。
   - 更具启发性的消融结果出现在 **Fig. 2B**：在缺乏 RecJ 过表达时，向 `ES95/SpPE` 引入 PE3 + LexA 负筛选，编辑效率反而**低于** PE2 对照（`-59 nick` 降至 ~35%，`+80 nick` 降至 ~16%）。这说明没有 RecJ 的 $5' \to 3'$ 缺口扩展，PE3 双切口既难以高效完成编辑链整合，又可能因非生产性损伤导致编辑动力学受阻。
   - 当 **RecJ 过表达** 与 **PE3 `-59 nick`** 结合时，双链对侧近距离切口叠加 RecJ 介导的 ssDNA 缺口扩展，形成类似双链断裂的**伪双链断裂（pseudo-double-strand break）**结构，强力招募 RecA 形成 RecA-ssDNA 丝状复合物。
2. **SOS 级联去阻遏与质粒清除**：
   - 激活态 RecA 催化阻遏蛋白 [[LexA阻遏蛋白|LexA]] 发生自切割（autocleavage），解除其对 `P_lexA` 启动子的转录抑制。
   - `P_lexA` 启动转录 `LexA_gRNA_Chl`（包含 Cas12a 直接重复序列 DR 与靶向氯霉素抗性基因 `Chl` 的 spacer），与由 `pBAD` 预先诱导表达的 **MAD7（ErCas12a）** 组装成核糖核蛋白复合体，特异性切割并清除携带 `Chl` 与 `ccdB` 的负筛选质粒（`pB-MAD7-CcdB` 或 `pS-MAD7-CcdB`）。
   - 注意一个关键的实验操作细节（Methods 第 3 页）：16 h 扩增培养基中仅含 Amp + Kan + L-阿拉伯糖，**特意撤除了氯霉素（Chl）**，从而允许已被 MAD7 切割的负筛选质粒在细胞分裂过程中彻底丢失，而不杀死已编辑细胞。
3. **aTc 诱导的毒素负筛选**：
   - 将 16 h 扩增菌液涂布于含 **40 μg/L aTc** 的 LB 平板（维持 Amp + Kan）。aTc 诱导 `pTet` 启动子高表达 DNA 促旋酶毒蛋白 **CcdB**。
   - **未编辑细胞**因未经历有效 PE3 双切口/SOS 激活，仍完整保留 `MAD7-CcdB` 质粒 $\to$ 表达 CcdB 毒蛋白 $\to$ 死亡淘汰；
   - **已编辑细胞**已在扩增期通过 SOS-MAD7 清除该质粒 $\to$ 无 CcdB 表达 $\to$ 存活并形成优势菌落，最终将 `xylB` +6T 编辑效率推升至 **82.41%**（`pB`）与 **80.61%**（`pS`）（Fig. 2D）。

```mermaid
flowchart TD
    S1["PE3 双切口 (-59 nick + pegRNA nick)<br/>+ RecJ 扩展 ssDNA 缺口"] --> S2["形成伪双链断裂 (Pseudo-DSB)<br/>暴露单链 DNA (ssDNA)"]
    S2 --> S3["RecA 结合 ssDNA 形成激活态复合物<br/>催化 LexA 蛋白自切割降解"]
    S3 --> S4["P_lexA 启动子去阻遏<br/>转录 gRNA-Chl (DR + Spacer-Chl)"]
    S4 --> S5["MAD7 (ErCas12a) + gRNA-Chl<br/>切割并清除 pB/pS-MAD7-CcdB 质粒"]
    S5 --> S6["涂布含 40 μg/L aTc 筛选平板<br/>(诱导 pTet-CcdB 毒素表达)"]
    S6 -->|"已编辑细胞 (质粒已清除)"| S7["无 CcdB 表达 → 存活并高度富集<br/>(xylB +6T 达 82.41%)"]
    S6 -->|"未编辑细胞 (质粒仍保留)"| S8["CcdB 毒素高表达 → 抑制促旋酶致死淘汰"]
```

## 4. 核心实验图表逐 Panel 深度拆解

### Figure 1：外切酶敲除（ES95）、扩增时间优化与 RecJ 过表达的协同效应

![c3p01_duan2026_fig1](../attachments/Zotero/duanPESTARPrimeEditing2026/c3p01_duan2026_fig1.png)

- **Panel A（分子机制分步模型）**：以 I–IV 四步展示 ES95 + `SpPE-recJ` 的编辑路径：步骤 I 为 SpCas9(H840A)–M-MLV RT–epegRNA 复合物结合靶位点并引入切口；步骤 II 为以 RTT 为模板逆转录延伸出携带编辑碱基（黄色）的 $3'$-flap；步骤 III 强调基因组敲除 `sbcB`、`xseA`、`exoX` 后显著削弱 $3'$-flap 降解；步骤 IV 展示 RecJ 定向强化竞争性 $5'$-flap 的切除，配合对侧 PE3 切口（黑色三角）推动 DNA 修复完成双链编辑。
- **Panel B（Sanger 测序验证）**：在 `xylB` 位点切口下游第 6 位（+6）精准插入单个胸腺嘧啶（T），测序峰图清晰无杂峰。
- **Panel C（PE2 效率：WT vs ES95 及 0 h vs 16 h）**：在野生型 MG1655 中，0 h 与 16 h 均几乎无法检出编辑（$\approx 0\%$）；在 ES95 中，0 h 达 **30.41%**，延长扩增至 16 h 后跃升至 **52.98%**（$P < 0.001$）。证明去除 $3' \to 5'$ 降解是细菌 PE 启动的先决条件，而 16 h 扩增显著放大了编辑群体比例。
- **Panel D（PE3 在 WT 与 ES95 中的表现，16 h）**：WT 背景下 `+80 nick` 与 `-59 nick` 效率均极低（$< 5\%$）；ES95 背景下 `-59 nick` 效率（~47%）显著高于 `+80 nick`（~36%）且极显著高于 WT（$P < 0.001$）。
- **Panel E（RecJ 在 WT 中的独立作用）**：在 WT 中共表达 RecJ（`SpPE-recJ`）仅使 PE3 `+80 nick` 与 `-59 nick` 效率从 ~4% 微升至 ~7%，证实缺乏 `ES95` 保护时 RecJ 无法单独克服 $3'$-flap 降解瓶颈。
- **Panel F（ES95 + RecJ 的协同峰值）**：在 ES95 中引入 RecJ 后，PE2 在 0 h（34.50%）与 16 h（44.76%）表现稳健；而 **PE3 `-59 nick` + RecJ（16 h）** 效率飙升至 **74.4%**，相比 `+80 nick`（~12%）形成强烈反差，确立了 `-59 nick` + RecJ 作为后续耦合 SOS 系统的最优修复引擎。

### Figure 2：SOS-LexA-MAD7-CcdB 负筛选耦合与 PE-STAR 系统确立

![c3p01_duan2026_fig2](../attachments/Zotero/duanPESTARPrimeEditing2026/c3p01_duan2026_fig2.png)

- **Panel A（消融实验 1：PE2 + SOS 无效）**：在 `ES95/SpPE` 中携带 `pS-MAD7-CcdB` 或 `pB-MAD7-CcdB`，使用 `pegRNA2_6Tins_lexA` 与普通 `pegRNA2_6Tins` 相比，编辑效率均维持在 ~50% 左右，无统计学提升。直接证明 **PE2 单链切口无法有效触发 SOS 应答**。
- **Panel B（消融实验 2：PE3 + SOS 缺乏 RecJ 时效率反降）**：在未过表达 RecJ 的 `ES95/SpPE` 中，将 PE3（`-59 nick` 或 `+80 nick`）与 LexA 负筛选耦合后，编辑效率反而低于 PE2 对照（降至 ~16%–35%）。这一关键负结果说明 PE3 双切口必须依赖 RecJ 加速修复转化，否则无法与 SOS 筛选形成正向协同。
- **Panel C（PE-STAR 完整机理闭环）**：将 ES95 保护 $3'$-flap、RecJ 切除 $5'$-flap、PE3 产生伪双链断裂、RecA-ssDNA 激活 LexA 自切割、`P_lexA` 诱导 `DR + Spacer-Chl` 引导 MAD7 消除 `MAD7-CcdB-Chl` 质粒以及 aTc 负筛选整合为单一闭环。
- **Panel D（完整 PE-STAR 效率突破）**：在 `ES95/SpPE-recJ` 基础上耦合负筛选质粒后，`pegRNA3_6Tins_-59nick_lexA` 在 `pS-MAD7-CcdB` 与 `pB-MAD7-CcdB` 背景下分别达到 **80.61%** 与 **82.41%**；而同期 PE2_lexA 与 PE3_+80nick_lexA 仍停留在 ~30%–37%，精准锁定了 **RecJ + PE3(-59 nick) + SOS 负筛选** 三者缺一不可的协同关系。
- **Panel E（NGS 突变谱与极高保真度）**：展示 `xylB` -59 nick PE-STAR 的正义链深度测序读段分布：预期编辑（`TTACACTGAA`，插 A 对应互补链 +6T）高达 **287,008 reads**，未编辑野生型（`TTAC-CTGAA`）为 **64,944 reads**，而排名前 5 的单碱基替换或错位副产物分别仅 200、124、122、100、91 reads。单一副产物占比低于预期编辑约 **3 个数量级**，所有副产物总和仍低于预期编辑 **2 个数量级以上**，验证了 PE-STAR 在不引入 DSB 下的超高精准度。

### Figure 3：PE-STAR 在多编辑类型、长片段（最高 46 bp）与多基因位点的普适性

![c3p01_duan2026_fig3](../attachments/Zotero/duanPESTARPrimeEditing2026/c3p01_duan2026_fig3.png)

- **Panel A（10 bp / 30 bp / 46 bp 靶向插入与 RTT 长度工程）**：对比四组配置（`SpPE`、`SpPE-recJ`、`SpPE-recJ + pS-MAD7-CcdB`、`SpPE-recJ + pB-MAD7-CcdB`）：
  - `10 bp 插入`：从 0.44% 逐步提升至 **6.78%**（`pB` 组提升约 **15.4 倍**，$P < 0.0001$）；
  - `30 bp 插入`：从 11.76% 提升至 **27.40%**（`pB` 组，$P < 0.01$）；
  - `46 bp 插入（15 nt RTT）`：`pS` 组从 11.22% 微升至 **12.97%**，而 `pB` 组略低于对照（~9%）；
  - `46 bp 插入（26 nt RTT）`：将 RTT 同源臂从 15 nt 延长至 **26 nt** 后，基础效率即提升至 20.12%，`pS` 组达 **24.56%**，`pB` 组达 **20.64%**，均超越对照。这表明长片段插入时，**延长 RTT 同源臂以增强 $3'$-flap 与基因组退火稳定性**是关键设计准则。
- **Panel B（1 bp / 10 bp / 30 bp / 46 bp 靶向缺失）**：PE-STAR（`SpPE-recJ + pB-MAD7-CcdB`）在所有缺失长度上均大幅领先经典 `SpPE`：1 bp 缺失 ~23% $\to$ **~60%**（$P < 0.0001$）；10 bp 缺失 ~50% $\to$ **近 90%**（$P < 0.0001$）；30 bp 缺失 ~23% $\to$ **~80%**（$P < 0.0001$）；46 bp 缺失 $< 20\%$ $\to$ **近 55%**（$P < 0.001$）。相比前期 BacPE 仅在 3 bp 缺失时达到 ~50%，PE-STAR 将高效率缺失范围拓展了一个数量级以上。
- **Panel C（1 bp / 10 bp / 30 bp / 46 bp 序列替换）**：1 bp 替换提升至 **84.60%**（$P < 0.01$）；10 bp（50.36%）与 30 bp（17.19%）替换与常规 `SpPE` 相当；但在最难的 **46 bp 长片段替换**上，PE-STAR 从常规 PE 的 ~10% 跃升至 **近 50%**（$P < 0.0001$），凸显了系统对复杂长修复模板的强大耐受性。
- **Panel D（跨位点验证：`galK` 与 `lacZ`）**：通过麦康凯（MacConkey）半乳糖/乳糖平板红白斑表型定量：`galK` 10 bp 缺失从 2.53% 升至 **39.64%**（~15.7 倍，$P < 0.01$），30 bp 插入从完全未检出升至 **9.78%**（$P < 0.001$）；`lacZ` 10 bp 缺失从 9.95% 升至 **24.06%**（$P < 0.05$），30 bp 插入从 0.66% 升至 **7.90%**（~12.0 倍，$P < 0.05$）。证实 PE-STAR 的增益不局限于单一 `xylB` 位点。

### Figure 4：基于 PE-STAR + Bxb1 的 PASTE-like 两步法大片段染色体整合

![c3p01_duan2026_fig4](../attachments/Zotero/duanPESTARPrimeEditing2026/c3p01_duan2026_fig4.webp)

- **Panel A（五质粒两阶段整合工作流）**：
  - **第一阶段（Phase I，着陆垫安装）**：利用质粒 1（`SpPE-recJ`, `p15A`/`AmpR`）、质粒 2（`pS/pB-MAD7-CcdB`, `pSC101`/`pBR322`/`ChlR`）与质粒 3（`pegRNA3-lexA`, `pUC19`/`KanR`），在 `xylB` 位点无 DSB 精准写入 46 bp `attB` 序列，获得 `ES95-attB` 菌株。
  - **第二阶段（Phase II，大片段位点特异性重组）**：转入质粒 4（`pS-Bxb1-Cre-Chl`, `pSC101`/`ChlR`, `pTet` 诱导表达 Bxb1 丝氨酸整合酶），随后电转入质粒 5（非复制型 `R6Kγ` 自杀供体，携 `GentR`、`attP` 及 3.2 kb `T7A1-GFP` 或 8.0 kb 核黄素合成操纵子）。由于 MG1655 缺乏 `pir` 基因无法支持 `R6Kγ` 质粒自主复制，只有在 Bxb1 催化下完成 `attB × attP → attL / attR` 染色体整合的细胞才能在庆大霉素（25 μg/mL）平板上存活。
- **Panel B（重组转化效率）**：GFP 整合菌株转化效率达 $\sim 2 \times 10^6\text{ CFU}/\mu\text{g}$ DNA，8.0 kb 核黄素通路整合菌株达 $\sim 3\text{--}4 \times 10^5\text{ CFU}/\mu\text{g}$ DNA（正文报告最高达 $10^6\text{ CFU}/\mu\text{g}$ DNA），且筛选菌落的 `attL`/`attR` 接合位点 PCR 阳性率达 **100%**。
- **Panel C（表型验证）**：左侧荧光显微镜显示 GFP 整合菌株呈现均一强烈的绿色荧光；右侧平板点斑与液体摇瓶培养均可见核黄素整合菌株产生显著的标志性黄色素积累。
- **Panel D & E（96 h 发酵生长曲线与 HPLC 定量）**：在含 15 g/L 葡萄糖的 100 mL LB 摇瓶中培养 96 h，核黄素整合菌株因代谢通量分流出现轻微生长负荷（96 h $\text{OD}_{600}$ 为 **2.72**，对照组为 **3.27**）；但核黄素在 0–24 h 快速合成（达 ~2.8 mg/L），至 96 h HPLC 定量滴度达到 **3.23 mg/L**，证明整合通路在染色体上稳定表达且具备持续催化活性。

```mermaid
flowchart LR
    P1["Phase I: PE-STAR 安装着陆垫<br/>SpPE-recJ + pB-MAD7-CcdB + pegRNA3-lexA"] --> P2["ES95-attB 菌株<br/>xylB 位点无 DSB 写入 46 bp attB"]
    P2 --> P3["Phase II: 引入 Bxb1 整合酶<br/>pS-Bxb1-Cre-Chl (pSC101 / pTet-Bxb1)"]
    P3 --> P4["电转 R6Kγ 自杀供体 (不可复制)<br/>attP + GentR + 3.2 kb GFP / 8.0 kb 核黄素通路"]
    P4 --> P5["Bxb1 催化 attB × attP → attL / attR<br/>庆大霉素 (25 μg/mL) 平板筛选"]
    P5 --> P6["筛选菌落整合率 100%<br/>转化率高达 10^6 CFU/μg ｜ 核黄素 3.23 mg/L"]
```

## 5. 横向对比：PE-STAR 与主流原核先导编辑及大片段整合技术

| 技术平台 | 代表文献 | 核心增效机制 | DSB 依赖 | 最大编辑长度与典型效率 | 局限性与适用场景 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **初代大肠杆菌 PE** | Tong et al., *Nat. Commun.* 2021 | 标准 PE2/PE3（野生型底盘） | 无 | $\le 4\text{ bp}$；效率通常 $< 10\%$（常 $< 1\%$） | 受内源 $3' \to 5'$ 外切酶严重抑制，实用性受限 |
| **BacPE** | Zhang et al., *Nat. Commun.* 2024 | 敲除或 CRISPRi 抑制 `sbcB`/`exoX`/`xseA` | 无 | 单碱基 50%–60%；3 bp 缺失 ~50%；长片段效率骤降 | 缺乏 $5'$ 切除驱动与细胞级富集，长片段能力不足 |
| **Make-or-Break PE** | Rengifo-Gonzalez et al., *Nat. Commun.* 2025 | 野生型 Cas9 产生 DSB 淘汰未编辑细胞（*S. pneumoniae*） | **有** | 高效富集短编辑 | 依赖 DSB 致死与特定宿主修复背景，难以直接泛化至 *E. coli* |
| **PE-STAR（本文）** | Duan et al., *NAR* 2026 | `ES95` 三外切酶敲除 + `RecJ` $5'$ 切除 + PE3 触发 `SOS-LexA-MAD7-CcdB` 负筛选 | **无** | 1–10 bp 达 **80%–90%**；46 bp 缺失 ~55% / 替换 ~50% / 插入 24.56%；联用 Bxb1 整合 **3.2 / 8.0 kb**（100% 筛选阳性） | 需预先构建三敲除底盘 `ES95` 且涉及三质粒（Phase II 需五质粒轮换）；10/30 bp 替换未超越标准 PE |

## 6. 批判性审稿与方法学细节洞察

> [!warning] 顶刊审稿视角：本文的工程局限与细微文本勘误
> 1. **底盘依赖性与跨菌种迁移门槛**：PE-STAR 目前依赖预先敲除 `sbcB`、`exoX`、`xseA` 的 `ES95` 工程菌株，且核心负筛选依赖完整的内源 RecA-LexA SOS 通路（在 `recA⁻` 常用克隆菌株如 DH5α 中将失效）。若迁移至非模式工业细菌，需先验证同源 $3' \to 5'$ 外切酶抑制（如采用 CRISPRi 瞬时敲低替代永久敲除）及宿主 SOS 启动子的严谨性。
> 2. **质粒复杂度与消除负担**：Phase I 需要同时维持 3 个质粒（`p15A`/`AmpR`、`pBR322` 或 `pSC101`/`ChlR`、`pUC19`/`KanR`），Phase II 需再导入 `pS-Bxb1-Cre-Chl` 与自杀供体（且 Fig. 4A 显示 Phase II 细胞中仍残留质粒 1 与 3），在工业发酵菌株构建中尚需额外设计无痕质粒消除与抗性标记回收（注：`pS-Bxb1-Cre-Chl` 名称中含 `Cre`，暗示后续可结合 loxP 回收 `GentR` 与 `R6K` 骨架，但正文未展开验证）。
> 3. **全基因组脱靶与 SOS 诱变风险评估缺失**：激活细菌 SOS 应答在生理上会同步去阻遏易错聚合酶（如 Pol IV/`dinB`、Pol V/`umuDC`）`[背景补充]`，可能提高全基因组背景突变率。本文仅对靶位点进行了深度扩增子测序（证实靶点副产物极低），但**未开展全基因组测序（WGS）**以量化 SOS 瞬时激活带来的全基因组自发突变负荷，这是后续工业化应用必须补齐的安全性评估。
> 4. **细微文本与图表表述勘误（精读核查发现）**：
>    - Results 第 8 页描述 Fig. 3A 时写道 *"when pegRNAs were expressed from the pBR322 backbone"*，但核对 Materials and Methods（第 3 页）与 Fig. 3A 坐标轴图注可知，**`pBR322` 与 `pSC101` 实际上是负筛选质粒 `pB-MAD7-CcdB` 与 `pS-MAD7-CcdB` 的复制子骨架**，而 pegRNA 质粒始终构建于 `pUC19` 载体上。此处为原文撰稿笔误，复现实验时务必以 Methods 与 Fig. 3A 底部矩阵为准。
>    - 在 `xylB` 替换编辑（Fig. 3C）中，10 bp（50.36%）与 30 bp（17.19%）替换的 PE-STAR 效率略低于常规 `SpPE`（~55% 与 ~21%），而 46 bp 替换却跃升近 5 倍（~10% $\to$ ~50%），其背后序列二级结构或 RTT/PBS 同时修改引发的退火动力学差异，原文未做定量机理解释。

## 7. 知识关联与科研启示

> [!example]- 可迁移的设计范式与研究延伸方向
> 1. **“双向外切酶平衡”理念对其他基因组编辑器的启发**：不仅是先导编辑，单链寡核苷酸重组（recombineering）、逆转录子（Retron）编辑乃至真核细胞的 PE4/PE5（抑制 MMR + 调控外切酶）均受制于编辑中间体的半衰期与链竞争。将“阻断逆向降解”与“加速正向清除”配对，是提高非 DSB 编辑效率的通用底层法则。
> 2. **无位点特异性的“损伤门控”富集回路**：PE-STAR 将 PE3 局部双切口转化为全局可编程的 SOS 转录信号，使负筛选模块（`P_lexA-gRNA-Chl` + `MAD7-CcdB`）完全与基因组靶序列解耦——更换靶位点时**无需重新设计任何负筛选元件**，极大降低了高通量文库构建与多基因并行编辑的成本。
> 3. **两步法（PASTE-like）在原核合成生物学中的战略价值**：先导编辑直接写入 $> 100\text{ bp}$ 片段仍受逆转录酶持续合成能力与 pegRNA 二级结构限制；而用 PE-STAR 高效、无 DSB 地“钉入” 46 bp `attB` 着陆垫，再交棒给 Bxb1 丝氨酸整合酶完成 8.0 kb 以上完整代谢通路的定向整合，形成“短片段高精度写入 + 长片段高通量装载”的黄金分工。

## 8. 高阶自测题（检验深度理解）

**问题 1（机理辨析）**：为什么在 PE-STAR 系统中，单独将 SOS 负筛选回路与 PE2 结合（Fig. 2A）完全无效，甚至与 PE3 结合但在缺乏 RecJ 过表达时（Fig. 2B）效率反而低于 PE2 对照？请从 DNA 损伤结构、RecA 激活阈值与修复动力学三个层面解释。

> [!success]- 点击展开标准解析
> 1. **PE2 无法跨越 SOS 激活阈值**：PE2 仅在靶DNA单链引入一个切口（nick），单链缺口暴露面积极小且可被宿主连接酶快速封闭，不足以形成足量激活态 RecA-ssDNA 核蛋白丝以催化 LexA 自切割，因此 `P_lexA-gRNA-Chl` 无法有效启动，负筛选回路处于静默状态。
> 2. **PE3 缺 RecJ 时的动力学失配**：PE3 在对侧链（`-59 nick`）引入第二切口形成伪双链断裂，虽能引发 DNA 损伤应激，但在缺乏 RecJ 强力执行 $5' \to 3'$ 切除与缺口扩展的情况下，竞争性未编辑 $5'$-flap 无法被及时清除，导致异源双链修复效率低下甚至产生非生产性停滞；部分未成功完成编辑的细胞也可能因切口损伤触发非特异性应激或生长受抑，致使整体效率低于 PE2 对照。
> 3. **三者协同闭环**：只有同时具备 `ES95`（保护编辑 $3'$-flap）+ `RecJ`（切除原生 $5'$-flap 并扩展 ssDNA 缺口，一方面驱动编辑链整合，另一方面放大 RecA 结合位点）+ `PE3 -59 nick`（提供对侧切口），才能将“高效编辑事件”与“强烈 SOS 质粒清除事件”严格偶联，从而在 aTc 负筛选平板上实现高达 82.41% 的定向富集。

**问题 2（实验设计与排错）**：在 PE-STAR 的标准操作流程中，电转复苏后的 16 h 液培扩增阶段加入了 Amp、Kan 和 0.2% L-阿拉伯糖，却**特意省略了氯霉素（Chl）**；而在最后的筛选平板上才加入 **40 μg/L aTc**。如果某位研究者在 16 h 扩增阶段误加入了 34 μg/mL Chl，会导致什么实验后果？

> [!success]- 点击展开标准解析
> 负筛选质粒 `pB/pS-MAD7-CcdB` 携带氯霉素抗性基因 `Chl`。在 PE-STAR 的设计中，已编辑细胞在 16 h 扩增期内通过 SOS 激活 `P_lexA-gRNA-Chl`，引导 MAD7 切割并**消除** `pB/pS-MAD7-CcdB` 质粒，以躲避后续平板上的 CcdB 致死筛选。
> 如果在 16 h 扩增液中误加 34 μg/mL Chl，就会施加**正向维持压力**：所有成功发生编辑并清除了 `pB/pS-MAD7-CcdB` 质粒的细胞将因失去氯霉素抗性而被 Chl 抑制生长甚至杀死，反而强制保留了未发生 SOS 清除（即未编辑）的细胞群体；随后涂布含 aTc 平板时，存活细胞又会被 CcdB 毒杀，最终导致菌落数锐减且编辑效率崩溃。

**问题 3（长片段优化与工具迁移）**：当使用 PE-STAR 在 `xylB` 位点插入 46 bp 片段（如 `attB` 着陆垫）时，作者采取了哪项关键 pegRNA 参数优化使效率接近翻倍？若未来要将 PE-STAR 迁移至一株缺乏成熟基因敲除工具的工业底盘菌中，你会如何重构该系统以规避预构建 `ES95` 菌株的限制？

> [!success]- 点击展开标准解析
> 1. **pegRNA 参数优化**：在 46 bp 长插入实验中，作者将 **RTT（逆转录模板）同源臂长度从 15 nt 延长至 26 nt**（Fig. 3A 底部），使 `pSC101` 组编辑效率从 12.97% 提升至 **24.56%**（`pBR322` 组从 ~9% 升至 20.64%）。原因在于长插入片段增大了 $3'$-flap 的熵罚与退火能垒，延长 RTT 同源区可显著增强编辑链与基因组互补链的碱基配对稳定性。
> 2. **面向非模式工业菌的重构策略**：
>    - 借鉴 BacPE 的 CRISPRi 思路，在编辑器质粒或辅助质粒上引入 dCas12a/dCas9（或利用已有的 MAD7 失活突变体 dMAD7）与多重 crRNA 阵列，在编辑窗口期**瞬时转录抑制**宿主同源的 $3' \to 5'$ 外切酶（`sbcB`/`exoX`/`xseA` 同源基因），避免耗时的三基因永久敲除；
>    - 筛选该宿主内源的强严谨型 SOS 启动子（如宿主自身 `recA` 或 `lexA` 启动子）驱动 `gRNA` 清除负筛选质粒，并在编辑后进行全基因组测序（WGS）排查 SOS 瞬时激活带来的背景突变风险。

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
