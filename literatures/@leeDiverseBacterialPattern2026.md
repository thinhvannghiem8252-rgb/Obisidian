---
title: Diverse bacterial pattern recognition receptors sense the core phage proteome
tags:
- Literature/GeneEditing
- prokaryotic-immunity/stand-ntpase
- prokaryotic-immunity/pattern-recognition
- phage-defense/avs-systems
- structural-biology/cryo-em
- host-factor/ef-tu
- genomics/defense-islands
authors:
- Hyunbin Lee
- Sofia Luengo-Woods
- Jianxiu Zhang
- Kira S. Makarova
- Yuri I. Wolf
- Collin Chiu
- Simone A. Evans
- Junyi Chen
- Haopeng Xiao
- Liang Feng
- Eugene V. Koonin
- Alex Gao
journal: Nature
year: 2026
published: '2026-09-17'
doi: 10.1038/s41586-026-10852-6
status: 精读完成
related: []
collections:
- 基因编辑/4. 原核抗噬菌体免疫与反防御机制
citekey: leeDiverseBacterialPattern2026
zotero-key: QEESXNWG
zotero_uri: zotero://select/library/items/QEESXNWG
---

# Diverse bacterial pattern recognition receptors sense the core phage proteome

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/QEESXNWG)
> - **PDF 附件**：[Lee 等 - 2026 - Diverse bacterial pattern recognition receptors sense the core phage proteome.pdf](file:///C:/Users/yang/Zotero/storage/DSAUS2KB/Lee%20%E7%AD%89%20-%202026%20-%20Diverse%20bacterial%20pattern%20recognition%20receptors%20sense%20the%20core%20phage%20proteome.pdf)
> - **Citekey**：`@leeDiverseBacterialPattern2026`

---

> [!abstract] 论文核心命题与突破概览
> 细胞内对外源分子的模式识别是横跨生命三域（细菌、古菌与真核生物）固有免疫的基石。在真核生物中，属于 [[信号转导多结构域ATP酶|STAND (Signal Transduction ATPases with Numerous Domains)]] 超家族的 [[NOD样受体|NLR (NOD-like receptors)]] 负责感知病原相关分子模式（[[病原相关分子模式|PAMPs]]）并寡聚化触发炎症或程序性细胞死亡。尽管细菌与古菌中同样富含 [[抗病毒STAND蛋白|Avs (Antiviral STANDs)]]，但此前仅明确 Avs1–4 识别噬菌体末端酶大亚基或门户蛋白。
>
> 斯坦福大学 Alex Gao 团队联合 NIH Eugene V. Koonin 团队与斯坦福 Liang Feng 团队，在本研究中实现了原核 [[模式识别受体|PRR (Pattern Recognition Receptor)]] 领域的里程碑式突破：
> 1. **全景进化版图**：系统挖掘 359,879 条代表性 STAND 序列（覆盖 589 个进化枝），鉴定出 **198 个高置信防御相关进化枝**与至少 **90 个高频且三维结构迥异的传感域家族**（684 个总结构簇），并发现与人类 SAMD9、凋亡体核心 [[凋亡蛋白酶激活因子1|Apaf-1]] 同源的细菌蛋白，以及在 STAND（Avs7）与非 STAND（[[防御相关Sirtuin 1|Dsr1]]、HEPN-RNase）间水平共享的双叶 [[四肽重复序列|TPR (Tetratricopeptide Repeat)]] 传感模块。
> 2. **三态冷冻电镜与宿主因子劫持新范式**：解析了 *Salmonella enterica* Avs7（SeAvs7）静息态（2.72 Å）、单体中间态（3.40 Å）与活性四聚体态（3.43 Å）三套高分辨结构，首次揭示细菌免疫受体以 **4:4:4 化学计量比**非破坏性招募高丰度宿主翻译延伸因子 **[[延伸因子Tu|EF-Tu]]**（开放非活性 GDP 构象）作为核心结构增强亚基，并阐明主衣壳蛋白（[[主衣壳蛋白|MCP]]）结合引发 30 Å 双叶钳合、C 端螺旋撞击解抑制与 90° NTPase 旋转四聚化的完整变构级联。
> 3. **覆盖有尾噬菌体核心蛋白质组的 14 个 Avs 家族**：构建 687 基因条形码筛选库与 4,360 对交互验证矩阵，一次性鉴定出 **Avs7、Avs8 与 Avs10–21** 共 14 个家族直接识别 **13 种保守有尾噬菌体核心结构与复制蛋白**（含 5 种首次报道触发细菌免疫的靶标），确立了**基于宏观三维折叠互补的结构模式识别**作为原核固有免疫的基础防御策略。

## 1. 文献元数据与核心工程参数速查

### 1.1 文献准确元数据与数据库登录号

| 字段 | 核对结果（源自 PDF 原文及 Methods） |
| :--- | :--- |
| **论文标题** | Diverse bacterial pattern recognition receptors sense the core phage proteome |
| **第一作者（共同一作）** | Hyunbin Lee*, Sofia Luengo-Woods*, Jianxiu Zhang* |
| **通讯作者与单位** | Alex Gao（`algao@stanford.edu`，Stanford University Department of Biochemistry & Department of Microbiology and Immunology）；合作团队含 Liang Feng（Stanford）、Kira S. Makarova / Yuri I. Wolf / Eugene V. Koonin（NIH/NLM） |
| **发表期刊与日期** | *Nature*（Received: 24 November 2024; Accepted: 26 June 2026; Online: 2026） |
| **DOI** | `10.1038/s41586-026-10852-6` |
| **PDB 原子模型登录号** | `9N00`（Apo SeAvs7，2.72 Å）；`9N01`（SeAvs7–ZL19 MCP–EcEF-Tu 单体中间态 Map G，3.40 Å）；`9YIX`（SeAvs7–ZL19 MCP–EcEF-Tu 蝴蝶形四聚体复合物 Map F，3.43 Å） |
| **EMDB 密度图登录号** | `EMD-48771`（Apo SeAvs7）；`EMD-48772`（单体 Map G）；`EMD-73001`（四聚体复合图 Map F）；`EMD-73003`（全局图 Map A，3.43 Å）；`EMD-73002`（局部图 Map B，4.01 Å）；`EMD-73006`（Map C，3.78 Å）；`EMD-73005`（Map D，3.77 Å）；`EMD-73004`（Map E，3.70 Å） |
| **质谱与基因组登录号** | PRIDE 蛋白质组学数据：`PXD079457`；帕洛阿尔托污水新分离噬菌体 Pal001–Pal013 基因组 GenBank：`PX985120–PX985132` |

### 1.2 全景 Avs 家族机制与工程参数总表

| 家族名称（别称） | 代表蛋白与来源菌株 | 尺寸 / 效应域类型 | 识别的噬菌体核心 PAMP | 识别核心区与 AF3 ipTM | 关键突变/消融与体外验证 | 活体 EOP 保护倍数（12 株大肠杆菌噬菌体） |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Avs7** | SeAvs7 (*S. enterica*); Se2Avs7 | 1,523 aa / [[Cap4核酸酶|Cap4]]（PD-(D/E)xK） | 主衣壳蛋白（MCP，HK97 折叠） | A-domain 五/六聚组装面 + P-domain + E-loop（Cryo-EM 3.43 Å; AF3 EF-Tu 界面 ipTM 0.85） | Cap4 Q60A/K62A、Δ2–225 失活；TPR 三重氢键突变 N1204A/Y1289A/N1361A 仍具活性；EF-Tu 界面突变体 II-1 至 III-2 呈梯度衰减；SEC 实证 4:4:4 组装 | 抗 9 株 *Drexlerviridae* 噬菌体最高达 $10^5\times$ |
| **Dsr1**（非 STAND） | EcDsr1 (*E. coli*) | 1,275 aa / SIR2（NAD⁺ 水解酶） | 主衣壳蛋白（MCP） | 共享 Avs7 同源双叶 TPR（301–1275 aa） | SIR2 催化突变 H166A 完全消除毒性与抗噬菌体活性 | 仅抗少数 *Drexlerviridae* 噬菌体（弱于 SeAvs7） |
| **Avs8**（PD-λ-4） | EcAvs8 (*E. coli*); KpAvs8 (*K. pneumoniae*) | ~1,000+ aa / Cap4 或类核酸酶 | 主衣壳蛋白（MCP） | MCP A-domain 组装界面（EcAvs8 ipTM 0.83） | KpAvs8 Walker A/B 基序退化（提示可能缺乏 ATPase 活性但仍可激活） | 强抗 T1、Pal008、Pal011 等（最高约 $10^4$–$10^5\times$） |
| **Avs10**（Erebus / Hypnos / bNACHT64） | EhAvs10 (*E. hormaechei*) | ~1,000+ aa / PD-DExK 核酸酶 | 主衣壳蛋白（MCP） | MCP A-domain 组装界面（Skarpretter MCP ipTM 0.75） | 效应域突变消除细胞死亡 | 广谱强抗 HdK1、T1、Pal011、T4、T2、Pal012、Pal013 等（最高约 $10^5$–$10^6\times$） |
| **Avs11** | CkAvs11 (*C. koseri*) | ~1,000+ aa / Cap4 核酸酶 | 门户蛋白（Portal） | 序列与结构完全独立于 Avs4；复合物模型未达 ipTM ≥ 0.7（Apo 呈自抑制构象） | 效应域突变消除细胞死亡 | 抗 ZL19（约 $10^4$–$10^5\times$） |
| **Avs12** | MsAvs12 (*Moraxella* sp.) | ~1,000+ aa / Mrr 核酸酶 | 门户接头蛋白（Portal adaptor）★新靶标 | 包绕单域球状折叠（PMBT57 1–236 aa，ipTM 0.81） | 效应域突变消除细胞死亡 | 12 株常规测序噬菌体中未见显著 EOP 下降（与其识别谱主要覆盖 N4-like/短尾噬菌体一致） |
| **Avs13** | MvAvs13 (*M. virescens*); HjAvs13 (*H. jincaotanensis*) | ~1,000+ aa / HNH 或类核酸酶 | 尾喷嘴蛋白（Tail nozzle）★新靶标 | 包绕球状核心（PhiV-1 1–792 aa，ipTM 0.81） | **体外 SEC 实证** MvAvs13 与 PhiV-1 尾喷嘴直接结合并发生寡聚化 | 12 株中未见强 EOP 下降（部分仅在 pBAD 共表达触发） |
| **Avs14** | AxAvs14 (*A. xenomutans*) | ~1,000 aa / Mrr 核酸酶 | 头-尾连接蛋白（Head–tail connector）★新靶标 | 包绕球状核心（Pal009 1–117 aa，ipTM 0.91） | 效应域突变消除细胞死亡 | 强抗 T1、Pal010 等（最高约 $10^5\times$） |
| **Avs15** | ApAvs15 (*A. pittii*) | ~1,000 aa / 类核酸酶 | 尾终止蛋白（Tail terminator）★新靶标 | 包绕球状核心（HK97 1–115 aa，ipTM 0.87） | 效应域突变消除细胞死亡 | 抗 Pal008（约 $10^2$–$10^3\times$），对 PhiV-1 等呈小斑表型 |
| **Avs16** | CsAvs16 (*C. sphaeroides*) | ~1,000+ aa / Mrr 核酸酶 | 尾管蛋白（TTP） | 尾管六聚环堆叠界面保守 **β-发夹**（ZL19 96–218 aa，ipTM 0.75） | 核心序列一致性低至 4%–12% 仍广泛触发 | 广谱强抗 HdK1、T1、Pal008、Pal011 等（最高约 $10^5\times$） |
| **Avs17** | KpAvs17 (*K. pneumoniae*) | ~1,000+ aa / Cap4 核酸酶 | 尾组装伴侣（TAC） | 程序性移码共享 N 端短核心（Pal009 1–120 aa，ipTM 0.80–0.82） | 截短实验证实仅表达 TAC short（1–120/142/157 aa）即充分且必要 | 强抗 HdK1、T1 等（最高约 $10^5\times$） |
| **Avs18** | SeAvs18 (*S. enterica*) | ~1,000+ aa / Cap4 核酸酶 | 卷尺蛋白（TMP）★新靶标 | 中央 ~130 aa 保守 α-螺旋段（Mu 62–196 aa，ipTM 0.74–0.77） | 截短实验证实仅 TMP⁶²⁻¹⁹⁶ 充分激活，N 端（1–61）与 C 端（197–690）无活性 | 抗 T5、Pal013 等（约 $10^2$–$10^3\times$） |
| **Avs19** | EcAvs19 (*E. coli*) | ~1,000+ aa / Cap4 核酸酶 | A 家族 DNA 聚合酶 | 聚合酶核心域（PhiV-1 234–704 / T5 362–855 / Pal009 250–763）；复合物模型未达 ipTM ≥ 0.7 | 催化失活突变体（D475A / D527A / D412A）**仍完全激活**；Exo/UDG 域无活性 | 抗 PhiV-1、Pal010 等（最高约 $10^3$–$10^4\times$） |
| **Avs20** | KpAvs20 / Kp2Avs20 (*K. pneumoniae*) | ~1,000+ aa / Cap4 核酸酶 | 引物-解旋酶 & RecA（RecA 型 ATPase 域） | 共享 RecA 型 ATPase 折叠（HdK1 RecA ipTM 0.82; T4 gp41 ipTM 0.76） | **体外 SEC 实证** KpAvs20–HdK1 RecA 寡聚；催化死突变（D109A / D467A / D311A）仍强烈激活 | 极广谱强抗 HdK1、Pal011、T4、T2、Pal012、Pal013 等（最高 $10^5$–$10^6\times$） |
| **Avs21** | KpAvs21 (*K. pneumoniae*) | ~1,000+ aa / NERD 核酸酶 | 单链 DNA 退火蛋白（SSAP） | 跨 **ERF 与 RecT** 两大无序列同源家族的 N 端 ssDNA 结合域（ipTM 0.70–0.71） | 截短证实 ERF¹⁻¹²⁵ 与 RecT¹⁻¹⁹⁴ 充分激活，CTD 无活性（在 Stbl3 菌株中测定） | 抗 T1（最高约 $10^5\times$），Pal008 呈小斑表型 |
| **Avs22–24 / bNACHT20** | EcAvs22–24, Ec-bNACHT20 | ~1,000+ aa / SIR2, HEPN, 金属磷酸酯酶等 | **原文未报告**（600 基因库未检出单基因触发因子） | Apo AF3 模型已解析（ED Fig. 10e–h） | 待进一步解析（可能涉及宿主因子扰动或非蛋白/多亚基信号） | 显著抗多株噬菌体（最高达 $10^5$–$10^6\times$） |

> [!info] 关于噬菌体逃逸突变谱的客观标注
> 本文核心策略为**正向高通量条形码共表达筛选（合成致死）+ 截短/点突变验证 + 跨谱系同源体交互矩阵**，未开展传统传代筛选以获取天然噬菌体逃逸突变体谱（**逃逸突变谱：原文未报告**）。相反，作者通过定点突变 SeAvs7–MCP 界面的 3 个氢键残基（N1204A/Y1289A/N1361A）及跨低序列一致性同源体测试，从机制上解释了为何宏观三维折叠识别能赋予系统极高的抗逃逸鲁棒性。

## 2. 原核防御相关 STAND 超家族的系统发育全景与传感域模块化

> [!tip] 机制直觉类比：模块化工业安防底盘与可热插拔传感器探头
> 如果将细菌的 STAND 免疫蛋白比作一套高度标准化的**工业安防报警系统**：中央的 STAND NTPase 域是“精密机械继电器与放大器”，N 端效应域是“执行终端”（如碎纸机 Cap4 核酸酶、断电开关 SIR2 NAD⁺ 水解酶或剪断通信线的 HEPN 核糖核酸酶），而 C 端长达 400–1,000+ 个氨基酸的超大传感域则是“三维轮廓光学扫描探头”。本研究发现，细菌不仅演化出了至少 90 种截然不同的探头形状，甚至还能把同一个探头（如 Avs7 双叶 TPR）直接从 STAND 底盘上拆下来，热插拔安装到完全没有继电器的 SIR2（Dsr1）或 HEPN 终端上，依然能精准识别噬菌体衣壳蛋白并拉响警报。

![c4p07_lee2026_prr_mech1](../attachments/Zotero/leeDiverseBacterialPattern2026/c4p07_lee2026_prr_mech1.webp)

> [!tip] 原理插图导读（原理图 1）
> 本图浓缩了 Lee et al. (2026) 的计算基因组学与结构进化主线：**Panel A** 展示了从 656 个种子蛋白出发，经两轮宽松 PSI-BLAST、MMseqs2 层次聚类、DefenseFinder 基因邻域统计与 Foldseek 三维结构聚类，最终收敛出 198 个高置信防御进化枝与 ≥90 个高频传感域家族的定量漏斗；**Panel B** 总结了原核 STAND 三联体架构及四大跨界保守三维传感折叠（TPR 重复、细菌 Apaf-1 WD40 β-螺旋桨、FGE-硫酸酯酶样折叠、SAMD9 样折叠）；**Panel C** 揭示了 Avs7 双叶 TPR 传感域在 SeAvs7、EcDsr1 与链霉菌 HEPN-RNase 三类异源防御系统中的模块化共享机制。

### 2.1 两步法系统发育挖掘与防御富集判据（Fig. 1 深度拆解）

为了突破原核 STAND 序列高度分化的检索瓶颈，研究团队采用了一套极其严谨的两步法计算管线：
1. **种子构建与超大规模扩增**：以 656 个涵盖已知 NACHT/Avs 及防御岛邻近 STAND 的种子蛋白（含 659 个 NTP 结合域）为起点，针对 NCBI `clustered_nr` 数据库进行两轮宽松 PSI-BLAST，共捕获 **1,708,335 条蛋白中的 1,750,195 个 NTP 结合域**。经 MMseqs2 聚类（75% 序列一致性、67% 覆盖度）并剔除 ABC 转运体、腺苷酸激酶和 Clp 蛋白酶等远缘 P-loop 杂音后，最终保留 **359,879 条代表序列**，经 FastTree（WAG + Gamma 模型）构树并在距叶尖深度 2.0 处切割为 **589 个 STAND 进化枝**。值得注意的是，尽管种子中并未全面纳入真核序列，该检索仍灵敏地回收了动植物 NLR（如动物 NAIP/NLRC4/NOD1/NOD2/NLRP/Apaf-1 与植物 ZAR1/RPM1/NRC4/ADR1/NRG），验证了算法的高灵敏度。
2. **双重防御关联评分**：若某一进化枝满足以下任一高置信标准即被归类为防御相关枝：① **效应域判据**：≥50% 代表序列携带已知免疫效应域（PSI-BLAST 注释 CDD，共 86 枝）；② **防御岛邻域判据**：利用 DefenseFinder 统计 5 kb 基因组邻域内已知抗噬菌体基因的出现频率，以随机非防御基因背景概率 $p_0 = 0.0153$ 执行单侧二项分布检验，$P \le 0.0001$（共 131 枝）。两者并集最终确立 **198 个高置信防御相关 STAND 进化枝**（包含 CRISPR 相关 STAND 与原噬菌体编码的 STAND）。

![c4p07_lee2026_prr_fig1](../attachments/Zotero/leeDiverseBacterialPattern2026/c4p07_lee2026_prr_fig1.webp)

- **Fig. 1a**：展示 STAND NTPase 典型的“N 端效应域—中央 STAND NTPase—C 端传感域”三联体结构域组合多样性，涵盖 359,879 条代表序列。
- **Fig. 1b**：589 个 STAND 进化枝的最大似然系统发育树。外圈清晰呈现了防御相关枝（黑色标记）与非防御枝（灰色，如转录调控因子 MalT/AfsR/GutR、端粒酶相关蛋白 TEP1 与初级纤毛蛋白 NPHP3）彼此高度交错的格局，表明 STAND 超家族在漫长演化中经历了频繁的“免疫 ↔ 非免疫”功能切换。
- **Fig. 1c–d**：从 198 个防御枝中提取 34,990 条长度 $\ge 400\text{ aa}$ 的 C 端传感域，经 MMseqs2（1,479 序列簇）与 AlphaFold3 + Foldseek 聚类（80% 覆盖度、$E \le 10^{-10}$、$\text{TM-score} \ge 0.40$）得到 **684 个三维结构簇**（其中 90 个高频簇满足成员数 $\ge 5$ 且防御枝占比 $\ge 25\%$）。尽管 TPR 样 α-螺旋重复占据绝对主流，但 Fig. 1c 展示了 STAND 枝 194（簇 49）的 **FGE-硫酸酯酶样传感域**（对标 PDB `1Y1E`），Fig. 1d 展示了 STAND 枝 327（簇 144）与真核凋亡体核心 **Apaf-1（PDB `3JBT`）高度同源的 WD40 β-螺旋桨传感域**——蓝细菌中此类细菌 Apaf-1 同源物常在 N 端直接融合类半胱天冬酶蛋白酶（省去了真核通过 CARD 域招募 procaspase-9 的中间步骤），呼应了多细胞原核生物与真核生物固有免疫的深度演化关联。

### 2.2 Avs7 与 Dsr1 跨系统共享 MCP 传感域的发现（Fig. 2 深度拆解）

作者首先锁定了高频且跨多 STAND 进化枝水平转移的 **Avs7** 家族（与至少 20 种不同 N 端效应域相连）。通过 PSI-BLAST 深度检索共获得 9,097 条含 Avs7 传感域的蛋白，意外发现它不仅存在于 STAND 家族中，还被完全缺乏 STAND NTPase 域的独立防御系统——包括 **Dsr1**（N 端为耗竭细胞内 $\text{NAD}^+$ 的 SIR2 结构域）以及链霉菌的 **HEPN-RNase** 蛋白所共享（Extended Data Fig. 2）。AlphaFold3 建模显示，SeAvs7（1,523 aa）、EcDsr1（1,275 aa）与链霉菌 HEPN 蛋白（1,089 aa）的传感域均折叠成高度一致的**锐折双叶（bilobed）TPR 架构**。

![c4p07_lee2026_prr_fig2](../attachments/Zotero/leeDiverseBacterialPattern2026/c4p07_lee2026_prr_fig2.png)

- **Fig. 2a**：大肠杆菌 BW25113 蚀斑实验表明，SeAvs7 对 *Drexlerviridae* 科噬菌体 ZL19 与 T1（以及 Extended Data Fig. 3a 中的其余 7 株噬菌体，共 9 株）提供强力防御，而 EcDsr1 仅对少数噬菌体有效。
- **Fig. 2b**：在 T1 噬菌体感染（MOI = 2，30 min）条件下，对 TwinStrep 标签化 SeAvs7 野生型（WT）与传感域缺失体（$\Delta\text{TPR}$，$\Delta 561\text{–}1523$）进行亲和下拉与 TMTpro-16 蛋白质组学定量（PRIDE `PXD079457`）。SDS–PAGE 与火山图（Extended Data Fig. 3c,d）共同揭示了两个极显著富集的结合蛋白：**T1 主衣壳蛋白（T1 ST47 / MCP）**与**宿主大肠杆菌翻译延伸因子 Tu（EcEF-Tu）**。
- **Fig. 2c–d**：为进行无偏遗传验证，团队构建了覆盖 ZL19 噬菌体全基因组 73 个基因的阿拉伯糖诱导（pBAD）20-nt 唯一条形码文库。共表达合成致死筛选显示，在整个噬菌体基因组中，**仅有 MCP 单基因**能同时触发 SeAvs7 与 EcDsr1 介导的剧烈细胞死亡（耗竭倍数 $\ge 1,000\times$）；而催化失活 SeAvs7 Cap4 核酸酶（`Q60A/K62A` 或 $\Delta 2\text{–}225$）或 EcDsr1 SIR2 域（`H166A`）均完全消除毒性与防御（Extended Data Fig. 3g,j），排除了“仅靠扣押 EF-Tu 导致细胞死亡”的假说。
- **Fig. 2e–h**：体外重组纯化 SeAvs7、ZL19 MCP 与 EcEF-Tu。尺寸排阻色谱（SEC）与 SDS–PAGE 证明，在 ATP 与 $\text{Mg}^{2+}$ 存在下，三者自发以 **1:1:1 摩尔比**组装为大型多聚体复合物（Fig. 2e）。线性 dsDNA 体外切割实验证实：Apo SeAvs7 毫无活性，复合物在 5–30 min 内迅速降解 dsDNA（Fig. 2f）；DNA 切割严格依赖 SeAvs7 与 ZL19 MCP 共存，而加入 10 μM EcEF-Tu 虽非绝对必需（延长孵育无 EF-Tu 亦可缓慢切割），但**极大地提升了 SeAvs7 对低浓度 MCP（0.2–0.8 μM）的响应灵敏度**（Fig. 2g,h）。

## 3. SeAvs7–MCP–EF-Tu 三元非对称蝴蝶形四聚体与宿主因子劫持机制

> [!tip] 机制直觉类比：带外置液压助推器的四翼蝴蝶形剪刀阵
> 想象 SeAvs7 的双叶 TPR 传感域是一把精密的**双颌机械卡钳**，专门用于咬合噬菌体新生 MCP 单体的立体曲面；而细菌胞内随处可见的丰富蛋白 EF-Tu（占总蛋白 6–10%），则像一个**现成的外部夹具助推块**，恰好卡在机械卡钳外侧的柔性铰链背面，既不堵住卡钳开口，又把卡钳外框稳稳顶住，大幅降低咬合 MCP 所需的浓度阈值。一旦四个这样的“卡钳—MCP—EF-Tu”翼片在中央 ATP 驱动轴上完成汇合，顶部的四个 Cap4 核酸酶就像四把精密咬合的剪刀（两把朝内直接剪碎双链 DNA，两把朝外作为刚性背板支撑），瞬间启动流产感染清除程序。

![c4p07_lee2026_prr_mech2](../attachments/Zotero/leeDiverseBacterialPattern2026/c4p07_lee2026_prr_mech2.jpg)

> [!tip] 原理插图导读（原理图 2）
> 本图从结构与定量生化的双重视角解析 SeAvs7 活性复合物：**Panel A** 直观呈现了 3.43 Å 冷冻电镜解析的 ~1 MDa 蝴蝶形非对称四聚体拓扑（4:4:4 化学计量比），突出中央 C2 对称 Cap4 核酸酶核（~1,300 Å² 界面，远超 SeAvs3 的 ~280 Å²）与非对称 NTPase 四聚环（~1,100 Å² NBD–WHD 界面）；**Panel B** 拆解了 TPR–MCP（3,700 Å² 超大包埋、高突变容忍度）与 TPR–EF-Tu（~1,450 Å²、专一结合 GDP 开放态 Domain II–III）两大核心界面及关键接触残基；**Panel C** 汇总了 WT 与四组 EF-Tu 界面突变体（II-1 至 III-2）在 SEC 组装、体外酶活增强与 9 株噬菌体保护效价上的严格同步梯度衰减。

### 3.1 三套冷冻电镜结构的原子级统计参数（Extended Data Table 1）

| 冷冻电镜参数 | Apo SeAvs7（静息态） | SeAvs7–MCP–EF-Tu 单体中间态 | SeAvs7–MCP–EF-Tu 蝴蝶形四聚体 |
| :--- | :--- | :--- | :--- |
| **PDB / EMDB 登录号** | `9N00` / `EMD-48771` | `9N01` / `EMD-48772` | `9YIX` / `EMD-73001` (Map F, 复合图) |
| **施加对称性 / 最终颗粒数** | C1 / 207,066 | C1 / 106,963（合并局部优化 166,830） | C1 / 78,090（初始 3,769,341） |
| **全局分辨率 (FSC = 0.143)** | **2.72 Å**（范围 2.18–43.6 Å） | **3.40 Å**（范围 3.1–55.0 Å） | **3.43 Å**（范围 3.0–54.3 Å；局部图 3.70–4.01 Å） |
| **模型分辨率 (FSC = 0.5)** | 2.9 Å | 3.7 Å | 3.6 Å |
| **模型非氢原子 / 残基 / 配体数** | 11,190 / 1,397 / 2（ADP + $\text{Mg}^{2+}$） | 13,144 / 1,659 / 1 | 67,828 / 8,550 / 12 |
| **MolProbity 评分 / Clashscore** | 1.99 / 15.15 | 1.78 / 11.46 | 2.35 / 19.22 |
| **Ramachandran 最优 / 允许 / 禁止 (%)** | 95.67 / 4.33 / 0 | 96.72 / 3.28 / 0 | 92.13 / 7.87 / 0 |

### 3.2 四聚体组装架构与双界面互作深度剖析（Fig. 3 深度拆解）

![c4p07_lee2026_prr_fig3](../attachments/Zotero/leeDiverseBacterialPattern2026/c4p07_lee2026_prr_fig3.webp)

- **Fig. 3a–c（四聚体与单体中间态对照）**：冷冻电镜三维分类同时捕获了 ~1 MDa 的**非对称蝴蝶形四聚体**（3.43 Å，含 4 拷贝 SeAvs7、4 拷贝 ZL19 MCP、4 拷贝 EcEF-Tu）与 ~250 kDa 的**单体复合物**（3.40 Å，各 1 拷贝）。四聚体中四个原聚体除 Cap4 核酸酶域取向外高度相似；而单体复合物中 **Cap4 核酸酶与 N 端 NTPase（NBD/HD1）完全缺乏电子密度**，直接证明这些结构域在结合 MCP 后处于高柔性解放态，直至四聚化才被稳定锁定。
- **Cap4 核酸酶核与 NTPase 非对称环（Extended Data Fig. 4）**：
  - 四个 Cap4 结构域组装成 **C2 对称核心**，由 2 个朝内（inward-facing）与 2 个朝外（outward-facing）亚基组成。朝内亚基经螺旋–螺旋界面对接，而朝外亚基与朝内亚基形成 2 条氢键并包埋约 **1,300 Å²（12% SASA）**——这一紧密支架界面远大于此前解析的 SeAvs3 Cap4 四聚体（仅约 280 Å²，2% SASA）。AF3 建模表明 dsDNA 结合于两个朝内亚基的 PD-(D/E)xK 活性口袋；且 SeAvs7 借延伸环 `199–215` 进行调控（不同于 SeAvs3 的 `41–60` 环）。
  - 相邻原聚体的 NTPase 域经 NBD 与 WHD 子域形成约 **1,100 Å²** 的非对称界面（含 3 条氢键），HD1 位于主界面外；每个原聚体通过保守残基 `Thr291`、`Lys292`、`Asp358` 与 `Arg395` 配位 **ATP 与 $\text{Mg}^{2+}$**。尽管几何上该开放环可容纳第 5 个亚基，但四聚体已足以完美脚手架化 Cap4 活性核，实验中未观察到五聚体。
- **Fig. 3d（TPR 传感域识别 MCP 的三维互补本质）**：SeAvs7 双叶 TPR 深度包绕 ZL19 MCP 的 HK97 折叠，包埋面积高达 **3,700 Å²**（占 MCP 总 SASA 15,800 Å² 的 23.4%），广泛覆盖参与五聚体/六聚体衣壳组装的保守 **A-domain**，并兼顾可变 P-domain 与 E-loop 的静电互补。尤为关键的是，即使同时将界面上的 3 个氢键残基突变为丙氨酸（`N1204A / Y1289A / N1361A`，Extended Data Fig. 5a,b），SeAvs7 依然完全保留对 ZL19 的强防御能力——证实其识别核心驱动力是**宏观三维形状与电荷互补**而非脆弱的单点氢键。
- **Fig. 3e–h（宿主因子 EcEF-Tu 的构象特异性劫持与定量验证）**：
  - EcEF-Tu 通过其经典 tRNA 结合域（**Domain II 与 Domain III**）结合于 SeAvs7 TPR 柔性铰链区（1010–1065）外表面，包埋面积约 **1,450 Å²**。结构叠合（Extended Data Fig. 5c,d）表明，复合物中的 EcEF-Tu 处于**开放、非活性的 GDP 结合构象**（对齐 PDB `1EFC`）；若处于闭合、活性的 GTP 结合构象（PDB `1OB2`），其 Domain I 将与 TPR N-lobe 发生剧烈空间碰撞。这意味着 SeAvs7 专一劫持胞内高丰度（6–10%）的非活性 EF-Tu 池，既避免了高昂的自身蛋白编码成本，又不干扰宿主翻译延伸。
  - 在 1,757 条 Avs7 同源物中，192 条聚为保守的 EF-Tu 关联进化枝（Extended Data Fig. 6a–d）。针对接触界面设计的四组阶梯突变体——`II-1 (Q999A/D1003A)`、`II-2 (Q999A/D1003K)`、`III-1 (K1044A/H1048A/D1059A)`、`III-2 (K1044E/H1048D/D1059K)`——在 SEC 复合物组装效率（Fig. 3f）、体外 EF-Tu 介导的核酸酶增强（Fig. 3g）以及抗 9 株 *Drexlerviridae* 噬菌体（MCP 一致性 48.9%–97.5%）EOP 防御（Fig. 3h）上呈现出完美同步的梯度衰减：最剧烈的 `III-2` 完全丧失 EF-Tu 整合能力，并导致对 5 株噬菌体的防御显著崩溃。

## 4. MCP 结合解除 SeAvs7 自抑制的三态变构级联机制

> [!tip] 机制直觉类比：安全保险闩、分子撬棍与棘轮式 90° 上膛
> 静息态的 SeAvs7 就像一把**上了三重机械保险的折叠武器**：第一道保险是口袋里死死卡住的 ADP（His545 充当插销），将 NBD 锁在闭合位；第二道保险是 Arg367 氢键网络将 NTPase 死死焊在 C-lobe 支架上；第三道保险是将 Cap4 核酸酶贴在 C-lobe 侧面，从几何空间上彻底堵死其四聚化路径。当噬菌体 MCP 单体落入双叶卡钳（并在 EF-Tu 助推下）使两叶发生 **30 Å 强力钳合**时，C-lobe 末端一段长度高度保守的 α-螺旋（1511–1521）宛如一根**分子撬棍**，径直顶撞进静息态 NBD 的两条螺旋内部！这一剧烈空间冲突瞬间撬断三重保险、甩出 ADP，使 NBD 与 Cap4 获得自由度；随后细胞内高浓度的 ATP 涌入结合（Arg395 扣住 γ-磷酸），驱动 NBD/HD1 相对 WHD 发生 **~90° 棘轮式旋转**，最终完成四聚体“上膛”与 DNA 处决。

![c4p07_lee2026_prr_mech3](../attachments/Zotero/leeDiverseBacterialPattern2026/c4p07_lee2026_prr_mech3.webp)

> [!tip] 原理插图导读（原理图 3）
> 本图以三列级联形式完整再现了 SeAvs7 激活的原子级构象演化路径：**状态 1（Apo 2.72 Å, PDB 9N00）** 展示 ADP 闭合锁（His545）、NTPase–C-lobe 锁（Arg367）与 Cap4 空间隔离锁；**状态 2（单体中间态 3.40 Å, PDB 9N01）** 凸显 MCP + EF-Tu 驱动的 ~30 Å 双叶钳合与 C 端螺旋（1511–1521）撞击 NBD（360–367 / 396–401）导致的自抑制瓦解与 NBD/Cap4 密度消失；**状态 3（活性四聚体 3.43 Å, PDB 9YIX）** 展示 ATP/Mg²⁺ 结合（Arg395–γ-磷酸）介导的 ~90° 旋转、四聚体组装与 Cap4 dsDNA 切割。

```mermaid
flowchart LR
    S1["静息自抑制态 (Apo SeAvs7: 2.72 Å, PDB 9N00)<br/>ADP + Mg2+ 滞留 (His545 锁定)<br/>R367 氢键锁 + Cap4 空间隔离"]
    S2["靶标捕获与钳合 (单体中间态: 3.40 Å, PDB 9N01)<br/>MCP 单体结合 + EF-Tu 稳固铰链<br/>TPR N/C-lobe 相对钳合 ~30 Å"]
    S3["分子撬棍冲突与解锁<br/>C端螺旋 (1511–1521) 撞击 NBD (360–367, 396–401)<br/>ADP 释放 + NBD/Cap4 进入高柔性态"]
    S4["ATP 构象开关与四聚组装 (3.43 Å, PDB 9YIX)<br/>ATP 结合 (Arg395 接触 γ-磷酸)<br/>NBD/HD1 相对 WHD 旋转 ~90° → 4:4:4 蝴蝶形四聚体"]
    S5["效应器处决 (流产感染)<br/>C2 对称 Cap4 内向二聚体裂解 dsDNA<br/>阻止噬菌体子代成熟"]

    S1 -->|"+ 新生 MCP 单体 / + EcEF-Tu"| S2
    S2 -->|"机械形变传导"| S3
    S3 -->|"+ ATP / Mg2+ (构象驱动非水解)"| S4
    S4 -->|"暴露 PD-(D/E)xK 活性中心"| S5
```

### 4.1 静息态解析与变构冲突的原子证据（Fig. 4 & Extended Data Fig. 7 深度拆解）

![c4p07_lee2026_prr_fig4](../attachments/Zotero/leeDiverseBacterialPattern2026/c4p07_lee2026_prr_fig4.webp)

- **Fig. 4a–b（2.72 Å Apo 结构与 NTPase 三态对比）**：尽管纯化全程添加了 1 mM ATP，Apo SeAvs7 活性位点中依然被 **ADP** 占据，呈现高度紧凑的闭合静息态（未见 EF-Tu 密度，提示无 MCP 时结合较弱）。对比三态 NTPase 可见：从 Apo 态到活性四聚体态，NBD 与 HD1 相对 WHD 发生了高达 **~90° 的刚体旋转**，而单体中间态则处于 NBD/HD1 完全柔性无密度的过渡态。
- **Fig. 4c–d（WHD 对齐揭示 30 Å 钳合与 C 端螺旋空间碰撞）**：以 WHD 为基准将 Apo 态与四聚体原聚体叠合，清晰显示 MCP 结合驱使 TPR N-lobe 与 C-lobe 相对夹紧约 **30 Å**。这一剧烈内收将 C-lobe 末端螺旋（残基 `1511–1521`，含 `D1515`、`K1518`、`R1522`）直接推入静息态 NBD 的两条螺旋（`360–367` 与 `396–401`，含 `I365`、`A366`、`F397`、`Y401`）所在空间，产生不可容忍的范德华冲突，强制瓦解自抑制稳态。
- **Fig. 4e（四步激活模型）**：完整总结了“静息 ADP 锁定 → MCP+EF-Tu 钳合撞击释放 ADP → ATP 结合驱动 90° 旋转四聚化 → Cap4 降解 DNA”的分子级联。

![c4p07_lee2026_prr_edfig7](../attachments/Zotero/leeDiverseBacterialPattern2026/c4p07_lee2026_prr_edfig7.webp)

- **Extended Data Fig. 7a–b（核苷酸构象开关机制）**：在 Apo 态中，`His545` 与 ADP 的 β-磷酸成氢键；激活后转为 `Arg395` 与 ATP 的 γ-磷酸相互作用。体外切割实验（Panel b）显示：**无核苷酸时完全无 DNA 切割活性**；ADP 或不可水解类似物 **AMP-PNP** 仅能支持显著放缓的切割，而 ATP 支持最强切割——这有力证明 STAND NTPase 是通过 **ATP 结合诱导的构象稳态转换**（而非 ATP 水解耗能做功）来驱动激活的。
- **Extended Data Fig. 7c–f（三重自抑制界面细节）**：展示 NTPase 与 C-lobe 之间的静电互补及围绕保守残基 `Arg367`（及 `H369/R370/Q373` 对接 `R1478/E1484/E1485`）的氢键网（Panel c,d）；Cap4 经 `S181/N182/Q224` 及连接区 `G227/S228/T229/P232` 与 NBD（`R346/E349`）结合，并借环 `199–215`（`S204/T208/Q211`）紧贴 C-lobe（`Y1289/Q1364`）（Panel d,e）；将活性 Cap4 四聚体强行叠合至 Apo 结构上会出现与 C-lobe 的严重空间碰撞（Panel f）。
- **Extended Data Fig. 7g–h**：以 $C_\alpha$ RMSD（0–40 Å）着色直观量化 MCP 结合引发的巨大位移，并统计 1,757 条 Avs7 同源物中 C-lobe 末端“撬棍螺旋”的长度高度集中在 10–13 aa，印证该变构解抑制机制在整个 Avs7 家族中具有高度进化保守性。

## 5. 覆盖有尾噬菌体核心蛋白质组的 13 个新 Avs 家族全景图谱

> [!tip] 机制直觉类比：覆盖全生产线关键工位的“三维质检探针阵列”
> 如果把有尾噬菌体在细菌胞内的增殖比作一条高度标准化的**精密导弹总装流水线**（包含弹头外壳 MCP、装药口 Portal、弹体连接颈部、推进尾管 TTP、组装模具 TAC、长度标尺 TMP，以及核心动力复制机床 DNA 聚合酶/解旋酶/退火酶），细菌并不押注于单一防线，而是通过水平基因转移在菌群泛基因组中部署了一整套 **17+ 个正交的 Avs 探针阵列**——几乎每一个维持噬菌体生存所必需的核心零部件，都对应着至少一种专一识别其三维核心骨架的细菌模式识别受体。

![c4p07_lee2026_prr_mech4](../attachments/Zotero/leeDiverseBacterialPattern2026/c4p07_lee2026_prr_mech4.jpg)

> [!tip] 原理插图导读（原理图 4）
> 本图将高通量遗传筛选结果映射至有尾噬菌体解剖学与复制机器全景：**Panel A** 将所有已知（Avs1–4）与本研究新鉴定的 14 个 Avs 家族（Avs7、Avs8、Avs10–21）精准标注于短尾、长尾与肌尾噬菌体的头部、颈部、尾部结构蛋白及 DNA 复制/重组非结构蛋白上（★标出 5 种全球首次报道的细菌免疫靶标）；**Panel B** 总结了 687 基因发现库与 4,360 对交互矩阵的设计逻辑，并按功能模块分类速览全部 14 个已解密家族与 4 个抗噬菌体但触发因子尚待解析的家族（Avs22–24 与 Ec-bNACHT20）。

### 5.1 高通量合成致死条形码筛选与 4,360 对正交矩阵（Fig. 5 & Extended Data Fig. 10 深度拆解）

团队从其余高频传感域结构簇中克隆了 30 个代表蛋白（优先选取肠杆菌科同源体以便在大肠杆菌中功能重建），构建了涵盖 **36 株多样化噬菌体与病毒（含 ssRNA、ssDNA、无尾与有尾 dsDNA 噬菌体）共 600 个基因**的条形码质粒库（加上 ZL19 库的 73 基因及后续补充验证，总计筛选 687 个噬菌体基因）。随后进一步组装包含 **218 个靶蛋白同源体**（每个靶标家族至少涵盖 6 个远缘同源体）的验证面板，与 18 个 Avs 代表执行了 **4,360 对交互**的深度测序定量。

![c4p07_lee2026_prr_fig5](../attachments/Zotero/leeDiverseBacterialPattern2026/c4p07_lee2026_prr_fig5.png)

- **Fig. 5a**：4,360 对交互耗竭热图呈现出极其锐利的**对角线正交特异性**：每一个 Avs 家族均强烈响应其同源靶蛋白家族的多个成员（耗竭倍数达 $100\times$ 至 $\ge 5,000\times$），而对非同源靶标几乎无交叉误激活。所有 14 个家族突变或删除其 N 端效应域（Cap4、Mrr、NERD、HNH、PD-DExK 等）后均完全消除细胞死亡（Supplementary Fig. 13）。
- **Fig. 5b**：将 14 个新家族与先前鉴定的末端酶传感器 Avs1–3、门户传感器 Avs4 汇总于有尾噬菌体生活史图谱，首次证明细菌 Avs 系统几乎无死角覆盖了有尾噬菌体的整个核心蛋白质组，且其中 **5 种靶蛋白——门户接头蛋白（Avs12）、尾喷嘴蛋白（Avs13）、头-尾连接蛋白（Avs14）、尾终止蛋白（Avs15）与卷尺蛋白（Avs18）**——此前从未被报道可触发任何原核免疫系统；而对于此前仅在逃逸突变中暗示与免疫相关的 3 种复制酶（引物-解旋酶、RecA 与 SSAP），本研究直接证明了它们可通过 Avs20 与 Avs21 触发直接蛋白结合激活（区别于 Hachiman/AbpAB 间接感知基因组完整性）。

![c4p07_lee2026_prr_edfig10](../attachments/Zotero/leeDiverseBacterialPattern2026/c4p07_lee2026_prr_edfig10.png)

- **Extended Data Fig. 10a–b（活体 EOP 防御与共表达毒性对照）**：在 12 株大肠杆菌噬菌体蚀斑实验中，大多数 Avs 家族均展现出强效活体保护（最高 EOP 降低 $10^5$–$10^6\times$），且其活体防御谱与 pBAD 共表达触发谱总体高度一致。个别偏差（如核心蛋白一致性高达 98% 的 Pal009 与 Pal010 却表现出个别 Avs 敏感度差异）提示真实感染过程中存在噬菌体编码的抗防御因子（anti-Avs）或表达时序动力学调控。
- **Extended Data Fig. 10c–i**：除鉴定出 4 个具有强抗噬菌体活性但单基因库未检出激活因子的家族（**EcAvs22、EcAvs23、EcAvs24 与 Ec-bNACHT20**）外，Panel c–d 展示了尚未获得高置信复合物模型的 CkAvs11 与 EcAvs19 的 Apo 自抑制构象，Panel i 则对比了 KpAvs5 与人类抗病毒限制因子 **SAMD9** 高度保守的 SIR2-like + OB-fold/CTD 架构。

## 6. 基于三维核心折叠互补的跨家族模式识别原理

> [!tip] 机制直觉类比：三维立体模具卡规 vs 二维条形码扫描仪
> 传统的短肽识别系统（如 Lit 蛋白酶或 CapRel 毒素-抗毒素系统）好比**二维条形码扫描仪**：只要噬菌体在衣壳蛋白表面环路上修改一个氨基酸（涂掉条形码上的一条细线），就能轻松逃过检测。而 Avs 家族的 TPR 传感域则是一套**三维立体模具卡规**：它不在乎零件表面的涂装花纹（氨基酸序列一致性甚至可以低于 5%），只检测零件最核心的承重几何骨架（如 MCP 的 A-domain 组装面、TTP 的堆叠 β-发夹或 RecA 型 ATPase 折叠）。噬菌体若想改变这一核心三维骨架以逃逸 Avs，必然导致自身衣壳无法组装或复制酶彻底瘫痪，从而陷入无法逃脱的演化死局。

![c4p07_lee2026_prr_mech5](../attachments/Zotero/leeDiverseBacterialPattern2026/c4p07_lee2026_prr_mech5.webp)

> [!tip] 原理插图导读（原理图 5）
> 本图提炼了 Avs 模式识别的普适结构法则：**Panel A** 对比了 Avs 宏观三维折叠包绕与 Lit/CapRel 短肽基序识别的演化优劣，并阐明了“专一捕获未组装新生单体”的动力学窗口（已组装寡聚体或底物结合态均存在严重空间位阻）；**Panel B** 系统梳理了 6 大经典异源同构识别案例，包括三大家族趋同靶向 MCP A-domain、Avs16 锁定 TTP β-发夹、Avs17 识别 TAC 移码短核心、Avs18 捕获超长 TMP 中央 130 aa 保守螺旋、Avs19/20 不依赖催化活性的纯结构传感，以及 Avs21 跨超家族识别无序列同源性的 ERF 与 RecT 退火酶。

### 6.1 11 组复合物结构建模、体外寡聚实证与截短/失活验证（Fig. 6 深度拆解）

作者利用 AlphaFold3 / ColabFold 对 13 个新家族进行了复合物结构预测，其中 **11 个家族获得了高置信模型（蛋白–蛋白 $\text{ipTM} = 0.71\text{–}0.91$）**，无一例外均呈现 TPR 样超螺旋传感域包绕**单个拷贝**靶标蛋白核心折叠的经典结合模式，并将靶标的可变外延域暴露于凹槽之外。

![c4p07_lee2026_prr_fig6](../attachments/Zotero/leeDiverseBacterialPattern2026/c4p07_lee2026_prr_fig6.webp)

- **Fig. 6a–c（三大独立家族趋同靶向 MCP A-domain）**：尽管 SeAvs7、EcAvs8（PD-λ-4，ipTM 0.83）与 EhAvs10（bNACHT64/Erebus/Hypnos，ipTM 0.75）拥有截然不同的传感域结构，但三者趋同演化出对 HK97 折叠 MCP **A-domain 五聚体/六聚体组装界面**的包绕识别，绕开 P22 等噬菌体的可变 I-domain 插入。
- **Fig. 6d–f（门户接头与尾喷嘴识别 + 体外寡聚实证）**：MsAvs12（ipTM 0.81）与 MvAvs13（ipTM 0.81）分别深度包裹 PMBT57 门户接头与 PhiV-1 尾喷嘴的球状核心；Fig. 6f 通过体外 SEC 与 SDS–PAGE 直接证实 **MvAvs13 与 PhiV-1 尾喷嘴在 ATP 存在下直接结合并寡聚化**。
- **Fig. 6g–j（颈部、尾管与尾组装伴侣）**：AxAvs14（ipTM 0.91）与 ApAvs15（ipTM 0.87）包绕单域球状头-尾连接蛋白与尾终止蛋白；CsAvs16（ipTM 0.75）锁定 TTP 参与六聚环纵向堆叠的保守 **β-发夹**（对核心一致性仅 4%–12% 的同源体均有效）；KpAvs17（ipTM 0.80）识别由程序性翻译移码产生的长/短 TAC 共享 N 端核心，截短实验证实仅表达 `TAC short`（1–120/142/157 aa）即可实现与全长等同的 $\ge 10^3\times$ 毒性耗竭。
- **Fig. 6k（超长卷尺蛋白 TMP 的保守螺旋定位）**：全长 690–815 aa 的 TMP 序列高度发散，SeAvs18（ipTM 0.74）专一捕获其中央一段约 130 aa 的 α-螺旋区（Mu TMP `62–196 aa`，PROMALS3D 独立判定为最保守片段）。截短实验证实仅 `TMP 62–196` 片段充分且必要，两端片段（`1–61` 与 `197–690`）毫无活性。
- **Fig. 6l–m（跨界识别引物-解旋酶与 RecA + 体外寡聚实证）**：KpAvs20 同时识别噬菌体引物-解旋酶（T4 gp41，ipTM 0.76）与 RecA（HdK1 RecA，ipTM 0.82）共有的 RecA 型 ATPase 核心域。体外 SEC 证实 **KpAvs20 与 HdK1 RecA 直接结合并寡聚化**（Fig. 6m）；且将 ATPase 催化关键天冬氨酸突变失活（RecA `D109A`、Pal013 解旋酶 `D467A`、T4 gp41 `D311A`）后依然强力激活 KpAvs20，确证其感知的是**三维蛋白折叠而非酶促活性或 DNA 损伤**。
- **Fig. 6n–o（跨超家族 SSAP 识别与催化死 DNA 聚合酶激活）**：KpAvs21（ipTM 0.71）同时识别几乎无序列同源性（一致性仅 3%–7%）的 **ERF 家族**（ZL19 `1–125 aa`）与 **RecT 家族**（ZX5 `1–194 aa`）SSAP 的 N 端 ssDNA 结合域，而 C 端域（CTD）无活性（Fig. 6n）。EcAvs19 的截短与突变实验（Fig. 6o）表明，A 家族 DNA 聚合酶的核心聚合域充分且必要，且催化失活突变体（PhiV-1 `D475A`、T5 `D527A`、Pal009 `D412A`）依然完全保留激活能力。

## 7. 宿主因子劫持范式比较与生物医学工程转化前景

![c4p07_lee2026_prr_mech6](../attachments/Zotero/leeDiverseBacterialPattern2026/c4p07_lee2026_prr_mech6.webp)

> [!tip] 原理插图导读（原理图 6）
> 本图将本研究置于更广阔的原核免疫与生物工程语境下进行横向综合：**Panel A** 系统对比了原核免疫与移动元件中的四大宿主因子借用范式（SeAvs7 非破坏性结构增强子 vs Lit/IV 型 Thoeris 靶向切割 EF-Tu 阻断翻译 vs bNACHT25/NLRP3 伴侣扰动卫兵 vs V-K CAST/Qβ RdRp 辅助亚基）；**Panel B** 量化展示了代表性 Avs 家族对 12 株大肠杆菌噬菌体的最高 EOP 保护倍数（普遍达 $10^5$–$10^6\times$）并解析了活体与共表达的细微解耦原因；**Panel C** 展望了三大工程转化方向：耐药菌噬菌体鸡尾酒理性设计、靶向激活内源 Avs 的新型抗菌剂以及可编程蛋白折叠传感开关。

### 7.1 四大宿主因子参与范式的横向比较

| 范式类别 | 代表系统 | 涉及的宿主因子 | 分子作用模式与对宿主的影响 | 演化优势与机制启示 |
| :--- | :--- | :--- | :--- | :--- |
| **结构增强子劫持**（本研究新范式） | **SeAvs7**（及 192 条同源进化枝） | **EF-Tu（GDP 开放非活性态）** | 非破坏性 1:1:1 结合 TPR 外侧铰链（~1,450 Å²），稳定 MCP 结合并提高低浓度灵敏度；不损伤正常翻译 | 借用高丰度（6–10%）保守宿主蛋白降低自身编码负荷；可能演化自利用某些 MCP（如 T4 gp23）与 EF-Tu 的固有结合 |
| **效应底物切割失活** `[背景补充]` | **Lit 蛋白酶**、**IV 型 Thoeris** | **EF-Tu** | 被噬菌体信号激活后直接蛋白水解切割 EF-Tu，引发全局翻译停滞与流产感染 | 以必需翻译因子作为“自毁开关”底物，与 SeAvs7 的结构性辅助角色截然相反 |
| **伴侣扰动卫兵（Guard）** `[背景补充]` | **bNACHT25**；真核 **NLRP3** | **DnaJ**（原核）；**NEK7**（真核） | 监测宿主分子伴侣或激酶在感染期间的空间/构象扰动以间接触发免疫 | 无需直接演化出针对每种病毒蛋白的结合口袋，以少御多 |
| **移动元件/病毒辅助亚基** `[背景补充]` | **V-K 型 CAST**；**Qβ 噬菌体 RdRp** | **核糖体蛋白 S15**；**EF-Tu / EF-Ts** | 招募高丰度宿主翻译组件作为转座复合物或 RNA 复制酶的必备结构亚基 | 跨越免疫系统、转座子与 RNA 病毒的普遍“寄生式结构外包”趋同策略 |

### 7.2 局限性、未解科学问题与转化应用价值

> [!warning] 客观局限与待解悬念
> 1. **未解密传感家族**：本研究发现的 **Avs22–24 与 Ec-bNACHT20** 具有极强活体抗噬菌体活性，但在 600 基因单表达库中未检出激活因子，提示原核 STAND 仍存在多亚基复合体感知、宿主因子扰动或非蛋白小分子感知等非经典激活机制。
> 2. **动态逃逸与反防御博弈**：Pal009 与 Pal010 核心蛋白一致性高达 98%，却在部分 Avs 上表现防御差异，说明噬菌体可能演化出了直接抑制 Avs 寡聚或遮蔽新生单体的 **anti-Avs 蛋白**，尚待系统挖掘。
> 3. **Avs11 与 Avs19 复合物结构空缺**：受限于当前多聚体结构预测算法，CkAvs11–Portal 与 EcAvs19–DNA pol 复合物尚未获得 $\text{ipTM} \ge 0.7$ 的高置信原子模型，有待后续冷冻电镜直接解析。

在应用转化层面，本研究为**精准噬菌体疗法**与**新型抗菌药物研发**指明了两条高度互补的路径：一方面，临床耐药病原菌泛基因组中广泛分布各类 Avs 系统，结合本文建立的 90+ 传感域结构图谱，可在治疗前预测噬菌体被宿主 Avs 拦截的风险，指导“即用型（off-the-shelf）”工程噬菌体鸡尾酒的理性组合；另一方面，小尺寸噬菌体核心折叠（如 120 aa 的 TAC short 或 130 aa 的 TMP 螺旋）可特异性引爆病原菌内源 Avs 自杀程序，为开发人工激活细菌固有免疫自毁通路的新型抗耐药菌药物奠定了坚实的分子基础。

## 8. 深度自测题（高阶机制与工程思辨）

**Q1. 为什么在 SeAvs7–ZL19 MCP 界面同时突变三个关键氢键残基（`N1204A / Y1289A / N1361A`）不会丧失抗 ZL19 噬菌体防御，而突变 SeAvs7–EcEF-Tu 界面的电荷残基（`III-2: K1044E/H1048D/D1059K`）却导致对 5 株噬菌体的防御显著崩溃？**

> [!success]- 解析与深度点评
> 这组鲜明对比深刻揭示了两大界面的热力学差异：
> 1. **TPR–MCP 界面的超冗余形状互补**：双叶 TPR 传感域深度包绕 MCP 单体，总包埋表面积高达 **3,700 Å²**（占 MCP 总表面积的 23.4%）。结合自由能高度分散在整个大面积的范德华形状贴合与宏观静电互补面上，因此移除局部 3 个氢键对整体结合能的扰动远未跌破激活阈值——这正是 Avs 能够抵御噬菌体单点逃逸突变并广谱识别低序列一致性同源体的根本原因。
> 2. **TPR–EF-Tu 界面的静电热点敏感性**：EF-Tu 结合于 TPR 柔性铰链外表面，总包埋面积仅约 **1,450 Å²**，且高度依赖 Domain III 处的局部电荷互补网络（`K1044/H1048/D1059` ↔ `K314/H320/R382`）。`III-2` 引入了**三重电荷反转**，直接产生强烈的静电排斥，彻底阻断了 EF-Tu 招募；而在面对亲和力本就处于临界阈值附近的 5 株噬菌体 MCP 时，失去 EF-Tu 的构象助推效应便导致四聚体组装效率跌破活体防御阈值。

**Q2. 为什么体外实验表明，当把反应体系中的 ATP 替换为不可水解类似物 AMP-PNP 或 ADP 时，SeAvs7 仍可检测到较慢的 dsDNA 切割，而完全撤除核苷酸时则彻底无活性？这一现象对理解 STAND NTPase 激活机制有何核心意义？**

> [!success]- 解析与深度点评
> 1. **构象开关而非化学能马达**：如果 SeAvs7 激活依赖 ATP 水解释放的化学能（如解旋酶或分子伴侣那样消耗 ATP 做功），那么不可水解的 **AMP-PNP** 应当像无核苷酸对照组一样完全阻断活性。然而实验（Extended Data Fig. 7b）表明 AMP-PNP 仍能驱动 DNA 切割（仅速率慢于 ATP），而无核苷酸则完全失活。
> 2. **γ-磷酸的原子级构象锁作用**：结合三态冷冻电镜结构可知，NTPase 域实质上是一个**核苷酸门控的构象开关**。静息态下 `His545` 锚定 ADP β-磷酸将 NBD 锁在闭合构象；MCP 结合撬开自抑制并释放 ADP 后，需要 ATP 结合并由 `Arg395` 精准配位其 γ-磷酸，才能将 NBD/HD1 稳定在相对 WHD 旋转 ~90° 的活性四聚化构象。AMP-PNP 因键角与电子云微差虽能部分模拟 γ-磷酸稳定作用（故活性较慢），但足以证明驱动四聚组装的核心是**配体结合诱导的构象稳态转移**。

**Q3. 本研究指出，几乎所有已解析的 Avs 传感域在结合其靶标时，若将靶标替换为已组装的成熟寡聚体（如 MCP 六聚体、尾管六聚环）或核酸结合态，均会发生严重空间位阻。请从噬菌体感染动力学角度分析，这对 Avs 在胞内的防御时机与工程化设计“人工 Avs 激活抗菌剂”分别意味着什么？**

> [!success]- 解析与深度点评
> 1. **感染动力学窗口（早期/中期单体截获）**：成熟噬菌体注入宿主细胞的仅是基因组（伴少量内部蛋白），其衣壳与尾部留在胞外；进入胞内增殖周期后，复制酶（DNA 聚合酶、解旋酶、SSAP）在感染早期即大量合成，而结构蛋白（MCP、TTP、TAC、TMP）在中晚期高速翻译并迅速自组装成前衣壳与尾管。Avs 专一识别**暴露了寡聚组装面或核酸结合面的游离新生单体**，意味着 Avs 必须在靶标蛋白“翻译释放后、多聚组装前”的动力学窗口内完成捕获——这也解释了为何需要高丰度 EF-Tu 提高 SeAvs7 对低浓度新生 MCP 单体的灵敏度，以便在子代病毒粒子组装成型前抢先启动流产感染。
> 2. **工程抗菌剂设计启示**：若要开发人工触发多重耐药菌内源 Avs 的多肽或小分子抗菌剂，递送或模拟的分子必须是**稳定单体化的核心折叠片段**（例如不易自聚的 TAC short 1–120 aa 或 TMP 62–196 aa 螺旋，或经界面突变消除自聚但保留 A-domain 骨架的 MCP 单体），避免药物分子在细胞内自发寡聚而遮蔽 Avs 识别表位导致失效。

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
