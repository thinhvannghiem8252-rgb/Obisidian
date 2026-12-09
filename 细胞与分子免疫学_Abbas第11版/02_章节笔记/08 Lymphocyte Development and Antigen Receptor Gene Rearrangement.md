---
book: Cellular and Molecular Immunology
edition: 11
chapter: 8
title_en: "Lymphocyte Development and Antigen Receptor Gene Rearrangement"
title_zh: 淋巴细胞发育与抗原受体基因重排
status: 待核对
source_pdf_pages: "205-234"
chapter_pdf_pages: 30
tags:
  - 免疫学
  - Abbas11
---

# 08 Lymphocyte Development and Antigen Receptor Gene Rearrangement · 淋巴细胞发育与抗原受体基因重排

[[00_免疫学知识库导航|返回总目录]] · [[02_章节笔记/07 Immune Receptors and Signal Transduction|上一章]] · [[02_章节笔记/09 Activation and Regulation of T Lymphocytes|下一章]]

## 教材与分析入口

- 本章教材：[[01_章节PDF/08 Lymphocyte Development and Antigen Receptor Gene Rearrangement.pdf|打开本章PDF]]
- 原始 PDF 第 205–234 页；拆分后共 30 页。
- 中文标题为学习用译名；英文标题依据本书书签。
- [[04_学习工具/Gemini逐章分析提示词|Gemini逐章分析提示词]]

## 本章原书结构

以下提纲来自原 PDF 书签，可用于核对 Gemini 是否覆盖本章内容。原书印刷页码与 PDF 文件页序不同。

- Overview of Lymphocyte Development（原PDF第205页；本章PDF第1页）
  - Commitment to the B- and T-Cell Lineages and Proliferation of Progenitors（原PDF第206页；本章PDF第2页）
  - Role of Epigenetic Changes and MicroRNAs in Lymphocyte Development（原PDF第207页；本章PDF第3页）
  - Antigen Receptor Gene Rearrangement and Expression（原PDF第208页；本章PDF第4页）
  - Selection Processes That Shape the B- and T-Lymphocyte Repertoires（原PDF第208页；本章PDF第4页）
- Rearrangement of Antigen Receptor Genes in B and T Lymphocytes（原PDF第209页；本章PDF第5页）
  - Germline Organization of Immunoglobulin and T-Cell Receptor Genes（原PDF第210页；本章PDF第6页）
    - Organization of Immunoglobulin Gene Loci（原PDF第210页；本章PDF第6页）
    - Organization of T-Cell Receptor Gene Loci（原PDF第212页；本章PDF第8页）
  - V(D)J Recombination（原PDF第213页；本章PDF第9页）
    - Recognition Signals That Drive V(D)J Recombination（原PDF第213页；本章PDF第9页）
    - Mechanism of V(D)J Recombination（原PDF第215页；本章PDF第11页）
  - Generation of Diversity in B and T Cells（原PDF第216页；本章PDF第12页）
- B-Lymphocyte Development（原PDF第218页；本章PDF第14页）
  - Stages of B-Lymphocyte Development（原PDF第218页；本章PDF第14页）
    - The Pro–B and Pre–B Stages of B-Cell Development（原PDF第218页；本章PDF第14页）
    - The Pre–B-Cell Receptor（原PDF第220页；本章PDF第16页）
    - Immature B Cells（原PDF第223页；本章PDF第19页）
    - Subsets of Mature B Cells（原PDF第223页；本章PDF第19页）
      - Follicular B Cells.（原PDF第223页；本章PDF第19页）
      - B-1 and Marginal Zone B Cells.（原PDF第224页；本章PDF第20页）
  - Selection of the Mature B-Cell Repertoire（原PDF第225页；本章PDF第21页）
