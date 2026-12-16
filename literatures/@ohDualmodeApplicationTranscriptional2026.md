---
title: Dual-mode application of transcriptional regulation and DNA editing using the ultra-compact TnpB system
tags:
- Literature/GeneEditing
- gene-editing/omega-tnpb
- gene-editing/dual-mode-switch
- gene-editing/transcriptional-regulation
- gene-editing/base-editing
- delivery/single-aav
- literature/nar-2026
authors:
- Yeounsun Oh
- Se-Been Jeon
- Lee Wha Gwon
- Bo-Woong Sim
- Seung Hwan Lee
journal: Nucleic Acids Research
year: 2026
published: '2026-08-24'
doi: 10.1093/nar/gkag849
status: 精读完成
related: []
collections:
- 基因编辑/2. 祖先型及新型非CRISPR引导系统
citekey: ohDualmodeApplicationTranscriptional2026
zotero-key: WW5UG73M
zotero_uri: zotero://select/library/items/WW5UG73M
---

# Dual-mode application of transcriptional regulation and DNA editing using the ultra-compact TnpB system

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/WW5UG73M)
> - **PDF 附件**：[Oh 等 - 2026 - Dual-mode application of transcriptional regulation and DNA editing using the ultra-compact TnpB sys.pdf](file:///C:/Users/yang/Zotero/storage/VV5S74L3/Oh%20%E7%AD%89%20-%202026%20-%20Dual-mode%20application%20of%20transcriptional%20regulation%20and%20DNA%20editing%20using%20the%20ultra-compact%20TnpB%20sys.pdf)
> - **Citekey**：`@ohDualmodeApplicationTranscriptional2026`

---

> [!abstract] 文献元数据与一句话核心贡献
> - **英文标题**：Dual-mode application of transcriptional regulation and DNA editing using the ultra-compact TnpB system
> - **作者团队**：Yeounsun Oh、Se-Been Jeon、Lee Wha Gwon、Bo-Woong Sim、**Seung Hwan Lee**\*（韩国中央大学生命科学系 Chung-Ang University；韩国生命工学研究院 KRIBB 等）
> - **发表期刊**：*Nucleic Acids Research*, 2026, 54(16), gkag849（收稿 2026-02-12；修订 2026-07-25；接收 2026-08-11）
> - **DOI**：`10.1093/nar/gkag849`
> - **测序数据**：NCBI SRA BioProject `PRJNA1415478`（靶向扩增子测序）、`PRJNA1415496`（RNA-seq）、`PRJNA1499350`（WGS）
> - **核心突破**：首次在人类细胞与小鼠体内建立基于转座子起源超微型核酸酶 **ISDge10 TnpB**（核心编码序列仅 1173 bp，识别 4-bp `TTAT` TAM）的**双模式基因组工程平台**——仅通过切换 [[向导RNA|ωRNA]] 向导区长度（**10 nt** 无切割转录调控 vs **20 nt** 变构激活 DNA 切割/HDR/碱基编辑），结合极简骨架 `ΔD1238` 与 N 端非特异性双链 DNA 结合域 **Sso7d** 融合，实现了单 [[腺相关病毒|AAV]] 载体高效递送与体内 *Pcsk9* 持续编辑。

## 1. 研究背景与核心科学问题

在经典 [[成簇规律间隔短回文重复序列|CRISPR-Cas9]] 体系（如 SpCas9，编码区约 4.1 kb）长期主导基因组编辑领域的同时，其庞大的蛋白分子量成为体内递送的刚性瓶颈：临床主流载体 [[重组腺相关病毒|rAAV]] 的包装上限仅为 **~4.7 kb**。一旦需要融合转录激活域（如 [[三元转录激活域|VPR]]）或脱氨酶以构建表观调控与碱基编辑工具，SpCas9 即使采用 [[内含肽|Npu intein]] 介导的双 AAV 拆分策略，仍会因总长度超限或反式剪接效率不足而难以实现高效体内递送。

源于原核生物 IS200/IS605 家族转座元件的 [[专性移动元件引导活性系统|OMEGA]] 效应蛋白 [[转座子相关RNA引导核酸内切酶|TnpB]]，在系统发育与结构拓扑上被证实是 V 型 CRISPR 效应酶（如 Cas12 家族）的进化祖先。多数 TnpB 同源物长度低于 400 aa，借助小分子非编码 RNA（ωRNA）识别靶 DNA 上游的 [[转座子相关基序|TAM]] 并通过保守的 [[RuvC催化结构域|RuvC]] 活性中心诱导 [[双链断裂|DSB]]。然而，此前研究最充分的原型 **ISDra2 TnpB** 需要较严格的 5-bp `TTGAT` TAM，限制了可靶向基因组空间；而识别最短 4-bp `TTAT` TAM 的 **ISDge10 TnpB** 此前仅在水稻等植物体系中得到验证，其在哺乳动物细胞中的基因编辑、转录调控及体内 AAV 治疗潜力尚未被系统阐明。

本研究旨在回答三个递进的核心工程问题：
1. **机制解耦**：能否不引入催化失活突变，仅通过调控 ωRNA 向导区长度，在保留野生型 ISDge10 TnpB 完整构象的前提下，将“DNA 结合”与“RuvC 催化切割”精准解耦，实现单一效应器下的双模式切换？
2. **理性增效**：如何通过 ωRNA 二级结构极简化裁剪与外源 DNA 锚定域融合，同步压缩分子体积并克服超微型核酸酶在人类染色质环境下的结合亲和力短板？
3. **递送与转化**：优化后的 ISDge10 TnpB 平台在单载体 AIO rAAV 包装、脱靶安全性以及小鼠肝脏体内编辑/激活中的定量表现如何？

## 2. 核心工程参数速查表

> [!info] 数据提取原则说明
> 表中所有数值均严格核对自 Oh et al. (2026) 正文、Methods 及 Figure 1–8；原文未披露项目明确标注“原文未报告”，基于分子生物学常识或文献背景推导的补充信息明确标注 `[背景补充]`。

| 工程维度 | 参数指标 | 原文实测值与工程规格 | 备注与对照基准 |
| :--- | :--- | :--- | :--- |
| **效应器尺寸与基因长度** | ISDge10 TnpB 编码区 | **1173 bp**（`[背景补充]` 对应 390 aa 编码序列，含终止密码子共 391 密码子） | 远小于 SpCas9（`[背景补充]` 1368 aa / ~4.1 kb）；原文强调多数 TnpB < 400 aa |
| **关键催化与失活位点** | RuvC 催化中心残基 | **Asp187 (D187)**（RuvC-I 保守基序）与 **Asp351 (D351)** | 对应 ISDra2 TnpB 的 D191 与 D361；失活变体优选 **dTnpB (D187A)** |
| **蛋白结构保守性** | AF3 模型 vs ISDra2 晶体/电镜 | 序列一致性 **41.5%**；单体比对 **TM-score = 0.827**（PDB: 8BF8 / 8H1J）；复合物蛋白比对 **TM-score = 0.88，RMSD = 2.55 Å** | ωRNA 空间叠合度较低（TM-score = 0.33，RMSD = 3.51 Å），归因于柔性区未解析及 RNA 预测局限 |
| **ωRNA 骨架与极简化** | 全长骨架 vs `ΔD1238` | 全长骨架坐标 **-178 至 -7 nt**（含 D1–D8 茎环）；删除溶液暴露区 **D1/D2/D3/D8**，保留蛋白接触核心区 **D4–D7** 构成 `ΔD1238` | `ΔD1238` 在 10-nt 激活中活性无损；20-nt 切割中活性微降 **3.47%**，可被 N-Sso7d 完全补偿并反超 |
| **向导 RNA 与 TAM 约束** | TAM 序列与向导长度 | **5'-TTAT-3'**（4 bp）；**10 nt**（无切割调控模式）↔ **20 nt**（切割/HDR/ABE 模式）；10-nt 激活偏好高 GC（**60%–80%** > 20%–50%） | 相比 ISDra2 的 5-bp `TTGAT`，靶向位点在 *CFTR*（3427 vs 571，**6.00×**）、*PCSK9*（172 vs 52，**3.3×**）、*TP53*（121 vs 18，**6.7×**）大幅扩展 |
| **增强域与连接肽优化** | 辅助 DNA 结合域与 Linker | N 端融合嗜热古菌 *Sulfolobus solfataricus* **Sso7d**（N 端显著优于 C 端）；TnpB–VPR 间优选 **33 aa** 柔性连接肽（V1 版本） | N-Sso7d 使多内源位点 Indel 效率提升 **1.57 ± 0.08×**；载体激活模块同时包含 **FUS-IDR** 相分离结构域 |
| **转录调控定量效率** | 质粒/rAAV 激活与抑制 | 质粒激活 *HBG*：SPH 较 VPR 提 **2.30 ± 0.33×**，VPR-SPH 提 **3.95 ± 0.29×**；*IFNG*（VPR-SPH）最高达 **358.42 ± 52.93-fold**；rAAV 激活 *HBG* 达 **8.7-fold**（较 CasMini-VPR 高 **2.70×**）；抑制 *HBG*（N-Sso7d-DNMT3L-TnpB-KRAB-MeCP2）降至 **0.58-fold** | 测试涵盖 *HBG*、*IFNG*、*CD2*、*HBB*、*CXCR4* 及 HEK293FT、U2OS、HeLa、K562 四种人源细胞系 |
| **基因编辑与 HDR 效率** | Indel 敲除与 *CFTR* ΔF508 HDR | 质粒编辑 9 个人类内源位点 Indel 达 **~5%–36%**（如 *EMX1* ~35%、*TET1* ~31%、*APOB-1* ~27%）；鼠源 NIH3T3 有效；*CFTR* ΔF508 HDR（End-TM 线性化供体）达 **0.61 ± 0.35%**（T1）与 **1.37 ± 0.31%**（T10） | 10-nt 向导在所有 9 个位点及体外 RNP 切割实验中均为 **0%（背景水平）** |
| **腺嘌呤碱基编辑（ABE）** | `dTnpB(D187A)-ABE` | 有效窗口：**TAM 下游 3–12 bp**；*HEK1* 4 个位点 A→G 转化率最高达 **~19.8%**（Target4 A8，C-term）与 **~14.1%**（Target2 A4，C-term）；整体上 N-term 融合在多数位点更优 | 仍存在编辑窗口偏宽（最高延展至 A14）的局限，需后续 linker 与脱氨酶改造 |
| **单 AAV 包装与体外性能** | rAAV-DJ（MOI $1\times10^4$ vg/cell） | AIO rAAV（N-Sso7d-TnpB + ΔD1238 ωRNA）编辑 *DNMT1*：**19.61 ± 1.01%**（Day 4，较拆分 SpCas9 高 **75.5×** / 图注 79.51×）与 **42.16 ± 3.96%**（Day 14，较拆分 SpCas9 高 **12.7×** / 图注 12.68×）；TnpB-VPR 表达盒 **< 4.7 kb** | 平行 AIO rAAV 对比（Day 14 *DNMT1*）：ISDge10 TnpB（~54%）远超 CasMini（~5.4%，**~10×**），略低于定向进化变体 eISDra2 TnpBd（~92%，1.69×） |
| **小鼠体内验证效率** | C57BL/6 雄鼠（HTVI / 尾静脉 rAAV） | HTVI 激活肝脏 dTomato：**2.13-fold**（Day 3，FACS）；HTVI 编辑 *Pcsk9*：**20.15-fold** vs NC（1 周，~0.34% Indel）；尾静脉单 AIO rAAV（$8.12\times10^{10}$ vg/只）编辑 *Pcsk9*：**1.73 ± 0.54%**（2 周）→ **12.44 ± 0.79%**（6 周） | 体内 rAAV 血清型：**原文未报告**（体外使用 rAAV-DJ，体内仅写 rAAV）；长期器官毒性与免疫原性：**原文未报告** |
| **脱靶与特异性检测** | RNA-seq / 错配扫描 / WGS | 靶向 *HBG* 全转录组 RNA-seq（$R^2 = 0.99$/$0.98$）仅显著上调 *HBG1/2*，16 个全匹配预测 OT 无激活；*DNMT1* 错配扫描显示 TAM 近端（1–13 位）高度敏感；4 基因 ≤4 MM 预测 OT 仅 *RUNX1-2* OT8 见微弱信号（~0.8%）；*EMX1* 无偏 WGS 在靶 **41.67%**，0–20 MM 候选位点无确证脱靶 | 无偏 DSB 捕获法（如 GUIDE-seq/CHANGE-seq）及染色体重排检测：**原文未报告** |

## 3. 核心分子机制深度拆解

### 3.1 ωRNA 向导长度介导的“变构分子开关”机制

> [!tip] 机制直觉类比
> 可将野生型 ISDge10 TnpB 视为一把带有**“深度插销联锁装置”的精密液压剪**。当插入 **10-nt 截短向导**这把“半长钥匙”时，它足以驱动核酸酶精准咬合靶 DNA（形成稳定但较短的 R-loop 异源双链），却无法触及触发 RuvC 催化钳闭合的内部力学止点，因此剪刀被牢牢锁死在“仅夹持、不剪切”的静默构象；而一旦换用 **20-nt 全长向导**这把“全长钥匙”，延伸的 RNA–DNA 异源双链会推动蛋白内部发生变构重排，将靶链与非靶链依次送入 RuvC 活性口袋（D187/D351），瞬间解锁双链断裂活性。

![c2p01_oh2026_mech1](../attachments/Zotero/ohDualmodeApplicationTranscriptional2026/c2p01_oh2026_mech1.webp)

> [!tip] 原理插图导读
> 本图从结构变构与功能输出双视角拆解了 ISDge10 TnpB 的双模式切换逻辑。左侧展示 10-nt 截短向导如何通过“异源双链长度不足”将 RuvC 催化口袋锁定在非活性状态，使野生型效应器安全承载 VPR/SPH 等转录调控模块；右侧展示 20-nt 全长向导如何触发 RuvC（D187/D351）变构激活以执行 NHEJ/HDR 编辑，以及在催化失活变体 `dTnpB(D187A)` 上偶联 TadA 实现 3–12 bp 窗口的 A→G 碱基转换。

这一机制的核心动力学与结构意义在于：**保留野生型蛋白催化中心比引入催化失活突变（D187A）更有利于转录激活**。作者在报告基因（Fig. 1D）与内源 *HBG* 位点（Supplementary Fig. S2F）均观察到，搭配 10-nt ωRNA 的野生型 `TnpB-VPR` 激活强度显著高于搭配 20-nt ωRNA 的 `dTnpB(D187A)-VPR`。作者推测，RuvC-I 催化天冬氨酸（D187）的丙氨酸置换虽然阻断了金属离子配位与磷酸二酯键水解，但同时扰动了 TnpB–ωRNA 复合物的局部构象动力学，削弱了其稳定驻留靶 DNA 的能力；相比之下，利用 10-nt 向导长度进行“变构门控”既维持了野生型蛋白最优的结合构象，又经体外 RNP 切割实验（Supplementary Fig. S5）证实彻底消除了内源性 DNA 切割活性。

```mermaid
flowchart TD
    A["ISDge10 TnpB 核心蛋白 (1173 bp / 识别 5'-TTAT TAM)"] --> B{"切换 ωRNA 3' 向导区长度"}
    B -- "10-nt 截短向导" --> C["形成短 RNA-DNA 异源双链 (R-loop 受限)"]
    C --> D["RuvC 催化中心未发生变构激活 (无 DSB)"]
    D --> E["融合 VPR / SPH / VPR-SPH: 可编程转录激活"]
    D --> F["融合 DNMT3L + KRAB-MeCP2: 可编程转录抑制"]
    B -- "20-nt 全长向导" --> G["形成完整 20-bp 异源双链 (触发变构重排)"]
    G --> H["WT TnpB (D187/D351 激活): 诱导 DSB"]
    H --> I["NHEJ 基因敲除 (Indel) / HDR 精准修复"]
    G --> J["dTnpB(D187A) + TadA: 单链 R-loop 脱氨"]
    J --> K["A→G 腺嘌呤碱基编辑 (TAM 下游 3-12 bp 窗口)"]
```

### 3.2 三步理性工程化架构：ωRNA 极简化、Sso7d 锚定与模块化拓展

> [!tip] 机制直觉类比
> 如果把天然 ISDge10 TnpB–ωRNA 复合物比作一台**初始版微型无人机**，它的机身虽小，却拖着过长的冗余天线（ωRNA 溶液暴露区 D1/D2/D3/D8），且在复杂染色质强风中的悬停抓地力不足。作者的三步工程化改造相当于：① 剪除不影响飞控芯片接触的冗余天线，保留直接贴合机身的 D4–D7 核心天线骨架（`ΔD1238`）；② 在机头（N 端）加装一枚轻量级万向磁吸爪（嗜热古菌非特异性 DNA 结合域 **Sso7d**），大幅增强对染色质双链 DNA 骨架的静态锚定；③ 通过一根 33 aa 的高弹性机械臂（V1 柔性连接肽）外挂不同任务载荷（VPR/SPH、KRAB-MeCP2、TadA），从而在单 AAV 载重红线内实现全能作业。

![c2p01_oh2026_mech2](../attachments/Zotero/ohDualmodeApplicationTranscriptional2026/c2p01_oh2026_mech2.webp)

> [!tip] 原理插图导读
> 本图系统归纳了 Oh et al. (2026) 对 ISDge10 TnpB 平台实施的三级递进工程化改造：（1）基于 RNAfold 最小自由能预测与 AF3 复合物界面分析，精准剔除不与蛋白直接接触的 D1/D2/D3/D8 茎环获得极简 `ΔD1238` 骨架；（2）将 Sso7d 融合于 N 端（显著优于 C 端），不仅将多内源位点 Indel 效率提升 1.57×，还完全逆转了 `ΔD1238` 带来的 3.47% 切割活性损失；（3）通过优化 33 aa 柔性连接肽（V1）实现激活、抑制、切割与碱基编辑四大功能模块的即插即用。

从分子互作细节来看，这一三步改造揭示了两条极具普适性的微型核酸酶工程规律：
- **RNA 骨架的功能分区**：AlphaFold3 复合物模型（Supplementary Fig. S3B–C）与系统缺失突变（Fig. 2C、Fig. 4C）高度一致——茎环 **D4、D5、D6、D7** 直接包绕并与 TnpB 蛋白表面形成氢键与静电接触，缺失任意一个均导致激活与切割活性断崖式崩塌；而 **D1、D2、D3、D8** 暴露于溶剂中，无直接蛋白接触，组合敲除后（`ΔD1238`）显著缩短了载体转录单元长度。
- **非特异性 DNA 锚定的位置极性与功能代偿**：Sso7d 融合于 N 端（`N-Sso7d-TnpB`）在质粒报告基因、内源转录激活及内源 Indel 切割三个维度均显著优于 C 端融合，提示 TnpB 的 N 端空间取向更贴近双链 DNA 磷酸骨架（或避免与 C 端效应域产生空间位阻）。更关键的是，在野生型 TnpB 中使用 `ΔD1238` 会使 *DNMT1* 切割活性微降 3.47%，而融合 N-Sso7d 后反而超越了“WT TnpB + 全长 ωRNA”的基线（Fig. 4C），证明外源非特异性 DNA 亲和力可有效补偿 RNA 骨架裁剪带来的构象熵增。

### 3.3 单 AAV 载量优势与 4-bp TAM 靶向空间扩展

![c2p01_oh2026_mech3](../attachments/Zotero/ohDualmodeApplicationTranscriptional2026/c2p01_oh2026_mech3.webp)

> [!tip] 原理插图导读
> 本图量化对比了 ISDge10 TnpB 与主流编辑系统的临床转化两大核心指标。左栏（A）以 4.7 kb rAAV 包装上限为基准线，直观呈现单载体 AIO TnpB 编辑器（核心基因 1173 bp）与 TnpB-VPR 激活器（< 4.7 kb）如何轻松规避 SpCas9 的双载体拆分损耗及 VPR 包装超限死结；右栏（B）展示 4-bp `TTAT` TAM 相比 5-bp `TTGAT` TAM 在三大疾病基因上的 3.3×–6.7× 靶点扩增，以及小鼠尾静脉单 rAAV 注射靶向内源 *Pcsk9* 从 2 周（1.73%）攀升至 6 周（12.44%）的持续体内编辑动态。

## 4. 正文全部 8 张核心 Figure 逐 Panel 深度拆解

### 4.1 Figure 1：ISDge10 TnpB 结构保守性与 ωRNA 向导长度双模式开关验证

![c2p01_oh2026_fig1](../attachments/Zotero/ohDualmodeApplicationTranscriptional2026/c2p01_oh2026_fig1.webp)

- **Panel A（双模式概念框架）**：清晰界定了三种操作模式——野生型 ISDge10 TnpB + 20-nt ωRNA 诱导 DSB；失活体 `dISDge10 TnpB (D187A)-TadA` + 20-nt ωRNA 执行 A→G 碱基编辑；野生型 `ISDge10 TnpB-VPR-FUS IDR` + 10-nt ωRNA 在无切割前提下驱动转录激活。
- **Panel B（三维结构叠合与活性中心定位）**：将 AlphaFold3 预测的 ISDge10 TnpB（橄榄绿）与已解析的 ISDra2 TnpB 晶体/电镜结构（青色，图注标 PDB: 8H1J，正文亦对照 PDB: 8BF8）叠合。尽管二者序列一致性仅 **41.5%**，整体折叠高度保守（**TM-score = 0.827**）。放大框精准标注了催化残基对应关系：ISDge10 的 **D187 / D351** 与 ISDra2 的 **D191 / D361** 空间位置完全重合。
- **Panel C（AlphaFold3 置信度评估）**：按 [[局部距离差异测试置信度|pLDDT]] 着色，绝大部分核心催化与核酸结合结构域处于深蓝高置信区（$\text{pLDDT} > 90$），仅柔性末端环区置信度偏低，支持基于结构开展位点理性设计。
- **Panel D（向导长度梯度扫描的互补“跷跷板”效应）**：
  - *实验设计*：以 `CMV-TnpB-Linker-VPR-FUS IDR-T2A-EGFP` 与 `U6-ωRNA` 构建 AIO 质粒，共转染上游含 `TTAT GGGCTGTTGTCAGACCCAAC` 靶序列的 `miniCMV-dTomato` 报告质粒；同一靶序列同时存在于 HEK293FT 内源基因组中，从而在同一细胞体系内同步测定“质粒荧光激活（代表 DNA 结合）”与“基因组 Indel 频率（代表 DNA 切割）”。
  - *定量结果*：当向导长度由 20 nt 逐级缩减至 8 nt（步长 2 nt）时，内源 Indel 频率呈对数级骤降——20 nt（~6%–7%）、18 nt（~5%）、16 nt（~5%）维持高切割，14 nt 骤降至 ~1%，12 nt 降至 ~0.08%，至 **10 nt 与 8 nt 时完全回落至阴性对照/D187A 本底水平（~0.04%）**；与此同时，dTomato 平均荧光强度自 14 nt 起显著攀升，在 **10 nt 达到峰值**（72 h 约 1.5–1.6，显著高于 20 nt 组且高于 `dTnpB D187A + 20 nt` 组的 ~1.0）。该互补曲线首次在 ISDge10 TnpB 中确立了 **10 nt = 纯结合调控、20 nt = 高效切割** 的工程阈值。

### 4.2 Figure 2：ωRNA 二级结构域扫描、极简化改造（`ΔD1238`）与 GC 偏好性

![c2p01_oh2026_fig2](../attachments/Zotero/ohDualmodeApplicationTranscriptional2026/c2p01_oh2026_fig2.webp)

- **Panel A–B（ωRNA 骨架分区与二级结构预测）**：通过 RNAfold 最小自由能预测，将 178 nt 的 ωRNA 骨架（-178 至 -7 nt，后接 `GUGUCAA` 过渡序列及 10/20 nt 3' 向导）划分为 8 个独立发夹/配对结构域 **D1–D8**。设计遵循“按完整发夹单元裁剪”而非随机截断的策略，避免破坏邻近茎环的热力学稳定性。
- **Panel C（系统缺失突变体的双指标筛选）**：在 10-nt 向导背景下，单独删除 D1、D2、D3、D8 或组合删除 `ΔD12`、`ΔD123`、`ΔD1238` 均维持甚至略微提升 dTomato 激活信号（其中 `ΔD3`、`ΔD8`、`ΔD1238` 均达 $P < 0.0001$）；而删除 **D4、D5、D6 或 D7** 中任一结构域均使激活活性回落至无统计学差异（ns）水平。底部对数坐标 Indel 柱状图证实，所有 10-nt 截短骨架变体均无切割活性（~0.05%–0.2% 背景噪声），仅 20-nt WT 对照产生 ~6%–7% Indel。
- **Panel D（内源 *HBG* 位点验证）**：在人类内源 *HBG* 基因启动子区 4 个位点（T1–T4）上，极简骨架 `ΔD1238`（10 nt）与全长 WT ωRNA 的 mRNA 激活倍数无统计学差异（ns，均约 2–5 倍），验证了 `ΔD1238` 在真实染色质上的功能等价性。
- **Panel E（10-nt 向导的 GC 含量效应）**：箱线图对比低 GC（20%–50%）与高 GC（60%–80%）靶点，高 GC 组的中位 mRNA 激活倍数显著更高。`[背景补充]` 这与热力学原理高度吻合：在向导长度压缩至 10 nt 后，G·C 三氢键配对对维持短 R-loop 异源双链的解链温度（$T_m$）和结合驻留时间起到决定性作用。

### 4.3 Figure 3：Sso7d 融合增效、复合激活域（VPR-SPH）与全转录组特异性评估

![c2p01_oh2026_fig3](../attachments/Zotero/ohDualmodeApplicationTranscriptional2026/c2p01_oh2026_fig3.webp)

- **Panel A–C（Sso7d 融合方向筛选）**：将 *S. solfataricus* 来源的 Sso7d 分别融合至 TnpB-VPR 的 N 端或 C 端。无论在 *DNMT1* 荧光报告体系（Panel B，N-Sso7d 约 3.2× vs C-Sso7d 约 2.7× vs 无 Sso7d 约 1.4×）还是在内源 *HBG* 位点（Panel C，N-Sso7d 达 ~16.5×，而 C-Sso7d 仅 ~3.3×，无 Sso7d 仅 ~2.5×），**N 端融合均展现出压倒性优势**，说明染色质靶标对 Sso7d 的空间取向极为敏感。
- **Panel D（多内源基因普适性）**：在 *HBG*、*IFNG*、*CD2* 三个内源基因的多个 TSS 近端位点上，`TnpB-VPR_N-Sso7d + ωRNA ΔD1238` 一致超越未融合版本（如 *HBG_T4* 达 ~38×、*IFNG_T2* 达 ~11×、*CD2_T2* 达 ~5.5×）。
- **Panel E–G（效应域升级为 SPH 与 VPR-SPH 及位点平铺效应）**：
  - 将 VPR 替换为 **SPH**（10×GCN4 表位通过 P2A 招募 scFv-p65-HSF1）或串联为复合激活器 **VPR-SPH** 后，*HBG* 激活效率分别较 VPR 进一步提升 **2.30 ± 0.33×**（达 ~43×）和 **3.95 ± 0.29×**（达 ~82×）；在 *IFNG* 位点，VPR-SPH 更是实现高达 **358.42 ± 52.93-fold** 的强效上调（Panel F）。
  - *IFNG* 启动子区 7 个位点（T1–T7）的平铺扫描（Panel G）揭示了强烈的位置依赖性：仅 T2 产生剧烈激活（~250×），其余位点（T1、T4–T7）响应微弱，反映出染色质可及性与核小体定位的强约束。
- **Panel H–I（全转录组与全匹配预测位点脱靶分析）**：
  - 全转录组 RNA-seq 散点图（Panel H）显示，靶向 *HBG* 时 `N-Sso7d-TnpB-VPR`（$R^2 = 0.99$）与 `N-Sso7d-TnpB-VPR-SPH`（$R^2 = 0.98$）几乎未引起全局转录组扰动，仅目标基因 ***HBG1*** 与 ***HBG2*** 显著脱离对角线大幅上调。
  - 针对人类基因组中 TSS 附近含有与 *HBG* 靶点**完全相同 14-bp 序列**（`TTAT TCTTCATCCC`）的 16 个非靶基因（OT1–OT16，包括 *PPP2R2B*、*CTNNB1*、*IL5RA* 等），RT-qPCR 检测显示全部 16 个位点的相对表达均维持在 ~1.0 倍本底水平（Panel I），无脱靶激活。不过正文同时指出，靶向 *IFNG* 时 VPR-SPH 会伴随下游/共表达基因上调（Supplementary Fig. S8），提示超强激活域在特定通路基因上存在级联共激活效应。

### 4.4 Figure 4：20-nt 向导恢复 DNA 切割与 *CFTR* ΔF508 疾病模型 HDR 构建

![c2p01_oh2026_fig4](../attachments/Zotero/ohDualmodeApplicationTranscriptional2026/c2p01_oh2026_fig4.webp)

- **Panel A–C（20-nt 切割模式下的 ωRNA 骨架依赖性与 Sso7d 补偿）**：恢复 20-nt 向导后，在 *DNMT1* 位点重复 D1–D8 缺失实验。结果与激活模式高度镜像：D4–D7 为绝对必需区（缺失后 Indel 归零），D1–D3 与 D8 为非必需区。关键发现是：**单纯 WT-TnpB 搭配 `ΔD1238` 会使切割活性下降 3.47%（由 ~10% 降至 ~6.5%），而融合 N-Sso7d 后直接跃升至 ~18%，不仅完全补偿了骨架裁剪的损失，还显著超越了“WT TnpB + 全长 ωRNA”的 ~14%**。
- **Panel D–E（切割模式 Sso7d 位置比较）**：在 *DNMT1* 位点，`N-Sso7d-TnpB`（~11.4%）同样显著优于 `C-Sso7d-TnpB`（~10.4%）与未融合 `TnpB`（~7.6%）。
- **Panel F–G（9 个人类内源位点的双模式切换与 N-Sso7d 增效）**：在 *APOB-1*、*APOB-2*、*EMX1*、*TET1*、*RUNX1-1*、*RUNX1-2*、*DNMT3b*、*HPRT1*、*AAVS1-T1* 及 *DNMT1* 等位点上，20-nt `ΔD1238` ωRNA 诱导高达 **15%–36%** 的 Indel，而同位点 10-nt ωRNA 全部归零（Panel F）。跨位点汇总显示，N-Sso7d 融合带来平均 **1.57 ± 0.08-fold** 的编辑效率提升（Panel G）。
- **Panel H–L（囊性纤维化 *CFTR* ΔF508 精准 HDR 建模）**：
  - 在 *CFTR* F508 突变位点上下游平铺筛选 10 条 ωRNA（T1–T10，Panel H–I），选定距突变仅 8 nt 的 T1（Indel ~17%）和距突变 594 nt 的最高效位点 T10（Indel ~23%）。
  - 构建同源臂两侧内嵌靶标切割位点的质粒供体 `Donor(End-TM)`，使供体 DNA 在细胞内被 TnpB 同步线性化以提高同源重组效率（Panel J）。深度测序显示，线性化供体显著提升了精准 CTT 三碱基缺失（ΔF508）的 HDR 效率，在 T1 与 T10 分别达到 **0.61 ± 0.35%** 与 **1.37 ± 0.31%**（Panel K）；Panel L 展示了代表性的精准 HDR、HDR+Indel 及纯 Indel 等位基因测序峰图。

### 4.5 Figure 5：基于失活 dTnpB(D187A) 的腺嘌呤碱基编辑器（dTnpB-ABE）

![c2p01_oh2026_fig5](../attachments/Zotero/ohDualmodeApplicationTranscriptional2026/c2p01_oh2026_fig5.webp)

- **Panel A（双构型设计）**：在 `N-Sso7d-dTnpB(D187A)`（配 20-nt `ΔD1238` ωRNA）的 N 端或 C 端融合 [[腺嘌呤脱氨酶|TadA]]，分别构建 `dTnpB-ABE (N-term)` 与 `dTnpB-ABE (C-term)`。
- **Panel B（4 个 *HEK1* 内源位点的编辑窗口与构型偏好）**：
  - *HEK1-Target1*：呈现较宽的编辑区间（A3–A14 均活跃），N-term 在 A5 达峰值 ~7.5%（C-term 约 5.3%）。
  - *HEK1-Target2*：高活性集中于 A4–A10（C-term 峰值 ~14.1% @ A4；N-term ~12.2% @ A4），A12 后断崖式下降至零。
  - *HEK1-Target3*：N-term 在 A2–A12 呈现显著编辑（峰值 ~5.5% @ A4–A5），而 C-term 活性极低（< 1.5%）。
  - *HEK1-Target4*：出现高度局域化的单峰——C-term 在 **A8 位点高达 ~19.8%**（N-term 仅 ~5.9%）。
  - *综合工程结论*：有效 A→G 编辑窗口稳定位于 **TAM 下游 3–12 bp**；整体而言 N-term 构型在多数位点具有更广的适用性，而特定序列上下文（如 Target4 A8）下 C-term 可实现近 20% 的高聚焦编辑。窗口偏宽（易产生旁观者编辑）是该版本明确待改进的方向。

### 4.6 Figure 6：单碱基错配扫描、预测脱靶验证与无偏全基因组测序（WGS）

![c2p01_oh2026_fig6](../attachments/Zotero/ohDualmodeApplicationTranscriptional2026/c2p01_oh2026_fig6.webp)

- **Panel A（与 SpCas9 在 *DNMT1* 共享位点的单碱基错配容忍度直面对比）**：
  - 设计同时兼容 5'-`TTAT` TAM（ISDge10 TnpB）与 3'-`TGG` PAM（SpCas9）的共享靶序列 `TTAT GGGCTGTTGTCAGACCCAAC TGG`，逐位引入单个错配碱基。
  - **鲜明的极性反转与保真度差异**：SpCas9 仅在靠近 3'-PAM 的种子区（第 2、8 行）敏感，而在 5' 远端（第 17–21 行）高度容忍错配（归一化活性甚至达 1.0–2.4×）；反观 ISDge10 TnpB，在靠近 5'-TAM 的广阔核心区（第 9–21 行，即 TAM 下游第 1–13 位，尤其是第 4–13 位）表现出极强的错配不耐受性，单个错配即可使归一化活性骤降至 **0.01–0.15**，仅在 TAM 远端（第 2–7 行，即第 15–20 位）保留 0.6–0.85 的容忍度。
- **Panel B（4 个内源基因的 Cas-OFFinder 预测脱靶深度测序）**：针对 *DNMT1*（5 个 OT）、*RUNX1-2*（9 个 OT）、*TET1*（10 个 OT）和 *EMX1*（10 个 OT）中含 ≤4 个错配的候选脱靶位点进行靶向扩增子测序。除 *RUNX1-2* 的 OT8 检测到微弱信号（~0.8%）外，`N-Sso7d-TnpB` 与 `WT-TnpB` 在其余 33 个位点均与阴性对照（NC）无统计学差异，证明 **N-Sso7d 的非特异性 DNA 结合并未牺牲 TnpB 固有的高特异性**。
- **Panel C（*EMX1* 位点的无偏全基因组测序 WGS）**：在 Illumina NovaSeq X Plus 上进行 PCR-Free WGS 并扣除对照组变异，对全基因组 0–20 个错配的候选位点进行系统筛查。结果显示，在靶 *EMX1* 位点（`chr2: 72,933,408 (+)`，0 MM）突变读段占比高达 **41.67%**，而全基因组范围内未检出任何确证的脱靶编辑位点。

### 4.7 Figure 7：rAAV 体外递送及与 Split-SpCas9、CasMini、eISDra2 TnpBd 的横向基准评测

![c2p01_oh2026_fig7](../attachments/Zotero/ohDualmodeApplicationTranscriptional2026/c2p01_oh2026_fig7.webp)

- **Panel A–B（rAAV 转录激活与启动子优化）**：将 `N-Sso7d-TnpB-VPR` 与 `U6-ωRNA ΔD1238-HBG` 包装为双 rAAV-DJ 颗粒转导 HEK293FT 细胞（MOI $1\times10^4$ vg/cell）。采用紧凑型 **`miniCMV + bGH` 组合**时，*HBG* 激活达 **8.7-fold**，比 `CMV - bGH` 组合高 **10.18×**；而 `Split-SpCas9-VPR` 因超出 4.7 kb 包装限值根本无法成毒（标注 `N/A`）。
- **Panel C–D（单载体 AIO rAAV 编辑 vs 双载体 Split-SpCas9）**：`CAG-N-Sso7d-ISDge10 TnpB + U6-ωRNA ΔD1238-DNMT1` 完整装入单个 rAAV，在 Day 4 与 Day 14 分别实现 **19.61 ± 1.01%** 与 **42.16 ± 3.96%** 的 *DNMT1* Indel 效率，相较需 Npu 内含肽双 AAV 反式剪接的 `Split-SpCas9` 分别高出 **75.5 倍**（图注标 79.51×）和 **12.7 倍**（图注标 12.68×）。
- **Panel E–F（与微型 CRISPR 激活器 CasMini-VPR 的平行对比）**：在相同 rAAV 递送配置下，靶向 *HBG* 时 `N-Sso7d-ISDge10 TnpB-VPR` 的 mRNA 激活倍数显著高于基于 Cas12f 的 `CasMini-VPR`（**2.70×**，约 5.3-fold vs 2.0-fold）。
- **Panel G–H（与 CasMini、eISDra2 TnpBd 的单 AIO rAAV 编辑基准对比）**：在相同 AIO rAAV 包装条件下靶向 *DNMT1*：
  - `N-Sso7d-ISDge10 TnpB`：Day 4 约 18%，Day 14 约 **54%**；
  - `CasMini`：Day 4 约 1.3%（0.07×），Day 14 约 5.4%（0.10×），被 ISDge10 TnpB 领先约一个数量级；
  - `eISDra2 TnpBd`（2026 年经深度突变扫描改造的高活性 ISDra2 变体）：Day 4 约 58%（3.16×），Day 14 约 **92%**（1.69×）。
  - *客观评价*：该组头对头数据非常诚实——未经蛋白本体定向进化的野生型序列 `N-Sso7d-ISDge10 TnpB` 在绝对切割速率上尚不及深度进化的 `eISDra2 TnpBd`，但其 **4-bp `TTAT` TAM 带来了 3.3×–6.7× 的靶向密度优势**，且未来叠加蛋白本体定向进化具备巨大提升空间。

### 4.8 Figure 8：小鼠肝脏体内转录激活与单 AIO rAAV 持续基因编辑验证

![c2p01_oh2026_fig8](../attachments/Zotero/ohDualmodeApplicationTranscriptional2026/c2p01_oh2026_fig8.webp)

- **Panel A–B（HTVI 体内报告基因激活）**：通过 [[尾静脉高压水动力注射|HTVI]] 将 10 μg AIO `N-Sso7d-TnpB-VPR-SPH`（10-nt `ΔD1238` ωRNA）质粒与 10 μg dTomato 报告质粒共递送至 7 周龄雄性 C57BL/6 小鼠肝脏，第 3 天分离肝细胞流式检测（排除 DAPI+ 死细胞），dTomato+ 荧光信号较非靶向对照显著提升 **2.13-fold**。
- **Panel C–D（HTVI 体内内源 *Pcsk9* 编辑）**：水动力注射 10 μg `N-Sso7d-TnpB`（20-nt `ΔD1238` ωRNA）质粒，1 周后肝脏 gDNA 深度测序检出内源 *Pcsk9* Indel 较未处理对照提升 **20.15-fold**（绝对值约 ~0.34%，受限于质粒水动力转染的瞬时表达效率）。
- **Panel E–F（系统性单 AIO rAAV 体内 *Pcsk9* 持续编辑）**：向 6 周龄雄性 C57BL/6 小鼠尾静脉单次注射 $8.12 \times 10^{10}$ vg/只 的 AIO `rAAV-N-Sso7d-ISDge10 TnpB`（靶向内源 *Pcsk9*），在 2 周和 6 周分别获得 **1.73 ± 0.54%**（较 NC 高 10.06×）和 **12.44 ± 0.79%**（较 NC 高 62.84×，$n=2$）的肝脏编辑效率，证实单载体 rAAV 可在哺乳动物体内驱动随时间累积的持续性治疗靶点编辑。

## 5. 横向平台对比与工程局限性审视

### 5.1 代表性紧凑型与经典基因编辑平台综合对比

| 平台名称 | 分类与起源 | 核心蛋白长度 | TAM / PAM 约束 | 单 AAV 适配性 | 调控/编辑双模式开关 | 本研究实测核心特点 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **N-Sso7d-ISDge10 TnpB**（本文） | OMEGA 转座子核酸酶 | **1173 bp**（~390 aa）+ Sso7d | **5'-TTAT**（4 bp） | **极佳**（AIO 编辑与 VPR 激活均 < 4.7 kb） | **支持**（10 nt 调控 ↔ 20 nt 切割，无需 dTnpB 突变） | 靶向空间广（3.3–6.7× vs ISDra2）、TAM 近端高保真、rAAV 体外编辑 *DNMT1* 达 42%–54%、体内 *Pcsk9* 6 周达 12.44% |
| **eISDra2 TnpBd**（Thornton et al. 2026） | 工程化 OMEGA 转座子核酸酶 | `[背景补充]` ~408 aa | **5'-TTGAT**（5 bp） | **极佳**（AIO 单 AAV） | 原文未测试双模式 | 同条件 AIO rAAV 编辑 *DNMT1* 达 ~92%（1.69× vs ISDge10），但 5-bp TAM 显著限制可靶向位点 |
| **CasMini**（工程化 Un1Cas12f1） | V-F 型微型 CRISPR | `[背景补充]` 529 aa | `[背景补充]` 5'-TTTR | **良好**（AIO 单 AAV） | 常规依赖 dCasMini | 本研究平行对比中，rAAV 激活 *HBG* 低于 ISDge10 TnpB（2.70× 差距），AIO rAAV 编辑 *DNMT1* 仅 ~5.4% |
| **SpCas9** | II-A 型经典 CRISPR | `[背景补充]` 1368 aa（~4.1 kb） | **3'-NGG**（3 bp） | **差**（需 Npu 内含肽双 AAV 拆分；VPR 超限 N/A） | `[背景补充]` 14–15 nt 截短 sgRNA 亦可解耦 | 质粒高活性，但双 AAV 拆分后 Day 14 *DNMT1* 效率被单 AAV TnpB 反超 12.7 倍；5' 端错配容忍度高 |

### 5.2 审稿人视角：核心局限性与后续工程迭代方向

> [!warning] 客观局限性与风险边界
> 1. **体内编辑的绝对效力与样本量尚处早期验证阶段**：单 AIO rAAV 靶向小鼠 *Pcsk9* 在 6 周达到 12.44%（$n=2$），虽证实了体内可行性，但距离临床降脂所需的肝细胞高效敲除阈值（通常 > 40%–60%）以及 `eISDra2 TnpBd` 的高催化速率仍有差距，且文中未报告血浆 PCSK9 蛋白或血清胆固醇表型数据。
> 2. **蛋白本体尚未经过定向进化**：本文仅对 ωRNA 骨架与外源融合域（Sso7d、VPR、SPH、TadA）进行了模块化工程改造，ISDge10 TnpB 核心蛋白序列本身仍为野生型。作者在 Discussion 中明确指出，未来结合结构导向理性设计、深度突变扫描或蛋白语言模型（如 EVOLVEpro）改造核心蛋白，有望在不增大体积的前提下同步拉升催化效率。
> 3. **TAM 远端错配容忍与正交脱靶检测缺口**：Fig. 6A 明确显示 ISDge10 TnpB 对 TAM 远端第 15–20 位错配具有较高容忍度（0.6–0.85），尽管 *EMX1* 位点的 WGS 未检出显著脱靶，但 WGS 测序深度对低频（< 1%–5%）脱靶事件灵敏度有限，后续必须引入 GUIDE-seq / DISCOVER-seq 等全基因组无偏 DSB 捕获技术以及免疫原性评估。
> 4. **碱基编辑窗口偏宽与 HDR 效率偏低**：`dTnpB-ABE` 有效窗口跨度约 10 bp（3–12 bp，个别延展至 A14），旁观者编辑风险较高；*CFTR* ΔF508 HDR 效率最高仅 1.37%，尚不足以脱离筛选直接用于体内原位修复。

## 6. 高阶自测题（科研思维与工程决策检验）

> [!question] 问题 1（机制解析）：为何在转录激活任务中，作者优先选择“野生型 ISDge10 TnpB + 10-nt 截短 ωRNA”而非“催化失活 dTnpB(D187A) + 20-nt 全长 ωRNA”？请从构象动力学与工程应用场景两方面作答。
> > [!success]- 点击展开标准解析
> > 1. **构象动力学优势**：实验数据显示（Fig. 1D 及 Supplementary Fig. S2F），无论是质粒报告系统还是内源 *HBG* 位点，`WT TnpB-VPR + 10-nt ωRNA` 的激活效率均显著高于 `dTnpB(D187A)-VPR + 20-nt ωRNA`。原因在于 RuvC-I 催化中心 Asp187 突变为 Ala 虽然阻断了磷酸二酯键切割，却可能扰动了效应蛋白的局部构象稳定性与 DNA 结合驻留状态；而 10-nt 截短向导在保留完整野生型蛋白构象的同时，因 RNA–DNA 异源双链过短无法触发 RuvC 变构激活，经体外 RNP 切割与细胞深度测序证实彻底消除了 DSB。
> > 2. **工程双模式复用价值**：保留野生型催化核心意味着同一套蛋白表达模块无需重新设计或替换载体，只需在细胞内提供不同长度的 ωRNA（10 nt 或 20 nt），即可在同一平台上实现“无切割表观/转录调控”与“DNA 切割编辑”的灵活切换，甚至在多路复用场景下具备同时对基因 A 进行激活、对基因 B 进行敲除的潜力。

> [!question] 问题 2（实验排查与优化）：在对 ISDge10 TnpB 进行 ωRNA 极简化改造时，`ΔD1238` 骨架在 10-nt 转录激活模式下活性无损，但在 20-nt 基因编辑模式下却导致野生型 TnpB 的 *DNMT1* Indel 效率下降了 3.47%。这一差异背后的分子原因是什么？作者是如何通过蛋白质工程解决该矛盾的？
> > [!success]- 点击展开标准解析
> > 1. **分子机制差异**：转录激活仅需复合物与靶 DNA 形成稳定的结合态（非切割态），而 20-nt 介导的 DNA 切割还需要 RNP 复合物跨越更高的变构能垒，进入催化就绪态。虽然 D1/D2/D3/D8 不与 TnpB 蛋白直接接触（暴露于溶液中），但同时删去四个外周结构域可能轻微增加了 ωRNA 的构象熵或降低了 R-loop 延伸至催化激活态的动力学稳定性，因此在对构象要求更严苛的切割模式下暴露出 3.47% 的效率衰减。
> > 2. **蛋白质工程补偿方案**：作者在 TnpB 的 N 端融合了源自嗜热古菌 *Sulfolobus solfataricus* 的小型非特异性双链 DNA 结合域 **Sso7d**（`N-Sso7d-TnpB`）。Sso7d 通过静电作用非特异性锚定靶标附近的双链 DNA 骨架，大幅延长了 RNP 在靶位点的有效接触与驻留时间，不仅彻底补偿了 `ΔD1238` 带来的 3.47% 切割损失，反而使 `N-Sso7d-TnpB + ΔD1238` 的编辑效率显著反超“WT TnpB + 全长 ωRNA”（多内源位点平均提升 **1.57 ± 0.08-fold**），且未增加脱靶切割。

> [!question] 问题 3（工具选型与临床转化）：若某基因治疗项目计划采用单载体 rAAV 递送方案，对人类 *CFTR* 或 *TP53* 基因的特定致病突变附近进行敲除或碱基编辑，在 `N-Sso7d-ISDge10 TnpB`、`eISDra2 TnpBd` 与 `SpCas9` 之间应如何权衡选型？请结合本文定量数据给出决策逻辑。
> > [!success]- 点击展开标准解析
> > 1. **首先排除单 AAV 下的 SpCas9**：SpCas9 编码区约 4.1 kb，无法与启动子及 sgRNA 装入单个 4.7 kb rAAV；若采用 Npu 内含肽双 AAV 拆分，本研究证实其在 *DNMT1* 位点 Day 14 的编辑效率落后单 AAV `N-Sso7d-ISDge10 TnpB` 达 **12.7 倍**，且融合 VPR 等大功能域后彻底超出包装上限（N/A）。
> > 2. **在 `eISDra2 TnpBd` 与 `N-Sso7d-ISDge10 TnpB` 间按“靶点可用性优先、催化活性其次”分层决策**：
> >    - 若致病位点理想编辑窗口内恰好存在 5-bp `TTGAT` TAM，则优先选用 **`eISDra2 TnpBd`**，因其经定向进化优化后，在单 AIO rAAV 递送下的绝对切割活性更高（Day 14 *DNMT1* 达 ~92%，为 ISDge10 TnpB ~54% 的 1.69 倍）。
> >    - 若目标位点缺乏 `TTGAT` TAM，或需要高密度平铺筛选（如 *CFTR* ΔF508 精准修复、碱基编辑窗口对准或 TSS 精确定位调控），则 **`N-Sso7d-ISDge10 TnpB`** 具有不可替代的优势——其 4-bp `TTAT` TAM 在 *CFTR*（3,427 vs 571，**6.00×**）和 *TP53*（121 vs 18，**6.7×**）提供了数倍的靶向密度；且如需切换至 10-nt 无切割转录激活模式，本平台已完整验证了其单/双 rAAV 递送可行性与高转录组特异性。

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
