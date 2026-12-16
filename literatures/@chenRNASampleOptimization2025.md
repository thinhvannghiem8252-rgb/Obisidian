---
title: RNA sample optimization for cryo-EM analysis
tags:
- Literature/GeneEditing
- 结构生物学/RNA冷冻电镜
- 前沿实验技术/样品制备优化
- 结构生物学/构象异质性解析
- 结构生物学/RNA原子建模
authors:
- Xingyu Chen
- Liu Wang
- Jiahao Xie
- Jakub S. Nowak
- Bingnan Luo
- Chong Zhang
- Guowen Jia
- Jian Zou
- Dingming Huang
- Sebastian Glatt
- Yang Yang
- Zhaoming Su
journal: Nature Protocols
year: 2025
published: 05/2025
doi: 10.1038/s41596-024-01072-1
status: 精读完成
related: []
collections:
- 基因编辑/6. 结构生物学与前沿实验技术
citekey: chenRNASampleOptimization2025
zotero-key: C3S3MQJE
zotero_uri: zotero://select/library/items/C3S3MQJE
---

# RNA sample optimization for cryo-EM analysis

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/C3S3MQJE)
> - **PDF 附件**：[Chen 等 - 2025 - RNA sample optimization for cryo-EM analysis.pdf](file:///C:/Users/yang/Zotero/storage/KAHVVRKG/Chen%20%E7%AD%89%20-%202025%20-%20RNA%20sample%20optimization%20for%20cryo-EM%20analysis.pdf)
> - **Citekey**：`@chenRNASampleOptimization2025`
> - **所属专题导读**：[[00_导读_基因编辑_06_结构生物学与前沿实验技术|6. 结构生物学与前沿实验技术]]

---

> [!abstract] 文献核心定位与研究背景
> 本协议由四川大学华西医院苏昭铭（Zhaoming Su）团队联合波兰雅盖隆大学 Sebastian Glatt 等团队发表于 *Nature Protocols*（2025 年 5 月刊，2024 年 11 月 15 日在线发表）。针对无蛋白辅助的[[单颗粒冷冻电镜|Single-Particle Cryo-EM, cryo-EM SPA]]在解析 RNA 三维结构时面临的**低分子量/低信噪比**、**高度[[构象异质性|Conformational Heterogeneity]]**及**[[气液界面|Air-Water Interface, AWI]]变性与取向偏好**三大核心瓶颈，作者建立了一套从线性化 DNA 模板设计、[[体外转录|In Vitro Transcription, IVT]]与双轨纯化复性、[[纳米动态光散射|Nano-Dynamic Light Scattering, nanoDLS]]高通量筛选、冷冻载网与冰厚工程，到低对比度颗粒拾取、连续/离散异质性分类及中低分辨率全原子建模（Steps 1–81）的**闭环迭代标准化工作流**（总耗时 3 天至 >3 周，适用于 ≥70 nt 形成稳定三维折叠的功能性 RNA）。

## 1. 核心工程参数速查表与代表性结构基准

### 1.1 全流程关键工程参数速查表

| 优化维度 | 关键参数 / 试剂 / 硬件 | 推荐工程阈值与操作规范 | 失效判据与迭代方向 |
| :--- | :--- | :--- | :--- |
| **模板末端均一性** | 5' 锤头核酶 / 3' HDV 核酶；2'-O-甲基化反向引物 | T7 启动子下游保留双 `G`；核酶自剪切加 40 mM $\text{MgCl}_2$ 热循环 3 轮（72°C 1 min → 65°C 5 min → 37°C 10 min） | 低产率或末端异质性 → 核查 `GG` 转录起始位点及引物 2'-O-Me 修饰 |
| **体外转录 (IVT)** | 1× 转录缓冲液 + T7 RNAP + 焦磷酸酶 + RNase 抑制剂 | 40 mM Tris-HCl pH 7.9, 20 mM $\text{MgCl}_2$, 2 mM 亚精胺, 0.01% Triton X-100, 10 mM DTT；37°C 反应 1–3 h，DNase I 消化 15 min | 产率低或副产物多 → 筛选 $\text{Mg}^{2+}$ 浓度、T7 RNAP 突变体或转入变性纯化 |
| **电泳质控分流** | 变性 PAGE (7 M 尿素, 300 V) vs. Native PAGE (4°C, 140 V) | <200 nt 用 8% 胶；200–500 nt 用 6% 胶；>500 nt 用 5% 胶；Native 胶需含与复性条件一致的 $\text{MgCl}_2$ | 单一条带 → 缓冲液置换 / SEC；多条带或弥散拖尾 → 切胶电洗脱 + 复性 |
| **退火复性 (Table 2)** | 缓冲液 (HEPES/Tris/MOPS pH 7.0–8.0) + 方案 A–G | 典型变性 85–95°C 1–3 min；冰浴速冷或程序降温（如方案 E: 95°C → 65°C 加 $\text{Mg}^{2+}$ → 20°C）；多数核酶/核糖开关最优 $\text{Mg}^{2+}$ 为 1–20 mM | 出现聚集或寡聚 → 降低 $\text{Mg}^{2+}$ 浓度或采用低 RNA 浓度复性后再超滤浓缩 |
| **nanoDLS 高通量筛** | Prometheus Panta（10 μL 毛细管×2，高敏模式） | RNA 终浓度 100–500 ng/μL；散射光强 $10^6$–$10^9$ cts/s；信噪比 SNR > 120；15,000g 离心 15 min (4°C) | 缓冲液对照出现杂峰 → 去垢剂超过 CMC 或未过 0.22 μm 滤膜；多峰 → 调缓冲液降 PDI |
| **亚 CMC 去垢剂** | CTAB / DTAC（阳离子）、CHAPS / CHAPSO（两性）、OGP / Triton X-100 / Digitonin / GDN（非离子） | **严格低于临界胶束浓度（推荐 0.1× CMC）**，防止形成胶束干扰颗粒拾取与背景 | 仍存界面变性或颗粒偏聚 → 交叉筛选不同电荷类型去垢剂 |
| **载网与支持膜** | Cu 铜网初筛；Au / UltrAuFoil / Au-flat / ANTcryo 进阶；支持膜（石墨烯、GO、rGO、2D 链霉亲和素/HFBI） | 支持膜触发阈值：**[RNA] < 1 μM (0.1 μg/μL) 且 MW > 100 kDa (~300 nt)**；无膜辉光放电 40–120 s，有膜 < 10 s | 漂移严重或分布差 → 铜网换金网/合金膜；颗粒极稀 → 启用超薄石墨烯/GO 膜 |
| **冷冻制样 (Vitrobot)** | 腔室 4°C, 100% RH；制样室环境 RH < 30% | 无支持膜：Blot 2–3 s；有支持膜：等待 30–60 s 富集后 Blot 1–2 s；液乙烷速冻，所有转移工具严格预冷 | 晶冰污染 → 控室湿 <30% 并预冷镊盒；冰过厚/过薄 → 微调 Blot time/force |
| **电镜与数据处理** | EPU (`Ice Filter`, `MeasureIce`)；MotionCor2 / CTFFIND4；CryoSPARC / Relion / EMAN2 | Thon 环需延伸至 > 6 Å；2D 分类 200 类、4× 降采样加速；3D 精修开启 `solvent-flattened FSCs`；手性错误用 `vop zflip #0` | 2D 无 RNA 特征 → 终止计算并退回样品/制样迭代；取向偏好 → 台倾采集 |
| **建模与验收标准** | Rfam + Chimera `fitmap`；SimRNA / FARFAR2 / RNAComposer；CryoREAD / ModelAngelo / EMRNA；Coot + Phenix | Phenix 精修开 `morphing`、关 `nqh_flips`，`bonds rmsd=0.002`、`angles=0.2`；完善 `.eff`（含 Saenger 分类）；**$\text{CC}_{\text{mask}} > 0.75$，Clashscore < 5** | 模型-密度不匹配或几何冲突 → `Regularize Zone` + ERRASER/QRNAS 迭代 |

### 1.2 代表性无蛋白 RNA 冷冻电镜结构基准（精选自原文 Table 1 与 Data Availability）

| RNA 样品 | 长度 / 分子量 (nt / kDa) | 分辨率 (Å) | 折叠缓冲液关键配方 | 载网类型 | 报道 PDB / EMDB 编号 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *Tetrahymena* I 组内含子（共转录折叠） | ~450 / 150 | 2.8–4.0（三态 2.98–4.05） | 40 mM Tris-HCl pH 7.0–7.9, 6–20 mM $\text{MgCl}_2$, 2 mM 亚精胺, 10 mM DTT, 0.01% Triton X-100 | 200 mesh Au R2/1 Quantifoil | 同源参考提及 `7XD5`（其余原文 Table 1 未报告） |
| *O. iheyensis* II 组内含子-TPP 核糖开关嵌合体 | 497 / 165 | 2.4–4.7 | 5 mM Na-cacodylate pH 6.5, 4 mM $\text{MgCl}_2$ | 300 mesh Cu R1.2/1.3 Quantifoil / Au-flat 1.2/1.3 | 原文 Table 1 未报告 |
| 水解内切核酶（HYER） | 633 / 195 | 2.6–3.4 | 20–40 mM HEPES pH 7.5–8.0, 50 mM KCl, 5–10 mM $\text{MgCl}_2$ | 300 mesh Au R1.2/1.3 with GO Quantifoil | 原文 Table 1 未报告 |
| 自组装 *Tetrahymena* 核酶 | 393 / 127 | 2.9–4.1 | 20 mM Tris-HOAc pH 8.0, 10–30 mM $\text{MgCl}_2$ | 400 mesh R1.2/1.3 Quantifoil | 原文 Table 1 未报告 |
| *Mycobacterium* SAM-IV 核糖开关 | 119 / 39 | 3.7–4.8 | 50 mM Na-HEPES pH 8.0, 10 mM $\text{MgCl}_2$ | 200/300 mesh Cu Quantifoil | 原文 Table 1 未报告 |
| SARS-CoV-2 移码刺激元件 (FSE) | 88 / 28 | 6.9 | 50 mM Na-HEPES pH 8.0, 10 mM $\text{MgCl}_2$ | 200/300 mesh Cu Quantifoil | 原文 Table 1 未报告 |
| ATP-TTR-3（单体/二聚体筛选模型） | 130 / 42 | 9.6–10（二聚体同步解析） | 50 mM Na-HEPES pH 8.0, 10 mM $\text{MgCl}_2$ | 200/300 mesh Cu/Au Quantifoil | `EMD-37072`（二聚体电镜密度图） |

## 2. 物理与胶体机制直觉：构象异质性与气液界面控制

> [!tip] 机制直觉类比：胶体电双层相变与界面 Gibbs 竞争吸附
> 理解 RNA 冷冻电镜制样的底层物理逻辑，可以将其严格映射为**带电高分子胶体热力学**与**气液界面物理化学**两个经典物理模型：
> 1. **$\text{Mg}^{2+}$ 调控的折叠—聚集相图 $\leftrightarrow$ 胶体 DLVO 静电屏蔽与亚稳态凝聚**：RNA 磷酸二酯骨架犹如高线电荷密度的聚阴离子胶体。在零二价阳离子下，长程库仑排斥力主导系统，分子处于高构象熵的伸展态（热力学未收敛）；投入适量 $\text{Mg}^{2+}$（1–20 mM）通过反离子凝聚（Counterion Condensation）屏蔽骨架排斥并实现位点特异性配位，使自由能面迅速塌缩至紧凑的全局极小值（天然单分散态）；然而一旦 $\text{Mg}^{2+}$ 或 RNA 浓度越过临界阈值，过剩二价阳离子在相邻分子负电补丁间架起“静电盐桥”，诱发跨越能垒的不可逆二聚化乃至无序絮凝沉淀。
> 2. **亚 CMC 去垢剂与支持膜防护 $\leftrightarrow$ 界面热力学中的 Gibbs 表面过剩与空间位阻屏蔽**：Vitrobot 滤纸吸液后形成的亚微米水膜具有极高的比表面积，气液界面存在显著的未饱和氢键网络与高界面自由能（表面张力）。扩散至界面的 RNA 分子如同在强剪切/界面张力场中受力，暴露疏水碱基面从而发生界面变性或单取向锁死。掺入**低于临界胶束浓度（0.1× CMC）**的两亲性去垢剂，利用其高表面活性优先在气液界面形成单分子致密吸附层（正 Gibbs 表面过剩），在不产生体相胶束背景噪声的前提下，大幅降低界面张力并将 RNA 物理隔离于体相薄冰之中。

## 3. 全流程双轨样品制备与条件高通量筛选（Steps 1–26）

![c6p02_mech1](../attachments/Zotero/chenRNASampleOptimization2025/c6p02_mech1.webp)

> [!tip] 原理插图导读
> 上图概括了本协议的前端工程核心——**双轨分流与闭环反馈机制**。实验首先通过 5'/3' 核酶或 2'-O-Me 引物解决转录末端异质性，随后以 4°C Native PAGE 为“门控开关”：构象均一者直接经蛋白酶 K 消化与 SEC 进入共转录原生轨道（轨道 A）；出现多带或弥散拖尾者则强制转入 7 M 尿素变性切胶纯化与程序退火轨道（轨道 B）。最终由 nanoDLS 与冷冻电镜初筛形成红线闭环，确保进入高通量数据采集的颗粒具备单分散与随机取向特征。

### 3.1 线性化 DNA 模板工程与体外转录（Steps 1–7）

![c6p02_fig1](../attachments/Zotero/chenRNASampleOptimization2025/c6p02_fig1.png)

RNA 样品制备的第一道关卡是消除序列长度不均一性。T7 RNA 聚合酶（T7 RNAP）在体外转录终止时常发生非模板依赖的 3' 端 `N+1` 核苷酸随机加尾，同时内部转录起始或提前终止会产生大量截短副产物。作者提供了两套互补的末端均一性工程方案（Fig. 1a）：
1. **双核酶自剪切嵌合设计**：在目标 RNA 序列的 5' 端和 3' 端分别融合**锤头核酶（Hammerhead Ribozyme）**与**丁型肝炎病毒（HDV）核酶**。IVT 完成后若核酶未完全自剪切，可将 $\text{MgCl}_2$ 调至 40 mM 并执行 3 轮热循环（72°C 1 min → 65°C 5 min → 37°C 10 min）强制释放精准末端。
2. **2'-O-甲基化修饰反向引物**：PCR 扩增线性模板时，在反向引物 5' 端引入两个 2'-O-甲基化核苷酸（`/i2OMe/`，见原文 Table 7 序列），可有效抑制 T7 RNAP 的末端滑移与非模板加尾。此外，T7 启动子下游紧邻起始位点必须保留两个鸟苷酸（`GG`）以保障高转录效率（Table 8）。

IVT 反应（Steps 5–6）在 1× 转录缓冲液（40 mM Tris-HCl pH 7.9, 20 mM $\text{MgCl}_2$, 2 mM 亚精胺, 0.01% Triton X-100, 10 mM DTT）中进行，37°C 孵育 1–3 h 后加入 DNase I 消化模板 15 min。值得注意的是，对于核糖开关（Riboswitch）等配体依赖性 RNA，可在 IVT 阶段直接加入对应配体以实现**共转录配体捕获**。

### 3.2 PAGE 双重诊断与双轨纯化策略（Steps 7–12）

```mermaid
flowchart TD
    A["IVT 产物 (Step 5-6)"] --> B["变性 PAGE 检链长纯度 (7 M 尿素, 300 V)"]
    B --> C["Native PAGE 检折叠均一性 (4°C, 140 V)"]
    C -->|"单一锐利主带"| D["轨道 A: 共转录原生纯化"]
    C -->|"多条带 / 弥散拖尾"| E["轨道 B: 变性纯化与热退火复性"]
    D --> D1["Step 8A: Proteinase K + 超滤换液 (MWCO=1/3 MW)"]
    D --> D2["Step 8B: Superdex 3.2/300 SEC 分离单体/二聚体"]
    E --> E1["Step 8C: 变性 PAGE 切胶 + 电洗脱 (100 V, 2-12 h)"]
    E1 --> E2["Steps 10-12: 缓冲液/Mg2+/退火方案 A-G 筛选"]
    D1 & D2 & E2 --> F["Steps 13-18: nanoDLS 定量粒径与 PDI"]
    F --> G["Steps 19-26: 冷冻制样与电镜初筛"]
    G -->|"冰厚/分散/2D特征不达标"| E2
```

在 Step 7 中，**变性 PAGE**（7 M 尿素，300 V）与 **Native PAGE**（4°C 低温防过热解链，140 V，凝胶内预先加入与复性条件一致的 $\text{MgCl}_2$）承担截然不同的诊断职责（Fig. 3a–d）：
- **共转录原生路径（Steps 8A–8B）**：若变性与非变性胶均呈现单一主带，说明 RNA 在共转录过程中已自发折叠至稳定天然态（如 *Tetrahymena* I 组内含子及多种共转录 RNA 折纸结构）。此时仅需 Proteinase K（37°C 30 min）消化酶蛋白，配合截留分子量（MWCO）约为 RNA 分子量 1/3 的超滤管换液（Step 8A），或经 4°C 下的 Superdex 75/200 Increase 3.2/300 分子排阻色谱（SEC，流速 0.3 mL/min，Step 8B）即可分离单体、二聚体及游离 NTPs。
- **变性纯化与复性路径（Steps 8C–12）**：若 Native PAGE 出现多条带（多构象共存或寡聚化）或弥散拖尾（结构松散或构象交换速率慢于电泳迁移），必须进行大规模变性 PAGE 切胶回收（推荐电洗脱 100 V, 2–12 h 以提高回收率），冻干后于 −80°C 可保存 1–2 年。随后进入**条件筛选矩阵（Tables 1–2）**：原文总结了 7 种标准退火程序（方案 A–G），涵盖 85–95°C 热变性、冰浴速冷（Snap-cool，方案 C/F）、梯度程序降温（如方案 E 每步降 1°C 共 70 个循环）以及室温直接加 $\text{Mg}^{2+}$（方案 G），从而定向捕获天然态、动力学陷阱错折叠态或催化中间态。

![c6p02_fig3](../attachments/Zotero/chenRNASampleOptimization2025/c6p02_fig3.webp)

### 3.3 $\text{Mg}^{2+}$ 浓度与 RNA 浓度驱动的折叠—寡聚化平衡

![c6p02_mech2](../attachments/Zotero/chenRNASampleOptimization2025/c6p02_mech2.webp)

> [!tip] 原理插图导读
> 上图揭示了二价镁离子浓度与 RNA 浓度对样品单分散性的非线性调控规律：适度 $\text{Mg}^{2+}$（1–10 mM）通过中和磷酸骨架负电荷并稳定局部配位口袋推动结构收敛；而过量 $\text{Mg}^{2+}$（≥100 mM）或高 RNA 浓度则诱发分子间盐桥交联，使不同序列呈现截然不同的寡聚化/聚集敏感度。

原文 Fig. 3d–f 与 Extended Data Fig. 1 展示了极其关键的实验对比：在逐步升高 $\text{Mg}^{2+}$ 浓度梯度时，80 μM 的 ATP-TTR-3 在 Native PAGE 上仍以单体为主，但在电镜视野下于 100 mM $\text{MgCl}_2$ 时出现明显颗粒聚集；而仅 5 μM 的 Vg1 核酶和 CTV 3' UTR 随着 $\text{Mg}^{2+}$ 升高，条带剧烈向二聚体（Dimer）甚至高阶聚集体迁移。**工程应对策略**包括：（1）在低 RNA 浓度下完成退火复性后再温和超滤浓缩；（2）对于小于 100 nt、信噪比极低的小 RNA，反向利用可控二聚化或高对称性自组装来成倍放大表观分子量（例如作者在同一套 ATP-TTR-3 数据中同步解析了单体与二聚体结构，`EMD-37072`）。

![c6p02_edfig1](../attachments/Zotero/chenRNASampleOptimization2025/c6p02_edfig1.png)

### 3.4 nanoDLS 高通量条件筛选与亚 CMC 去垢剂界面工程（Steps 13–18）

![c6p02_fig4](../attachments/Zotero/chenRNASampleOptimization2025/c6p02_fig4.webp)

当常规 Native PAGE 通量不足以覆盖缓冲液 pH、离子强度与表面活性剂的组合空间时，协议引入了 **Prometheus Panta nanoDLS** 平台（Steps 13–18，仅需 20 μL 样品、每根毛细管 10 μL）。为保证散射信号可靠，样品需先于 4°C 下 15,000g 离心 15 min 去除大颗粒沉淀，终浓度控制在 100–500 ng/μL，并确保散射光强在 $10^6$–$10^9$ cts/s 且信噪比 SNR > 120（Table 8）。通过监测**流体力学半径（$r_H$）分布**与**多分散指数（PDI）**，可在上机冷冻前快速剔除产生多峰聚集的缓冲体系。

![c6p02_mech3](../attachments/Zotero/chenRNASampleOptimization2025/c6p02_mech3.webp)

> [!tip] 原理插图导读
> 上图解析了冷冻制样过程中气液界面（AWI）破坏 RNA 天然构象的物理根源，并展示了“**亚 CMC 去垢剂单分子钝化 + 超薄支持膜物理锚定**”的双保险防御架构。严格将去垢剂控制在 0.1× CMC 以下，是避免形成去垢剂胶束伪影（如 nanoDLS 中出现额外散射峰）的红线。

针对电镜筛网中常见的 **RNA 变性**与**取向偏好**（Fig. 4 & Fig. 5f–g），协议系统列出了 8 种三类去垢剂筛选清单（Table 3）：阳离子型（CTAB, DTAC）、两性离子型（CHAPS, CHAPSO）以及非离子型（OGP, Triton X-100, Digitonin, GDN）。作者在 ATP-TTR-3 中对比了 0.1× CMC 浓度下的 CTAB、GDN、OGP 和 Digitonin：nanoDLS 验证了各去垢剂在 0.1× CMC 下缓冲液本底几乎无大尺寸胶束峰干扰（Fig. 4a–b），且电镜下单体与二聚体颗粒分布显著改善（Fig. 4c–g）。

> [!warning] 去垢剂与支持膜使用的工程红线
> 1. **禁止超 CMC 添加去垢剂**：若 nanoDLS 的缓冲液空白对照出现明显散射峰，说明去垢剂浓度已超过临界胶束浓度（CMC），必须下调浓度并用 0.22 μm 滤膜过滤缓冲液（Table 8）。
> 2. **支持膜触发条件与辉光放电时长**：仅当 RNA 终浓度低于 1 μM（约 0.1 μg/μL）且分子量大于 100 kDa（~300 nt）时推荐使用支持膜。裸网常规辉光放电 40–120 s，而覆有超薄支持膜（如单层石墨烯、GO）的载网**辉光放电必须控制在 < 10 s**（极脆弱膜甚至不建议放电），且上样后需在 Vitrobot 腔室内**静置等待 30–60 s** 促使颗粒吸附富集，随后仅 Blot 1–2 s。

### 3.5 玻璃态冰层优化、载网材质演进与 EPU 自动化筛选（Steps 19–28）

![c6p02_fig5](../attachments/Zotero/chenRNASampleOptimization2025/c6p02_fig5.webp)

高质量冷冻样品的物理标准是：**颗粒单分散、随机取向地悬浮于厚度恰好匹配其最大几何尺寸的无定形薄冰中**。Fig. 5 直观给出了 7 种典型冷冻制样状态：冰过薄导致颗粒被挤出或破冰（a）、冰过厚引发多重散射与多层重叠（b）、颗粒吸附于碳箔边缘导致孔内空虚（c）、理想均匀分布（d）、颗粒聚集（e）、界面变性解链（f）以及 2D 分类和角度分布揭示的严重取向偏好（g）。

![c6p02_mech4](../attachments/Zotero/chenRNASampleOptimization2025/c6p02_mech4.webp)

> [!tip] 原理插图导读
> 上图构建了冰层厚度的“倒 U 型 SNR 优化窗口”：过薄与过厚均会摧毁有效信号。通过从铜网初筛向纯金网/镍钛合金膜升级以抑制电子束诱导漂移，并结合 EPU `Ice Filter` 与 `MeasureIce` 定量筛选孔位，可在数据采集源头最大化有效颗粒占比。

在载网与自动化采集层面（Table 4 & Extended Data Figs. 2–3）：
- **载网材质升级**：初筛阶段通常采用廉价的 200/300 mesh Cu 铜网（如 Quantifoil R1.2/1.3, R2/1）；一旦进入高分辨数据采集，强烈建议切换为 **Au 金网（Quantifoil Au, UltrAuFoil, Au-flat）或非晶镍钛合金膜（ANTcryo）**，以消除电子束辐照引起的碳箔热漂移、降低表面张力并改善小 RNA 分布（Extended Data Fig. 2）。
- **环境湿度控制**：Vitrobot 腔室设定 4°C、100% 相对湿度（RH），但**制样室环境湿度必须控制在 < 30%**，否则液氮表面极易凝结晶冰污染载网；液氮转移镊子与冷冻盒必须严格预冷（Step 22 & Table 8）。
- **EPU 自动化工作流**：即使在同一方格（GridSquare）内，不同微孔的冰厚仍存在显著差异。利用 EPU 的 Atlas → GridSquare → Hole 三级导航（Extended Data Fig. 3），开启 `Ice Filter`（`Filter Ice Quality`）或实时 `MeasureIce` 工具定量锁定最优冰厚孔位，并配合**多点曝光（Multiple exposures）**与偏置自动聚焦/漂移测量大幅提升采集通量（Step 28）。

![c6p02_edfig2](../attachments/Zotero/chenRNASampleOptimization2025/c6p02_edfig2.png)

![c6p02_edfig3](../attachments/Zotero/chenRNASampleOptimization2025/c6p02_edfig3.webp)

## 4. 冷冻电镜数据处理与动态构象异质性解析（Steps 29–50）

![c6p02_fig2](../attachments/Zotero/chenRNASampleOptimization2025/c6p02_fig2.png)

### 4.1 预处理、低对比度颗粒拾取与 2D 分类质控门控（Steps 29–35）

![c6p02_mech5](../attachments/Zotero/chenRNASampleOptimization2025/c6p02_mech5.webp)

> [!tip] 原理插图导读
> 上图展示了针对低分子量、低对比度动态 RNA 的计算解析管线：前端融合无模板高斯圆斑、2D/3D 模板匹配与 CNN 深度学习三代拾取算法；中端以 2D 分类是否出现清晰 RNA 螺旋特征作为“止损门控”并校验双螺旋手性；后端则以 Relion 颗粒减影无对齐分类与 CryoSPARC 3DVA 双引擎剥离柔性结构域的多重构象。

数据处理模块在 Relion 4.0 与 CryoSPARC 4.4.1 中可灵活互换（表 6 基准显示：对于含 5,185 个 movie stacks、160 万初始颗粒的数据集，在 40 核 CPU + 8× RTX2080Ti GPU 平台上，CryoSPARC 2D 分类仅需 2.6 h，而 Relion 需 46 h）：
1. **漂移校正与 CTF 估计（Steps 29–30）**：使用 MotionCor2（常规设 `5, 5` patches，`-Iter 10`；对于小 RNA 或稀疏颗粒可降为 `3, 3` patches），随后使用 CTFFIND4（像散限值设 1,000 Å；倾转数据推荐 CTFFIND5 或 Patch CTF）筛选 Thon 环延伸至 **> 6 Å** 的优质显微照片。
2. **三代颗粒拾取协同（Step 31, Fig. 6）**：
   - **cryoSPARC Blob Picker（无模板粗筛）**：设置预期粒径范围（如 *Tetrahymena* 内含子设 50–150 Å）并开启 `Circular blob`，随后在 `Inspect Particle Picks` 中通过调节 `Power Histogram` 的 NCC/Power 阈值平衡召回率与算力开销（Fig. 6a–g）。
   - **Relion 模板匹配**：利用初筛得到的优质 2D 平均（`class_averages.star`）或 3D 密度投影（20 Å 低通滤波）作为参考进行 GPU 加速拾取（Fig. 6h–j）。
   - **EMAN2 CNN / Topaz 去噪**：针对极低对比度图像，先用 Topaz 降噪（Table 8），或在 EMAN2 中跨越不同欠焦值手选 15–20 个正样本与背景参考训练神经网络，通过交互调整 `Threshold1`（初值 2）实现精准自动挑取（Fig. 6k–p）。
3. **2D 分类门控与手性校验（Steps 32–41）**：将颗粒 4 倍降采样（如 256 → 64 px）以加速 200 类 2D 分类（迭代 2–3 轮去伪影）。**核心工程门控**：若 2D 平均未出现任何清晰的 RNA 双螺旋沟槽或结构特征，**立即终止后续计算**，退回 Steps 10–34 重新优化折叠或冷冻条件。确认特征后提取原始尺度颗粒进行 3D 分类（6 类，E-step 限分辨率 8–12 Å）及 3D 自动精修（小分子量 RNA 务必开启 `solvent-flattened FSCs`）。**手性校验铁律**：由于单颗粒重构存在手性模糊性，必须在 Chimera 中核查 A 型 RNA 双螺旋是否为右手螺旋；若呈左手螺旋，立即执行 `vop zflip #0` 翻转密度图。

![c6p02_fig6](../attachments/Zotero/chenRNASampleOptimization2025/c6p02_fig6.webp)

### 4.2 柔性结构域的离散分类与连续构象解析（Steps 42–50）

![c6p02_fig7](../attachments/Zotero/chenRNASampleOptimization2025/c6p02_fig7.png)

绝大多数功能性 RNA 具有局部柔性结构域（例如 *Tetrahymena* I 组内含子的动态 P1 螺旋）。为避免刚性核心对齐信号掩盖柔性区的构象变化，协议提供了两大异质性解析引擎（Fig. 7）：
- **路线 A：Relion 颗粒减影与无对齐聚焦 3D 分类（Step 42A）**：在 Chimera 中利用 `Volume Eraser` 圈选目标柔性区并执行 `vop #0 subtract #1` 剥离该区域密度，在 Relion 中生成掩膜后运行 `Particle subtraction` 扣除刚性核心信号，随后在关闭图像对齐（`Perform image alignment = No`）的条件下进行聚焦 3D 分类；筛选出目标构象后，将 `revert to original particles` 设为 `Yes` 还原完整颗粒进行高分辨精修。
- **路线 B：CryoSPARC 3DVA（Step 42B）**：输入颗粒栈与掩膜，设置 `Filter resolution = 4 Å` 求解 3 个主变分模态，随后在 `3DVA Display` 中选择 `cluster` 模式输出 6 个聚类或连续运动轨迹帧。对于多结构域复杂连续运动，还可扩展至 Relion `3D multi-body`、CryoSPARC `3DFlex`、`CryoDRGN` 或 `DynaMight`。

最终颗粒经各向异性放大倍率校正、单颗粒 CTF 精修（`Per-particle` defocus/B-factor，估计 `beamtilt` 与 `trefoil`）及贝叶斯抛光（Bayesian polishing）后，利用 Chimera `Surface color` 绘制局部分辨率分布图。

## 5. 中低分辨率 RNA 密度图建模与全原子验证（Steps 51–81）

![c6p02_mech6](../attachments/Zotero/chenRNASampleOptimization2025/c6p02_mech6.webp)

> [!tip] 原理插图导读
> 上图完整呈现了从三维密度图到全原子 PDB 坐标的四级级联工作流：先验化学探测二级结构是应对 3–10 Å 中等分辨率模糊性的关键基石；无论是同源匹配、以多通连接为锚点的人工分段拼装，还是 AI 自动化建模，最终都必须经过 Coot 逐残基构象核查与 Phenix `.eff` Saenger 碱基对约束精修，并以 $\text{CC}_{\text{mask}} > 0.75$ 和 $\text{Clashscore} < 5$ 作为入库验收红线。

### 5.1 同源对接与多通连接锚定分段建模（Steps 51–69）

![c6p02_fig8](../attachments/Zotero/chenRNASampleOptimization2025/c6p02_fig8.png)

建模前强烈建议预先获取基于 DMS、SHAPE-MaP 或 M2seq 的精确二级结构信息。工作流按同源结构可及性分为两条路径：
1. **同源结构检索与刚体拟合（Steps 51–59, Fig. 8）**：在 **Rfam** 数据库检索目标 RNA 序列，若发现已知家族晶体/电镜结构，在 Chimera 中通过 `fitmap #1 #0` 进行刚体拟合，分区域微调时务必在 `Fit in Map -> Options` 中取消勾选 `Move whole molecules` 以防破坏已对齐区域，保存时勾选 `save relative to model` 锁定相对坐标系，随后在 Coot 中通过 `Simple Mutate` 逐一修正为目标序列。
2. **结构预测辅助的人工从头拼装（Steps 60–69, Fig. 9）**：若无同源结构，可利用 **SimRNAweb 2.0**、**FARFAR2** 或 **RNAComposer** 输入序列与二级结构进行分段 3D 预测（对于内部断裂的茎区，可临时插入 `GAAA` 四环辅助预测后再手动删去）。人工拼装的**黄金实战技巧**是：首先在二级结构中识别**多通连接（Multiway junction）**并将其与密度图中的分叉核心锚定，再将相邻各茎区逐一拟合入密度（Fig. 9b）。在 Coot 中合并链段、统一链 ID 并核查每个残基——需注意 **RNAComposer 预测的模型常缺失 5' 端磷酸基团**，合并报错时需删除末端残基并在 Coot 中重新替换补全（Table 6 continued）。

![c6p02_fig9](../attachments/Zotero/chenRNASampleOptimization2025/c6p02_fig9.png)

### 5.2 AI 自动化建模、实空间精修与质量验证（Steps 70–81）

![c6p02_fig10](../attachments/Zotero/chenRNASampleOptimization2025/c6p02_fig10.png)

在 Step 70 中，协议集成了四大主流自动化/半自动化 RNA 建模工具：`phenix.map_to_model`、`ModelAngelo`（Relion 5.0 内置，注意当前版本即使纯 RNA 结构也**必须输入一条占位蛋白 FASTA 序列**，且关闭 HMMer 搜索）、`CryoREAD`（深度学习预测磷酸/糖环/碱基概率云并构建全原子模型）以及 `EMRNA`（命令行结合二级结构点括号文件），此外亦可联用 `Auto-DRRAFTER`。但作者明确指出，自动化输出模型在柔性低分辨率区域仍不可避免存在错误，**必须经过 Coot 逐残基核查**（Steps 67–69）：
- 检查每个核苷酸的 N-糖苷键构象：绝大多数应处于热力学更稳定的 ***anti* 构象**，罕见的 ***syn* 构象**必须有高分辨密度铁证支持（Fig. 9d）。
- 当局部或整体分辨率达到 **≤ 3 Å** 时，可在磷酸氧原子近旁指认配位的 **$\text{Mg}^{2+}$ 离子**，并在较大额外密度中指认缓冲液小分子（如**亚精胺**，Fig. 9e–f）。

模型精修与验证（Steps 72–81, Fig. 10）在 `phenix.real_space_refine` 中执行：勾选 `morphing`，取消 `nqh_flips` 与拉氏图约束，设置 `target bonds rmsd = 0.002`、`target angles rmsd = 0.2`。最为关键的是点击 `Find Secondary Structures` 生成 `.eff` 约束文件后，**必须用文本编辑器人工补全缺失的碱基配对（含精确 Saenger 分类编号）与碱基堆积（stacking）约束**。精修后在 Coot 中用 `Regularize Zone` 修复几何异常残基，并可借助 `ERRASER` 与 `QRNAS` 进一步正则化核酸骨架。最终需通过 **MolProbity**（加氢全原子接触分析）与 **RCSB-PDB OneDep** 预验证，确保达到 **模型-密度相关系数 $\text{CC}_{\text{mask}} > 0.75$** 且 **Clashscore < 5** 的出版级验收门槛。

## 6. 实践边界、局限性与高频排障决策树

> [!info] 协议适用边界与潜在盲区
> - **适用范围**：本协议专为能折叠形成稳定或半稳定 3D 结构的 RNA（≥70 nt，如核酶、核糖开关、病毒非编码元件、功能性 lncRNA 结构域及 RNA 折纸）设计；对于缺乏固定三级结构的 mRNA 编码区并不适用。
> - **分辨率瓶颈**：即便经过全面优化，蛋白-自由 RNA 的冷冻电镜结构仍常落于中等分辨率区间（4–10 Å），此时无法直接分辨单个碱基精细取向或离子配位，高度依赖先验化学探测二级结构与预测算法的协同约束。

> [!example]- 高频工程故障与快速排障清单（归纳自原文 Table 8）
> - **IVT 产率极低或无产物**：检查载体 T7 启动子下游是否紧邻两个 `G`；筛选 $\text{MgCl}_2$ 浓度、T7 RNAP 突变体及孵育时间。
> - **RNA 样品降解**：立即重配 DEPC 处理水与缓冲液；超滤管与电洗脱槽使用前用 DEPC 水与缓冲液润洗 3 遍；操作台及移液器喷洒 RNaseZap。
> - **nanoDLS 散射光强异常**：低于 $10^6$ cts/s 需提高 RNA 浓度（100–500 ng/μL）；高于 $10^9$ cts/s 需稀释或衰减激光功率；缓冲液空白出现峰则排查去垢剂是否超 CMC。
> - **载网出现结晶冰**：制样室湿度超标（需 <30%）或液氮转移工具未充分预冷导致玻璃态冰升温重结晶。
> - **低对比度颗粒拾取失效**：先用 Topaz 对显微照片降噪，再提取少量高信噪比 2D 平均作为模板进行二次拾取。

## 7. 深度思考与工程实践自测题

1. **【热力学与样品工程】** 某研究团队拟解析一段 140 nt 病毒非编码 RNA 的冷冻电镜结构。IVT 产物在 7 M 尿素变性 PAGE 上呈单一锐利条带，但在 4°C Native PAGE 上（含 10 mM $\text{MgCl}_2$）出现一条主带与两条迁移率更慢的弱条带，且条带间存在轻微弥散拖尾。请结合本协议双轨工作流，设计下一步最优的实验分流与条件优化方案，并说明为何不直接采用 Step 8A 超滤换液上机？

> [!success]- 参考解析
> - **不能直接走 Step 8A 的原因**：变性 PAGE 单带仅证明链长/共价一级结构均一，而 Native PAGE 出现多条带及拖尾说明存在**多种三维构象异构体、寡聚化（如二聚体）或慢构象交换**。直接超滤换液无法剔除异质性构象，会导致 2D/3D 分类对齐模糊、分辨率严重受限。
> - **最优分流与优化方案**：
>   1. **路径一（若追求高产率单分散构象）**：若两条慢带对应稳定二聚体/多聚体且目标状态明确，可先尝试 Step 8B 在 4°C 下用 Superdex 75/200 Increase 3.2/300 进行 **SEC 分子排阻色谱分离**，分别收集单体与二聚体峰后用 Native PAGE 复检。
>   2. **路径二（若存在动力学错折叠或需系统优化）**：转入 Step 8C 大规模变性 PAGE 切胶电洗脱，随后利用 **Steps 10–18（Native PAGE + nanoDLS）** 系统筛选更低的 $\text{MgCl}_2$ 浓度（如 1–5 mM，抑制盐桥交联诱发的寡聚）、不同缓冲液 pH（7.0–8.0）及退火程序（Table 2 方案 A–G，如冰浴速冷 vs 程序梯度降温），直到 nanoDLS 显示单峰低 PDI 且 Native PAGE 收敛为单一锐利条带。

2. **【界面物理与载网工程】** 在对上述 RNA（经优化后 MW ≈ 45 kDa，浓缩终浓度仅能达到 0.6 μM）进行冷冻制样时，初筛 200 mesh Cu R1.2/1.3 铜网发现大量 RNA 颗粒变性解链，且 2D 分类呈现严重取向偏好。若有人建议“直接改用单层石墨烯支持膜并按常规条件辉光放电 60 s 后等待 2 s 立即 Blot 3 s”，该方案存在哪些致命错误？应如何依据本协议修正？

> [!success]- 参考解析
> 该方案存在**三处违背本协议物理与工程原则的错误**：
> 1. **支持膜适用门槛误判**：本协议明确指出支持膜主要推荐用于 **浓度 < 1 μM 且分子量 > 100 kDa（~300 nt）** 的样品；该 RNA 仅 45 kDa，使用碳膜甚至有局部噪声的支撑膜会进一步恶化小分子的信噪比（SNR）。虽然石墨烯背景极低，但优先应通过**亚 CMC 去垢剂（0.1× CMC CTAB/GDN/CHAPSO 等）**钝化气液界面并解决变性与取向偏好，同时可换用 **Au 金网/UltrAuFoil** 抑制漂移并改善分布。
> 2. **辉光放电过长击穿石墨烯**：若确实必须使用石墨烯支持膜，常规 60 s 辉光放电会直接破坏脆弱的单层石墨烯结构；有支持膜的载网辉光放电时间**必须严格控制 < 10 s**（极脆弱膜甚至不放电）。
> 3. **Vitrobot 等待与吸液时间颠倒**：使用支持膜需要颗粒通过扩散吸附富集在膜表面，等待 2 s 远不足以完成吸附；正确参数为**等待 30–60 s**，随后缩短至 **Blot 1–2 s**。此外，对于顽固性取向偏好，可在数据采集阶段启用**样品台倾转（Tilted data collection）**补齐缺失锥空间采样。

3. **【重构与建模排障】** 在使用 CryoSPARC 精修得到一幅 3.6 Å 分辨率的核酶密度图后，团队发现其局部一个 35 nt 茎环区密度模糊；同时在 Chimera 中观察到核心区的 A 型双螺旋呈左手螺旋形态；随后团队用 `ModelAngelo` 自动建模时软件报错退回，且用 `RNAComposer` 拼装的一段茎区在 Coot 合并后无法连接磷酸二酯键。请逐一诊断这三个问题的成因并给出精确的操作指令/解决方案。

> [!success]- 参考解析
> 1. **左手螺旋现象**：这是单颗粒 cryo-EM 从 2D 投影重构 3D 密度时固有的**手性模糊性**（Mirror-image ambiguity）所致。RNA 天然双螺旋必为右手螺旋，必须在 Chimera 命令行中执行 `vop zflip #0` 将密度图沿 Z 轴镜像翻转以恢复正确手性，之后再进行一切拟合与建模。
> 2. **局部 35 nt 茎环密度模糊**：这是典型的 RNA 局部柔性导致的构象平均效应。可选择 **Relion 聚焦 3D 分类（Step 42A）**（Chimera `Volume Eraser` + `vop subtract` 生成柔性区掩膜 → `Particle subtraction` 扣除刚性核心 → 关闭对齐 `image alignment = No` 进行聚焦分类 → `revert to original particles = Yes` 还原高分辨精修）或 **CryoSPARC 3DVA（Step 42B）**（Filter 4 Å，聚类为 6 态或分析连续运动轨迹）。
> 3. **建模工具双报错**：
>    - `ModelAngelo` 报错：当前版本即使解析纯 RNA 结构，也**必须提供一条蛋白 FASTA 序列作为强制占位输入**，并将 `Perform HMMer search` 设为 `No`。
>    - `RNAComposer` 片段无法连接：因为 RNAComposer 输出的模型**默认缺失 5' 端磷酸基团**，导致 Coot 无法与上游 3'-OH 成键；需在 Coot 中删除该缺失磷酸基的 5' 末端核苷酸，并利用 `Replace/Add Terminal Residue` 重新补入完整核苷酸后再进行 `Real Space Refine Zone` 与 Phenix `.eff`（Saenger 分类）实空间精修。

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