- T-Lymphocyte Development（原PDF第225页；本章PDF第21页）
  - Role of the Thymus in T-Cell Maturation（原PDF第226页；本章PDF第22页）
  - Stages of T-Cell Maturation（原PDF第227页；本章PDF第23页）
    - Double-Negative Thymocytes（原PDF第227页；本章PDF第23页）
    - Pre–T-Cell Receptor（原PDF第228页；本章PDF第24页）
    - Double-Positive Thymocytes（原PDF第230页；本章PDF第26页）
  - Selection Processes in the Maturation of MHC-Restricted αβ T Cells（原PDF第230页；本章PDF第26页）
    - Positive Selection of Thymocytes: Development of the Self MHC–Restricted T-Cell Repertoire（原PDF第230页；本章PDF第26页）
    - Negative Selection of Thymocytes: Central Tolerance（原PDF第232页；本章PDF第28页）
  - γδ T Lymphocytes（原PDF第232页；本章PDF第28页）
- Summary（原PDF第233页；本章PDF第29页）
- Selected Readings（原PDF第234页；本章PDF第30页）

## 章节学习笔记

> [!abstract] 🎯 本节核心脉络
> 人类基因组仅约 2 万个基因，却能生成覆盖超过 $10^{11}$ 种抗原特异性的淋巴细胞受体库，其奥秘在于中枢淋巴器官（骨髓与胸腺）内高度受控的**体细胞 [[V(D)J重排|V(D)J]] 基因重组**。本节系统解析了造血干细胞在 **IL-7** 与谱系主控转录因子（B 细胞：E2A/EBF/PAX5；T 细胞：NOTCH1/GATA3）驱动下的定向分化、**[[RAG1/RAG2]] 重组酶**遵循 **12/23 规则**与非同源末端连接（NHEJ）完成 DNA 切割拼接并借由 **[[TdT]]** 制造海量连接多样性的分子机制，以及通过**前抗原受体检验点（pre-BCR / pre-TCR）、等位基因排斥、受体编辑与胸腺阳性/阴性选择**严格雕琢出“既有效又耐受自身”的成熟淋巴细胞库的全过程。

> [!info] 🧬 关键分子与细胞速查
> - **[[白细胞介素-7|IL-7]]**：骨髓和胸腺基质细胞分泌 / 结合淋巴祖细胞 IL-7R（含 $\gamma_c$ 链） / 驱动早期 B/T 前体细胞存活与增殖（==人类 IL-7R$\alpha$ 缺陷仅阻断 T 细胞发育，不影响 B 细胞==）
> - **[[RAG1/RAG2]]**：淋巴细胞特异性 V(D)J 重组酶（RAG1 含催化内切酶活性，RAG2 识别 H3K4me3 并辅助结合 RSS） / 仅在 pro/pre-B 与 DN/DP 胸腺细胞期表达 / 介导 RSS 联会与 DNA 双链发夹切割
> - **[[Artemis]] 与 DNA-PKcs**：NHEJ 修复复合体核心核酸内切酶 / 在 DNA-PKcs 磷酸化激活下切开编码端 DNA 发夹（Hairpin） / 制造回文 P 核苷酸；==缺陷致放射敏感型 SCID==
> - **[[TdT]]（末端脱氧核苷酸转移酶）**：淋巴细胞特异性 DNA 聚合酶（无模板依赖性） / 在重排切割的编码端随机添加 **N 核苷酸** / 是==连接多样性（尤其 CDR3 区）的最主要来源==
> - **[[前B细胞受体|pre-BCR]]**：完整 $\mu$ 重链 + 替代轻链（**VpreB + $\lambda$5**） + Ig$\alpha$/Ig$\beta$ / 无需外源配体即可自主交联发信号 / 触发前 B 细胞增殖、重链**等位基因排斥**并启动轻链重排
> - **[[前T细胞受体|pre-TCR]]**：完整 TCR $\beta$ 链 + 恒定 **pre-T$\alpha$** + CD3/$\zeta$ / 自主发信号 / 介导 **$\beta$-选择**、增殖、$\beta$ 链等位基因排斥及向双阳性（DP）胸腺细胞分化
> - **[[AIRE]]**：胸腺髓质上皮细胞（mTEC）表达的自身免疫调节因子 / 异位驱动数千种外周组织限制性抗原（TRA）在胸腺表达 / 保障胸腺**阴性选择**与中枢耐受；缺陷致 APS-1
> - **[[ThPOK]] 与 [[RUNX3]]**：胸腺 DP→SP 谱系抉择主控转录因子 / 长时程强 MHC-II 信号诱导 **GATA3→ThPOK** 定向 CD4 谱系；短时程 MHC-I 信号诱导 **RUNX3** 沉默 CD4 定向 CD8 谱系

