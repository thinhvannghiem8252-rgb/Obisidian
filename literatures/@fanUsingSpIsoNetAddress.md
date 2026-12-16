---
title: Using spIsoNet to address the preferred-orientation problem in cryoEM reconstructions
tags:
- Literature/GeneEditing
- 结构生物学/冷冻电镜算法
- 前沿实验技术/优势取向校正
- 深度学习/自监督重构
- 实验协议/RELION集成
authors:
- Hongcheng Fan
- Yun-Tao Liu
- Z. Hong Zhou
journal: ''
year: 2026
published: '2026'
doi: 10.64898/2026.06.29.735357
status: 精读完成
related: []
collections:
- 基因编辑/6. 结构生物学与前沿实验技术
citekey: fanUsingSpIsoNetAddress
zotero-key: 77ME8X4F
zotero_uri: zotero://select/library/items/77ME8X4F
---

# Using spIsoNet to address the preferred-orientation problem in cryoEM reconstructions

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/77ME8X4F)
> - **PDF 附件**：[Fan 等 - Using spIsoNet to address the preferred-orientation problem in cryoEM reconstructions.pdf](file:///C:/Users/yang/Zotero/storage/5UBQB2FU/Fan%20%E7%AD%89%20-%20Using%20spIsoNet%20to%20address%20the%20preferred-orientation%20problem%20in%20cryoEM%20reconstructions.pdf)
> - **Citekey**：`@fanUsingSpIsoNetAddress`
> - **所属专题导读**：[[00_导读_基因编辑_06_结构生物学与前沿实验技术|6. 结构生物学与前沿实验技术]]

---

> [!abstract] 论文核心定位与贡献总览
> 本文由加州大学洛杉矶分校（UCLA）**Z. Hong Zhou（周正洪）**团队的 **Hongcheng Fan** 与 **Yun-Tao Liu**（共同第一作者）撰写，作为其 2025 年 *Nature Methods* 原创算法论文（Liu et al., *Nat. Methods* 22, 113–123, 2025）的**标准操作协议（Protocol）**发布于 bioRxiv。文章系统提供了开源自监督深度学习软件 **spIsoNet v1.0** 的端到端实战指南，围绕单颗粒冷冻电镜（[[单颗粒冷冻电镜|Single-Particle CryoEM, SPA]]）与冷冻电子断层扫描子断层平均（[[子断层平均|Subtomogram Averaging, STA]]）中的[[优势取向|Preferred Orientation]]难题，构建了两大互补且可串联的工作流：（1）**图谱各向异性校正（Procedure 1: Map Anisotropy Correction）**，直接基于两套半图、溶剂掩膜与三维傅里叶壳层相关（[[三维傅里叶壳层相关|3D Fourier Shell Correlation, 3DFSC]]）体积恢复方向分辨率并抑制噪声；（2）**粒子错位校正（Procedure 2: Particle Misalignment Correction）**，通过 `relion_wrapper.py` 将 spIsoNet 嵌入 RELION 外部重构迭代闭环，逐轮正则化参考图以纠正欧拉角估计误差。协议在四卡 NVIDIA A100 工作站上约 **7 小时**即可走完全部双流程，并以中度偏倚的倾转流感血凝素（HA）三聚体（`EMD-8731`）与极重度偏倚的未倾转 HA 三聚体（`EMPIAR-10096`）为基准，给出了完整的命令行参数、质量控制检查点、RELION 5.0 兼容方案、故障排查矩阵及 EMDB 沉积合规标准。

## 1. 核心工程参数速查表

为便于结构生物学实验与计算人员在集群环境中快速部署与复现，下表汇总了本文披露的全部核心元数据、硬件基线、算法超参数、基准案例指标与未报告项核查结果。

| 参数类别 | 核心指标 / 参数名 | 原文核实值 / 工程规范 | 备注与适用边界 |
| :--- | :--- | :--- | :--- |
| **文献元数据** | 标题 / 作者 / 年份 | Fan H.#, Liu Y.-T.#, Zhou Z. H.* (2026) | bioRxiv 2026-07-03；DOI: `10.64898/2026.06.29.735357` |
| **开源生态** | 代码仓库与协议 | `https://github.com/IsoNet-cryoET/spIsoNet` | **spIsoNet v1.0**，MIT License；教程见 `/tree/main/tutorial` |
| **数据与社区** | 基准数据 / 讨论组 | Zenodo `records/20783378` / Google Group `spisonet` | 含预期结果、教程子集与社区排障汇总 |
| **最低硬件基线** | GPU / CPU / RAM / 磁盘 | ≥1× NVIDIA GPU (≥12 GB VRAM)、≥64 CPU、64 GB RAM、250 GB 磁盘 | 基准测试环境为 **4× NVIDIA A100 GPU** |
| **依赖软件栈** | RELION / IMOD / ChimeraX | RELION **3.1 或 4.0**；IMOD ≥4.11；ChimeraX ≥1.6.0 | RELION 5.0+ 需独立 Conda 环境并**禁用 Blush 正则化** |
| **评估指标体系** | 方向分辨率 / 取向效率 | **3DFSC**（球度）、**FSO**、**Bingham 检验 (BT)**、**cryoEF** ($E_{od}$) | **cFAR** 指标：**原文未报告** |
| **Procedure 1 耗时** | Map Anisotropy Correction | 总计 **~40 min**（准备 1 min + 3DFSC 2 min + 训练 35 min + 后处理 2 min） | 独立半图输入，支持 RELION 与 cryoSPARC 风格半图 |
| **Procedure 1 超参** | `--alpha` / `--beta` / `--limit_res` / `--epochs` | 默认 `alpha=1`、`beta=0.5`、`limit_res=3.5`（默认金标准 FSC）、`epochs=30` | `acc_batches=2` 降显存；`--epochs 0` 支持预训练直接预测 |
| **Procedure 2 耗时** | Particle Misalignment Correction | 总计 **~6 h**（4×A100 GPU，EMPIAR-10096 子集） | 每轮 RELION 迭代内部重训 spIsoNet，显著慢于常规精修 |
| **Procedure 2 环境变量** | 触发条件与训练控制 | `START_HEALPIX=3`、`START_RESOLUTION=15`、`RETRAIN_EACH_ITER=True`、`EPOCHS=5` | `WHITENING=True` (`LOW=10`)、`FSC_WEIGHTING=True` |
| **Procedure 2 RELION 参数** | 必选与防坍塌开关 | `--external_reconstruct`、`--solvent_mask`、`--solvent_correct_fsc`、`--keep_lowres` | `--keep_lowres` 保留至 `--ini_high 10` Å 的可靠参考低频 |
| **基准案例 1 (中度)** | 倾转流感 HA 三聚体 (`EMD-8731`) | Procedure 1 后 405–454 α-螺旋螺距与侧链显著恢复；30 与 50 epochs 无质变 | 具体定量 3DFSC 球度与拟合 PDB 编号：**原文未报告** |
| **基准案例 2 (极重度)** | 未倾转流感 HA 三聚体 (`EMPIAR-10096`) | 标准 RELION 彻底坍塌 → Procedure 2 达 **~3.5 Å**（FSC 0.143），C3 对称，170 Å 直径 | 154–175 / 195–228 / 238–251 β-片层与 405–454 α-螺旋清晰；PDB 编号：**原文未报告** |

## 2. 问题物理本质与机制直觉类比

在单颗粒冷冻电镜中，生物大分子在玻璃态冰层中的三维取向均匀性决定了三维傅里叶空间的采样完备度。然而在实际冷冻制样过程中，蛋白质复合物极易吸附于[[气水界面|Air-Water Interface, AWI]]或支持膜界面，引发严重的**优势取向**（甚至伴随复合物解离与构象变性）。根据[[中央切片定理|Central Slice Theorem]]，每张二维投影图像的二维傅里叶变换对应于三维傅里叶空间中一个过原点的中心切片；当颗粒欧拉角高度集中于某一优势视角（例如未倾转流感 HA 三聚体绝大多数呈现俯视图）时，三维傅里叶空间中沿垂直冰面方向（$k_z$ 轴）会形成大范围的**欠采样区或缺失锥（Missing Cone / Under-sampled Region）**。

> [!tip] 机制直觉类比：有限角 CT 缺失锥插值与各向同性先验约束
> 可以将冷冻电镜的优势取向问题精准类比为**受限角度工业/医学 X 射线计算机断层扫描（Limited-Angle CT）**中的缺失锥重建病态反问题：
> 1. **傅里叶空间缺失锥与点扩散函数（PSF）拉长**：当 CT 扫描机架无法围绕被测物体完成完整 $180^\circ$ 旋转（例如仅能采集赤道面附近视角，缺失极轴方向投影）时，三维傅里叶空间极轴方向出现信息空洞（对应冷冻电镜中低强度的 3DFSC 区域）。该空洞在实空间等效于真实物体密度与一个沿极轴严重拉长的各向异性点扩散函数发生卷积，直接导致重建体沿 Z 轴出现条纹拖尾、截面拉长与局部边界模糊（即 **Map Anisotropy**）。
> 2. **自监督旋转等变性的物理本质**：与依赖外部解剖图谱库的有监督修复不同，spIsoNet 利用了生物大分子在局部微观尺度上满足**三维旋转各向同性统计先验**（即无论 α-螺旋或 β-折叠指向空间哪个方向，其局部化学键与二级结构密度特征服从同一物理分布）。它好比对已重建的 CT 体积施加随机三维旋转，把原本扫描最清晰的赤道方向结构特征人为转入“缺失锥盲区”，再用实测的 3DFSC 缺失锥掩膜将其遮挡，强迫神经网络学会仅凭周边完整方向的上下文来精准补全被遮挡的缺失锥高频信息。
> 3. **双级联错位阻断**：在标准冷冻电镜迭代精修中，缺失锥不仅扭曲静态图像，还会把畸变的参考体积反馈给下一轮姿态配准——如同用一把刻度弯曲的尺子反复校准投影角度，导致欧拉角误差雪崩式累积（**Particle Misalignment**）。spIsoNet 的 Procedure 2 相当于在每一轮 CT 反投影迭代之间插入一个“各向同性物理正则化器”，先修正参考尺子的形变，再重新配准粒子角度，从而打破恶性循环。

![c6p07_mech1](../attachments/Zotero/fanUsingSpIsoNetAddress/c6p07_mech1.webp)

> [!tip] 原理插图导读
> **图 M1** 从物理制样、傅里叶空间映射与实空间后果三个层级完整拆解了优势取向的双级联失效机制：（1）左栏对比理想玻璃态冰层的均匀取向与气水界面（AWI）吸附导致的俯视图绝对主导现象（如 `EMPIAR-10096`）；（2）中栏依据中央切片定理展示傅里叶空间赤道面高采样区与极轴缺失锥（Missing Cone）的几何关系，并阐明 3DFSC 扁球体如何作为方向分辨率与欠采样分布的定量代理；（3）右栏区分了两类递进伪影——直接由缺失锥引发的图谱各向异性（对应 Procedure 1）以及由畸变参考图诱发的迭代粒子错位累积（对应 Procedure 2），并点明两者并存时应遵循“先 P2 修正姿态、后 P1 提升各向同性”的串联逻辑。

### 2.1 诊断工具生态与既有缓解策略的局限

在介入校正之前，结构生物学家通常从**图谱域**与**取向域**两个维度量化优势取向的严重程度：
- **图谱域指标**：包括经典的 **3DFSC 球度（Sphericity）**（评估各方向分辨率的离散程度），以及近年提出的[[傅里叶壳层占有率|Fourier Shell Occupancy, FSO]]与[[宾厄姆检验|Bingham Test, BT]]。FSO 曲线随空间频率升高而变化，接近 1 表示近均匀各向同性，数值下降则指示各向异性加剧；BT 进一步检验球面上可靠方向分布的均匀性，用于区分“方向性各向异性”与“全局高频信号均匀衰减”。
- **取向域指标**：以 **cryoEF** 为代表，基于粒子分配到的欧拉角计算取向分布效率指标 $E_{od}$；$E_{od}$ 越低，说明非均匀角采样越容易在重构中引发方向依赖的分辨率损失。

在缓解手段上，早期实验策略（化学修饰如 PEGylation、添加表面活性剂如 CHAPSO 或 DM 抑制 AWI 吸附、使用连续支持膜如超平石墨烯/HFBI/链霉亲和素、微流控时间分辨快速冷冻、厚冰区采集及倾转样品台采集）往往需要耗时的试错筛选，且伴随背景噪声升高、新界面吸附、束流诱导漂移加剧或倾转离焦梯度增大等代价。在计算端，既有方法各具侧重：
- **有监督后处理工具（DeepEMhancer、EMReady）**：基于实验图谱与原子模型生成的目标密度对进行有监督训练，主要用于增强视觉可读性，但存在引入外部模型先验偏倚的风险；
- **非深度学习反卷积（AR-Decon）与信噪比迭代重构（SIRM）**：前者通过反卷积表征优势取向的点扩散函数恢复各向同性，后者通过剔除错位颗粒并结合双空间信噪比约束迭代重构缓解畸变；
- **生成式辅助颗粒法（cryoPROS）**：利用自监督深度生成模型合成取向均匀的“辅助颗粒（auxiliary particles）”并与实验颗粒协同精修以改善姿态估计。

相比之下，**spIsoNet** 采用完全**自监督（self-supervised）**范式，直接从目标数据集本身的半图与 3DFSC 学习各向同性先验，既能独立改善图谱各向异性，又能无缝接入 RELION 迭代精修框架修正粒子欧拉角，且同时兼容 SPA 与 cryoET STA。

![c6p07_fig1](../attachments/Zotero/fanUsingSpIsoNetAddress/c6p07_fig1.png)

如**原文 Fig. 1** 所示，spIsoNet 协议由橙色分支（Procedure 1: Map Anisotropy Correction）与蓝色分支（Procedure 2: Particle Misalignment Correction）构成，中间以虚线箭头标示了可选的**串联通道**——即 Procedure 2 输出的错位校正半图可进一步输入 Procedure 1 进行深度各向异性精修。

## 3. Procedure 1 深度解析：图谱各向异性校正（Map Anisotropy Correction）

Procedure 1 是 spIsoNet 的核心算法底座，也推荐作为用户评估自身数据改善潜力的快速测试入口（4×A100 环境下总耗时仅约 **40 分钟**）。

### 3.1 输入准备与 3DFSC 代理滤波器构建

Procedure 1 严格需要三类输入文件（见**原文 Fig. 2**）：（1）来自 RELION 3D 精修或 cryoSPARC 均一/非均一精修的**两套未滤波独立半图**（`half_map_1.mrc` 与 `half_map_2.mrc`）；（2）界定蛋白边界的**溶剂掩膜**（`mask.mrc`）；（3）描述三维方向分辨率各向异性的 **3DFSC 体积**（`FSC3D.mrc`）。

![c6p07_fig2](../attachments/Zotero/fanUsingSpIsoNetAddress/c6p07_fig2.webp)

在具体操作中，第一步通过 CPU 多线程并行计算 3DFSC 体积（耗时 ~2 min，无需 GPU）：

```bash
conda activate spisonet
spisonet.py fsc3d emd_8731_half_map_1.mrc emd_8731_half_map_2.mrc \
  emd_8731_msk_1.mrc --ncpus 16 --limit_res 3.5
```

此处 `--limit_res` 默认采用基于金标准 FSC 0.143 判据的全局分辨率（本案例显式设为 `3.5` Å）。在得到的 `FSC3D.mrc` 正交切片（Fig. 2f）中，低灰度值区域直接对应傅里叶空间欠采样方向；将该 3DFSC 体积作为傅里叶滤波器作用于任意三维密度图，即可在数学上近似模拟具有同等优势取向偏倚的冷冻电镜观测退化过程。

> [!info] 手性差异检查点（Pause Point）
> 在基准测试集 `EMD-8731` 中，下载的两套半图与溶剂掩膜相对于 EMDB 沉积终图 `emd_8731.mrc` 具有相反的手性（Handedness）。原文明确指出，**手性相反不影响 spIsoNet 的网络训练**；用户既可在训练前翻转输入，也可如本协议所示，在后处理完成后于 UCSF ChimeraX 中执行 `vop flip #vol_num` 翻转终图以对齐沉积手性。

### 3.2 自监督 3D U-Net 双损失机制与超参数调控

spIsoNet 采用 3D U-Net 架构，在无需任何外部原子模型或干净真值配对数据的前提下，通过**数据一致性损失（Data-Consistency Loss）**与**三维旋转等变性损失（Rotation-Equivariance Loss）**的协同优化实现缺失锥信息恢复，并默认融合[[Noise2Noise 跨半图降噪|Noise2Noise Denoising]]以生成更洁净的密度图 `[背景补充：Noise2Noise 利用两套独立半图信号相同、随机噪声零均值且相互独立的统计特性，以另一半图为监督目标实现无干净真值的去噪]`。

![c6p07_mech2](../attachments/Zotero/fanUsingSpIsoNetAddress/c6p07_mech2.webp)

> [!tip] 原理插图导读
> **图 M2** 完整剖析了 Procedure 1 的自监督训练引擎与工程闭环：（A）左栏列出三元标准输入及其物理角色；（B）中栏展示 3D U-Net 如何将输入半图映射到双分支损失——上方**数据一致性分支**利用 3DFSC 滤波器与另一独立半图监督比对，在保真实测高频信号的同时完成 Noise2Noise 降噪（由 `--beta` 调控降噪权重）；下方**旋转等变性分支**对网络预测图施加随机三维旋转并再次叠加 3DFSC 缺失锥退化，迫使网络重建被遮挡方向的各向同性结构（由 `--alpha` 调控平滑度与等变权重）；（C）右栏强调输出产物为**未锐化半图**，必须配合 `relion_postprocess` 锐化并遵守 EMDB 沉积红线。

从零启动训练的标准命令如下（4×A100 耗时 ~35 min）：

```bash
spisonet.py reconstruct emd_8731_half_map_1.mrc emd_8731_half_map_2.mrc \
  --aniso_file FSC3D.mrc --mask emd_8731_msk_1.mrc \
  --limit_res 3.5 --epochs 30 --alpha 1 --beta 0.5 \
  --output_dir isonet_maps --gpuID 0,1,2,3 --acc_batches 2
```

四大关键超参数的物理意义与工程调优策略如下：
1. **`--alpha`（默认 `1`）**：控制数据一致性损失与旋转等变性损失的相对权重。增大 `--alpha` 会加重旋转等变约束，通常产生更平滑的密度图。
2. **`--beta`（默认 `0.5`）**：控制降噪与缺失信息恢复的相对权重。当校正图出现过多高频噪声时，应适当增大 `--beta` 以增强去噪效果。
3. **`--limit_res`（默认金标准 FSC 分辨率）**：设定训练分辨率上限。若设定过高（超出数据真实信噪比支撑），会将噪声引入网络，导致输出过噪，需采用更保守的截断值。
4. **`--epochs`（默认 `30`）与断点续训/直接推理**：输出目录会保存校正半图 `correctedXXX.mrc`、权重文件 `XXX.pt` 与损失曲线 `lossXXX.png`。若任务中断或需延长训练，可通过 `--pretrained_model spisonet_maps/XXX.pt` 配合新 `--epochs`（例如 `20`，等效总计 `50` epochs）增量续训；若设 `--epochs 0` 并指定 `--pretrained_model`，则跳过训练直接执行前向预测。

### 3.3 后处理锐化与收敛性质量控制

spIsoNet 本身不内置图谱锐化模块，必须调用 RELION 的 `relion_postprocess` 执行自动 B-factor 估算（`--auto_bfac`）或手动指定 B-factor 与低通滤波（`--adhoc_bfac` / `--low_pass`）。为客观判断最佳训练轮次，作者建议对不同 epoch 输出的半图施加**相同的 B-factor** 锐化后，在 **IMOD** 中快速载入并对比正交切片。

![c6p07_edfig1](../attachments/Zotero/fanUsingSpIsoNetAddress/c6p07_edfig1.webp)

**原文 Extended Data Fig. 1** 展示了 `EMD-8731` 训练过程中的损失函数收敛曲线与正交切片演变：平均损失从 Epoch 0 的约 `1.06` 急速下降，至 Epoch 30 降至约 `0.68` 并进入平台期；继续训练至 Epoch 50（约 `0.67`）时，在同等锐化参数下正交切片未见实质性画质提升，验证了默认 **30 epochs** 的最优计算性价比。

## 4. Procedure 2 深度解析：粒子错位校正（Particle Misalignment Correction）

当数据集存在极端优势取向时，仅对最终畸变图谱做 Procedure 1 无法挽回已经在迭代精修中分配错误的粒子欧拉角。此时必须启用 **Procedure 2**，将 spIsoNet 的各向异性校正能力深度耦合进 RELION 的 3D 自动精修（`relion_refine_mpi`）循环中。

### 4.1 RELION 外部重构闭环耦合架构

Procedure 2 的核心工程机制是利用 RELION 提供的**外部重构钩子（External Reconstruction Hook）**：通过在 Shell 环境中配置 `RELION_EXTERNAL_RECONSTRUCT_EXECUTABLE` 指向 `spIsoNet/bin/relion_wrapper.py`，使 RELION 在每一轮精修的 M-step 重建出独立半图后，自动移交控制权给 spIsoNet。

```mermaid
flowchart TD
    A["输入: 颗粒栈 (.mrcs) + CTF元数据 (.star) + 掩膜 + 10 Å参考图"] --> B["RELION E-step: 全局/局部欧拉角姿态搜索"]
    B --> C["RELION M-step: 按更新姿态独立重建半图 (备份 *_unfil_backup.mrc)"]
    C --> D{"是否达到触发阈值? (HEALPIX>=3 或 分辨率<=15 Å)"}
    D -- "否" --> B
    D -- "是" --> E["relion_wrapper.py: 白化(>=10 Å) + FSC加权 + 实时计算3DFSC"]
    E --> F["逐轮从头重训 spIsoNet (RETRAIN_EACH_ITER=True, EPOCHS=5)"]
    F --> G["金标准FSC低通滤波 + 可选 --keep_lowres 锚定低频(<=10 Å)"]
    G --> H{"RELION 精修是否收敛?"}
    H -- "否 (输出各向同性参考半图)" --> B
    H -- "是" --> I["输出 run_data.star 与独立半图 run_half1/2_class001_unfil.mrc"]
    I --> J["relion_postprocess 锐化 (可直接用于金标准FSC评估与EMDB主沉积)"]
    I -. "可选串联" .-> K["输入 Procedure 1 进一步提升图谱各向同性"]
```

![c6p07_mech3](../attachments/Zotero/fanUsingSpIsoNetAddress/c6p07_mech3.webp)

> [!tip] 原理插图导读
> **图 M3** 详细刻画了 Procedure 2 的闭环数据流与关键工程护栏：（1）左侧闭环展示 RELION 在 E-step（全局 `healpix_order 2` 过渡至局部 `auto_local_healpix_order 5`）与 M-step（独立半图重建与备份）之间如何触发 `relion_wrapper.py`；（2）虚线框内揭示了内部三段式处理——触发阈值检查与白化/FSC 加权预处理、每轮从头轻量重训（5 epochs，防止固化早期低分辨伪影）、以及金标准 FSC 低通截断与 `--keep_lowres` 低频参考锚定；（3）右侧栏重点解答了为何最终半图依然严格满足金标准 FSC 独立性（由 RELION 依据更新后的 `run_data.star` 独立反向投影生成），并强调了避免 AlphaFold 参考偏倚的约束策略。

### 4.2 关键环境变量与 RELION 命令行全解

运行 Procedure 2 前需依次激活环境并导出以下核心变量：

```bash
export RELION_EXTERNAL_RECONSTRUCT_EXECUTABLE="python <path_to_spIsoNet>/spIsoNet/bin/relion_wrapper.py"
export CONDA_ENV="spisonet"
export PATH=<path_to_spIsoNet>/spIsoNet/bin:$PATH
export PYTHONPATH=<path_to_spIsoNet>:$PYTHONPATH

# spIsoNet 内部超参与行为控制（均可通过环境变量微调）
export CUDA_VISIBLE_DEVICES="0,1,2,3"
export ISONET_ALPHA=1
export ISONET_BETA=0.5
export ISONET_START_HEALPIX=3
export ISONET_START_RESOLUTION=15
export ISONET_RETRAIN_EACH_ITER=True
export ISONET_EPOCHS=5
export ISONET_KEEP_LOWRES=False        # 可被 RELION 参数 --keep_lowres 覆盖
export ISONET_WHITENING=True
export ISONET_WHITENING_LOW=10
export ISONET_FSC_WEIGHTING=True
```

随后在基线目录启动 RELION 4.0 外部重构精修（以 `EMPIAR-10096` 子集为例，4×A100 耗时约 **6 小时**）：

```bash
mpirun -np 5 `which relion_refine_mpi` --o Refine3D/job001/run \
  --auto_refine --split_random_halves --i job025_tutorial.star \
  --ref HA_reference.mrc --firstiter_cc --ini_high 10 \
  --dont_combine_weights_via_disc --preread_images --pool 30 --pad 2 \
  --ctf --particle_diameter 170 --flatten_solvent --zero_mask \
  --solvent_mask mask.mrc --solvent_correct_fsc \
  --oversampling 1 --healpix_order 2 --auto_local_healpix_order 5 \
  --offset_range 5 --offset_step 2 --sym C3 --low_resol_join_halves 40 \
  --norm --scale --j 4 --gpu "" \
  --external_reconstruct --keep_lowres --pipeline_control Refine3D/job001/
```

> [!warning] `--keep_lowres` 与低分辨参考图的双刃剑效应
> 在极重度优势取向数据中，常规 RELION 迭代往往在早期即彻底跑飞。开启 `--keep_lowres` 会在后续全部迭代中持续保留用户提供参考图在 `--ini_high`（此处 `10 Å`）以内的低频结构信息，为粒子配准提供稳固的全局低频锚点。但必须警惕**参考偏倚（Reference Bias）**：
> - **首选来源**：来自少量倾转冷冻电镜数据重建或 cryoET 子断层平均（STA）的实验低分辨密度图；
> - **慎用 AlphaFold 模型**：若不得已采用 AlphaFold 预测模型转换的参考图，必须通过 `--ref_resolution` 严格限制高频信息注入，并将结果与未校正流程对照，确认改善的结构特征确由实验密度支撑。

每轮迭代中，RELION 会将外部校正前的原始半图备份为 `run_itXXX_half1_unfil_backup.mrc`，同时保存当轮 `correctedXXX.mrc`、3DFSC 体积、模型权重 `XXX.pt` 与损失曲线 `lossXXX.png`。**原文 Extended Data Fig. 3** 清晰记录了 `EMPIAR-10096` 在 Iterations 0、3、6、10、16、22 的正交切片演化：可见从第 0 轮模糊的低频轮廓，经第 6–10 轮二级结构初现，至第 16–22 轮高分辨蛋白内部密度与三聚体清晰边界逐步锁定。

![c6p07_edfig3](../attachments/Zotero/fanUsingSpIsoNetAddress/c6p07_edfig3.webp)

## 5. 双基准案例实证与工作流决策框架

论文选取了同一生物大分子体系——**流感血凝素（Influenza Hemagglutinin, HA）三聚体**在两种不同采集条件下的公开数据集，精准展示了中度与极重度优势取向的针对性解法。

### 5.1 基准案例 1：中度偏倚倾转集（EMD-8731）与 Procedure 1

`EMD-8731` 是通过倾转样品台采集并经标准 RELION 精修得到的 HA 三聚体图谱。尽管倾转采集在一定程度上缓解了缺失锥，但该沉积图谱仍存在明显的方向分辨率各向异性：在**原文 Fig. 3a–b** 中，标准精修图谱的跨膜/茎部区域（红圈所示）连续性差，代表性 α-螺旋区段（残基 **405–454**）呈现光滑的棒状密度，螺旋螺距模糊且侧链密度微弱甚至缺失。

经 spIsoNet Procedure 1（`--limit_res 3.5 --epochs 30 --alpha 1 --beta 0.5`）及 RELION 后处理锐化后（**原文 Fig. 3c–d**），整体图谱各向同性显著改善，残基 **405–454** 的 α-螺旋展现出清晰的螺旋螺距（α-helical pitch）以及连续、可辨识的氨基酸侧链密度，大幅提升了原子模型搭建的置信度。

![c6p07_fig3](../attachments/Zotero/fanUsingSpIsoNetAddress/c6p07_fig3.webp)

### 5.2 基准案例 2：极重度偏倚未倾转集（EMPIAR-10096）与 Procedure 2

`EMPIAR-10096` 代表了单颗粒冷冻电镜中极具挑战性的极端案例：在未倾转条件下采集的原始显微照片与 RELION 2D 分类（**原文 Fig. 4a–b**）显示，颗粒几乎完全以俯视图形式吸附，仅在极少数类别中观察到斜视图与侧视图（白色星标）。若直接采用标准 RELION 流程精修，图谱会因严重错位与缺失锥拖尾彻底坍塌（**原文 Fig. 4c**），完全丧失可解读的二级结构。

通过运行 spIsoNet Procedure 2（耦合 RELION 4.0 外部重构、C3 对称、`--ini_high 10` 与 `--keep_lowres`），粒子欧拉角历经全局与局部重新搜索后得以精确校正。最终由 RELION 独立重建并后处理的图谱在金标准 FSC 0.143 处达到约 **3.5 Å** 的近原子分辨率（**原文 Fig. 4d–e**）。在原子模型拟合视图（**原文 Fig. 4f**）中，无论是头部 β-折叠区域（残基 **154–175、195–228、238–251**）还是长 α-螺旋茎部区域（残基 **405–454**），主链走向与大体积侧链密度均清晰可辨。

![c6p07_fig4](../attachments/Zotero/fanUsingSpIsoNetAddress/c6p07_fig4.webp)

### 5.3 适用边界、实验协同与跨方法横向定位

作者在 Limitations 中保持了严谨的科学克制：**spIsoNet 无法凭空创造超出实验冷冻电镜数据物理支撑的高分辨率信息**。若某数据集极端受限于单一视角（傅里叶空间绝大部分区域处于信息真空），纯计算恢复将触及物理上限。此时应将 spIsoNet 与低成本实验优化策略联用，例如：采用 **20–30° 单角度倾转采集**、改用**连续支持膜载网**，或在样品中添加**温和去垢剂**。除基准测试外，论文还援引了 2025–2026 年间多项发表于 *Cell*、*Science*、*Nature*、*Nature Communications* 与 *Cell Reports* 的前沿结构研究（包括溶酶体 KICSTOR-GATOR1-SAMTOR 超复合物、流感 RNP 复合物、趋化因子受体-Arrestin 复合物、中心体 γ-TuRC 及人类 Argonaute2），证实了 spIsoNet 在真实高难度生物大分子体系中的普适价值。

![c6p07_mech4](../attachments/Zotero/fanUsingSpIsoNetAddress/c6p07_mech4.webp)

> [!tip] 原理插图导读
> **图 M4** 将诊断研判、工作流选择与基准实证浓缩为一张工程决策视图：（1）顶部四格矩阵根据偏倚严重度与失效模式划分出四大实战场景，明确给出单跑 Procedure 1、单跑 Procedure 2、串联 P2→P1 以及“实验+计算联用”的触发条件；（2）底部左右对照复盘了 `EMD-8731`（中度偏倚，40 min 恢复 405–454 α-螺旋螺距与侧链）与 `EMPIAR-10096`（极重度偏倚，6 h 将坍塌图谱拉升至 ~3.5 Å 近原子分辨率）的核心参数与结构验证细节，并归纳了 spIsoNet 与 DeepEMhancer / EMReady / cryoPROS / AR-Decon / SIRM 的技术生态差异。

## 6. 实战故障排查、版本兼容与 EMDB 数据沉积合规指南

本文 Table 2 汇总了 spIsoNet Google Group 社区中最高频的工程报错与合规疑问，是实验室落地部署时极具价值的排障手册。

```mermaid
flowchart LR
    P1["常见报错与异常现象"] --> A["CUDA OOM 显存溢出"]
    P1 --> B["校正图过噪 / 改善不明显"]
    P1 --> C["RELION 5.0+ 环境冲突"]
    P1 --> D["外部重构未触发 / mask_file=None"]
    A --> A1["调大 --acc_batches / 减小 batch / 多卡 / 裁剪或分箱"]
    B --> B1["增大 --beta 降噪 + 降低 --limit_res + 必做 relion_postprocess"]
    C --> C1["隔离独立 Conda 环境 + 指定完整 Python 路径 + 关闭 Blush 正则化"]
    D --> D1["检查 EXECUTABLE 权限 + 必传 --solvent_mask 与 --solvent_correct_fsc"]
```

![c6p07_mech5](../attachments/Zotero/fanUsingSpIsoNetAddress/c6p07_mech5.webp)

> [!tip] 原理插图导读
> **图 M5** 以四象限全景呈现 spIsoNet 工程落地的关键避坑点：（1）左上表浓缩四大超参数的物理权衡与断点续训用法；（2）右上区给出硬件基线、CUDA OOM 四重缓解策略以及 **RELION 5.0+ 隔离 Conda 环境并关闭 Blush 正则化**的专项警示；（3）左下区列出半图命名规范、外部重构环境变量检查、掩膜缺失报错与 AlphaFold 参考偏倚防火墙；（4）右下区以红绿双卡严格区隔 **Procedure 1 与 Procedure 2 产物在原子建模与 EMDB 数据沉积中的合规边界**。

为便于在终端排障时按步骤精确检索，以下折叠区块完整收录了原文 Table 2 对应各操作步骤的故障现象、根因与标准处置方案。

> [!example]- 完整社区故障排查对照表（摘编自原文 Table 2）
> - **步骤 All｜命令无法运行**：通常为 spIsoNet 未正确安装或 Conda 环境未激活；按 GitHub 指南重装并执行 `conda activate spisonet`。
> - **步骤 1｜半图不被识别**：文件名格式不规范；建议采用 RELION 或 cryoSPARC 风格命名，并提供完整绝对路径。
> - **步骤 2｜3DFSC 失败或过慢**：核查输入半图与掩膜路径是否齐全；通过 `--ncpus` 增加 CPU 并行核数。
> - **步骤 3｜CUDA OOM / 输出过噪**：OOM 时减小 batch size、增加 GPU 数量、对输入图裁剪/分箱或增大 `--acc_batches`；过噪时调优 `--alpha` 与 `--beta`（调大 `--beta` 增强去噪）并采用更保守的 `--limit_res`。
> - **步骤 4–5｜续训或直接预测失败**：必须同时完整提供半图、溶剂掩膜、3DFSC 体积、分辨率上限及 `--pretrained_model` 权重。
> - **步骤 6｜校正半图看不出明显改善**：spIsoNet 输出未锐化半图，必须运行 `relion_postprocess`；若自动 B-factor 效果不佳，改用 `--adhoc_bfac` 手动寻优。
> - **步骤 7｜RELION 5.0+ 兼容性问题**：推荐 RELION 3.1/4.0；若使用 5.0+，须将 RELION 与 spIsoNet 置于独立 Conda 环境，外部重构变量指向 spIsoNet 环境的完整 Python 可执行路径 + `relion_wrapper.py`，并在 GUI 中**关闭 Blush 正则化**。
> - **步骤 8–11｜未调用 wrapper / 找不到 `*_unfil.mrc` / `mask_file = None`**：核查 `RELION_EXTERNAL_RECONSTRUCT_EXECUTABLE` 与执行权限并先用短任务测试；确保 RELION 作业传入 `--solvent_mask`（写入优化集）与 `--solvent_correct_fsc`。
> - **步骤 6 & 12｜EMDB 沉积规范**：**Procedure 1** 校正图用于辅助建模，沉积时须以**原始半图与原始 FSC 为主数据**，校正图作为**附加图**；**Procedure 2** 终图由 RELION 按更新欧拉角独立重建，后处理锐化后**可直接用于原子建模及 EMDB 主数据沉积**。

## 7. 深度思考与工程实践自测题

### 问题 1：为何 Procedure 2 产出的半图可以直接用于金标准 FSC 评估和 EMDB 主图沉积，而 Procedure 1 产出的半图在 EMDB 沉积时只能作为附加图？

> [!success]- 参考解析
> 两者的根本差异在于**两套半图之间是否保持了严格的统计独立性，以及终图是否直接由实验原始颗粒反向投影重建而成**：
> 1. **Procedure 1** 的输出（`correctedXXX.mrc`）是由 3D U-Net 直接对输入半图施加非线性神经网络滤波与跨半图 Noise2Noise 降噪后的产物。这一过程引入了网络权重学习到的先验相关性与跨半图信息交互，不再满足传统金标准 FSC 要求的两套半图完全独立性，因此只能用于辅助视觉解读与模型搭建；向 EMDB 沉积时必须提交未修改的原始半图与原始 FSC 作为主数据，校正图仅作为附加图（Additional Map）。
> 2. **Procedure 2** 虽然在迭代精修的中间步骤调用 spIsoNet 正则化参考图以优化粒子欧拉角，但每轮校正后的参考图均经过金标准分辨率低通滤波，且精修收敛后最终输出的 `run_half1_class001_unfil.mrc` 与 `run_half2_class001_unfil.mrc` 是由 RELION 严格依据更新后的颗粒姿态文件（`run_data.star`），将两套随机分半的原始实验颗粒**完全独立反向投影重建**而成的。因此，其统计独立性与实验数据保真度完全保留，可直接用于金标准 FSC 0.143 分辨率评估、原子建模及 EMDB 主数据沉积。

### 问题 2：在运行 Procedure 2 处理极重度优势取向数据集时，为什么既需要设置 `ISONET_RETRAIN_EACH_ITER=True`（每轮 5 epochs），又往往需要配合 RELION 的 `--keep_lowres` 参数？

> [!success]- 参考解析
> 这两项配置分别解决了迭代精修中**动态频率漂移**与**低频包络坍塌**两个正交的工程难题：
> 1. **为何每轮从头重训（`RETRAIN_EACH_ITER=True`, `EPOCHS=5`）**：随着 RELION 自动精修从早期粗搜索（>15 Å）推进至后期局部精细搜索（~3.5 Å），每一轮重构出的半图分辨率特征、信噪比以及 3DFSC 欠采样几何分布都在动态变化。若复用上一轮权重继续训练，早期低分辨的粗糙特征或错位伪影容易在网络参数中固化并污染后期高频恢复；每轮从头轻量训练 5 epochs 既能适配当轮最新的 3DFSC 与频谱分布，又能将整体 20 余轮迭代的总计算开销控制在可接受范围（4×A100 下 ~6 h）。
> 2. **为何需配合 `--keep_lowres`**：在类似未倾转 HA 三聚体（`EMPIAR-10096`）的极端优势取向数据中，迭代初期由于侧视图极度匮乏，即使引入各向异性正则化，全局低频三维包络仍可能发生畸变或坍塌。启用 `--keep_lowres` 可在每轮迭代中持续锚定可靠初始参考图在 `--ini_high`（如 10 Å）以内的低频信息，为全局欧拉角搜索提供稳定的低频骨架；而高频细节（<10 Å）则完全交由实验数据在迭代中自主演进恢复，从而在防止坍塌与规避高频参考偏倚之间取得平衡。

### 问题 3：假设你的课题组拿到一套在 RELION 5.0 上处理的新型膜蛋白单颗粒数据，3DFSC 显示明显各向异性但 α-螺旋主链尚可辨认，运行 Procedure 1 时遇到 CUDA OOM，且初步试跑后的校正图在 ChimeraX 中显得噪声偏大。请给出完整的排障与参数优化方案。

> [!success]- 参考解析
> 针对该复合工程场景，应按以下四个步骤系统排查与优化：
> 1. **工作流与环境隔离判断**：因主链尚可辨认（提示欧拉角未发生严重坍塌，属于中度各向异性），优先单跑 **Procedure 1**（~40 min）验证改善幅度即可；若后续确需接入 **Procedure 2** 联用 RELION 5.0，必须将 RELION 5.0 与 spIsoNet 隔离在两个独立的 Conda 环境中，将 `RELION_EXTERNAL_RECONSTRUCT_EXECUTABLE` 设为 spIsoNet 环境的完整 Python 可执行文件路径加 `relion_wrapper.py`，并在 RELION 5.0 GUI 中**显式关闭 Blush 正则化**。
> 2. **解决 CUDA OOM 显存溢出**：在 `spisonet.py reconstruct` 命令中首先增大梯度累积步数（如将 `--acc_batches` 从 `2` 提升至 `4` 或更高）或调小 batch size；若单卡显存接近 12 GB 下限且膜蛋白提取盒子（box size）过大，可对输入半图与掩膜在保持完整颗粒包络的前提下进行适度裁剪（crop）或分箱（bin），或通过 `--gpuID` 调用多卡并行。
> 3. **抑制校正图高频过噪**：过噪通常源于 `--limit_res` 设定激进或 `--beta` 偏低。应将 `--limit_res` 回调至更保守的数值（不超过金标准 FSC 0.143 对应分辨率），同时**调大 `--beta`**（例如从默认 `0.5` 上调）以加重 Noise2Noise 降噪权重，必要时微调增大 `--alpha` 以增强旋转等变平滑约束。
> 4. **规范后处理与质量对比**：切勿直接对比 spIsoNet 输出的未锐化半图；必须对校正半图执行 `relion_postprocess`（若 `--auto_bfac` 过锐导致噪点放大，改用 `--adhoc_bfac` 手动指定更温和的负 B-factor 及 `--low_pass`），并在 IMOD 中与原始未校正锐化图在相同 B-factor 下横向核验正交切片与侧链连续性。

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
