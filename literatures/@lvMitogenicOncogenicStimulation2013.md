---
title: Mitogenic and oncogenic stimulation of K433 acetylation promotes PKM2 protein kinase activity and nuclear localization
tags:
- Literature/TumorMetabolism
- tumor-metabolism/glycolysis
- ptm/acetylation
- non-canonical-kinase/pkm2
- signaling/mitogenic-oncogenic
- literature/molecular-cell
authors:
- Lei Lv
- Yan-Ping Xu
- Di Zhao
- Fu-Long Li
- Wei Wang
- Naoya Sasaki
- Ying Jiang
- Xin Zhou
- Ting-Ting Li
- Kun-Liang Guan
- Qun-Ying Lei
- Yue Xiong
journal: Molecular cell
year: 2013
doi: 10.1016/j.molcel.2013.09.004
status: 精读完成
related: []
collections:
- 肿瘤代谢
citekey: lvMitogenicOncogenicStimulation2013
zotero-key: YQ3JYNFY
zotero_uri: zotero://select/library/items/YQ3JYNFY
published: '2013'
---

# Mitogenic and oncogenic stimulation of K433 acetylation promotes PKM2 protein kinase activity and nuclear localization

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/YQ3JYNFY)
> - **PDF 附件**：[Lv et al. - 2013 - Mitogenic and oncogenic stimulation of K433 acetylation promotes PKM2 protein kinase activity and nu.pdf](zotero://open-pdf/library/items/YWTLFE49)
> - **Citekey**：`@lvMitogenicOncogenicStimulation2013`

---

> [!abstract] 文献核心档案与一句话凝练
> - **文献标题**：*Mitogenic and Oncogenic Stimulation of K433 Acetylation Promotes PKM2 Protein Kinase Activity and Nuclear Localization*
> - **作者与单位**：Lei Lv*, Yan-Ping Xu*（共同一作）, Kun-Liang Guan, Qun-Ying Lei, Yue Xiong（共同通讯）；复旦大学上海医学院/生物医学研究院/生命科学学院/中山医院 + UCSD + UNC Chapel Hill
> - **发表期刊**：*Molecular Cell*，2013 年 11 月 7 日，52(3): 340–352（DOI: `10.1016/j.molcel.2013.09.004`）
> - **一句话结论**：⭐ 丝裂原（血清、[[表皮生长因子|EGF]]）与致癌信号（高危型 [[人乳头瘤病毒16型E7蛋白|HPV16-E7]]）通过 [[乙酰转移酶p300|p300]] 特异性乙酰化 [[丙酮酸激酶M2|PKM2]] 外显子 10 独有的 **K433** 残基，==中和其正电荷并引入空间位阻以阻断变构激活剂 [[果糖-1,6-二磷酸|FBP]] 的结合==，从而阻止低活性二聚体向高活性四聚体转化，驱动 PKM2 入核并由“胞质代谢激酶”切换为以 [[磷酸烯醇式丙酮酸|PEP]] 为磷酸供体的“核内蛋白激酶”（磷酸化 [[信号转导及转录激活蛋白3|STAT3]] Y705 与 [[组蛋白H3|Histone H3]] T11），促进细胞增殖与肿瘤发生。

---

## 1. 科学背景与核心未解之谜

在哺乳动物糖酵解的终末限速步骤中，[[丙酮酸激酶|Pyruvate Kinase (PK)]] 将 [[磷酸烯醇式丙酮酸|PEP]] 的高能磷酸基团转移给 ADP，生成丙酮酸和 ATP。人类基因组由 `PKLR` 和 `PKM2`（现多称 *PKM* [背景补充]）两个基因编码四种亚型：L、R（分别在肝和红细胞由不同启动子表达）以及 M1、M2（由同一基因经互斥剪接外显子 9 与外显子 10 产生）。

**为什么快速增殖的胚胎细胞与肿瘤细胞偏偏弃用高活性的 PKM1，转而高表达低基底活性、受变构调控的 PKM2？** 既往学术界存在看似分离的两大学派：

1. **经典代谢分流假说（Metabolic Bottleneck Model）**：[[丙酮酸激酶M1|PKM1]] 呈组成型高活性四聚体，无需 FBP 激活；而 PKM2 受 FBP 变构调控，肿瘤细胞可通过磷酸酪氨酸结合（Christofk et al., 2008）或 Y105 磷酸化（Hitosugi et al., 2009）抑制 FBP 结合与 PKM2 活性，在糖酵解出口制造“代谢闸门”，促使上游糖酵解中间产物积累，分流至磷酸戊糖途径、丝氨酸合成等生物合成通路以支持细胞分裂（与 [[瓦伯格效应|Warburg Effect]] 协同）。
2. **非经典核内功能假说（Non-Metabolic Nuclear Kinase Model）**：PKM2（而非 PKM1）可转位至细胞核，作为 [[缺氧诱导因子1|HIF-1α]] 或 [[β-连环蛋白|β-catenin]] 的转录共激活因子（Luo et al., 2011; Yang et al., 2011）；更惊人的是，**二聚体形态**的 PKM2 可以直接使用 PEP 为磷酸供体，作为蛋白激酶磷酸化 **STAT3 Y705**（Gao et al., 2012）及 **组蛋白 H3 T11**（Yang et al., 2012），后者导致 [[组蛋白去乙酰化酶3|HDAC3]] 从 *CCND1*（Cyclin D1）和 *MYC* 启动子解离，激活促癌基因转录。

然而，在 Lv et al. (2013) 发表之前，领域内悬而未决的两大核心问题在于：
- **机制之谜**：细胞究竟通过何种分子开关，打破 FBP 与 PKM2 极紧的非共价结合，精确控制 PKM2 从“胞质四聚体代谢激酶”向“核内二聚体蛋白激酶”的身份切换？
- **信号偶联之谜**：这一分子开关如何被正常的丝裂原增殖信号与异常的致癌信号动态调控？

> [!note] 物理/生理直觉类比：高速收费站的“双模切换阀”
> 你可以把胞质四聚体 PKM2 想象成**全速放行的糖酵解高速收费站**，FBP 是插在卡槽里的“常开通行钥匙”，死死卡住阀门让碳流直奔丙酮酸和 ATP；而 K433 乙酰化就像 p300 在钥匙孔里焊入一块**既消磁又占位的金属塞**——FBP 钥匙再也插不进去，收费站随之降闸（上游碳源积蓄用于盖新楼/生物合成），与此同时，解体的二聚体“站长”脱下工装走进指挥室（细胞核），亲自用口袋里多余的 PEP 给转录引擎（STAT3、组蛋白 H3）点火加速。

---

## 2. 核心生化反应式与信号传导全景

### 2.1 三组核心化学与酶促反应

**1. 乙酰转移酶 p300 催化的 PKM2 K433 赖氨酸乙酰化（电荷中和 + 空间位阻引入）**

$$\text{PKM2-K433-(CH}_2)_4\text{-NH}_3^+ + \text{Acetyl-CoA} \xrightarrow{\text{p300}} \text{PKM2-K433-(CH}_2)_4\text{-NH-COCH}_3 + \text{CoA-SH} + \text{H}^+$$

**2. 胞质四聚体 PKM2（FBP 结合态）催化的经典代谢丙酮酸激酶反应**

$$\text{PEP} + \text{ADP} \xrightarrow[\text{Mg}^{2+},\ \text{K}^+]{\text{Tetrameric PKM2}\cdot\text{FBP}} \text{Pyruvate} + \text{ATP}$$

**3. 核内二聚体 AcK433-PKM2 催化的非经典蛋白激酶反应（以 PEP 而非 ATP 为磷酸供体）**

$$\text{PEP} + \text{Protein-}(\text{Tyr705}_{\text{STAT3}}\ /\ \text{Thr11}_{\text{H3}})\text{-OH} \xrightarrow{\text{Dimeric AcK433-PKM2}} \text{Pyruvate} + \text{Protein-}(\text{pY705}_{\text{STAT3}}\ /\ \text{pT11}_{\text{H3}})$$

### 2.2 丝裂原/致癌信号至核内转录激活的逻辑链（Mermaid 全景图）

```mermaid
flowchart TD
    A1["丝裂原信号: 血清 10% FBS / EGF 100 ng/mL / 低细胞密度"] --> B["乙酰转移酶 p300 催化 PKM2 K433 乙酰化"]
    A2["致癌信号: 高危型 HPV16-E7 (桥接 p300 与 PKM2)"] --> B
    A3["静息抑制: 血清饥饿 / 高密度接触抑制"] -.->|"抑制 K433ac"| B
    B --> C["K433 正电荷中和 + 乙酰基空间位阻"]
    C --> D["彻底阻断 FBP 6'-磷酸结合 (压倒强非共价亲和力)"]
    D --> E["阻止二聚体向四聚体转化 (二聚体升至 78.9%, 四聚体降至 20.1%)"]
    E --> F1["胞质效应: 丙酮酸激酶活性下降 → 糖酵解中间产物积累用于生物合成"]
    E --> F2["核转位效应: 二聚体构象暴露隐蔽 NLS 或结合核转运伴侣 → 富集于细胞核"]
    F2 --> G1["酪氨酸激酶活性 (供体: PEP): 磷酸化 STAT3 Y705"]
    F2 --> G2["苏氨酸激酶活性 (供体: PEP): 磷酸化组蛋白 H3 T11 → HDAC3 解离"]
    G1 --> H["促增殖与成瘤表型: H1299 增殖加速 / U87 裸鼠移植瘤增大 / 乳腺癌核富集 (5/6)"]
    G2 --> H
```

---

## 3. 原文主图逐 Panel 深度解析与零幻觉参数核验

### 3.1 Figure 1：PKM2 K433 位于 FBP 口袋并由 p300 特异性乙酰化

![lv2013_fig1](../attachments/Zotero/lvMitogenicOncogenicStimulation2013/lv2013_fig1.webp)

- **Panel A（分子模拟，PDB `1T5A`）**：展示人源 PKM2 单体（slate blue cartoon）的 FBP 结合口袋。K433 编码于 PKM2 独有的**外显子 10**（在所有脊椎动物 PKM2 中高度保守，而在 PKM1 中不存在），是 M1 与 M2 差异的 22 个残基中**唯一直接接触 FBP** 的氨基酸。左图显示未修饰 K433 侧链（黄色碳链、蓝色 $\varepsilon$-氨基氮）与 FBP 的 $6'$-磷酸基团氧原子之间形成关键静电吸引（绿色虚线）；参考酵母 PK 同源位点 T403 突变为带负电的谷氨酸可使 FBP 解离常数 $K_D$ 飙升 **540 倍**（Bond et al., 2000）。右图模拟 K433 乙酰化后，侧链正电荷被中和且末端引入体积庞大的乙酰基（绿色），直接产生显著的**空间位阻（steric hindrance）**。
- **Panel B（点突变验证主要乙酰化位点）**：HEK293T 细胞转染 Flag-PKM2 WT、不可乙酰化保正电突变体 **K433R** 及乙酰化模拟电中性突变体 **K433Q**，Flag-IP 后用泛乙酰化赖氨酸抗体（anti-pan-AcK）检测。K433R 与 K433Q 均显著降低 PKM2 总体乙酰化水平，证明 K433 是 PKM2 的主要乙酰化位点。
- **Panel C（位点特异性抗体验证）**：自制抗 AcPKM2(K433) 抗体可特异性识别 WT HA-PKM2，而对 HA-PKM2^K433R 信号微弱（Preimmune serum 无杂带），结合 Fig. S1B–D 确认抗体高度特异。
- **Panel D（内源乙酰化与去乙酰化酶抑制剂响应）**：HEK293T 细胞经广谱去乙酰化酶抑制剂 **TSA（曲古抑菌素 A）+ NAM（烟酰胺）** 处理后，内源 `PKM2-AcK433 / 总 PKM2` 相对比值由 **1.0 上升至 2.3**，证实培养细胞中存在动态的内源 K433 乙酰化。*注：原文未鉴定负责 K433 去乙酰化的哺乳动物内源去乙酰化酶（原文未报告）。*
- **Panel E（乙酰转移酶筛选）**：在 HEK293T 中分别过表达四种主流 HAT——Flag-p300、Flag-CBP、Flag-PCAF、Myc-GCN5，==仅有 **p300** 显著提升 PKM2 K433 乙酰化==，其余三种（包括与 p300 高度同源的 CBP，以及既往报道乙酰化 K305 的 PCAF）均无明显作用。
- **Panel F（内源互作验证）**：HEK293T 细胞裂解液内源 p300 免疫共沉淀（co-IP）可拉下内源 PKM2（IgG 阴性对照无信号）；体外 pull-down（Fig. S1F）进一步证实 p300 与 PKM2 为直接物理结合。
- **Panel G（体外 HAT 实验）**：重组 Flag-PKM2 与纯化 p300 在体外使用 Millipore HAT 试剂盒孵育，p300 直接催化 PKM2 K433 乙酰化。
- **Panel H（内源敲低必要性验证）**：HEK293T 转染 `si-p300` 使 *P300* mRNA 水平降至约 **0.55**（qPCR），同步显著降低内源 PKM2 K433 乙酰化，总 PKM2 蛋白量不变。

---

### 3.2 Figure 2：K433 乙酰化阻断 FBP 结合并阻止二聚体向四聚体转化

![lv2013_fig2](../attachments/Zotero/lvMitogenicOncogenicStimulation2013/lv2013_fig2.webp)

- **Panel A（LDH 偶联法测 PK 活性）**：HEK293T 免疫纯化的 Flag-PKM2（100–200 ng，含 1.5 mM ADP、1.5 mM PEP、25 μM NADH、10 U LDH，± 500 μM FBP）：FBP 将 WT 活性强力激活 **2 倍**（相对活性约从 ~410 升至 ~800）；对保正电的 **K433R** 激活幅度降至 **+55%**（~340 升至 ~530）；对乙酰化模拟体 **K433Q** 则**几乎完全无激活效应**（~395 vs ~405）。
- **Panel B（放射性标记 FBP 结合实验）**：大肠杆菌纯化重组 PKM2 与放射性标记 FBP（0–10 μM）孵育并透析后液闪计数。WT（~1700–2200 CPM）与 K433R（~2750–3500 CPM，结合甚至更强）均稳定结合 FBP，而 **K433Q 几乎彻底归零（0 CPM）**，直接证明中性化/乙酰化完全摧毁 FBP 结合。*（严谨勘误备忘：原文图注文字写为 `14C-FBP`，而 Fig. 2B 纵坐标图内标注为 `3H-FBP`，属于原稿排版笔误，本文予以忠实记录。）*
- **Panel C（p300 过表达抑制 FBP 激活）**：HEK293T 共转染 Flag-p300 显著提高 Flag-PKM2 AcK433 水平，不仅降低基底 PK 活性，更几乎完全阻断 FBP 对高乙酰化 PKM2 的激活（激活倍数由 >2.1 倍骤降至 <0.9）。
- **Panel D（co-IP 检测亚基寡聚化）**：在细胞内通过 Flag-PKM2 拉下内源 PKM2 反映四聚体组装。过表达 Flag-p300 显著削弱 WT Flag-PKM2 与内源 PKM2 的结合，但对不可乙酰化的 **Flag-PKM2^K433R 完全无影响**。
- **Panel E（重组蛋白 Superdex 200 凝胶过滤）**：大肠杆菌纯化的 WT PKM2 主要洗脱于高分子量四聚体组分（Fr 18–24，440–158 kDa 区间），而 **K433Q 明显向低分子量迁移**，富集于二聚体与单体组分（Fr 26–34）。
- **Panel F（内源 AcK433-PKM2 寡聚态定位）**：HEK293T 全细胞裂解液经 Superdex 200 分离（0.5 mL/min, 0.5 mL/管）。总 PKM2 广泛分布于四聚体、二聚体与单体组分（Fr 25–34），而 **内源 PKM2-AcK433 仅在低分子量二聚体组分（Fr 30–33，约 75–158 kDa 之间）被检出**！
- **Panel G（p300 拮抗 FBP 促四聚化的精确定量）**：ImageQuant TL 定量四聚体（Fr 25–27）、二聚体（Fr 28–33）、单体（Fr 34–36）占比：
  - **基础态（-p300, -FBP）**：四聚体 **26.2%**、二聚体 **66.5%**、单体 **7.3%**；
  - **FBP 激活态（-p300, +FBP）**：四聚体跃升至 **43.8%**、二聚体降至 **56.0%**、单体几乎消失（**0.1%**）；
  - **p300 拮抗态（+p300, +FBP）**：即便外加 FBP，四聚体仍被压低至 **20.1%**，二聚体高达 **78.9%**，单体 **1.0%**。

![lv2013_illust1_k433_fbp_structural_switch](../attachments/Zotero/lvMitogenicOncogenicStimulation2013/lv2013_illust1_k433_fbp_structural_switch.webp)

> [!tip] 原理插图导读：K433 乙酰化如何以“静电中和 + 空间位阻”压倒 FBP 强结合？
> FBP 与 PKM2 的非共价结合极为紧密，甚至常规亲和纯化、透析和柱层析都无法将其洗脱（Christofk et al., 2008）。本图直观对比了未乙酰化状态（左）与 p300 乙酰化状态（右）：K433 位于 PKM2 独有的外显子 10，其正电侧链像磁铁一样吸住 FBP 的 $6'$-磷酸氧并促成二聚体-二聚体界面闭合；p300 的共价乙酰化同时消除了正电荷并塞入乙酰基位阻，使 FBP 无法落座，从而把动态平衡强行锁死在二聚体端（Fig. 2G 定量二聚体达 78.9%）。

---

### 3.3 Figure 3：K433 乙酰化受血清、EGF 与细胞密度等丝裂原状态动态调控

![lv2013_fig3](../attachments/Zotero/lvMitogenicOncogenicStimulation2013/lv2013_fig3.webp)

- **Panel A（血清饥饿与复加动力学）**：人非小细胞肺癌 **H1299** 细胞经 0% FBS 血清饥饿（0–5 天），**24 hr** 内 AcK433 即明显下降，**4 天后降至几乎不可检**；反之，饥饿 2 天后重新加入 **10% FBS**，**1 hr（60 min）内** AcK433 即显著升高并在 180–360 min 持续维持高水平，总 PKM2 蛋白量全程恒定。
- **Panel B（血清饥饿恢复 FBP 敏感性）**：293T 细胞中，0% FBS 血清饥饿显著增强 FBP 对 WT PKM2 的激活倍数（因 K433ac 下降释放了 FBP 口袋），但对 **K433R 突变体无此增强效应**（其 10% 与 0% FBS 下的 FBP 激活倍数无差异）。
- **Panel C（血清饥饿促四聚体回升）**：H1299 细胞无血清培养 2 天后凝胶过滤显示，PKM2 明显向高分子量四聚体组分（Fr 22–26）偏移。
- **Panel D（EGF 丝裂原激活）**：人胶质母细胞瘤 **U87** 细胞经 0.5% FBS 饥饿 24 hr 后，用 **EGF（100 ng/mL）处理 6 hr**，内源 PKM2 K433 乙酰化显著升高。
- **Panel E（细胞密度与接触抑制负调控）**：H1299 细胞按梯度密度接种（`3.1, 6.2, 9.3, 12.4, 15.5, 18.6 × 10³ cells/cm²`），培养 2.5 天后收获（终密度达 `10.8, 25.9, 34.0, 39.6, 41.3, 43.8 × 10³ cells/cm²`）。稀疏快速增殖期 AcK433 极高，一旦细胞相互接触并进入高密度接触抑制（接种 $\ge 12.4 \times 10^3\text{ cells/cm}^2$），AcK433 骤降至几乎检测不到（见 Fig. S2）。

---

### 3.4 Figure 4：高危型致癌蛋白 HPV16-E7 通过募集 p300 促进 K433 乙酰化与二聚化

![lv2013_fig4](../attachments/Zotero/lvMitogenicOncogenicStimulation2013/lv2013_fig4.webp)

> [!warning] 零幻觉核验：原文测试的致癌信号清单
> 既往文献综述常将多种致癌激酶与 PKM2 调控混谈，但严格核对 Lv et al. (2013) 全文：**本研究测试的丝裂原与致癌刺激为血清（10% FBS）、EGF、细胞密度以及病毒致癌蛋白 HPV16-E7**；**原文并未测试 v-Src**（原文未报告）。

- **Panel A（HPV16-E7 剂量依赖性上调 K433ac）**：早在 1999–2001 年即已知高危型 HPV16-E7 可结合 PKM2 并使其在高 FBP 环境下仍转变为低活性二聚体，但机制未知（Zwerschke et al., 1999; Mazurek et al., 2001）。本图在 NIH 3T3 细胞中证实，转染递增剂量的 HA-HPV16-E7 使 PKM2 K433 乙酰化呈剂量依赖性升高 **2.3 倍**。
- **Panel B（分子支架机制）**：结合已知的 E7–p300 互作（Bernat et al., 2003），Flag-p300 co-IP 证实共表达 **HPV16-E7 显著增强 p300 与 PKM2 的结合**，揭示了 E7 充当“分子桥梁”促成 p300 乙酰化 PKM2 的结构逻辑。
- **Panel C（K433R 抵抗 E7 诱导的解聚）**：3T3 细胞（$1 \times 10^7$）凝胶过滤表明，HPV16-E7 促使 WT HA-PKM2 从四聚体大幅转向二聚体，但对 **HA-PKM2^K433R** 几乎无影响。
- **Panel D（高危型 vs 低危型特异性）**：高危型 **HPV16-E7** 强力诱导 K433ac，而致瘤活性极弱的低危型 **HPV11-E7** 几乎无任何效应。
- **Panel E（转化缺陷突变体对照）**：两个丧失细胞转化能力的 HPV16-E7 突变体——**C24G**（破坏保守的 LXCXE 基序，削弱 p300 结合）与 **Δ79–83**（丧失与 PKM2 结合及与致癌 *ras* 协同转化能力）——均彻底丧失诱导 PKM2 K433 乙酰化的能力。
- **Panel F（p300 依赖性）**：敲低 p300（`si-p300`）完全阻断 HPV16-E7 诱导的 K433 乙酰化。

---

### 3.5 Figure 5：K433 乙酰化是 EGF 诱导 PKM2 核转位的必要条件

![lv2013_fig5](../attachments/Zotero/lvMitogenicOncogenicStimulation2013/lv2013_fig5.webp)

- **Panel A（核质分离 WB）**：HEK293T 细胞核质分离（Tubulin 为胞质标志物，Lamin A/C 为核标志物）显示，总 PKM2 主居胞质，但 **K433 乙酰化 PKM2 高度富集于细胞核**。
- **Panel B（免疫荧光共定位与肽段竞争对照）**：人骨肉瘤 U2OS 与小鼠胚胎成纤维细胞（MEFs）免疫荧光显示，$\alpha$-PKM2 信号遍布胞质，而 $\alpha$-AcPKM2(K433) 信号与 DAPI 高度重合于细胞核；加入相应抗原肽（`+ Ag peptide`）后信号完全淬灭，证实染色高度特异。
- **Panel C（EGF 驱动核蓄积）**：血清饥饿的 U87 细胞经 EGF（100 ng/mL, 6 hr）处理，核内总 PKM2 与 AcK433-PKM2 均显著增加（3T3 表达 HPV16-E7 亦然，见 Fig. S4A）。
- **Panel D（K433R 阻断 EGF 诱导核转位）**：U87 细胞转染 Flag-PKM2 WT 或 K433R（0.5% FBS 饥饿 24 hr → EGF 100 ng/mL 6 hr）。定量柱状图显示：WT 核内相对 AcK433 水平由 `-EGF` 时的 **~4.9** 飙升至 `+EGF` 时的 **~12.1**（胞质由 1.0 升至 ~1.9），并伴随 Flag-PKM2 显著入核；而 **K433R 完全阻断 EGF 诱导的核转位**（同时 Fig. S4B 显示 K433Q 比 WT/K433R 更易在核内蓄积）。
- **Panel E（EGF 瓦解四聚体互作）**：U87 细胞中 Flag-PKM2 在无 EGF 时可强力 co-IP 内源 PKM2，而 EGF 处理 6 hr 后结合大幅下降。
- **Panel F（核质分离 + 凝胶过滤双重锁定）**：无 EGF 时（下图），U87 细胞 PKM2 主居胞质四聚体，核内几乎检不出；EGF 刺激后（上图），胞质 PKM2 向二聚体/单体偏移，且**核内蓄积的 PKM2 几乎 100% 呈二聚体与单体形态**！

---

### 3.6 Figure 6：K433 乙酰化赋能 PKM2 蛋白激酶活性（STAT3 Y705 与组蛋白 H3 T11）

![lv2013_fig6](../attachments/Zotero/lvMitogenicOncogenicStimulation2013/lv2013_fig6.webp)

- **Panel A（体外重组酪氨酸激酶实验）**：以 PEP 为磷酸供体、纯化重组 STAT3（10 μg/mL）为底物，大肠杆菌纯化的 **His-PKM2^K433Q** 展现极强的 STAT3 Y705 磷酸化活性，而 WT His-PKM2 几乎无活性。
- **Panel B（核内 vs 胞质 PKM2 活性对比）**：从 EGF 处理的 U87 细胞分别免疫纯化核内与胞质 Flag-PKM2，核内组分因高度富集 AcK433，其 STAT3 Y705 磷酸化活性显著高于胞质组分。
- **Panel C（EGF 刺激提升内源酶蛋白激酶活性）**：EGF（100 ng/mL, 6 hr）处理 U87 细胞使 Flag-PKM2 的 K433ac 与体外 STAT3 Y705 激酶活性同步上升。
- **Panel D（苏氨酸激酶底物组蛋白 H3 T11 与 p300 依赖性）**：U87 细胞经 EGF 刺激后，AcK433-PKM2 与 **H3pT11** 同步显著升高；`si-p300` 敲低 p300 后，两者均被大幅压低。
- **Panel E（⭐ 全文最精妙的因果拆解：CobB × FBP 2×2 析因实验）**：将 EGF 处理 U87 细胞核内免疫纯化的 Flag-PKM2 用细菌 NAD⁺ 依赖性去乙酰化酶 **CobB** 体外去乙酰化，再在有/无 **5 mM FBP** 条件下测 STAT3 Y705 激酶活性：
  - `CobB− / FBP−`（泳道 2）：AcK433 完整，二聚体态 → **强 pY705**；
  - `CobB− / FBP+`（泳道 3）：AcK433 阻断 FBP 结合，维持二聚体 → **仍强 pY705**；
  - `CobB+ / FBP−`（泳道 4）：CobB 已抹除 AcK433，但缺乏 FBP 无法将二聚体转回四聚体 → **仍强 pY705！**
  - `CobB+ / FBP+`（泳道 5）：去乙酰化释放 K433 口袋 + 5 mM FBP 驱动二聚体→四聚体转换 → **pY705 几乎完全消失！**
- **Panel F（敲低回补必要性验证）**：U87 细胞 `shPKM2` 敲低彻底消除 EGF 诱导的 STAT3 pY705 与 H3 pT11；回补 **WT Flag-PKM2** 可完全挽救双底物磷酸化，而回补不可乙酰化的 **K433R 突变体则无法挽救**。

![lv2013_illust3_cobb_fbp_epistasis](../attachments/Zotero/lvMitogenicOncogenicStimulation2013/lv2013_illust3_cobb_fbp_epistasis.webp)

> [!tip] 原理插图导读：为什么 Fig. 6E 堪称“教科书级”生化因果设计？
> 如果只做 `CobB + FBP` 就看到活性消失，审稿人会追问：“是不是乙酰基自身直接参与了催化磷酸转移？”作者巧妙加入泳道 4（`CobB+ / FBP−`）：乙酰基已被彻底切掉，但只要不给 FBP，二聚体构象就不塌缩、蛋白激酶活性就丝毫不减！这以 100% 的严密性证伪了“直接催化论”，确立了**“K433 乙酰化 = FBP 拮抗型构象锁”**的间接赋能机制。

---

### 3.7 Figure 7：K433 乙酰化促进体外增殖、裸鼠成瘤及在临床乳腺癌核内富集

![lv2013_fig7](../attachments/Zotero/lvMitogenicOncogenicStimulation2013/lv2013_fig7.webp)

- **Panel A & B（H1299 稳转敲低回补株与 5 天生长曲线）**：构建内源 PKM2 敲低并等量回补 Flag-PKM2 WT / K433R / K433Q 的 H1299 稳转细胞（$5 \times 10^4$/孔，6 孔板三复孔，每 24 hr 计数共 5 天）。第 5 天细胞数呈现清晰阶梯：**K433Q（~9.0 × 10⁵） > WT（~5.8 × 10⁵） > K433R（~3.8 × 10⁵）**。
- **Panel C–F（U87 裸鼠皮下移植瘤表型与统计学检验）**：6–8 周龄雄性 nu/nu 裸鼠皮下接种 $4 \times 10^6$ 个 U87 稳转细胞，约 **9 周**后解剖测量（每组 **$n = 14$ 个移植瘤**），WB 确认移植瘤中回补蛋白表达量均等持续（Panel D）：
  - **肿瘤体积（Panel E）**：WT 均值约 ~42 mm³，**K433Q** 均值飙升至 ~84 mm³（vs WT，**$P = 0.0002^*$**），**K433R** 均值骤降至 ~14 mm³（vs WT，**$P = 0.0110^*$**）；
  - **肿瘤重量（Panel F）**：WT 均值约 ~15 mg，**K433Q** 均值升至 ~33 mg（vs WT，**$P = 0.0009^*$**），**K433R** 均值降至 ~6 mg（vs WT，**$P = 0.0037^*$**）。
- **Panel G（临床乳腺癌样本核质分离 WB——非 IHC！）**：采集自复旦大学中山医院的 **6 对新鲜人类乳腺癌组织及其配对癌旁正常组织（#1–#6）**，匀浆后行胞质（C）/ 细胞核（N）组分分离并做 Western Blot（Tubulin 与 Lamin A/C 质控，#5/#6 附 AcK433 抗原肽阻断阴性对照）。结果显示：在 **5/6 对样本**中，癌组织的总 PKM2 与 AcK433-PKM2 均显著高于配对正常组织，且 ==AcK433-PKM2 主要富集于肿瘤细胞核（N）组分==。*（严谨核验：原文并未进行临床样本免疫组化 IHC 染色，此处为核质分离 WB 数据。）*

![lv2013_illust2_mitogenic_oncogenic_signaling](../attachments/Zotero/lvMitogenicOncogenicStimulation2013/lv2013_illust2_mitogenic_oncogenic_signaling.webp)

> [!tip] 原理插图导读：从膜受体/病毒蛋白到染色质重塑的完整闭环
> 本图将 Figure 3 至 Figure 7 的全链条证据整合为“上游输入—胞质开关—核内输出”三列架构：无论是生理性增殖信号（EGF、血清、稀疏生长）还是病理性病毒癌蛋白（高危 HPV16-E7），都汇聚到 **p300 → PKM2 K433ac** 这一单一瓶颈节点，同步实现胞质生物合成碳源蓄积与核内 STAT3/H3 激酶信号放大，最终在裸鼠成瘤与人类乳腺癌组织中得到体内验证。

---

## 4. 核心多维对比与机制区隔表

### 4.1 PKM2 四聚体代谢激酶 vs 二聚体蛋白激酶全维度对比

| 对比维度 | 四聚体 PKM2（胞质代谢激酶态） | 二聚体 AcK433-PKM2（核内蛋白激酶态） |
| :--- | :--- | :--- |
| **K433 修饰状态** | 未乙酰化（侧链带正电 $-\text{NH}_3^+$） | **p300 催化乙酰化**（电中性 $-\text{NH-COCH}_3$ + 空间位阻） |
| **FBP 结合状态** | 紧密结合 FBP（与 $6'$-磷酸强静电作用） | **彻底阻断 FBP 结合**（K433Q 结合力归零） |
| **优势生理/病理场景** | 血清饥饿、细胞静息期、高密度接触抑制 | 血清/EGF 刺激、低密度快速增殖、HPV16-E7 转化、乳腺癌 |
| **亚细胞定位** | 主居**细胞质** | **跨核膜转位并高度富集于细胞核** |
| **磷酸供体与受体** | 供体：PEP；受体：**ADP** | 供体：**PEP**；受体：蛋白 **Tyr705 (STAT3) / Thr11 (H3)** |
| **丙酮酸激酶活性** | **高活性**（高 PEP 亲和力，FBP 激活 2 倍） | **低活性 / 几乎失活**（促进上游糖酵解中间产物积累） |
| **蛋白激酶活性** | **无**（四聚体构象阻隔蛋白大分子底物） | **强双特异性（Tyr/Thr）蛋白激酶活性** |
| **肿瘤生物学效应** | 抑制肿瘤生长（与小分子四聚体激活剂 Anastasiou 2012 同向） | **显著促进细胞增殖与裸鼠成瘤**（K433Q > WT > K433R） |

### 4.2 PKM2 多位点翻译后修饰分工：K433ac vs K305ac 及其他修饰

| 修饰位点与类型 | 催化酶 / 诱因 | 亚型特异性（据本文 Discussion） | 对 PK 代谢活性的影响 | 对蛋白命运与非代谢功能的影响 | 代表文献 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| ⭐ **K433 乙酰化** | **p300**（EGF、血清、HPV16-E7） | **唯一 PKM2 独有**（外显子 10 编码；M1/L/R 均无） | 阻断 FBP 结合与四聚化 → 显著降低 PK 活性 | **不诱导降解**；驱动核转位并开启 **STAT3 Y705 / H3 T11 蛋白激酶活性** | **Lv et al., 2013** (*Mol Cell*) |
| **K305 乙酰化** | PCAF `[背景补充]`（高葡萄糖刺激） | 非独有（PKM1/L/R 均保守存在） | 降低 PKM2 丙酮酸激酶活性 | 增强与 HSC70 结合，靶向 **[[分子伴侣介导的自噬|CMA]] 溶酶体降解**（下调酶量积累中间产物） | Lv et al., 2011 (*Mol Cell*) |
| **Y105 磷酸化** | 致癌酪氨酸激酶如 FGFR1 `[背景补充]` | 非独有 | 诱导构象变化抑制 FBP 结合与 PK 活性 | 促进 Warburg 效应与肿瘤生长 | Hitosugi et al., 2009 (*Sci Signal*) |
| **C358 氧化** | 活性氧（ROS）`[背景补充]` | 非独有（PKM1/L/R 均保守存在） | 抑制 PKM2 活性 | 促进磷酸戊糖途径 NADPH 生成以抵御氧化应激 `[背景补充]` | Anastasiou et al., 2011 `[背景补充]`；本文引作 Lv 2011 提及 |
| **P403 / P408 羟化** | PHD3（缺氧调控） | 非独有（存在于其他 PK 亚型） | 原文未报告直接影响 | 增强 PKM2 与 **HIF-1α** 互作，促进 HIF-1 靶基因转录共激活 | Luo et al., 2011 (*Cell*) |

![lv2013_illust4_pkm2_ptm_division_of_labor](../attachments/Zotero/lvMitogenicOncogenicStimulation2013/lv2013_illust4_pkm2_ptm_division_of_labor.webp)

> [!tip] 原理插图导读：同课题组两篇 *Molecular Cell*（K305 vs K433）的精妙分工
> 雷群英、管坤良、熊跃团队在 2011 年与 2013 年先后揭示了 PKM2 的两个赖氨酸乙酰化位点，呈现出惊人的“功能正交性”：高糖触发的 **K305 乙酰化**走的是“**减法路线**”（通过 CMA 降解降低酶量，把糖酵解中间产物留下来）；而丝裂原/致癌信号触发的 **K433 乙酰化**走的是“**复用路线**”（不破坏蛋白，而是利用 PKM2 外显子 10 的独有位点阻断 FBP 四聚化，把闲置的代谢酶改造成核内信号激酶）。此外，Anastasiou et al. (2012) 开发的小分子 PKM2 四聚体激活剂将 PKM2 锁定为类 PKM1 态并抑瘤，与 K433ac 锁定二聚体促瘤构成了药理与生理上的完美互逆闭环。

### 4.3 实验关键参数与量化数据速查表（零幻觉核验）

| 实验模块 | 核心体系与关键参数 | 精确量化结果 | 对应图表 |
| :--- | :--- | :--- | :--- |
| **去乙酰化酶抑制** | HEK293T + TSA + NAM | 内源 `AcK433/PKM2` 比值：**1.0 → 2.3** | Fig. 1D |
| **p300 敲低效率** | HEK293T + `si-p300` (qPCR) | *P300* mRNA 降至约 **0.55**，AcK433 显著下降 | Fig. 1H |
| **PK 活性测定体系** | Flag-PKM2 (100–200 ng), pH 7.6, 50 mM 咪唑, 120 mM KCl, 60 mM MgSO₄, 1.5 mM ADP, 1.5 mM PEP, 25 μM NADH, ± 500 μM FBP, 10 U LDH (Hitachi F-4600) | +FBP 激活倍数：WT **2 倍**，K433R **+55%**，K433Q **≈0%** | Fig. 2A |
| **凝胶过滤定量** | Superdex 200 (冷 PBS 4 °C, 0.5 mL/min, 0.5 mL/管); Fr 25–27 四聚体, Fr 28–33 二聚体, Fr 34–36 单体 | `-p300/-FBP`: 26.2% / 66.5% / 7.3%<br>`-p300/+FBP`: **43.8%** / 56.0% / 0.1%<br>`+p300/+FBP`: **20.1%** / **78.9%** / 1.0% | Fig. 2G |
| **血清与 EGF 刺激** | H1299 (0% vs 10% FBS); U87 (0.5% FBS 24 hr → EGF **100 ng/mL, 6 hr**) | 饥饿 24 hr 下降、4 天近消失；复加血清 **1 hr** 上升；U87 核 AcK433 由 ~4.9 升至 **~12.1** | Fig. 3A, 3D, 5D |
| **HPV16-E7 激活** | NIH 3T3 转染 HA-HPV16-E7（对照：HPV11-E7, C24G, Δ79–83） | AcK433 剂量依赖升高 **2.3 倍**；低危与转化缺陷突变体均无效 | Fig. 4A, 4D–E |
| **体外蛋白激酶与 CobB** | Flag/His-PKM2 (10 μg/mL) + 重组 STAT3 (10 μg/mL) + PEP ± CobB/NAD⁺ ± **5 mM FBP** | 仅 `CobB+ & FBP+` 同时存在时 STAT3 pY705 消失 | Fig. 6A, 6E |
| **体外增殖与裸鼠成瘤** | H1299 ($5\times 10^4$/孔, 5d); U87 ($4\times 10^6$ 皮下, 6–8 wk 雄性 nu/nu 裸鼠, **9 周**, **$n=14$**) | 体积：K433Q vs WT ($P=0.0002^*$)，K433R vs WT ($P=0.0110^*$)<br>瘤重：K433Q vs WT ($P=0.0009^*$)，K433R vs WT ($P=0.0037^*$) | Fig. 7B–F |
| **临床乳腺癌验证** | 6 对新鲜乳腺癌 vs 配对正常组织（核质分离 WB，非 IHC） | **5/6** 样本癌组织总 PKM2 与 AcK433 显著升高，且 AcK433 **主居细胞核** | Fig. 7G |

---

## 5. 批判性思考与领域延伸（Discussion 深度延伸）

```mermaid
flowchart LR
    Q1["未解机制 1: 二聚体如何入核?"] --> H1["假说 A: 构象重排暴露隐蔽 NLS"]
    Q1 --> H2["假说 B: 暴露结合面招募核转运伴侣"]
    Q2["未解机制 2: 哺乳动物内源去乙酰化酶是谁?"] --> H3["Fig 1D TSA+NAM 有效 → 提示可能涉及 HDAC/Sirtuin 家族"]
    Q3["转化医学启示"] --> H4["小分子 PKM2 四聚体激活剂 (Anastasiou 2012) 或 p300 抑制剂"]
```

1. **为什么核转位与蛋白激酶活性总是同步发生？** 作者在 Discussion 中敏锐指出，在血清、EGF、E7、接触抑制与成瘤等所有场景中，PKM2 核转位与蛋白激酶活性高度同步，暗示二者由**同一个构象事件（四聚体→二聚体转变）**统一驱动：二聚体不仅可能暴露出在四聚体中被掩埋的核定位信号（NLS）或核转运伴侣结合面，同时也打开了催化裂隙的空间可及性，使体积庞大的蛋白底物（STAT3、组蛋白 H3）得以接近 PEP 磷酸供体位点。
2. **尚待回答的开放性问题**：
   - **内源去乙酰化酶未明**：Fig. 1D 使用了同时抑制 HDACs（TSA）与 Sirtuins（NAM）的组合，并未单独拆分 TSA 与 NAM 或鉴定特异性的哺乳动物去乙酰化酶（例如后续研究探讨的 SIRT2/SIRT6 等 `[背景补充]`）。
   - **K433R 的“次优 FBP 激活”细节**：Fig. 2A 中 K433R 对 FBP 的激活幅度（+55%）低于 WT（2 倍），但 Fig. 2B 中 K433R 结合 FBP 的 CPM 甚至高于 WT——这提示精氨酸（Arg）更长的胍基侧链虽增强了与 FBP 磷酸基的静电结合，但可能略微改变了 FBP 激活环的变构传递效率。
   - **领域后续争议 `[背景补充]`**：关于 PKM2 在生理条件下是否具有高催化效率的直接蛋白激酶活性，后续在 2015 年曾引发过重要方法学争论（Hosios et al., 2015, *Mol Cell*），提示在体外激酶实验中需严格排除痕量 ATP 污染及共纯化激酶干扰；但 K433 乙酰化调控 PKM2 寡聚态与核定位这一核心发现已被广泛引用与证实。

---

## 6. 高阶自测题（点击折叠块查看参考解析）

### 题目 1：为什么 K433 乙酰化能被视为 PKM2 区别于 PKM1 的“专属分子开关”？

> [!success]- 点击展开参考解析
> 1. **基因剪接唯一性**：PKM1 与 PKM2 仅在互斥剪接的外显子 9 与外显子 10 存在 **22 个氨基酸残基差异**，K433 编码于 PKM2 独有的外显子 10，在 PKM1（以及 PKL、PKR）中完全不存在；相比之下，K305、C358、P403/408 等其他修饰位点在其他 PK 亚型中均保守存在。
> 2. **变构功能唯一性**：在这 22 个差异残基中，K433 是**唯一直接参与 FBP 结合**的残基（结合 FBP $6'$-磷酸氧）。p300 对其乙酰化直接中和正电荷并产生空间位阻，赋予了 PKM2 独有的、压倒极紧非共价 FBP 结合的共价开关能力。

### 题目 2：Fig. 6E 中“仅加 CobB 而不加 FBP（泳道 4）”为什么依然保留了强烈的 STAT3 Y705 磷酸化活性？这一结果排除了哪种替代假说？

> [!success]- 点击展开参考解析
> - **生化原因**：核内纯化的 AcK433-PKM2 原本处于二聚体状态；CobB（依赖 NAD⁺）虽然成功切除了 K433 上的乙酰基并重新暴露出带正电的赖氨酸口袋，但在**缺乏变构激活剂 FBP** 的情况下，二聚体无法自发组装为四聚体，因此依然维持具有蛋白激酶活性的二聚体构象。只有同时加入 **5 mM FBP**（泳道 5），FBP 结合回裸露的 K433 口袋并触发二聚体→四聚体转化，蛋白激酶活性才会彻底关闭。
> - **排除的假说**：该结果严格证伪了“**K433 乙酰基直接参与蛋白激酶催化中心或直接结合蛋白底物**”的假说，证明 K433 乙酰化是通过**阻断 FBP 结合以锁定二聚体构象**来间接维持蛋白激酶活性的。

### 题目 3：HPV16-E7 并不具备乙酰转移酶活性，它是如何升高 PKM2 K433 乙酰化并抑制四聚体形成的？作者用了哪三类关键对照来夯实这一机制？

> [!success]- 点击展开参考解析
> - **分子机制**：HPV16-E7 充当**分子支架（molecular scaffold）**，同时结合 PKM2 与 p300，显著增强细胞内 p300 与 PKM2 的物理互作（Fig. 4B），从而高效促进 p300 催化 PKM2 K433 乙酰化（升高 2.3 倍，Fig. 4A）并驱动四聚体向二聚体转化（Fig. 4C）。
> - **三类关键对照**：
>   1. **病毒亚型致癌性对照**：低危型 **HPV11-E7** 无效（Fig. 4D）；
>   2. **功能域点突变/缺失对照**：丧失 p300 结合力的 **HPV16-E7^C24G**（破坏 LXCXE 基序）与丧失 PKM2 结合力的 **HPV16-E7^Δ79–83** 均无法诱导 K433 乙酰化（Fig. 4E）；
>   3. **上游酶与底物位点必要性对照**：`si-p300` 敲低（Fig. 4F）与不可乙酰化 **PKM2^K433R**（Fig. 4C）分别阻断 E7 诱导的乙酰化与二聚化。

### 题目 4：请对比同课题组报道的 PKM2 K305 乙酰化（Lv et al., 2011）与 K433 乙酰化（Lv et al., 2013）在代谢调控与蛋白命运上的本质差异。

> [!success]- 点击展开参考解析
> 1. **亚型特异性**：K305 在 PKM1/M2/L/R 中保守存在；K433 仅 PKM2 独有。
> 2. **上游信号与催化酶**：K305ac 受高葡萄糖诱导（由 PCAF 催化 `[背景补充]`）；K433ac 受丝裂原（血清、EGF、低密度）与致癌信号（HPV16-E7）诱导，由 **p300** 特异性催化。
> 3. **蛋白命运与促瘤机制**：两者均降低胞质丙酮酸激酶活性以利糖酵解中间产物积累，但 **K305ac** 通过增强 HSC70 结合引导 PKM2 经 **CMA 溶酶体途径降解**（减少酶总量）；而 **K433ac 不诱导降解**，而是将 PKM2 锁定为二聚体并驱动其**入核成为蛋白激酶**（磷酸化 STAT3 Y705 与 H3 T11），实现代谢酶向转录调控激酶的“功能重编程”。

### 题目 5：若你基于本文机制设计抗肿瘤小分子药物，除了直接抑制 p300，还可以采取何种“反其道而行之”的变构策略？其生物学依据是什么？

> [!success]- 点击展开参考解析
> - **变构策略**：开发可结合 PKM2 亚基界面、**不依赖 FBP（或能绕过 K433 乙酰化位阻）强制诱导并锁定 PKM2 四聚体**的小分子激活剂（如 Discussion 中引用的 Anastasiou et al., 2012）。
> - **生物学依据**：强制四聚化可一石二鸟——一方面恢复高活性丙酮酸激酶，耗竭上游用于生物合成的糖酵解中间产物；另一方面从构象上锁死 PKM2 于胞质四聚体态，阻断其二聚体化、核转位及 STAT3 Y705 / H3 T11 蛋白激酶活性，从而模拟甚至超越 K433R 的抑瘤效果。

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