## 1. 核心机制与过程拆解

### 1.1 谱系定向、早期增殖与表观遗传开放

- **谱系主控转录因子**：多能造血干细胞（HSC）→ 共同淋巴祖细胞（CLP）。
  - **B 细胞定向（骨髓）**：转录因子 **E2A、EBF1 与 PAX5** 协同激活 B 细胞特异性基因（RAG1/2、Ig$\alpha$/$\beta$、CD19、VpreB/$\lambda$5），并由 PAX5 主动抑制非 B 细胞谱系基因。
  - **T 细胞定向（胸腺）**：胸腺上皮细胞表面表达的 Notch 配体（DLL4）结合祖细胞 **NOTCH1**，经 $\gamma$-分泌酶切割释放胞内段入核，联合 **GATA3** 与 **TCF1** 锁定 T 细胞命运。
- **染色质开放控制重排顺序**：RAG 重组酶虽同时存在于发育中的 B/T 细胞，但通过**谱系特异性组蛋白乙酰化与 H3K4me3 修饰**（RAG2 的 PHD 结构域专一识别 H3K4me3），确保 B 细胞仅开放并重排 Ig 基因座，T 细胞仅重排 TCR 基因座。

### 1.2 抗原受体胚系基因座结构与 V(D)J 重排机制

- **胚系基因座排布（Germline Organization）**：
  - **含 V、D、J 三类片段（先 D-J 后 V-DJ）**：**Ig 重链（14 号染色体）**、**TCR $\beta$ 链（7 号染色体）**、**TCR $\delta$ 链（嵌套于 14 号染色体 TCR $\alpha$ 基因座内部！）**。
  - **仅含 V、J 两类片段（直接 V-J）**：**Ig $\kappa$ 链（2 号染色体）**、**Ig $\lambda$ 链（22 号染色体）**、**TCR $\alpha$ 链（14 号染色体）**、**TCR $\gamma$ 链（7 号染色体）**。
  - ⭐ **重要结构细节**：由于 TCR $\delta$ 基因座完全嵌套在 TCR $\alpha$ 基因座的 $V_\alpha$ 与 $J_\alpha$ 之间，一旦胸腺细胞启动 **TCR $\alpha$ 重排，整个 TCR $\delta$ 基因座会被环状切除丢弃**，彻底锁定细胞走 $\alpha\beta$ T 细胞而非 $\gamma\delta$ T 细胞路线！
- ⭐ **重组信号序列（RSS）与 12/23 规则**：
  - 每个 V、D、J 基因片段侧翼均带有保守的 **RSS**，由 **七聚体（7 bp）- 间隔区（12 bp 或 23 bp）- 九聚体（9 bp）**组成。
  - **12/23 规则**：RAG1/2 复合体只能将一个带 **12 bp 间隔区**的片段与一个带 **23 bp 间隔区**的片段相连（如 IgH 中 $V_H$ 和 $J_H$ 为 23 bp，两侧 $D_H$ 为 12 bp，从而在机制上杜绝了 $V_H$ 直接连 $J_H$ 跳过 $D_H$ 的错误）。

