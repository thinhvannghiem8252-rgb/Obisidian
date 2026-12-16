---
title: Systematic mapping of the prokaryotic noncoding sequence space with a genomic
  language model
tags:
- Literature/GeneEditing
- 基因组语言模型/非编码序列空间
- 分子计算/功能图谱
- RNA设计/引导RNA与核酶
- 科研智能体/自动挖掘
authors:
- Gwanggyu Sun*
- Tim Hudelmaier*
- Joshua C. Gilligan
- Gabriel A. Gonzalez
- Peter Yin
- Fangping Wan
- Zijian (Carl) Ma
- Matthew G. Durrant
- Chiara Ricci-Tam
- April Pawluk
- Andreas S. Puschnik
- Silvana Konermann
- Patrick D. Hsu†
journal: ''
year: 2026
published: '2026'
doi: 10.64898/2026.10.21.760802
status: 精读完成
related: []
collections:
- 基因编辑/5. AI 与大模型驱动的分子计算与设计
citekey: sunSystematicMappingProkaryotic
zotero-key: 8YJUKUZE
zotero_uri: zotero://select/library/items/8YJUKUZE
---

# Systematic mapping of the prokaryotic noncoding sequence space with a genomic language model

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/8YJUKUZE)
> - **PDF 附件**：[Sun 等 - Systematic mapping of the prokaryotic noncoding sequence space with a genomic language model.pdf](file:///C:/Users/yang/Zotero/storage/56NFSYDB/Sun%20%E7%AD%89%20-%20Systematic%20mapping%20of%20the%20prokaryotic%20noncoding%20sequence%20space%20with%20a%20genomic%20language%20model.pdf)
> - **Citekey**：`@sunSystematicMappingProkaryotic`
> - **所属专题导读**：[[00_导读_基因编辑_05_AI与大模型驱动的分子计算与设计|5. AI 与大模型驱动的分子计算与设计]]

---

> [!abstract] 核心贡献与一句话定位
> 来自 Arc Institute 与斯坦福大学 Patrick D. Hsu 团队的 Sun 与 Hudelmaier 等人（2026）在 1.32 Tbp 原核基因组与宏基因组提取的 7.50 亿条去冗余基因间区上对 [[Evo 2 7B|Evo 2 7B]] 进行领域继续预训练，构建了原核基因间区专用模型 **Evo-PIN** 及无偏结构序列图谱 **COMPASS**。该工作将 **3.76 亿**条[[基因间区|intergenic regions]]组织为 **514 万（5.14M）** 个序列簇，提名了 **20,149** 个具有强碱基共变与共定位蛋白伴侣的结构化 [[非编码RNA|ncRNA]] 候选簇；通过 Token 熵自相关周期谱无参考重现 CRISPR、TIGR 与 VIPR 阵列，在 IS110 桥接重组酶邻域发现超长双特异性引导序列（TPN = 34 nt）的[[桥接RNA|bridge RNA]]变体，并结合“科学家-智能体协同”架构（`compass-agent`）挖掘出远缘氟离子核糖开关、锤头状核酶以及 PhoH2 相关 357 nt 多茎 ncRNA。

## 一、 核心工程参数速查表

| 维度 | 参数项 | 论文实测值 / 配置规格 | 备注与来源 |
| :--- | :--- | :--- | :--- |
| **数据源规模** | 基因组 + 宏基因组总量 | **1.32 Tbp**（GTDB r226 465 Gbp / 143,614 物种 + OpenGenome2 855 Gbp） | 细菌 136,646 + 古菌 6,968（97.4% 细菌，2.6% 古菌） |
| **语料库规模** | 原始提取 / 去冗余基因间区 | **10.1 亿（1.01B）** 条（192.4 Gbp）→ **7.50 亿（750M）** 条代表序列 | 长度 10–10,000 nt（中位 113 bp，GC 50.0%）；MMseqs2 70% id / 80% cov |
| **已知注释覆盖** | 初始 Rfam 15.0 + ωRNA/bRNA 命中 | 仅 **0.4%** 序列有显著命中（双元件共现仅占命中集 1.8%） | 凸显原核非编码“暗物质”比例极高 |
| **基座与微调模型** | Evo-PIN 架构与参数量 | 基于 **Evo 2 7B**（1M 上下文版本），全参数继续预训练 | 词表/嵌入维数 $D = 4,096$；提取层为 **Block 25 pre-norm** |
| **微调超参数** | 算力、步数与优化器 | **32× H100 GPU**（ZeRO-1），上下文 2,048 tokens，全局批大小 524,288 tokens | AdamW（$\beta_1=0.9, \beta_2=0.95$），峰值 LR $5\times10^{-5}\to 5\times10^{-6}$，**400K 步**（35% 数据） |
| **低熵池化阈值** | Token 熵过滤标准 | 链特异性重索引（$i\to i+1$），阈值 $H_i < \mathbf{1.3047\text{ nats}}$ | 随机序列熵分布底端 1% 分位；双链低熵 token 计数加权平均 |
| **聚类质量跃升** | 10M 基准集归一化质量分 | Evo 2 均值 **0.43** → Evo-PIN 均值 **0.60** → Evo-PIN 低熵 **0.65** | 微调提升 +39.5%，低熵池化再提升 +8.3% |
| **大规模聚类** | 向量压缩与社区发现 | **3.99 亿**质控序列 → IVFPQ（PQ512+OPQ，79,859 质心）+ HNSW → Leiden（res=$10^5$） | 嵌入 16 KB → 512 B；二次去重后 **3.76 亿序列 / 5.14M 簇**（中位 44 条，纯度 0.92） |
| **结构与共定位筛选** | CMfinder + ±5 kb 上下文 | **1,516,886** 簇获代表基序；剔除 31.4% 终止子与 1.5% 已知；**20,149** 强共变高共定位簇 | 强共变（$\ge 5$ 对，$O/E\ge 0.50$）；Fisher $p\le 10^{-30}$ 且 $\ge 20\%$ 位点，$f_c>0.5$ |
| **周期阵列挖掘** | FFT 熵自相关（$p=2\text{–}120$ nt） | **1,672** 簇（365K 序列，显著度 $\ge 0.7$）：CRISPR **1,481** / VIPR **99** / TIGR **26** | 96.1% 落入三大周期带；另有 21 簇非经典 VIPR 与串珠状回文簇 #8,581 |
| **bRNA 靶向重聚类** | IS110 邻域可编程性 | 2,332 簇 → 181,180 序列 → **86 个精修 CM**（32,190 位点）；**6,113** 个 TPN > 28 nt | 中位 TPN 25 nt（12–40 nt）；**c14 rank 17 TPN = 34 nt**（Protenix ipTM 0.859） |
| **智能体挖掘规模** | 探针与评分准则战役 | 核糖开关探针中位 AUROC **0.997**；锤头核酶 **0.9998**；盲筛 **11,849** 假设 | 发现 #418,142（氟离子核糖开关）、#1,533,398（锤头核酶）、#1,412,455（PhoH2 RNA） |
| **开放资源** | Web 应用与 MCP 接口 | Web：`https://compass.arcinstitute.org/`（255,213 精选簇）；MCP：`https://compass.arcinstitute.org/mcp` | 全量 5.14M 簇、CMfinder 比对与熵轨迹均可通过只读 MCP 检索；原始训练代码链接 `原文未报告` |

## 二、 物理与信息论直觉：如何穿透序列比对的“暮光区”？

在原核生物基因组中，蛋白质编码区（CDS）已能通过 AlphaFold/ESMFold 与 Foldseek 结构字母表实现跨门类的遥远同源聚类；然而，[[非编码RNA|noncoding RNA]]（ncRNA）的功能往往由**保守的二级/三级空间折叠与局部催化核心**决定，其一级碱基序列在进化中高度分化。当两条同源 ncRNA 的序列一致性跌破 **50–60% 的“暮光区”（twilight zone）** 时，传统的序列比对（BLAST/MMseqs2）与基于种子比对的协方差模型（Infernal/Rfam）便会彻底失效。

> [!tip] 机制直觉类比：非编码基因组中的“声呐压缩与谐波共振”
> 1. **从“逐字抄写”到“语义潜空间压缩”（Evo-PIN 嵌入聚类）**：传统序列比对就像试图通过比较两篇外文文章的字母拼写重合度来判断它们是否讲述同一个物理定律；而基因组语言模型（gLM）在 7.50 亿条进化序列上“通读”后，将折叠规则与功能约束内化为潜空间坐标（Block 25 隐层向量）。即便两段 DNA 的一级碱基一致性仅剩 **28.5%**（本图谱簇内中位数），只要它们服务于同一类分子结构，就会在 4,096 维流形中落入同一个邻域。
> 2. **信息论“消音器与聚光灯”（链特异性低熵池化）**：一条基因间区 DNA 往往只有一小段是真正的 ncRNA，其余部分是随机漂变的间隔噪音。如果对全长做均值池化，相当于把一段交响乐主旋律与大段白噪音混音平均。Evo-PIN 的 **Token 熵（$H_i$）** 就像一台实时信噪比探测器：在进化严格受约束的功能碱基处，模型预测极具把握（熵值骤降，低于 $1.3047\text{ nats}$）；在背景噪音处，预测接近均匀分布（$\ln 4 \approx 1.39\text{ nats}$）。只对低熵位点做加权池化，等于把聚光灯精准打在功能元件本体上。
> 3. **双通道雷达脉冲与谐波共振（类别雅可比 & 熵自相关）**：
>    - **类别雅可比（Categorical Jacobian）** 如同向 RNA 序列发射单碱基突变“雷达脉冲”，观察下游哪些碱基的概率分布发生共振偏折——这直接暴露了维持茎环配对的进化共变接触。
>    - **Token 熵自相关（Autocorrelation）** 则像对一维声波做傅里叶频谱分析：CRISPR、TIGR、VIPR 这类“保守重复单元 + 可变间隔区”的串联阵列，会在熵轨迹上刻下等间距的“低谷-高峰”驻波，无需任何先验模板即可通过频谱峰值直接报出阵列周期（5 nt / 18 nt / 60–79 nt）。

```mermaid
flowchart LR
    A["1.32 Tbp 原核基因组与宏基因组"] --> B["Prodigal / tRNAscan-SE / Barrnap 切分与去重 (750M 基因间区)"]
    B --> C["Evo 2 7B 继续预训练 400K 步 -> Evo-PIN"]
    C --> D1["信号 1: Block 25 低熵池化嵌入 (H < 1.3047 nats)"]
    C --> D2["信号 2: 双向类别雅可比 (碱基共变接触图)"]
    C --> D3["信号 3: Token 熵 FFT 自相关 (串联重复周期)"]
    D1 --> E["IVFPQ + HNSW + Leiden -> 5.14M 序列簇 (376M 序列)"]
    E --> F["链重定向 + CMfinder/CaCoFold + ±5 kb 蛋白上下文"]
    F --> G["20,149 高置信候选簇 + compass-agent 智能体挖掘"]
```

## 三、 Evo-PIN 模型构建与 COMPASS 全域图谱管线

### 3.1 语料库构建、领域继续预训练与双轨验证

由于基因间区仅占原核基因组的约 **10%**，通用基因组语言模型 Evo 2（7B 参数，1M 上下文架构）在原始预训练中对非编码区的表征深度不足。研究团队从 **GTDB r226**（465 Gbp，涵盖 136,646 种细菌与 6,968 种古菌）和 **OpenGenome2** 宏基因组（855 Gbp）中提取位于注释 CDS、tRNA 与 rRNA 之间、长度为 10–10,000 nt 的片段，共计 **10.1 亿条（192.4 Gbp）**。经 MMseqs2 linclust（70% 一致性，80% 覆盖度）去冗余后，保留 **7.50 亿条**代表性序列（中位长度 113 bp，中位 GC 50.0%）。

![c5p08_mech1](../attachments/Zotero/sunSystematicMappingProkaryotic/c5p08_mech1.webp)

> [!tip] 原理插图导读
> **图 M1（`c5p08_mech1.webp`）** 完整展示了 COMPASS 管线的三级工程架构：从双源 1.32 Tbp 数据切分与去冗余（左），到 Evo 2 7B 在 32× H100 上进行 400K 步领域微调并实现 Block 25 聚类质量分从 0.43 跃升至 0.65（中），再到利用 IVFPQ+OPQ 将 4,096 维嵌入压缩 32 倍（16 KB → 512 B）并经 Leiden（分辨率 $10^5$）划分出 514 万非编码序列簇（右）。

在 10M 序列基准集（466 个至少含 3 条严格注释的已知 ncRNA 家族）上，微调至 **400K 步**（覆盖 35% 训练集）的 Evo-PIN 在保持无监督训练的前提下，使聚类质量分从 Evo 2 的 0.43 提升至 0.60。更重要的是，利用**类别雅可比（Categorical Jacobian）**对 5 个代表性家族（6S/SsrS、细菌 RNase P A 类、钴胺素核糖开关、bridge RNA、$\omega$RNA）进行的单碱基饱和扰动测试表明，Evo-PIN 无需任何二级结构标签即自发强化了碱基共变接触预测能力（如 bridge RNA 接触图 AUROC 显著提升）。

![c5p08_fig1](../attachments/Zotero/sunSystematicMappingProkaryotic/c5p08_fig1.png)

### 3.2 链特异性低熵池化与 Block 25 隐层优化

在自回归语言模型中，位置 $i$ 的隐层输出用于预测位置 $i+1$ 的碱基，因此作者在提取特征时：
1. **双侧翼填充与坐标重索引**：将每条基因间区向两端邻近基因各延伸 **20 nt** 作为上下文填充，前向推理后将位置 $i$ 的嵌入与熵重索引至 $i+1$，再掩蔽填充区。
2. **链特异性 Token 熵（Token Entropy）**：计算正链与反链输出 logits 的香农熵 $H_i = -\sum_{v\in\{A,T,G,C\}} p(v)\ln p(v)$。实验发现，已知 ncRNA 内部的中位熵在 Evo-PIN 中比外部区域低 **73%**（Evo 2 为 55%，$p < 1\times 10^{-4}$），且正反链熵轨迹存在显著不对称性（**Fig. S2D**）。
3. **低熵阈值加权池化**：基于随机等长序列熵分布的底端 1% 分位设定阈值 **$1.3047\text{ nats}$**，仅对低于该阈值的位点在 **Block 25 pre-norm** 层提取 4,096 维向量求平均，并按正反链各自低熵 token 数加权融合，将聚类质量分进一步推高至 **0.65**。

![c5p08_mech2](../attachments/Zotero/sunSystematicMappingProkaryotic/c5p08_mech2.webp)

> [!tip] 原理插图导读
> **图 M2（`c5p08_mech2.webp`）** 剖析了从自回归模型提取高纯度结构信号的内部机制：左侧展示了 $i \to i+1$ 坐标对齐及正义链/反义链熵轨迹在 ncRNA 核心区出现的非对称骤降（$H < 1.3047\text{ nats}$）；右侧展示了如何通过“正向传代 ($j>i$) + 反向互补传代 ($j<i$)”拼接完整 $L\times 4\times L\times 4$ 雅可比张量并经 APC 校正重建碱基配对接触图。

![c5p08_sfig2](../attachments/Zotero/sunSystematicMappingProkaryotic/c5p08_sfig2.png)

> [!info] 十亿级向量索引与 Leiden 分辨率消融细节
> 在剔除宏基因组 contig 边界序列（128M）、含模糊碱基序列（1.5M）及双链低熵 token 均不足 10 个的短/无信息序列（223M，仅误伤 0.2% 已知 ncRNA）后，剩余 **3.99 亿**条序列通过 Faiss **IVFPQ**（79,859 质心 $=4\sqrt{N}$，PQ512 + OPQ 旋转）与 **HNSW** 粗量化器构建 $k=16$ 近邻图。最终选取 Leiden 分辨率 **$10^5$**（在簇规模 $\ge 50$ 且纯度 $\ge 0.9$ 条件下最大化覆盖 676 个已知 ncRNA 家族），经簇内 70% 二次去重后，得到 **3.76 亿条序列、5,138,521 个簇**（中位大小 44，已知家族平均一致性 0.92，簇内中位序列一致性仅 28.5%，75.4% 的簇跨越多门类物种）。

## 四、 簇级结构基序挖掘与 ±5 kb 基因组共定位推断

聚类仅完成了“物以类聚”，要将无标签序列簇转化为生物学假说，必须解决**链方向统一、保守 RNA 结构重建**以及**邻近功能蛋白关联**三大问题。

![c5p08_mech3](../attachments/Zotero/sunSystematicMappingProkaryotic/c5p08_mech3.webp)

> [!tip] 原理插图导读
> **图 M3（`c5p08_mech3.webp`）** 呈现了 COMPASS 的下游功能注释引擎：首先通过双链低熵嵌入内积迭代对齐实现 80% 簇的完全同链重定向；随后用 CMfinder 与 R-scape CaCoFold 对 1.52M 簇进行结构共变分层，剔除 31.4% 转录终止子背景；最后对 ±5 kb 窗口内的 14.7 亿蛋白执行 Pfam 架构与 ProstT5+Foldseek 结构折叠双轨富集，锁定 **20,149** 个高置信 RNA-蛋白伴侣簇。

### 4.1 无参考链重定向与 CMfinder/CaCoFold 共变分层

由于双链加权平均后的聚类嵌入对链方向不敏感，作者设计了一种无需序列比对的**嵌入内积迭代翻转算法**：对簇内每条序列的 L2 归一化正/反链嵌入 $(f_i, r_i)$，反复比较 $f_i\cdot \mu_f + r_i\cdot \mu_r$ 与翻转后的内积并切换较优链，收敛后根据多数邻近基因的转录方向确定全局正义链。该算法在 28,223 个已知 ncRNA 簇中实现了 **80.0% 完全同链一致**（91.4% 的簇一致性 $>90\%$）。

随后，每簇抽样 $\le 20$ 条序列运行 CMfinder 0.4.1.9 并用 Infernal 扩展至全簇，在 **1,516,886 个簇**中获得覆盖度 $\ge 50\%$ 的代表性结构基序。经分层过滤：
- **已知 ncRNA**：仅 **1.5%** 与宽松 Rfam 注释重叠。
- **Rho 非依赖转录终止子**：利用 TerminatorNet（得分 $\ge 0.9$）、单发夹无假结结构及 $\ge 80\%$ 上游同链 CDS 规则，精准剔除 **476,178 个（31.4%）** 终止子背景。
- **CaCoFold 共变分级**：强共变支持（$\ge 5$ 对显著共变碱基且 $O/E \ge 0.50$）占 **25.3%**，弱共变占 **28.3%**，无共变/功效不足占 **15.0%**。

### 4.2 ±5 kb 蛋白结构域与 Foldseek 3Di 结构折叠富集

在 ±5 kb 窗口内共提取 **14.7 亿（1,471,319,620）** 条邻近蛋白序列（90% 一致性聚类为 4.14 亿代表蛋白）：
- **已知结构域架构**：InterProScan（Pfam 37.4）为 62.7% 的蛋白赋予了 N-to-C 端结构域架构；单侧 Fisher 精确检验（Bonferroni 校正 $p \le 10^{-30}$ 且 $\ge 20\%$ 位点邻接）联合强共变筛选出 **20,149 个**高置信候选簇（$f_c > 0.5$）。该管线不仅自发重现了 IS110 桥接 RNA（簇 #217,088）与 IsrB $\omega$RNA（簇 #16,688），还发现代谢酶共调控 5' 前导序列（簇 #630,527）及未知结构域 DUF736 上游基序（簇 #378,112）。
- **无 Pfam 注释蛋白的折叠挖掘**：通过 **ProstT5** 将 4.14 亿代表蛋白翻译为 Foldseek 3Di 结构字母表并聚类比对 PDB100/Swiss-Prot，在无 Pfam 富集的强共变簇中成功发现如 **簇 #566,452**——其下游紧邻一个未注释但结构高度类似枯草芽孢杆菌应激蛋白 **YndB** 的保守折叠。

![c5p08_fig2](../attachments/Zotero/sunSystematicMappingProkaryotic/c5p08_fig2.png)

## 五、 周期性 Token 熵谱与桥接 RNA 靶向进化挖掘

### 5.1 Token 熵自相关揭示 RNA 引导串联重复阵列

为了在不依赖任何种子序列的情况下系统发现 CRISPR 样串联重复阵列，团队对 **4,951,832** 个（$\ge 20$ 条可用序列）簇计算双链最小熵轨迹的零填充 FFT 自相关（滞后 $p=0\text{–}120\text{ nt}$），并剔除遗漏 CDS 第三位密码子摆动导致的 **3 nt 及其倍数周期**假阳性。在峰显著度 $\ge 0.7$ 的 **1,672 个周期簇（365K 序列）** 中，主周期呈现极度尖锐的三模态分布（占 **96.1%**）：

| 周期带 | 簇数量 / 序列数 | 典型重复单元特征 | 共定位效应蛋白及 ESMFold TM-score | 新发现与变体 |
| :--- | :--- | :--- | :--- | :--- |
| **5 nt** | **99 簇** | 经典 `GGY/NN`（3 nt 固定 + 2 nt 可变） | **Vipr**（UniProt: X1U2U4），**TM = 0.800** | **21 簇（6,318 序列）非经典变体**（`GAC/NN`、`CAC/NN`、`WGT/NN`、`TGH/NN`） |
| **18 nt** | **26 簇** | 短交替直接重复序列 | **FpTasA**（TIGR-Tas），**TM = 0.678** | 完整重现 TIGR 阵列与效应蛋白结构偶联 |
| **60–79 nt** | **1,481 簇（317K）** | 61 / 66 / 73 nt 三峰子分布（DR+Spacer） | **Cas12f**（PDB: 8J12），**TM = 0.790** | 仅凭非编码嵌入即可一致区分 Cas 亚型（cctyper 验证） |
| **其他（3.9%）** | **66 簇** | 10 nt（32 簇 A-tracts DNA 弯曲）；**8 nt / 7 nt** | 无显著蛋白共定位 | **#8,581（8 nt）**与 **#156,623（7 nt）**反向互补回文“串珠状”发夹阵列 |

![c5p08_mech4](../attachments/Zotero/sunSystematicMappingProkaryotic/c5p08_mech4.webp)

> [!tip] 原理插图导读
> **图 M4（`c5p08_mech4.webp`）** 展示了如何利用信息论周期谱实现“无参考”效应系统反推：通过剔除 3 nt 密码子噪音，FFT 自相关精确分离出 VIPR（5 nt）、TIGR（18 nt）与 CRISPR（60–79 nt）三大阵列家族，并捕捉到缺乏已知蛋白伴侣的回文“串珠状”RNA 候选阵列（#8,581，邻近基因 89% 同向排列）。

![c5p08_fig3](../attachments/Zotero/sunSystematicMappingProkaryotic/c5p08_fig3.png)

### 5.2 IS110 桥接重组酶靶向重聚类：超长引导序列（TPN = 34 nt）bRNA

[[桥接RNA|bridge RNA]]（bRNA）是 IS110 转座酶的双特异性引导 RNA，其靶标结合环（TBL）和供体结合环（DBL）分别识别靶标 DNA 与供体 DNA。在基因组工程应用中，**总可编程核苷酸（Total Programmable Nucleotides, TPN）** 越长，位点特异性越高。

![c5p08_mech5](../attachments/Zotero/sunSystematicMappingProkaryotic/c5p08_mech5.webp)

> [!tip] 原理插图导读
> **图 M5（`c5p08_mech5.webp`）** 演示了 COMPASS 从“宏观全景”切入“单家族精修”的工程范式：聚焦 2,332 个 IS110 邻域簇（181,180 条序列）进行精确 kNN 重聚类，结合 MGEfinder 空位点边界重建与 CCMpred 跨分子带符号共变分析，从 32,190 个位点中锁定 **6,113 个 TPN > 28 nt** 的超长引导变体，并通过 **Protenix** 无约束全原子共折叠验证了 **c14 rank 17（TPN = 34 nt）** 的突触四聚体配对构象。

具体定量结果如下：
- **模型构建与规模**：86 个经人工核验 4 位点 RNA-DNA 共变的协方差模型覆盖 **32,190 个 bRNA 位点**，全库 TPN 范围为 **12–40 nt**（中位 **25 nt**）。
- **基准保真度**：大肠杆菌经典 IS621 所在的 **Cluster 267** 中位 TPN 为 27 nt（实验值为 28 nt），预测的 4 段引导区几乎完全复现实验配对（仅 DBL 相差 2 bp）。
- **高特异性候选**：共有 **6,113 个（19.0%）** bRNA 预测 TPN 超过 28 nt。在中位 TPN 高达 30 nt 的 6 个顶尖簇中，**Cluster 14**（359 位点）有 68% 成员超越 IS621；其代表位点 **c14 rank 17** 具备 **34 nt** 引导配对（TBL 17 bp = 8+9，DBL 17 bp = 9+8）。使用开源 AlphaFold3 复现架构 **Protenix** 对 4 个重组酶单体、1 条 166 nt bRNA 及 8 条预解链 DNA 进行无约束共折叠，自发形成 35 对引导碱基配对（重原子中位距离 **2.75 Å**，**ipTM = 0.859**，pTM = 0.879，平均 pLDDT = 82.3）。

![c5p08_fig4](../attachments/Zotero/sunSystematicMappingProkaryotic/c5p08_fig4.png)

## 六、 “科学家-智能体协同”大规模暗物质挖掘

面对仅 1.5% 已注释的 514 万非编码簇，传统人工逐簇检索无法匹配数据规模。团队基于 OpenAI Codex CLI 开发了 **`compass-agent`** 协同框架：由主控智能体（`gpt-6-astra`）调度最多 6 个并行挖掘子智能体（`gpt-6.1-sol`），通过只读 **COMPASS MCP 服务器**（12 个类型化工具 + 6 GB 内存限额只读 SQL）、**Europe PMC/PubMed MCP** 及本地生信工具链（Infernal、R-scape、Foldseek、ViennaRNA 等）自主执行分析，并由无上下文的**独立盲审评分智能体**按预设准则复核。

![c5p08_mech6](../attachments/Zotero/sunSystematicMappingProkaryotic/c5p08_mech6.webp)

> [!tip] 原理插图导读
> **图 M6（`c5p08_mech6.webp`）** 总结了 `compass-agent` 的两种科研挖掘范式：左侧为三层智能体与双 MCP 工具底座；中间为**交互式探针+ISM 模式**，在 Rfam 模型全面失效的“亚阈值区”重现了远缘氟离子核糖开关与锤头状核酶；右侧为**准则驱动的无人值守战役**，在 11,849 条假设中经盲审与 9 套公共 RNA-seq 实证锁定 **PhoH2 相关 357 nt 多茎 ncRNA（#1,412,455）**。

![c5p08_fig5](../attachments/Zotero/sunSystematicMappingProkaryotic/c5p08_fig5.png)

### 6.1 交互式探针挖掘与 ISM 可解释性归因

在 4,096 维簇质心嵌入上训练 L2 正则逻辑回归探针，在留一家族交叉验证（held-out family）中：
- **核糖开关探针**（29 种配体家族）：中位 AUROC 达 **0.997**；成功在未注释簇中锁定 **Cluster #418,142**（307 位点），其稳定共定位于 `crcB` 氟离子转运蛋白上游，具备完整适配体与 Shine-Dalgarno 序列，但全部成员在 Rfam RF01734 模型下最高仅 28.9 bits（低于 GA 阈值 34.0）。
- **核酶探针**（10 类催化 RNA，1,975 正例簇 vs 3,960 非催化 ncRNA 负例）：锤头状核酶留一家族 AUROC 高达 **0.9998**（远超余弦最近邻基线 0.672）；锁定 **Cluster #1,533,398**（152 位点），保留了经典三茎架构与 `5'-CUGA-3'` 催化核心，但 6 个 Rfam 锤头模型最高仅 26.4 bits（均未达标）。
- **In silico 饱和突变（ISM）**：对代表位点逐碱基替换并重算探针 logit 变化，证实探针的决策敏感峰精准落在保守适配体与催化核心基序上，而非侧翼序列偏倚。

![c5p08_sfig13](../attachments/Zotero/sunSystematicMappingProkaryotic/c5p08_sfig13.png)

### 6.2 准则驱动的无人值守挖掘：PhoH2 相关多茎 ncRNA

针对核酸酶–解旋酶（PIN–PhoH）邻域，智能体军团在 4 轮独立测试中筛选了 **14,722 个簇**（评估 **11,849** 条假设），经 9 项加权准则（0–4 分，总分 $\ge 60\%$、证据覆盖度 $\ge 80\%$ 且通过 11 项硬性检查）与盲审后，**Cluster #1,412,455** 成为唯一全项达标的最高分候选：
- **结构与共定位**：携带 **357 nt** 保守多茎 RNA 结构（75% 共变支持），在 326 个位点中有 148 个紧邻、228 个在 ±5 kb 内存在 **PhoH2**（PIN_4–PhoH）基因。
- **转录组实证**：智能体自主检索 SRA 公共数据库，分析 *Pedobacter mucosus* Q8-18 的 **9 套链特异性 RNA-seq 文库**（1.209 亿质控读段对，98.56–99.34% 比对率），证实该 357 nt 基序存在极高浓度的正义链转录覆盖。
- **进化谱系分化**：对 7,477 条代表性 PhoH2 蛋白构建最大似然系统发育树，揭示了不同 PhoH2 进化枝（如 Bacteroidota 支系）分别与截然不同的 5' 或 3' 端结构化 RNA 家族共演化。

## 七、 局限性与未来展望

> [!warning] 方法边界与未解之题
> 1. **计算预测尚待湿实验验证**：文中报道的 20,149 个候选簇、超长引导 bRNA（如 c14 rank 17）、远缘核糖开关/核酶及 PhoH2 相关 ncRNA 均属计算与转录组层面的高置信提名，其真实体内结合、催化与重组活性仍需生化与细胞实验验证。
> 2. **解释偏倚**：尽管聚类过程完全无监督，下游筛选仍依赖于**碱基共变**与**周期重复**等已知特征，可能遗漏缺乏强二级结构或非重复型的新型非编码功能元件。
> 3. **向病毒与真核基因组拓展的挑战**：病毒基因组高度致密且存在大量重叠阅读框，难以干净切分基因间区；而真核基因间区长出数个数量级（无法直接全长池化），且缺少原核操纵子式的紧密基因组共定位信号，共变统计功效亦受限于真核样本多样性。

## 八、 深度自测与工程实践思考题

**1. 为什么在从 Evo-PIN 提取基因间区嵌入时，作者没有采用标准的全局均值池化（mean pooling），而是专门设计了“坐标重索引 ($i\to i+1$) + 双链低熵阈值（$<1.3047\text{ nats}$）计数加权池化”？这一设计解决了自回归基因组语言模型的哪两个底层痛点？**

> [!success]- 参考解析
> 该设计同时解决了自回归语言模型的**因果错位痛点**与**长序列信噪比稀释痛点**：
> 1. **因果坐标对齐**：自回归模型在位置 $i$ 的隐层表征是为了预测位置 $i+1$ 的碱基，因此必须将嵌入和熵整体向右重索引至 $i+1$，才能在掩蔽侧翼 20 nt 编码区填充时精确剥离基因间区边界，并在双链比对时对齐同一物理碱基坐标。
> 2. **消除背景序列稀释与链不对称性**：基因间区中位长度 113 bp（最长可达 10,000 nt），功能性 ncRNA 往往只占其中一小段，全局均值池化会被大量进化中性漂变的间隔区向量稀释（质量分仅 0.60）。由于模型仅在 ncRNA 的实际编码链（正义链）上表现出极低的预测不确定性（熵中位数降低 73%），利用随机序列 1% 分位阈值 $1.3047\text{ nats}$ 过滤并按双链低熵 token 数加权融合，相当于在无需任何结构标注的情况下实现了“功能位点注意力聚焦”，将聚类质量分进一步提升至 0.65。

**2. 在基于 Categorical Jacobian 重建 RNA 碱基接触图时，如果仅对单向正义链做单碱基突变扰动，会丢失一半的接触信号。作者是如何克服自回归模型的单向因果掩码（causal mask）限制的？**

> [!success]- 参考解析
> 在自回归（因果）语言模型中，位置 $i$ 的突变只能影响下游位置 $j > i$ 的输出 logits，无法反向影响上游位置 $j < i$，因此单次正向传代只能填充接触矩阵的上三角（$j > i$）。作者通过**正向序列 + 反向互补序列双路扰动**解决这一限制：正向传代计算所有 $j > i$ 的雅可比条目；将序列取反向互补后再次进行饱和突变，提取下游响应并把位置坐标和碱基类型映射回原始正义链，从而精准补齐所有 $j < i$ 的下三角条目；最后对完整 $L\times 4\times L\times 4$ 张量沿四轴中心化、对称平均、取 $4\times 4$ 块 Frobenius 范数并施加平均乘积校正（APC），即可在不修改模型因果架构的前提下得到无偏的全对全 RNA 碱基共变接触图。

**3. 对比传统 Rfam 协方差模型（CM）搜索与本文的“Evo-PIN 线性探针 + ISM + `compass-agent`”工作流，为什么 Cluster #418,142（氟离子核糖开关）和 #1,533,398（锤头状核酶）在所有 Rfam 模型下均未达到 GA 阈值，却能被线性探针以 >0.997 的 AUROC 检出？在实际基因组挖掘管线中应如何防范“高分假阳性”？**

> [!success]- 参考解析
> **检出原因**：Rfam 协方差模型依赖固定共识比对列与严格的一级/二级结构打分（GA 阈值），当远缘同源物在核心区外围发生较大长度变化或碱基分化时（如 #418,142 在 RF01734 下最高仅 28.9 bits < GA 34.0），比对惩罚会使其落入阈值盲区。而 Evo-PIN 在 7.50 亿条进化序列上学会了抽象的“功能语义流形”，线性探针（L2 正则逻辑回归）只需在 4,096 维质心空间中找到分隔核心功能的超平面，即可容忍外围序列分歧并精准捕获远缘家族。
> **防假阳性工程策略**：如本文第 4.31–4.37 节所实践的，绝不能仅凭探针高分下结论，必须建立四重硬性护栏：（1）**ISM 归因验证**，确认探针高分确实由保守功能核心（如 `5'-CUGA-3'`）驱动而非 GC/长度混杂因子；（2）**R-scape CaCoFold 共变检验**，验证存在真实的进化补偿性碱基对；（3）**±5 kb 上下文共定位统计**（如 `crcB` 或 `PhoH2`），结合 Fisher 精确检验；（4）**盲审隔离机制**，由无探索对话历史的独立评分智能体按固定 Rubric 复核全部原始数据与公共 RNA-seq 转录证据。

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
