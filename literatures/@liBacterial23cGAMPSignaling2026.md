---
title: Bacterial 2′,3′-cGAMP signaling induces membrane splitting in antiphage CBASS immunity
tags:
- Literature/GeneEditing
- 原核免疫/CBASS
- 信号转导/23-cGAMP
- 膜重塑/脂双层劈裂
- 噬菌体反防御/Acb2
- 结构生物学/冷冻电镜与晶体学
- 流产感染/Abi
authors:
- Zhuolin Li
- Wanbiao Chen
- Yuelong Li
- Yushan Xia
- Xin-Yang Wei
- Liang Yang
- Jun-Tao Zhang
- Chongyuan Wang
- Ning Jia
journal: Molecular Cell
year: 2026
published: '2026-11-19'
doi: 10.1016/j.molcel.2026.10.014
status: 精读完成
related: []
collections:
- 基因编辑/4. 原核抗噬菌体免疫与反防御机制
citekey: liBacterial23cGAMPSignaling2026
zotero-key: QFURGNTF
zotero_uri: zotero://select/library/items/QFURGNTF
---

# Bacterial 2′,3′-cGAMP signaling induces membrane splitting in antiphage CBASS immunity

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/QFURGNTF)
> - **PDF 附件**：[Li et al. - 2026 - Bacterial 2′,3′-cGAMP signaling induces membrane splitting in antiphage CBASS immunity.pdf](file:///C:/Users/yang/Zotero/storage/92RGEE6H/Li%20et%20al.%20-%202026%20-%20Bacterial%202%E2%80%B2%2C3%E2%80%B2-cGAMP%20signaling%20induces%20membrane%20splitting%20in%20antiphage%20CBASS%20immunity.pdf)
> - **Citekey**：`@liBacterial23cGAMPSignaling2026`

---

> [!abstract] 一句话核心结论（TL;DR）
> 南方科技大学贾宁、张俊涛团队与中国科学院深圳先进技术研究院王崇元团队在 *Molecular Cell* 报道了苏云金芽孢杆菌（*Bacillus thuringiensis* 407）I 型 [[环状寡核苷酸抗噬菌体信号系统|CBASS]]（CdnB–Cap14）的完整结构与分子机理：CdnB 催化核心呈固有激活构象，受 C 端 [[AGS-C自抑制结构域|AGS-C]] 与高浓度胞内 ATP/GTP 的双重门控；噬菌体 DNA 入侵协同核苷酸耗竭激活 CdnB 以 $\text{Mn}^{2+}$ 依赖方式合成与哺乳动物 [[cGAS-STING通路|cGAS–STING]] 完全相同的第二信使 [[2′,3′-环鸟苷酸-腺苷酸|2′,3′-cGAMP]]；该信使充当“分子胶水”驱动跨膜效应蛋白 Cap14 由静息 C2 同源二聚体（$3.40\text{ \AA}$）重组为双链头尾相接的拉链状丝状体（$2.90\text{ \AA}$），借由 TM3 螺旋深插与亲疏水表面重排将宿主单层脂双层物理劈裂为两个离散脂双层，诱发膜去极化与破裂并执行 [[流产感染|Abortive infection (Abi)]]；而 T4 噬菌体则利用 N 端含 Y8 回折臂的 [[抗CBASS蛋白2|Acb2]] 六聚体分子海绵非酶解截留 2′,3′-cGAMP 实现免疫逃逸。

## 1. 文献元数据与核心工程参数速查表

| 维度 | 精确提取参数（核对自 PDF 原文与 STAR★Methods） |
| :--- | :--- |
| **完整标题** | *Bacterial 2′,3′-cGAMP signaling induces membrane splitting in antiphage CBASS immunity* |
| **作者与机构** | Zhuolin Li*, Wanbiao Chen*（共同一作）, Yuelong Li, Yushan Xia, Xin-Yang Wei, Liang Yang, Jun-Tao Zhang\*（通讯）, Chongyuan Wang\*（通讯）, Ning Jia\*（Lead Contact）；南方科技大学医学院生物化学系/稳态医学研究院 & 中国科学院深圳先进技术研究院 |
| **发表信息** | *Molecular Cell* **86**, 1–16 (e1–e6), November 19, 2026（Corrected proof；收稿 2026-04-29，修回 2026-09-06，接收 2026-10-09） |
| **DOI 与原始数据** | DOI: `10.1016/j.molcel.2026.10.014`；Mendeley Data: `10.17632/t9m5hcrsr2.2` |
| **结构与序列登录号** | **PDB**: `24XF`（CdnB$\Delta$C Apo, $1.27\text{ \AA}$）、`24YD`（CdnB$\Delta$C–ATP–GTP, $1.43\text{ \AA}$）、`46EC`（Cap14 Apo 二聚体, $3.40\text{ \AA}$）、`46CV`（Cap14 激活丝状体, $2.90\text{ \AA}$）；**EMDB**: `EMD-83716`、`EMD-83694`；**蛋白登录号**: Bt 407 CdnB (`EEM25276.1`)、Bt 407 Cap14 (`WP_001028553.1`)、T4 Acb2 (`UniProt: P13314`)、T2 Acb2 (`UniProt: A0A2Z5WL31`) |
| **环化酶 CdnB 架构** | 全长 **433 aa**；N 端 [[cGAS/DncV样核苷酸转移酶|CD-NTase]] 催化核心（aa **1–302**，双叶混合 $\alpha/\beta$ 折叠，保守催化三联体 D79/D81/D135 即 DID 基序）+ C 端 **AGS-C** 免疫球蛋白样 $\beta$-折叠自抑制/DNA 结合域（aa **303–433**） |
| **效应蛋白 Cap14 架构** | 全长 **368 aa**；N 端跨膜效应区 **TMD**（aa **1–106**，含 4 段跨膜 $\alpha$-螺旋 TM1–TM4，序列预测为 Saf-2TM 样模块但冷冻电镜实测为 4TM）+ C 端胞质 [[SAVED结构域|SAVED]] 环核苷酸传感域（aa **107–368**，含两个 CARF-like 模体） |
| **第二信使与催化条件** | 产物为 **2′,3′-cGAMP**（前体离子 $m/z = 675.1$，特征碎片 $m/z = 476.0$，SRM 通道 $+675/+476$）；严格依赖 $\text{Mn}^{2+}$（$1\text{ mM}$，$\text{Mg}^{2+}$ 仅稳定预催化态无活性）；体外高效催化窗口为底物 ATP/GTP **$\sim 0.1\text{ mM}$**（$\ge 0.5\text{–}5\text{ mM}$ 完全抑制）；**$K_d$ / $\text{EC}_{50}$：原文未报告**（冷冻电镜孵育浓度 $200\text{ }\mu\text{M}$） |
| **CdnB$\Delta$C 寡聚动力学** | 质量光度法（Refeyn OneMP）表观分子量随 ATP+GTP 升高单调下降：$0\text{ mM} \to \mathbf{784\text{ kDa}}$，$0.1\text{ mM} \to \mathbf{309\text{ kDa}}$（活性态），$0.5\text{ mM} \to \mathbf{231\text{ kDa}}$（失活），$5\text{ mM} \to \mathbf{170\text{ kDa}}$（失活） |
| **Cap14 膜重塑与损伤定量** | Apo 二聚体（C2 对称，62,159 颗粒，$3.40\text{ \AA}$，单层连续脂双层）$\to$ 激活丝状体（C1 不对称，80,133 颗粒，$2.90\text{ \AA}$，8 原体/8 分子 cGAMP，两条独立脂双层）；流式细胞术（Cytek Aurora，300,000 events/样本）示 DiBAC$_4$(3) 荧光右移 $>10^4\text{ AU}$、PI 摄取呈双高峰（$10^4$ 与 $2\times 10^5\text{ AU}$），与阳性对照多黏菌素 B 相当 |
| **EOP 保护倍数与抗性谱** | 在 *E. coli* MG1655（Cap14$^{\text{L130V}}$ 降毒保活背景）测试 BASEL 噬菌体库：对 *Tevenvirinae* 亚科保护最强，抗 **Bas38** 高达 **$\sim 10^4$ 倍**（$\sim 4\text{ }\log_{10}$），抗 **T2** 约 **$\sim 2\times 10^3$ 倍**（$\sim 3.3\text{ }\log_{10}$），T2 子代释放量（MOI = 0.1）下降 **$\sim 6\text{ }\log_{10}$**；对 **T4** 保护为 0（完全逃逸） |
| **反防御 Acb2 截留参数** | T4 Acb2 六聚体 N 端 `MIEDIKGY`（关键残基 **Y8** + F82 形成 $\pi\text{–}\pi$ 堆积），摩尔比 **$>5:1$**（蛋白:cGAMP）即可近乎完全截留 $0.1\text{ mM}$ 2′,3′-cGAMP；$95\text{ }^\circ\text{C}$ 热变性 $10\text{ min}$ 释放完整配体（非酶解海绵）；**$K_d$：原文未报告** |

> [!info] 研究背景与同期背靠背文献定位 `[背景补充]`
> 哺乳动物 cGAS–STING 通路以 **2′,3′-cGAMP**（含非经典 2′-5′ 与经典 3′-5′ 混合磷酸二酯键）为核心第二信使，而大多数早期解析的细菌 CBASS 系统合成的是 3′,3′-cGAMP、3′,2′-cGAMP 或环状三核苷酸。2023 年 Tak 等人（*bioRxiv*）首次报道苏云金芽孢杆菌 CdnB–Cap14 系统能够合成与哺乳动物完全一致的 2′,3′-cGAMP。2026 年该领域迎来三项背靠背顶刊突破：Tak 等（*Cell Host & Microbe* 2026）解析了相同序列 Cap14 的 SAVED 丝状体但未能解析跨膜区密度；Gao 等（*Cell* 2026）解析了序列一致性约 82% 的 3TM-SAVED 效应器（结构 RMSD 仅 $0.879\text{ \AA}$）的膜剪切机制；而本文（Li et al., *Molecular Cell* 2026）不仅独立解析了全长 Cap14 在脂质环境中从 C2 二聚体向双层脂双层劈裂丝状体的完整跨膜重构，更首次补齐了上游 **CdnB 催化核心高分辨晶体结构（$1.27\text{ / }1.43\text{ \AA}$）、AGS-C 自抑制与 ATP/GTP 寡聚门控，以及下游 T4 噬菌体 Acb2 跨异构体分子海绵逃逸** 的完整闭环。

![c4p08_li2026_ga](../attachments/Zotero/liBacterial23cGAMPSignaling2026/c4p08_li2026_ga.png)

![c4p08_li2026_mech1](../attachments/Zotero/liBacterial23cGAMPSignaling2026/c4p08_li2026_mech1.webp)

> [!tip] 原理插图导读（图 1：CdnB–Cap14 通路与 Acb2 博弈全景）
> 本图将全篇四大核心模块整合为三栏因果闭环：**左栏（未感染稳态）**展示高胞内 ATP/GTP 池与 AGS-C 结构域对 CdnB 的双重锁死，以及单层脂双层内静息的 Cap14 C2 同源二聚体；**中栏（噬菌体感染激活）**揭示噬菌体 DNA 与核苷酸耗竭协同触发 2′,3′-cGAMP 合成，进而借由“分子胶水”诱导 Cap14 双链拉链组装与单层膜劈裂（Bilayer 1 + Bilayer 2），最终以流产感染阻断病毒扩增；**右栏（T4 反防御逃逸）**刻画 T4 Acb2 六聚体通过 N 端 Y8 口袋截留游离 2′,3′-cGAMP，在信使传递环节精准截胡防御信号。

## 2. 机制流程总览（Mermaid 信号逻辑图）

```mermaid
flowchart TD
    A["未感染宿主稳态<br/>(ATP ≈ 3 mM, GTP ≈ 0.9 mM)"] --> B["全长 CdnB 双重锁定<br/>(AGS-C 自抑制 + 高底物寡聚解离)"]
    B --> C["Cap14 维持 C2 同源二聚体<br/>(单层连续脂双层, TM3 平躺)"]
    D["噬菌体感染<br/>(如 T2 / Bas38)"] --> E1["信号 1: 噬菌体 DNA 入侵<br/>(结合 AGS-C 正电簇 Cluster 1-3)"]
    D --> E2["信号 2: 胞内 ATP/GTP 耗竭<br/>(降至 ~0.1 mM 催化窗口)"]
    E1 --> F["CdnB 解除自抑制并高阶寡聚<br/>(Mn²⁺ 依赖, DID 催化核心)"]
    E2 --> F
    F --> G["合成第二信使 2′,3′-cGAMP<br/>(m/z = 675.1, 2′-5′/3′-5′ 混合键)"]
    G --> H{"T4 噬菌体 Acb2 是否存在?"}
    H -- "是 (T4 Acb2, N端 MIEDIKGY 含 Y8)" --> I["六聚体分子海绵截留 2′,3′-cGAMP<br/>(摩尔比 >5:1, 非酶解封存)"]
    I --> J["阻断 Cap14 激活 → 噬菌体逃逸"]
    H -- "否 (或 T2 Acb2 缺失 Y8)" --> K["2′,3′-cGAMP 充当分子胶水<br/>(结合相邻 SAVED 原体界面)"]
    K --> L["SAVED 变构重排组装开放式双链丝<br/>(C2 二聚体 → C1 拉链丝状体)"]
    L --> M["空间位阻重构跨膜区 TM1-TM4<br/>(TM3 深插成膜层 1, TM2/4 重排成膜层 2)"]
    M --> N["脂双层物理劈裂 + 膜去极化 + PI 渗入<br/>(流产感染 Abi: 宿主死亡, 阻断病毒传播)"]
```

## 3. 逐层机制深度拆解与原图 Panel 精读

### 3.1 CdnB–Cap14 介导广谱流产感染并合成 2′,3′-cGAMP（Figure 1 精读）

> [!tip] 机制直觉类比：精密“焦土防御”与低毒工程化探针
> 将细菌群落视作一座防御严密的城池，[[流产感染|Abortive infection (Abi)]] 犹如城防哨兵在敌军突破单座哨塔时拉响的“自毁拉环”——牺牲单个被感染细胞，令噬菌体在完成装配前同归于尽，从而保全整个菌群。然而野生型 CdnB–Cap14 在异源大肠杆菌中存在极高的本底泄漏毒性（犹如过于敏感的拉环），研究者筛选出位于变构环区的 **Cap14$^{\text{L130V}}$** 突变体，相当于给拉环增加了一道恰到好处的阻尼弹簧：既消除静息误触发，又完整保留了遇袭时的 $10^4$ 倍强力引爆能力。

![c4p08_li2026_fig1](../attachments/Zotero/liBacterial23cGAMPSignaling2026/c4p08_li2026_fig1.png)

**Figure 1 逐 Panel 深度拆解**：
- **Panel A（操纵子架构）**：苏云金芽孢杆菌 407（*B. thuringiensis* 407）的 I 型 CBASS 操纵子编码两个紧密连锁的蛋白——效应蛋白 **Cap14**（1–368 aa）与核苷酸环化酶 **CdnB**（1–433 aa，含保守的 **DID** 催化基序）。
- **Panel B（BASEL 噬菌体库抗性谱热图）**：在 *E. coli* MG1655 中共表达 CdnB–Cap14$^{\text{L130V}}$，覆盖 *Drexlerviridae*、*Dhillonvirus*、*Queuovirinae*、*Demerecviridae*、*Tevenvirinae*、*Vequintavirinae*、*Ounaviridae* 与 *Studiervirinae* 等多科噬菌体。系统呈现广谱防御，对 *Tevenvirinae* 亚科尤为强劲：抗 **Bas38** 的 EOP 保护倍数达 **$\sim 10^4$ 倍**（$\sim 4\text{ }\log_{10}$），抗 **Bas26、Bas39、T2、Bas47** 达 $10^{2.5}\text{–}10^3$ 倍；唯独同属 *Tevenvirinae* 的 **T4 噬菌体** 表现为完全逃逸（保护倍数为 0），直接引出后文对 T4 抗防御因子的追踪。
- **Panel C（子代噬菌体释放动力学）**：以 $\text{MOI} = 0.1$ 感染 T2 噬菌体，空载体（EV）上清滴度在 4–5 h 内由 $\sim 5.2$ 升至 $\sim 7.3\text{ }\log_{10}(\text{PFU/mL})$；而 CdnB–Cap14 组滴度在 1 h 即骤降至 $\sim 2.4$，2–5 h 维持在 $\sim 1.0\text{–}1.4\text{ }\log_{10}(\text{PFU/mL})$，子代病毒释放被抑制约 **6 个数量级**。结合液培感染曲线（Figure S1A：$\text{MOI} = 0.1$ 有效保护，但 $\text{MOI} = 1, 10$ 时菌群崩溃）与 CFU 恢复实验（Figure S1B：高 MOI 下细胞无法恢复生长），铁证该通路通过触发不可逆细胞死亡执行经典 **Abi**。
- **Panel D（遗传必需性验证）**：抗 T2 噬菌体空斑实验显示，WT CdnB–Cap14 将噬菌体滴度由 EV 组的 $\sim 10.3$ 降至 $\sim 7.0\text{ }\log_{10}(\text{PFU/mL})$（下降 $\sim 3.3\text{ }\log_{10}$）；单独缺失 CdnB、单独缺失 Cap14 或突变催化基序（$\text{DID} \to \text{AIA}$）均使滴度完全反弹至 $\sim 10.4\text{–}10.5\text{ }\log_{10}(\text{PFU/mL})$，证明催化合成第二信使与下游效应器缺一不可。
- **Panel E–G（体外 DNA 激活与 LC-MS/MS 化学鉴定）**：薄层色谱（TLC，Panel E）证明纯化的全长 CdnB 仅在 **ATP + GTP + T2 噬菌体基因组 DNA + $\text{Mn}^{2+}$** 同时存在时才催化生成与 2′,3′-cGAMP 标准品共迁移的产物，而 $\text{CdnB}^{\text{AIA}}$ 无产物。补充核酸谱实验（Figure S1C）表明质粒 DNA、合成 ssDNA 与 dsDNA 均可激活 CdnB，但 *E. coli* 基因组 DNA、ssRNA 与 dsRNA 几乎无激活作用；且反应严格依赖 $\text{Mn}^{2+}$（Figure S1D）。串联质谱镜像比对（Panel G）确认产物前体离子 $m/z = 675.1$，且 2′,3′-cGAMP 特异诊断碎片 **$m/z = 476.0$** 以及 524.1、330.1、312.1、152.1、136.1 与标准品完全重合，证实反应为 $\text{ATP} + \text{GTP} \xrightarrow{\text{CdnB, Mn}^{2+}} \text{2′,3′-cGAMP} + 2\text{ PP}_i$（Panel F）。

### 3.2 CdnB 催化核心结构与双重门控激活机制（Figure 2 精读）

> [!tip] 机制直觉类比：带物理安全盖与“高压断路器”的双保险扳机
> 哺乳动物 cGAS 在静息时催化口袋处于坍塌失活态，需要 dsDNA 结合“掰正”活性中心；而细菌 CdnB 的催化核心（CD-NTase）出厂时即处于时刻准备击发的**预激活构象**。为防止误伤宿主，进化为它装上了两道串联保险（AND 逻辑门）：第一道是 **C 端 AGS-C 安全盖**，平时像机械卡榫一样锁住催化核心，只有噬菌体 DNA 结合其正电表面才掀开安全盖；第二道是 **ATP/GTP 浓度断路器**——健康细菌胞内极高的 ATP（$\sim 3\text{ mM}$）和 GTP（$\sim 0.9\text{ mM}$）会迫使 CdnB 解离为低聚无活性态，唯有噬菌体疯狂复制导致核苷酸池暴跌至 $\sim 0.1\text{ mM}$ 时，CdnB 才能维持活性寡聚态并瞬间倾泻 2′,3′-cGAMP。

![c4p08_li2026_fig2](../attachments/Zotero/liBacterial23cGAMPSignaling2026/c4p08_li2026_fig2.png)

![c4p08_li2026_mech2](../attachments/Zotero/liBacterial23cGAMPSignaling2026/c4p08_li2026_mech2.webp)

> [!tip] 原理插图导读（图 2：CdnB 双重门控激活机制）
> 本图从结构、生化与单分子质量光度三个维度拆解 CdnB 激活逻辑：**左栏（A）**精细标注单活性口袋内 GTP（Q62/Y139/H153/C123/N122/R125）与 ATP（Y253/K189/S64/G203）的碱基与三磷酸识别网络，及与人源活性 cGAS（PDB: `4K9B`）高度重合的催化三联体 D79/D81/D135；**中栏（B）**汇总 AGS-C 表面三组正电荷残基簇（Cluster 1–3）的突变表型分化；**右栏（C）**以 Figure 2F 实测质量光度数据（784 $\to$ 309 $\to$ 231 $\to$ 170 kDa）定量揭示高底物诱发寡聚解离的“代谢哨兵”AND 门控模型。

**Figure 2 逐 Panel 深度拆解**：
- **Panel A（CdnB$\Delta$C–ATP–GTP 高分辨晶体结构与底物识别）**：全长 CdnB 难以结晶，作者截除 C 端 AGS-C 后获得了 CD-NTase 域（aa 1–302，即 CdnB$\Delta$C）的 Apo 晶体结构（PDB: `24XF`，**$1.27\text{ \AA}$**）及以非催化离子 $\text{Mg}^{2+}$ 替代 $\text{Mn}^{2+}$ 捕获的 ATP/GTP 预催化复合物结构（PDB: `24YD`，Table 1 实测分辨率 **$1.429\text{ \AA}$**，正文写 $1.43\text{ \AA}$，图注中 $1.36\text{ \AA}$ 系原文排版笔误）。Apo 与底物结合态整体构象几乎无变化（$\text{C}\alpha\text{ RMSD} = 0.292\text{ \AA}$）。活性口袋内，**ATP 腺嘌呤**与 **Y253** 形成氢键，其三磷酸由 **K189** 及 **S64、G203** 骨架配位；**GTP 鸟嘌呤**与 **Q62、Y139** 形成特异氢键并与 **H153** 产生部分 $\pi$-堆积，核糖由 **C123** 稳定，三磷酸由 **N122**（侧链及骨架）与 **R125** 配位。两个二价金属离子桥接三磷酸与保守催化酸性三联体 **D79、D81、D135**。在 $\text{Mg}^{2+}$ 预催化态中，$\text{Mg}^{2+}$ 距 GTP 的 2′-OH/3′-OH 分别为 $2.5/2.4\text{ \AA}$，而 2′-OH/3′-OH 距 ATP $\alpha$-磷酸分别为 $3.9/3.8\text{ \AA}$，未显露亲核进攻偏好，提示 $\text{Mn}^{2+}$ 才是重塑过渡态几何、精准引导 2′-OH 进攻 ATP $\alpha$-磷酸的关键辅因子。
- **Panel B（与人源 cGAS 活性/非活性态叠合）**：CdnB$\Delta$C 的催化三联体（D79/D81/D135）与 dsDNA 激活态人源 cGAS（PDB: `4K9B`，E211/D213/D307）精准重叠，而显著偏离静息态 Apo cGAS（PDB: `4K8V`），直接证明游离的 CD-NTase 域天生锁定在**持续激活构象**。
- **Panel C–D（AGS-C 自抑制的体外与体内实证）**：在无 DNA 条件下，全长 CdnB 在 $0.1\text{–}10\text{ }\mu\text{M}$ 梯度均无产物，而 CdnB$\Delta$C 在 $10\text{ }\mu\text{M}$ 即强烈合成 2′,3′-cGAMP（Panel C）。相应地，体内诱导共表达 CdnB$\Delta$C–Cap14 使大肠杆菌活菌数由 $\sim 9.2$ 骤降至 **$\sim 4.6\text{ }\log_{10}(\text{CFU/mL})$**，而催化失活突变体 $\text{CdnB}^{\Delta\text{C-AIA}}\text{–Cap14}$ 完全无毒性（Panel D）。AlphaFold3 预测 AGS-C（aa 303–433）为富含 $\beta$-折叠的免疫球蛋白样结构域，与 Pycsar 系统 AGS-C 高度相似；EMSA 证实仅全长 CdnB 结合 54-bp dsDNA 而 CdnB$\Delta$C 不结合（Figure S1K）。AGS-C 表面三组正电簇突变显示：**Cluster 1（K307/R311/K314）**削弱抗噬菌体活性（偏向 DNA 感知），而 **Cluster 2（K353/K355/K358/K360）**与 **Cluster 3（K405/R407/K409）**反而诱发本底细胞毒性（提示破坏了 AGS-C 对催化核心的自抑制界面）。
- **Panel E–F（高浓度 ATP/GTP 抑制与质量光度寡聚解离）**：令人意外的是，无论是 DNA 激活的全长 CdnB 还是持续活性的 CdnB$\Delta$C，均仅在 **$0.1\text{ mM}$** 底物浓度下高效催化，而在 **$0.5\text{ mM}$ 与 $5\text{ mM}$** 下完全失活（Panel E），且单独升高 ATP 或 GTP 同样抑制活性（Figure S2A）。单分子质量光度法（Refeyn OneMP，Panel F）显示，随着 ATP+GTP 从 $0 \to 0.1 \to 0.5 \to 5\text{ mM}$ 升高，CdnB$\Delta$C 的表观分子量由 **$784\text{ kDa} \to 309\text{ kDa} \to 231\text{ kDa} \to 170\text{ kDa}$** 逐级解离。鉴于大肠杆菌生理浓度（ATP $\sim 3\text{ mM}$、GTP $\sim 0.9\text{ mM}$）远超 $0.1\text{ mM}$ 阈值，这一特征与 [[Gabija防御系统|Gabija]]、[[Septu防御系统|Septu]] 的核苷酸耗竭感知异曲同工；不过作者在 Limitations 中严谨指出，该体外高底物抑制在真实噬菌体感染体内的生理贡献仍需进一步活体定量确证。

### 3.3 2′,3′-cGAMP 驱动 Cap14 双链拉链丝状体组装与脂双层劈裂（Figure 3 精读）

> [!tip] 机制直觉类比：从“平铺贴片”到“双轨拉链劈木楔”
> 传统 CBASS 膜破坏效应器（如磷脂酶 CapV）好比向细胞膜倾倒化学腐蚀剂，通过水解磷脂分子凿穿膜壁；而 **Cap14 则是一台纯粹的纳米级机械“劈木楔”**。静息时，Cap14 成对以 C2 二聚体平稳漂浮于单层脂双层中，其 TM3 螺旋像折叠收拢的金属翼片平卧在膜表面。一旦 2′,3′-cGAMP 像高强度“分子胶水”将胞质侧 SAVED 结构域头尾粘接成刚性双链拉链，巨大的空间位阻迫使原本平卧的 TM3 螺旋垂直翻转、成排深插进脂双层形成独立的**脂双层 1**，同时 TM2/TM4 重排构成平行的**脂双层 2**，生生将一张连续的细菌内膜沿中间亲水断层一劈为二，瞬间摧毁跨膜电位与物理屏障。

![c4p08_li2026_fig3](../attachments/Zotero/liBacterial23cGAMPSignaling2026/c4p08_li2026_fig3.webp)

![c4p08_li2026_mech3](../attachments/Zotero/liBacterial23cGAMPSignaling2026/c4p08_li2026_mech3.webp)

> [!tip] 原理插图导读（图 3：2′,3′-cGAMP 分子胶水与 SAVED 域相变）
> 本图聚焦胞质侧 SAVED 域的原子级识别与构象传递：**左栏（A）**拆解 2′,3′-cGAMP 在单链相邻原体（$n$ 与 $n+1$）界面处的非对称夹持网络（顺式 I187/R211/Y345/Y350/D262/Y116 + 反式 T335′），并附 Figure 4B 丙氨酸扫描定量柱图；**中栏（B）**精炼对比激活态的两大 CARF-like 变构重排（外侧 $\beta$-发夹刚体位移 + N282 侧链 $180^\circ$ 翻转；连接环重折叠为短 $\alpha$-螺旋建立 D262–H309′ 盐桥），并从结构上阐明 **L130V**（位移 $5.5\text{ \AA}$）降毒保活的分子根源；**右栏（C）**直观展示从 C2 孤立二聚体向 C1 开放式双链丝状体的对称性破缺与位阻传导。

![c4p08_li2026_mech4](../attachments/Zotero/liBacterial23cGAMPSignaling2026/c4p08_li2026_mech4.webp)

> [!tip] 原理插图导读（图 4：Cap14 跨膜螺旋重构、脂双层劈裂与流式定量）
> 本图深入膜内侧揭示“膜劈裂”的物理本质：**左栏（A）**对比静息单脂双层（全疏水外表面、TM3 平卧）与激活双脂双层（TM3/TM3′ 深插形成 Bilayer 1、TM2/TM4 平行重排形成 Bilayer 2，两者间暴露亲水表面产生脂质密度不连续断层）；**中栏（B）**完整列出跨膜丝状体界面突变体（F1–F4，其中 F3/F4 经 Cryo-EM 证实退化为无序单链）与亲疏水表面突变体（R1–R4，其中 R2 完全失活）的遗传消融谱；**右栏（C）**重现 300,000 细胞流式直方图（DiBAC$_4$(3) 与 PI）及荧光显微斑点聚集表型。

**Figure 3 逐 Panel 深度拆解**：
- **Panel A（活细胞荧光显微定位）**：采用全功能 C 端 mNeonGreen 融合蛋白（Cap14$^{\text{L130V}}$-mNG），协同 FM 4-64（膜，红）与 DAPI（DNA，蓝）染色（比例尺 $2\text{ }\mu\text{m}$）。单表达 Cap14、共表达全长 CdnB 或共表达催化失活 $\text{CdnB}^{\Delta\text{C-AIA}}$ 时，绿色荧光均沿细菌外周膜呈均匀弥散环状；唯有共表达持续活性 **$\text{CdnB}^{\Delta\text{C}}$** 时，Cap14 发生剧烈的空间重排，在细胞膜上聚集成离散、明亮的**斑点状高阶簇（Puncta）**，与体外丝状体组装遥相呼应。
- **Panel B（膜去极化与膜破裂流式细胞术定量）**：Cytek Aurora 全光谱流式仪每样本采集 300,000 个细胞。在电压敏感染料 **DiBAC$_4$(3)** 检测中（左），EV 与 $\text{CdnB}^{\Delta\text{C-AIA}}\text{–Cap14}$ 呈低荧光单峰（$\sim 10^3\text{ AU}$），而 $\text{CdnB}^{\Delta\text{C}}\text{–Cap14}$ 荧光显著右移至 $>10^4\text{ AU}$，与阳性对照膜破坏抗生素 **多黏菌素 B（Polymyxin B）** 高度一致；在膜不透性染料 **碘化丙啶（PI）** 检测中（右），$\text{CdnB}^{\Delta\text{C}}\text{–Cap14}$ 呈现强烈的双高峰（$\sim 10^4$ 与 $\sim 2\times 10^5\text{ AU}$），确证 Cap14 激活不仅破坏跨膜电位，更造成大分子可自由穿透的物理膜完整性丧失。
- **Panel C–D（Apo Cap14 同源二聚体冷冻电镜结构）**：在 HEK293S $\text{GnTI}^-$ 细胞中以 BacMam 系统表达野生型 Strep-tagged Cap14，GDN 胶束/脂质纳米盘体系下获得 $3.40\text{ \AA}$ C2 对称冷冻电镜结构（PDB: `46EC`，`EMD-83716`）。每个原体由 N 端 **4 段跨膜螺旋 TMD（TM1–TM4，aa 1–106）** 与胞质 **SAVED 域（aa 107–368）** 构成（DALI 比对示其 SAVED 域与 TIR-SAVED 和 HNH-SAVED 的 RMSD 分别为 $3.9\text{ \AA}$ 和 $3.5\text{ \AA}$）。二聚体胞质界面主要由反向电荷盐桥（R120、E122、E132 $\leftrightarrow$ E176′、K136′、R138′）维持，E122A/E132A 突变显著削弱抗噬菌体防御（Figure S4C）。在跨膜区，TM1、TM2、TM4 紧密垂直堆积于单一连续脂双层内，表面几乎全为疏水残基，而 **TM3 位于外周且近乎平行于膜平面平卧**。
- **Panel E（2′,3′-cGAMP 激活态 Cap14 双层拉链丝状体冷冻电镜结构）**：与 $200\text{ }\mu\text{M}$ 2′,3′-cGAMP 冰上孵育 30 min 后，解析出 **$2.90\text{ \AA}$**（Methods 精确报告 $2.87\text{ \AA}$，Table 2 报告 $2.90\text{ \AA}$）C1 不对称冷冻电镜结构（PDB: `46CV`，`EMD-83694`，建模含 8 个原体共 2,575 个残基及 8 分子 2′,3′-cGAMP）。配体结合驱动 Cap14 从孤立二聚体跃迁为开放式、双链头尾相接的丝状体：SAVED 聚合产生的空间位阻彻底瓦解原始 TM2/TM4 对称二聚界面，促使 TM2 与 TM4 重排为平行排布（**脂双层 2**），更震撼的是原本分离平卧的 **TM3 与 TM3′ 螺旋汇聚并垂直深插入脂双层**，形成一条全新的膜内丝状体（**脂双层 1**）。电镜密度图直接观测到原本连续的单层膜被劈裂为**两条清晰分离的脂双层**，且两层之间存在明显的密度不连续断层。表面静电与亲疏水分析（Figure S7C–D）揭示：在脂双层 1 中 TM3 亲水残基朝向溶剂、疏水残基嵌入脂核；在脂双层 2 中 TM2 亲水面外翻、TM4 疏水面嵌核。遗传消融实验彻底验证了“**有序双链组装 + 亲疏水表面排布**”的双重要求：跨膜组装界面突变体 **F1**（I38S/L42S/I45S/F49S）、**F2**（L87S/I91S/V94S/I98S）、**F3**（F93S/L96S/F100S）与 **F4**（F37S/F40S/L44S）均完全丧失防御与毒性，冷冻电镜直接证实 F3/F4 仅能拼装出松散无序的单链丝而无法形成双链拉链（Figure S7A–B）；表面极性突变体 **R1–R4** 均不同程度削弱防御，其中 **R2**（L52S/I56S/V60S/I63S）完全丧失膜去极化与 PI 透膜能力（作者亦严谨注明 R2 仅经细胞实验表征，尚不能排除其对插膜或蛋白稳定性的间接影响）。

### 3.4 2′,3′-cGAMP 精准识别与噬菌体 T4 Acb2 分子海绵反防御（Figure 4 精读）

> [!tip] 机制直觉类比：单点残基决定的“分子海绵”与“漏网之鱼”
> 在噬菌体与细菌的军备竞赛中，面对细菌换用含异构 2′-5′ 键的 2′,3′-cGAMP 来躲避常规降解酶（Acb1），T4 噬菌体部署了名为 **Acb2** 的“纳米分子海绵”：其六聚体在每个结合槽口处利用回折的 N 端臂伸出芳香族残基 **Y8**，与内部的 **F82** 组成上下夹击的“三明治”芳香环钳，像海绵吸水一样将胞质中游离的 2′,3′-cGAMP 悉数锁死（而不破坏其化学结构）。令人拍案叫绝的是，近亲 T2 噬菌体虽也编码 Acb2，但仅因 N 端缩短且第 8 位由酪氨酸（Y）变成了带负电的天冬氨酸（D），失去了回折“钳盖”，导致 2′,3′-cGAMP 自由逃逸，最终在 CdnB–Cap14 面前全军覆没。

![c4p08_li2026_fig4](../attachments/Zotero/liBacterial23cGAMPSignaling2026/c4p08_li2026_fig4.png)

![c4p08_li2026_mech5](../attachments/Zotero/liBacterial23cGAMPSignaling2026/c4p08_li2026_mech5.webp)

> [!tip] 原理插图导读（图 5：T4 vs. T2 Acb2 分子海绵分歧与 Acb1–Acb5 抗防御图谱）
> 本图剖析噬菌体反防御的结构精确性与生态多样性：**左栏（A）**将 T4 与 T2 Acb2 的 1–30 aa 序列比对与六聚体结合口袋并置，直观凸显第 8 位 **Y8 vs. D** 及 N 端回折构象的生死差异，并汇总 Figure 4D 点板挽救与 Figure S7H 超滤热变性 TLC 验证结果；**右栏（B）**系统梳理目前已知五大抗 CBASS 家族（Acb1/Acb5 磷酸二酯酶、Acb2/Acb4 分子海绵、Acb3 合成酶遮蔽剂）的差异化靶点与演化博弈逻辑。

**Figure 4 逐 Panel 深度拆解**：
- **Panel A（Cap14 2′,3′-cGAMP 跨原体结合口袋）**：2′,3′-cGAMP 镶嵌于同一链内两个相邻 SAVED 原体的界面口袋中：鸟嘌呤（GMP）与 **I187** 发生疏水堆积并与 **R211** 形成氢键；腺嘌呤（AMP）与 **Y345** 堆积并与 **D262、Y350** 形成氢键；3′-5′ 磷酸二酯键由 **I318–S322** 与 **T255–I258** 环区配位；而区分哺乳动物型信使的关键 **2′-5′ 磷酸二酯键**，则由顺式原体的 **Y116** 与相邻反式原体的 **T335′** 协同氢键锁定，构成“分子胶水”的核心化学锚点。
- **Panel B（配体识别残基丙氨酸扫描）**：抗 T2 噬菌体空斑实验定量显示（单位 $\log_{10}(\text{PFU/mL})$）：EV 组 $\sim 10.2$，WT CdnB–Cap14 组 $\sim 7.0$；**Y116A** 与 **Y350A** 损伤最为剧烈（滴度反弹至 $\sim 9.0$，防御损失约 $100$ 倍），**R211A**、**T335A**（$\sim 8.0$）及丝状体界面关键残基 **R330A**（$\sim 7.8$）亦显著受损，而 **D262A** 保持接近野生型的保护水平（$\sim 7.0$），提示 Y116 对 2′-5′ 键的顺式识别与 Y350 对腺嘌呤的氢键锁定在功能上权重最高。
- **Panel C（T4 vs. T2 Acb2 序列与结构比对）**：基因组比对排除 Acb1（T2 与 T4 仅差 1 个 N 端残基，Figure S7E）后，聚焦于 Acb2。T4 Acb2 的 N 端序列为 `MIEDIKGY`，而 T2 Acb2 为 `..MKILRD`。将已报道的 T4 Acb2–3′,3′-cGAMP 六聚体晶体结构（PDB: `7UQ2`）与 AlphaFold3 预测的 T2 Acb2 六聚体叠加发现：T4 Acb2 的 N 端回折贴靠相邻原体，使 **Y8** 与 **F82** 共同与 cGAMP 嘌呤环形成强 $\pi\text{–}\pi$ 堆积；而 T2 Acb2 既无 N 端回折构象，又缺乏 Y8（对应为 Asp），彻底丧失结合口袋封闭能力。
- **Panel D（体内细胞存活点板挽救实验）**：在 $10^0\text{–}10^7$ 梯度稀释点板中，诱导表达 $\text{CdnB}^{\Delta\text{C}}\text{–Cap14}$ 造成约 5–6 个数量级的致死毒性；共表达 **T4-Acb2** 几乎完全挽救菌株存活，且在敏感株中过表达 T4-Acb2 同样使 T2 噬菌体逃逸 CdnB–Cap14 防御（Figure S7F）；而单点突变 **$\text{T4-Acb2}^{\text{Y8D}}$** 完全复刻 **T2-Acb2** 的失活表型，丧失任何挽救能力。进一步通过 3 kDa 超滤截留与 TLC 分析（Figure S7H）证明：当 T4-Acb2:2′,3′-cGAMP 摩尔比 **$>5:1$** 时，滤液中游离 2′,3′-cGAMP 几乎完全消失且无任何降解条带；经 $95\text{ }^\circ\text{C}$ 加热 10 min 变性蛋白后，完整 2′,3′-cGAMP 被重新释放，铁证 T4 Acb2 为非酶解的**化学计量分子海绵**。
- **Panel E（完整分子机制模型）**：汇总未感染稳态、噬菌体感染双信号激活、2′,3′-cGAMP 驱动 Cap14 膜劈裂 Abi 以及 T4 Acb2 分子海绵截留四大环节的完整时空图谱。

## 4. 跨界演化对比、系统优势与工程化前景

![c4p08_li2026_mech6](../attachments/Zotero/liBacterial23cGAMPSignaling2026/c4p08_li2026_mech6.webp)

> [!tip] 原理插图导读（图 6：跨界演化对比与 CdnB$\Delta$C 工程转化前景）
> 本图将 CdnB–Cap14 置于原核—真核免疫演化的宏大坐标系中：**上半部分对比表**横向剖析 Bt CdnB–Cap14、哺乳动物 cGAS–STING 及经典 CBASS 磷脂酶（CapV）、核酸酶（Cap5/NucC）、NADase（TIR-SAVED/STING）在感知机制、第二信使、跨膜/效应架构与细胞结局上的核心差异；**下半部分双卡片**提炼从原核“机械膜劈裂自杀”向真核“无损膜转录级联”的演化跃迁，并前瞻紧凑型持续活性酶 **CdnB$\Delta$C（302 aa）** 在肿瘤 STING 免疫治疗与合成生物学可编程自杀开关中的转化价值。

| 对比维度 | Bt CdnB–Cap14（本研究） | 哺乳动物 cGAS–STING `[背景补充]` | 经典 CBASS 磷脂酶（如 CapV） `[背景补充]` | 经典 CBASS 核酸酶/NADase（Cap5 / TIR-SAVED） `[背景补充]` |
| :--- | :--- | :--- | :--- | :--- |
| **上游传感器与调控** | CdnB（433 aa）：AGS-C 自抑制 + DNA 感知 + 低 ATP/GTP 寡聚门控；$\text{Mn}^{2+}$ 依赖 | cGAS（522 aa）：无 AGS-C，dsDNA 诱导活性口袋重排 + 液-液相分离；$\text{Mg}^{2+}/\text{Mn}^{2+}$ | DncV 等 CD-NTase；依赖感染触发或泛素样修饰/cabRNA | CdnG / 多种 CD-NTase |
| **第二信使** | **2′,3′-cGAMP** | **2′,3′-cGAMP** | 3′,3′-cGAMP 等环状二核苷酸 | 3′,2′-cGAMP、3′,3′,3′-cAAA 等 |
| **效应器膜拓扑** | Cap14：N 端 **4TM**（1–106）+ C 端 **SAVED**（107–368） | STING：N 端 **4TM**（ER/高尔基体）+ C 端 **CBD** + CTT | 可溶性 Patatin 样磷脂酶，招募至内膜 | 可溶性 HNH 核酸酶 / TIR NADase + SAVED 传感域 |
| **激活后寡聚与杀伤机制** | 二聚体 $\to$ 双链拉链丝状体；**TM3 深插物理劈裂单层膜为双脂双层**（机械失稳） | 二聚体 $\to$ 并排高阶寡聚体；**不破坏膜**，借 CTT 招募 TBK1 $\to$ IRF3 转录 | 丝状组装激活酶活，**化学水解内膜磷脂** | 四聚/六聚或螺旋丝状体激活，**降解 DNA 或耗竭 $\text{NAD}^+$** |
| **生理结局** | 膜去极化 + 破裂 $\to$ **流产感染（Abi）** | I 型干扰素抗病毒与肿瘤免疫监视 | 内膜裂解 $\to$ **流产感染（Abi）** | 基因组崩解/代谢停摆 $\to$ **Abi** |

> [!warning] 本研究局限性与待解科学问题（作者显式披露与批判性审视）
> 1. **全长自抑制态与 DNA 激活态结构缺失**：本文仅解析了截短体 CdnB$\Delta$C（1–302 aa）的晶体结构，AGS-C 域系 AlphaFold3 预测；全长 CdnB 如何被 AGS-C 在原子层面物理锁死，以及噬菌体 DNA 在活细胞内如何精准解除该抑制（尤其为何不响应宿主 *E. coli* 基因组 DNA 却响应质粒与合成短 DNA），尚待全长复合物冷冻电镜解析。
> 2. **核苷酸耗竭门控的体内生理相关性待证实**：高浓度 ATP/GTP（$\ge 0.5\text{ mM}$）诱导 CdnB$\Delta$C 解离失活的发现极具启发性，但目前仅限于体外 TLC 与质量光度实验；噬菌体感染早期胞内局域 ATP/GTP 是否确实跌落至 $\sim 0.1\text{ mM}$ 窗口，需活细胞实时代谢探针验证。
> 3. **工程探针 L130V 与 R2 突变体的背景边界**：所有体内功能与流式/荧光显微实验均采用 Cap14$^{\text{L130V}}$ 降毒背景（体外电镜为 WT）；此外表面极性突变体 R2 未进行体外纯化与电镜表征，尚不能完全排除其因折叠/插膜缺陷导致失活的可能。
> 4. **定量结合动力学空白**：原文未测定 2′,3′-cGAMP 与 Cap14 SAVED 域、以及 2′,3′-cGAMP 与 T4 Acb2 之间的平衡解离常数 $K_d$ 或半数有效激活浓度 $\text{EC}_{50}$，未来借由 ITC/SPR 测定两者亲和力差值将能定量刻画“海绵截胡”的化学计量阈值。

## 5. 高阶科研自测题（检验深度掌握）

> [!question] 题目 1（结构与酶学机制）
> 为什么研究者在解析 CdnB$\Delta$C 与 ATP、GTP 的高分辨复合物晶体结构（PDB: `24YD`）时，刻意选用 $\text{Mg}^{2+}$ 替代生理催化必需离子 $\text{Mn}^{2+}$？结合结构距离数据说明该复合物为何被界定为“预催化态”而非“催化胜任态”？

> [!success]- 点击展开参考解析
> 1. **结晶学与反应阻滞策略**：在 $\text{Mn}^{2+}$ 存在下 CdnB$\Delta$C 具有极强的持续环化活性，会迅速将 ATP 与 GTP 转化为 2′,3′-cGAMP 并释放焦磷酸，导致无法获得高分辨底物共晶衍射；而 $\text{Mg}^{2+}$ 无法支持 CdnB 产生可检测的环化催化活性，却能保留双金属离子配位框架，从而将酶稳定捕获在结合双底物的**预催化态（$1.43\text{ \AA}$）**。
> 2. **几何距离判据**：在 $\text{Mg}^{2+}$ 复合物中，$\text{Mg}^{2+}$ 距受体 GTP 的 2′-OH 与 3′-OH 分别为 $2.5\text{ \AA}$ 和 $2.4\text{ \AA}$，且 2′-OH 与 3′-OH 距供体 ATP $\alpha$-磷酸的距离分别为 $3.9\text{ \AA}$ 和 $3.8\text{ \AA}$，两者几乎完全等距，未表现出对 2′-OH 亲核进攻的几何选择性。因此作者推断，只有换为 $\text{Mn}^{2+}$ 才能精细重塑活性中心配位几何，优先去质子化并定位 GTP 的 2′-OH 对 ATP $\alpha$-磷酸发起亲核进攻，最终专一生成含 2′-5′ 键的 2′,3′-cGAMP。

> [!question] 题目 2（跨膜重塑与结构—功能因果论证）
> 如何通过结构和突变实验严格证明 Cap14 杀伤宿主依赖的是“有序双链拉链组装引发的脂双层物理劈裂”，而非单体的简单插膜打孔或单链聚合？又如何解释工程突变体 Cap14$^{\text{L130V}}$ 既能消除本底自毒又不影响抗噬菌体活性？

> [!success]- 点击展开参考解析
> 1. **双链拉链与亲疏水重排的双重证据链**：
>    - **冷冻电镜直接成像**：Apo Cap14 为单一连续脂双层中的 C2 二聚体（TM3 平卧外周）；结合 2′,3′-cGAMP 后转为 C1 双链头尾拉链丝状体，TM3/TM3′ 垂直深插形成独立**脂双层 1**，TM2/TM4 平行重排形成**脂双层 2**，两层间可见明显脂质密度不连续断层。
>    - **正交突变体消融 + 反向电镜验证**：破坏跨膜丝状体界面的 **F1–F4** 突变体（如 F3: F93S/L96S/F100S；F4: F37S/F40S/L44S）虽不影响蛋白表达，却彻底丧失抗噬菌体防御、膜去极化（DiBAC$_4$(3)）与 PI 透膜能力；关键在于对纯化的 F3/F4 突变体做冷冻电镜发现其**仍能形成松散无序的单链丝状体，唯独无法组装有序双链拉链**，从而一举排除了单链聚合即可杀伤的假说。配合亲疏水表面突变体（R1–R4，尤其 R2）削弱/丧失功能，完整证明了“有序双链组装 + 亲疏水不对称重排”缺一不可。
> 2. **Cap14$^{\text{L130V}}$ 的变构能垒微调机制**：L130 位于 SAVED 域 N 端环区，**不直接参与 2′,3′-cGAMP 结合**；但在从静息二聚体向激活丝状体跃迁时，L130 所在环区发生高达 **$\sim 5.5\text{ \AA}$** 的大幅位移。将亮氨酸替换为体积略小的缬氨酸（L130V）微调了该构象转变的能量阈值，有效压低了无配体时的本底自发聚合毒性，同时在噬菌体感染产生高浓度 2′,3′-cGAMP 时仍能顺利跨越能垒完成丝状体组装与膜劈裂。

> [!question] 题目 3（进化博弈与实验逻辑设计）
> T2 与 T4 噬菌体同属 *Tevenvirinae* 亚科且均编码 Acb1 和 Acb2，作者通过哪四步层层递进的实验逻辑最终坐实“T4 凭借 Acb2 的分子海绵机制而非酶解机制逃逸 CdnB–Cap14”？如果要在哺乳动物肿瘤免疫治疗中利用本文发现的 CdnB$\Delta$C，你会设计怎样的可控工程化方案？

> [!success]- 点击展开参考解析
> 1. **四步严密归因逻辑**：
>    - **第一步（排除 Acb1、锁定 Acb2 分歧）**：序列比对发现 T2 与 T4 的 Acb1 仅差 1 个 N 端残基，难以解释截然相反的逃逸表型；而 Acb2 的 N 端显著分化（T4 为 `MIEDIKGY` 含关键 **Y8**，T2 为 `..MKILRD` 缺失 Y8 且对应 Asp）。
>    - **第二步（体内功能充分性与必要性验证）**：共表达 T4-Acb2 可完全挽救 $\text{CdnB}^{\Delta\text{C}}\text{–Cap14}$ 诱导的细菌死亡，并令敏感的 T2 噬菌体逃逸防御；而单点突变 **$\text{T4-Acb2}^{\text{Y8D}}$** 完全丧失挽救能力，精准复刻 T2-Acb2 表型。
>    - **第三步（结构解释）**：对比 T4 Acb2（PDB: `7UQ2`）与 AF3 预测的 T2 Acb2 证实，T4 N 端回折贴靠相邻原体，使 Y8 与 F82 形成夹持 cGAMP 嘌呤环的 $\pi\text{–}\pi$ 堆积口袋，而 T2 缺失该回折结构与 Y8。
>    - **第四步（区分“海绵截留”与“磷酸二酯酶降解”）**：将 $0.1\text{ mM}$ 2′,3′-cGAMP 与梯度浓度 T4-Acb2 孵育后经 3 kDa 超滤，摩尔比 $>5:1$ 时游离配体几乎消失且无水解产物；经 $95\text{ }^\circ\text{C}$ 加热 10 min 变性蛋白后，完整 2′,3′-cGAMP 从复合物中重新释放至滤液，确证为非酶解分子海绵机制。
> 2. **CdnB$\Delta$C 肿瘤免疫工程化思路（开放拓展）**：
>    - 鉴于 CdnB$\Delta$C 仅 **302 aa**（比人源 cGAS 522 aa 更紧凑）、无需 dsDNA 即可合成内源性 STING 激动剂 2′,3′-cGAMP，可将其编码基因装载于肿瘤靶向溶瘤病毒、工程化厌氧菌（如减毒沙门氏菌/大肠杆菌 Nissle 1917）或脂质纳米颗粒（LNP-mRNA）中，利用肿瘤微环境特异启动子（如缺氧响应或低 pH/肿瘤特异 miRNA 脱靶抑制）原位表达 CdnB$\Delta$C，持续激活肿瘤微环境内 STING–TBK1–IRF3 轴以将“冷肿瘤”转化为“热肿瘤”；同时需注意通过定向进化优化其 $\text{Mg}^{2+}$ 兼容性或生理高 ATP/GTP 耐受度（克服体外 $0.5\text{–}5\text{ mM}$ 高底物抑制瓶颈），以适配哺乳动物细胞内高 ATP（$1\text{–}5\text{ mM}$）环境。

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