![[Abbas11e_Fig_8.8.png|600]]
> **🖼️ Fig. 8.8 看图要点**：牢记 12/23 规则的几何排布以及两种重排拓扑方式——当 V 与 J 同向排列时，中间 DNA 被环出**缺失（Deletion）**；当反向排列时，中间 DNA 发生**倒位（Inversion）**。

- ⭐ **V(D)J 重排的四步分子手术**：
  1. **联会（Synapsis）**：染色质成环，将符合 12/23 规则的两个 RSS 拉近。
  2. **切割（Cleavage）**：**RAG1/RAG2** 在七聚体与编码段交界处引入单链切口，自由 3'-OH 攻击互补链形成**平末端信号端（Signal ends）**和**共价闭合的编码端发夹（Coding end hairpins）**。
  3. **发夹打开与末端加工**：**Ku70/Ku80** 招募 **DNA-PKcs** 激活内切酶 **Artemis**，在不对称位点切开发夹（单链回补产生短回文 **P 核苷酸**）；同时核酸外切酶随机切除数个碱基，而 **TdT** 在无模板情况下随机塞入最多 20 个 **N 核苷酸**。
  4. **连接（Joining）**：由普遍存在的 **NHEJ 机器（XRCC4 + DNA 连接酶 IV）**将加工后的编码端拼接成完整外显子，并将信号端环化丢弃（如胸腺细胞排出的 **TRECs**，可用于新生儿 SCID 筛查）。

![[Abbas11e_Fig_8.10.png|600]]
> **🖼️ Fig. 8.10 看图要点**：精准定位每一把“分子剪刀与胶水”：RAG1/2（联会与发夹切割）→ Ku70/80 + DNA-PKcs + Artemis（发夹打开）→ TdT（加 N 核苷酸）→ XRCC4/DNA Ligase IV（NHEJ 封口）。

- **多样性的两大来源**：**组合多样性**（有限，$10^6$ 级，源于 V/D/J 挑选与 H/L 或 $\alpha/\beta$ 配对）vs **连接多样性**（==天文数字，$10^{11}\text{–}10^{16}$ 级，占绝对主导==，源于 P/N 核苷酸增删，精准落于编码 **CDR3** 的交界区！）。注意：重排导致 2/3 的概率发生移码（非生产性重排），只有阅读框正确的 1/3 为生产性重排。

### 1.3 B 淋巴细胞发育与检验点选择（骨髓 → 脾脏）

1. **Pro-B 细胞（原 B）**：表达 RAG1/2 与 TdT，依次进行 Ig 重链 **$D_H\text{-}J_H$ → $V_H\text{-}D_H J_H$ 重排**。
2. ⭐ **Pre-B 细胞（前 B）与第一检验点（pre-BCR）**：若重链重排成功，翻译出的 $\mu$ 链与**替代轻链（VpreB + $\lambda$5）**及 Ig$\alpha$/Ig$\beta$ 组成 **pre-BCR**。经 **BTK** 等信号传导触发四大事件：① 大幅增殖扩增（产生大量携带同一重链的前 B 克隆）；② 下调 RAG 并关闭另一条染色体的重链重排（**等位基因排斥 Allelic exclusion**，保证单个 B 细胞仅表达一种特异性）；③ 下调 TdT（因此轻链几乎无 N 核苷酸）；④ 开放轻链基因座启动重排（先 $\kappa$ 链，双等位均失败再重排 $\lambda$ 链，实现**轻链同种型排斥**）。
3. **未成熟 B 细胞（Immature B）与骨髓阴性选择**：轻链重排成功，表面表达完整 **mIgM**。若 mIgM 高亲和力识别骨髓多价自身抗原：
   - ⭐ **受体编辑（Receptor editing，首选挽救机制）**：重新激活 RAG1/2，在轻链（$\kappa$ 下游 J 段或转至 $\lambda$ 链）进行二次 V-J 重排，换掉自身反应性轻链。
   - **克隆清除（Clonal deletion）或无能（Anergy）**：编辑失败则凋亡；若仅弱识别可溶性自身抗原，则下调 mIgM 进入无能状态。
4. **成熟 B 细胞（Mature B）与亚群分化**：未成熟 B 细胞迁出骨髓进入脾脏（经 Transitional B 阶段），借由重链初级转录本的**选择性剪接**同时共表达 **mIgM 与 mIgD**，分化为 **滤泡 B 细胞（Follicular B，主力，参与 T 依赖应答）**或 **边缘区 B 细胞（MZ B，驻留脾边缘区，快速应答血源多糖）**；另有一支源自胎肝的 **B-1 细胞** 驻留腹腔/胸腔，产生天然 IgM。

![[Abbas11e_Fig_8.13.png|600]]
> **🖼️ Fig. 8.13 看图要点**：沿时间轴纵向核对 B 细胞各阶段的表型标志（CD19/CD43/IgM/IgD）、RAG/TdT 表达波峰（RAG 有双峰：重链期与轻链期；TdT 仅在重链期高表达）以及 pre-BCR 检验点。

### 1.4 T 淋巴细胞发育与胸腺阳性/阴性选择（胸腺皮质 → 髓质）

1. **双阴性胸腺细胞（DN1–DN4，CD4$^-$CD8$^-$）**：骨髓前体进入胸腺皮髓交界处，在皮质迁移过程中依次经历 DN1→DN4。在 DN3 期启动 **TCR $\beta$ 链重排**（若同时重排 $\gamma/\delta$ 成功则分化为 **$\gamma\delta$ T 细胞**）。
2. ⭐ **$\beta$-选择检验点（pre-TCR）**：生产性 TCR $\beta$ 链与恒定的 **pre-T$\alpha$** 及 CD3/$\zeta$ 组装成 **pre-TCR**，经 LCK 自主发信号触发：增殖扩增、$\beta$ 链**等位基因排斥**、抑制 $\gamma\delta$ 基因座、并上调 CD4 与 CD8 进入 **双阳性（DP，CD4$^+$CD8$^+$）**阶段。
3. **DP 期与 TCR $\alpha$ 链重排**：重新上调 RAG，启动 **TCR $\alpha$ 链 V-J 重排**（同时切除嵌套其中的 TCR $\delta$ 基因座）。因 TCR $\alpha$ 基因座无等位基因排斥且拥有多达约 60 个 $J_\alpha$ 片段，允许在双染色体上反复重排直至通过阳性选择（故少数 T 细胞可表达两种 TCR $\alpha$ 链）。
4. ⭐ **胸腺皮质阳性选择（Positive Selection → 获得自身 MHC 限制性）**：DP 胸腺细胞利用 $\alpha\beta$ TCR 扫描**皮质胸腺上皮细胞（cTEC）**表面的自身肽-自身 MHC。
   - **弱/中等亲和力结合**：获得存活信号（防止“忽视性死亡 Death by neglect”），停止 RAG 表达，并按所识别的 MHC 类别定向分化为单阳性（SP）细胞（识别 MHC-II → 持久强信号 → **GATA3 + ThPOK** → **CD4+ SP**；识别 MHC-I → 短促信号 → **RUNX3** 沉默 CD4 → **CD8+ SP**）。
   - **完全不结合**：3–4 天内凋亡（**>90% 的胸腺细胞死于忽视性死亡**）。
5. ⭐ **胸腺髓质阴性选择（Negative Selection → 建立中枢耐受）**：SP 细胞迁入髓质，接触 **髓质胸腺上皮细胞（mTEC，受 AIRE 驱动表达全身外周组织限制性抗原）**和胸腺 DC。
   - **高亲和力识别自身肽-MHC**：绝大多数触发凋亡（**克隆清除**）；部分自身反应性 CD4+ 胸腺细胞被定向诱导表达 **FoxP3**，分化为胸腺来源的**调节性 T 细胞（tTreg）**，主动维护外周耐受。

![[Abbas11e_Fig_8.19.png|600]]
> **🖼️ Fig. 8.19 看图要点**：按解剖分区记忆胸腺发育路线——皮髓交界入胸腺 → 被膜下区 DN 增殖与 $\beta$-选择 → 皮质 cTEC 介导阳性选择（MHC 限制性 + CD4/CD8 分流） → 髓质 mTEC（AIRE）与 DC 介导阴性选择（清除或生成 Treg）。

![[Custom_Ch08_VDJ_Checkpoints_Thymic_Selection.png|700]]
> **🖼️ 拓展机制图看图要点**：直观把握“亲和力金发姑娘窗口（Goldilocks model）”——无结合死于忽视、弱结合通过阳性选择、强结合被阴性选择清除或转为 Treg；并将 V(D)J 酶系突变与 SCID/Omenn 综合征一一对应。

```mermaid
graph TD
    A["双阴性 DN3 胸腺细胞<br/>重排 TCR β 链"] -->|"pre-TCR (β-选择)"| B["双阳性 DP (CD4+CD8+)<br/>重排 TCR α 链 (切除 δ 基因座)"]
    B -->|"皮质 cTEC: 自身 pMHC 扫描"| C{"TCR 亲和力阈值"}
    C -->|"无结合 (>90%)"| D["忽视性死亡 (凋亡)"]
    C -->|"低-中亲和力 (阳性选择)"| E["MHC-II -> ThPOK -> CD4+ SP<br/>MHC-I -> RUNX3 -> CD8+ SP"]
    C -->|"高亲和力 (髓质 mTEC AIRE / DC)"| F["阴性选择: 克隆清除 (凋亡)<br/>或部分 CD4+ 分化为 FoxP3+ Treg"]
```

## 2. 核心概念与亚群对比

### 表 8.1：免疫球蛋白与 TCR 受体多样性来源量化对比（Abbas Table 8.1）
| 多样性机制 | 免疫球蛋白（Ig H / $\kappa$ / $\lambda$） | $\alpha\beta$ TCR（$\alpha$ / $\beta$） | $\gamma\delta$ TCR（$\gamma$ / $\delta$） |
| :--- | :--- | :--- | :--- |
| **V 片段数（人类近似）** | H: ~45；$\kappa$: ~35；$\lambda$: ~30 | $\alpha$: ~45；$\beta$: ~50 | $\gamma$: ~5；$\delta$: ~3（另有部分 $V_\alpha$ 共用） |
| **D 片段数** | H: 23；轻链: 0 | $\alpha$: 0；$\beta$: 2 | $\gamma$: 0；$\delta$: 3（可串联用多个 D！） |
| **J 片段数** | H: 6；$\kappa$: 5；$\lambda$: 4 | $\alpha$: ~50–60；$\beta$: 13 | $\gamma$: 5；$\delta$: 4 |
| **组合多样性（含链配对）** | 约 $10^6$ | 约 $10^6$ | 极有限 |
| **连接多样性（P/N 核苷酸 + 切除）** | 约 $10^{11}$ | 约 **$10^{16}$**（极高） | 约 **$10^{18}$**（因多个 D 串联） |
| **体细胞高频突变（SHM）** | **有**（外周生发中心活化后发生） | **无** | **无** |

### 表 8.2：成熟 B 细胞三大亚群对比
| 亚群 | 起源 | 主要解剖位置 | 多样性（TdT 参与） | 核心抗原类型与功能 |
| :--- | :--- | :--- | :--- | :--- |
| **滤泡 B 细胞（Fo B）** | 成人骨髓 | 淋巴结、脾脏淋巴滤泡 | 极高（高连接多样性） | **主力 B 细胞**；参与 T 细胞依赖应答、生发中心、高亲和力 IgG/IgA/IgE 及记忆 |
| **边缘区 B 细胞（MZ B）** | 成人骨髓 | 脾脏边缘区 | 有限 | 快速响应血源性**多糖（T 非依赖）**抗原，分泌 IgM |
| **B-1 细胞** | 胎肝为主 | 腹腔、胸腔及黏膜固有层 | 极有限（缺乏 TdT） | 产生**天然抗体（主要 IgM）**，识别细菌磷脂酰胆碱等保守表位 |

> [!example]- 🏥 临床关联与经典实验（默认折叠）
> - **RAG1/RAG2 完全缺陷 vs 部分缺陷**：
>   - **完全功能丧失**：无法启动 V(D)J 重排，导致 **$T^-B^-NK^+$ 型重症联合免疫缺陷（SCID）**。
>   - **亚效（部分活性）突变**：产生极少数寡克隆自身反应性 T 细胞扩增，引发 **Omenn 综合征**（严重红皮病、嗜酸性粒细胞增多、高 IgE、肝脾淋巴结肿大）。
> - **Artemis 突变**：导致 **放射敏感型 $T^-B^-NK^+$ SCID（RS-SCID）**，因 NHEJ 双链断裂修复障碍，患儿对电离辐射极度敏感。
> - **DiGeorge 综合征（22q11.2 缺失）**：第 3、4 咽囊发育不良致胸腺缺如，T 细胞发育完全受阻。
> - **AIRE 突变**：导致 **自身免疫性多内分泌腺病综合征 1 型（APS-1 / APECED）**，表现为慢性皮肤黏膜念珠菌病、甲状旁腺功能减退和肾上腺皮质功能减退。
> - **新生儿 SCID 筛查（TRECs 检测）**：定量检测外周血干血斑中 TCR $\alpha$ 重排丢弃的环状 DNA 副产物（**T 细胞受体切除环 TRECs**），是全球标准的新生儿 T 细胞发育缺陷筛查金标准。

> [!warning] ⚠️ 易错点、例外与边界条件
> 1. **TCR $\alpha$ 链没有等位基因排斥**：Ig 重链、Ig 轻链和 TCR $\beta$ 链均有严格等位基因排斥，但 **TCR $\alpha$ 链例外**——双染色体可同时重排，以提高通过阳性选择的成功率（不过通常仅其中一条 $\alpha$ 链能有效与 $\beta$ 链配对并通过自身 MHC 选择）。
> 2. **受体编辑仅见于 B 细胞，不见于胸腺 T 细胞**：骨髓未成熟 B 细胞识别自身抗原后优先启动轻链受体编辑；胸腺阴性选择中的自身反应性 T 细胞则直接走向克隆清除或分化为 Treg。
> 3. **成熟初始 B 细胞共表达 IgM 与 IgD 并非 DNA 重排**：而是同一长初级 RNA 转录本通过**选择性 RNA 剪接与多聚腺苷酸化**同时产生 $\mu$ 和 $\delta$ 两种 mRNA（保留同一 VDJ 外显子）。
> 4. **人类 vs 小鼠 IL-7R 缺陷差异**：小鼠缺乏 IL-7R 时 B 和 T 细胞均无法发育；而**人类 IL-7R$\alpha$ 突变导致 $T^-B^+NK^+$ SCID**（人类 B 细胞发育不依赖 IL-7）。

---
**🔗 关联概念索引**：[[V(D)J重排|V(D)J]] · [[RAG1/RAG2]] · [[Artemis]] · [[TdT]] · [[白细胞介素-7|IL-7]] · [[前B细胞受体|pre-BCR]] · [[前T细胞受体|pre-TCR]] · [[AIRE]] · [[ThPOK]] · [[RUNX3]]

## 待核对与追问

- [ ] 核对原书小节、关键图表与机制解释的覆盖情况。
- [ ] 区分教材原文、辅助解释和模型推断。
- [ ] 确认图表编号、原书页码与本章 PDF 页序。

## 复习记录

| 日期 | 复习内容 | 仍不理解的问题 |
| --- | --- | --- |
| | | |
