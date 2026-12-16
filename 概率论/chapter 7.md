---
title: Chapter 7 参数估计（Parameter Estimation）
course: 概率论与数理统计
chapter: 7
tags:
  - 概率论与数理统计
  - 数理统计
  - 参数估计
  - 极大似然估计
  - 矩估计
  - 充分统计量
  - Rao-Blackwell定理
  - 置信区间
  - 速查表
  - 课件笔记
aliases:
  - Parameter Estimation
  - 参数估计笔记
  - Chapter 7 Cheat Sheet
references:
  - Hogg, Tanis & Zimmerman, Probability and Statistical Inference (9th/10th ed.), Ch. 6.4, 7.1–7.3
  - 魏宗舒《概率论与数理统计教程》（第3版），6.1–6.3、6.5节
created: 2026-12-08
status: 已完成
---


# Chapter 7 参数估计（Parameter Estimation）

> [!abstract] 本章导航与配套资料
> - **文末速查表**：见文末 **[[#7.5 核心公式与决策速查表（Cheat Sheet）|7.5 核心公式与决策速查表]]**（考前/做题快速检索所有估计量与置信区间公式）
> - **参考教材**：
>   1. Robert V. Hogg, Elliot A. Tanis, Dale Zimmerman, *Probability and Statistical Inference* (9th/10th ed.), Chapters 6.4, 7.1–7.3.
>   2. 魏宗舒，《概率论与数理统计教程》（第 3 版），第 6.1, 6.2, 6.3, 6.5 节。
> - **核心关键词**：估计量与估计值 · 矩估计 (MM) 与极大似然估计 (MLE) · 无偏性、相合性与有效性 · 充分统计量与 Rao–Blackwell 改进 · 置信区间 (CI)
> - **阅读提示**：文中所有例题的完整解答均已折叠，点击绿色 **`点击展开完整解答`** 即可查看，方便自测刷题！

```mermaid
flowchart TB
    Root["Chapter 7 参数估计 Parameter Estimation"] --> S1["7.1 基本概念"]
    Root --> S2["7.2 点估计的方法与评价"]
    Root --> S3["7.3 区间估计 Interval Estimation"]

    S1 --> S1A["参数空间 Θ"]
    S1 --> S1B["估计量（随机变量）vs. 估计值（观测数）"]

    S2 --> S2A["构造方法"]
    S2 --> S2B["评价标准"]
    S2 --> S2C["充分性与改进"]

    S2A --> M1["矩估计法 MM"]
    S2A --> M2["极大似然估计法 MLE"]
    S2B --> E1["无偏性 / 相合性 / 有效性"]
    S2C --> C1["Fisher-Neyman 因子分解"]
    S2C --> C2["Rao-Blackwell 定理降方差"]

    S3 --> I1["枢轴量法一般原理"]
    S3 --> I2["单总体均值 μ (Z / t / CLT)"]
    S3 --> I3["两总体均值差 μX-μY (独立6类 / 配对t)"]
    S3 --> I4["方差 σ² (χ²) 与方差比 (F)"]
```

---

## 7.1 估计量与估计值（Estimator and Estimate）

> [!info] 本节目标
> 严格区分**未知的总体参数**（固定常数）、基于样本构造的**估计量**（随机变量）以及代入具体数据后的**估计值**（具体数值）。

### 7.1.1 引入问题：为什么样本均值可以估计总体均值？

假设随机变量 $X$ 表示随机抽取的一名上海居民的年收入，其总体均值 $\mu$ 未知。如何估计 $\mu$？

1. **收集数据**：随机抽取 $n$ 名居民，记录年收入样本 $X_1, \dots, X_n$。
2. **计算样本汇总统计量**：
   $$\overline{X}_n = \frac{1}{n}\sum_{i=1}^n X_i$$
3. **理论依据（弱大数定律 WLLN）**：当样本量增大时，
   $$\overline{X}_n \xrightarrow{P} \mu$$
   因此，$\overline{X}_n$ 是总体均值 $\mu$ 的一个自然估计量。

### 7.1.2 点估计与核心定义

- **模型假设**：总体服从分布 $X \sim f(x;\theta)$（也常记为 $f(x\mid\theta)$），其中未知参数 $\theta$ 可以是一个标量，也可以是一个参数向量。
- **点估计（Point Estimation）**：利用样本数据 $X_1,\dots,X_n$ 计算出一个**单一数值**，作为未知总体参数的“最佳猜测（best guess）”。

> [!important] 定义：参数空间、估计量与估计值
> 设 $X_1, \dots, X_n$ 是来自总体 $X$ 的随机样本，总体分布由未知参数（或参数向量）$\theta$ 决定：
> 1. **参数空间（Parameter Space）**：$\theta$ 所有可能取值构成的集合，记为 $\Theta$。
> 2. **估计量（Estimator）**：样本的一个函数（**它是随机变量**）：
>    $$\widehat{\theta} = g(X_1, \dots, X_n)$$
> 3. **估计值（Estimate）**：当观测到具体样本值 $X_1 = x_1, \dots, X_n = x_n$ 时，代入得到的具体数值（**它是一个常数**）：
>    $$\widehat{\theta} = \widehat{\theta}(x_1, \dots, x_n)$$

> [!note] 符号说明（Remark）
> 1. 在大多数文献与教材中，符号 $\widehat{\theta}$ 会同时用于表示估计量和估计值，需结合上下文区分其随机性（大写 $X_i$ 对应随机变量，小写 $x_i$ 对应观测值）。
> 2. 当总体含有未知参数向量 $\theta$ 时，其概率密度函数（pdf）或概率质量函数（pmf）常写作 $f(x \mid \theta)$。

---

## 7.2 点估计的方法与评价（Methods & Evaluation）

> [!info] 本节目标
> 掌握两大核心点估计构造方法（**矩估计法 MM**、**极大似然估计法 MLE**），学会用**无偏性、相合性、有效性**对比估计量优劣，并能借助**充分统计量**与 **Rao–Blackwell 定理**系统性地改进估计量。

### 7.2.1 矩估计法（Method of Moments, MM）

> [!important] 定义：矩估计法
> **核心思想**：用**样本矩**替换未知的**总体矩**（Replace unknown population moments by their sample counterparts）。
>
> 假设总体的前 $k$ 阶原点矩存在，记为：
> $$\mu_j(\theta) = \mathrm{E}_\theta(X^j), \qquad j = 1, \dots, k$$
> 构造矩估计量 $\widehat{\theta}_{\mathrm{MM}}$ 的标准三步法：
> 1. **计算前 $k$ 阶样本原点矩**：
>    $$A_j = \frac{1}{n}\sum_{i=1}^n X_i^j, \qquad j = 1, \dots, k$$
> 2. **建立矩方程（令样本矩等于总体矩）**：
>    $$A_j = \mu_j(\theta), \qquad j = 1, \dots, k$$
> 3. **求解方程组**：解出未知参数 $\theta$，所得解即为矩估计量 $\widehat{\theta}_{\mathrm{MM}}$。

#### 双参数情形的矩估计步骤
当模型含两个未知参数 $\theta_1, \theta_2$ 时：
1. 求前两阶总体原点矩：$\mathrm{E}(X) = \mu_1(\theta_1,\theta_2)$，$\mathrm{E}(X^2) = \mu_2(\theta_1,\theta_2)$；
2. 计算前两阶样本原点矩：$A_1 = \overline{X}$，$A_2 = \frac{1}{n}\sum_{i=1}^n X_i^2$；
3. 联立求解 $A_1 = \mu_1(\theta_1,\theta_2)$ 与 $A_2 = \mu_2(\theta_1,\theta_2)$，得 $\widehat{\theta}_1, \widehat{\theta}_2$。

#### ⚠️ 矩估计何时不存在？

> [!example] 经典反例：柯西位置模型（Cauchy Location Model）
> 设 $X_1, \dots, X_n$ 是来自柯西分布的随机样本，其概率密度函数为
> $$f(x \mid \theta) = \frac{1}{\pi\,[1 + (x - \theta)^2]}, \qquad -\infty < x < \infty$$
> 其中 $\theta \in \mathbb{R}$ 未知。试问：$\theta$ 的矩估计量是否存在？

> [!success]- 点击展开完整解答（Cauchy 反例）
> 矩估计法首先需要将样本均值 $\overline{X}_n$ 与总体期望 $\mathrm{E}_\theta(X)$ 匹配。然而，考察绝对期望积分：
> $$\int_{-\infty}^{\infty} |x|\,f(x \mid \theta)\,dx = \int_{-\infty}^{\infty} \frac{|x|}{\pi\,[1+(x-\theta)^2]}\,dx = \infty$$
> 因此 $\mathrm{E}_\theta(X)$ **不存在**。事实上，柯西分布的任何正整数阶矩都不存在。所以常规的矩估计法无法使用，即：
> $$\boxed{\widehat{\theta}_{\mathrm{MM}} \text{ 不存在 (does not exist)}}$$

> [!warning] 核心启示（Takeaway）
> 矩估计法要求**方程中涉及的总体矩必须存在**；仅仅样本均值 $\overline{X}_n$ 是有限数值远远不够！

---

> [!example] 例 5（Example 5）：幂函数分布的矩估计
> 设 $X_1, \dots, X_n$ 是来自概率密度函数为
> $$f(x \mid \theta) = \theta x^{\theta - 1}, \qquad 0 < x < 1,\quad \theta > 0$$
> 的总体的随机样本。求 $\theta$ 的矩估计量。

> [!success]- 点击展开完整解答（Example 5）
> **第一步：计算总体一阶矩（均值）**
> $$\mathrm{E}_\theta(X) = \int_0^1 x \cdot \theta x^{\theta - 1}\,dx = \theta \int_0^1 x^\theta\,dx = \frac{\theta}{\theta + 1}$$
>
> **第二步：令样本一阶矩 $\overline{X}$ 等于总体均值并求解**
> $$\overline{X} = \frac{\theta}{\theta + 1} \implies \overline{X}(\theta + 1) = \theta \implies \theta(1 - \overline{X}) = \overline{X}$$
>
> **第三步：写出矩估计量并检查良定义性**
> $$\boxed{\widehat{\theta}_{\mathrm{MM}} = \frac{\overline{X}}{1 - \overline{X}}}$$
> **验证**：因为每个观测值 $X_i \in (0,1)$，必然有 $0 < \overline{X} < 1$，分母 $1-\overline{X} > 0$ 且估计值恒正，满足 $\theta > 0$，因此该估计量良定义（well defined）。

---

> [!example] 例 6（Example 6）：正态分布的双参数矩估计
> 设总体 $X \sim N(\mu, \sigma^2)$。求 $\mu$ 和 $\sigma^2$ 的矩估计量，并判断它们是否为无偏估计量。

> [!success]- 点击展开完整解答（Example 6）
> **第一步：写出前两阶总体原点矩**
> $$\mathrm{E}(X) = \mu, \qquad \mathrm{E}(X^2) = \mathrm{Var}(X) + [\mathrm{E}(X)]^2 = \mu^2 + \sigma^2$$
>
> **第二步：建立矩方程组并求解**
> $$\overline{X}_n = \widehat{\mu}, \qquad \frac{1}{n}\sum_{i=1}^n X_i^2 = \widehat{\mu}^2 + \widehat{\sigma^2}$$
> 解得：
> $$\boxed{\widehat{\mu}_{\mathrm{MM}} = \overline{X}_n}$$
> $$\boxed{\widehat{\sigma^2}_{\mathrm{MM}} = \frac{1}{n}\sum_{i=1}^n X_i^2 - \overline{X}_n^2 = \frac{1}{n}\sum_{i=1}^n (X_i - \overline{X}_n)^2}$$
>
> **第三步：判断无偏性**
> 它们的数学期望分别为：
> $$\mathrm{E}(\widehat{\mu}_{\mathrm{MM}}) = \mu, \qquad \mathrm{E}(\widehat{\sigma^2}_{\mathrm{MM}}) = \frac{n-1}{n}\sigma^2$$
> **结论**：$\mu$ 的矩估计量是**无偏的**，而 $\sigma^2$ 的矩估计量是**有偏的**（系统性地低估了总体方差）。

---

### 7.2.2 极大似然估计法（Maximum Likelihood Estimation, MLE）

> [!important] 定义：似然函数与极大似然估计
> 设观测到的随机样本为 $x_1, \dots, x_n$，来自具有 pdf/pmf 为 $f(x \mid \theta)$ 的总体，则**似然函数（Likelihood Function）**定义为：
> $$L(\theta) = L(x_1, \dots, x_n; \theta) = \prod_{i=1}^n f(x_i \mid \theta)$$
> **极大似然估计值（MLE）**定义为使似然函数达到最大值的参数：
> $$\widehat{\theta}_{\mathrm{MLE}} = \widehat{\theta}_{\mathrm{MLE}}(x_1, \dots, x_n) = \arg\max_{\theta \in \Theta} L(\theta)$$
> 由于自然对数 $\ln(\cdot)$ 是严格单调递增函数，最大化 $L(\theta)$ 等价于最大化**对数似然函数（Log-likelihood）** $\ell(\theta) = \ln L(\theta)$：
> $$\widehat{\theta}_{\mathrm{MLE}} = \arg\max_{\theta \in \Theta} \ln L(\theta)$$
> 对应的随机变量 $\widehat{\theta}_{\mathrm{MLE}}(X_1, \dots, X_n)$ 称为**极大似然估计量**。

#### 为什么优先使用对数似然 $\ell(\theta) = \ln L(\theta)$？
1. **化乘积为求和**：$\prod_{i=1}^n f(x_i|\theta)$ 变为 $\sum_{i=1}^n \ln f(x_i|\theta)$，求导极易展开；
2. **简化指数项**：如正态、泊松、指数分布中的 $e^{(\cdot)}$ 取对数后直接线性化；
3. **极大值点完全一致**：严格单调递增变换不改变 $\arg\max$ 的位置。

#### 求解 MLE 的标准流程
- **单参数情形**：
  1. 写出 $\ell(\theta)$ 并明确参数空间 $\Theta$（**尤其注意支撑集是否依赖 $\theta$！**）；
  2. 求解得分方程 $\ell'(\theta) = 0$，找出内部驻点候选解；
  3. **验证极值性质与边界**：检查二阶导 $\ell''(\widehat{\theta}) < 0$（或一阶导变号），并务必检查参数空间的边界点。
- **双参数情形** $\boldsymbol{\theta} = (\theta_1, \theta_2)$：
  1. 写出联合似然 $L(\theta_1,\theta_2)$ 及对数似然 $\ell(\theta_1,\theta_2)$；
  2. 联立求解两个得分方程（偏导为零）：
     $$\frac{\partial \ell}{\partial \theta_1} = 0, \qquad \frac{\partial \ell}{\partial \theta_2} = 0$$
  3. 验证二阶偏导条件（Hessian 矩阵负定）以及解是否满足参数空间约束。

![极大似然估计原理对比：内点驻点极值 vs. 支撑边界极值](../img/chapter7_fig1_mle_boundary_vs_interior.webp)

---

> [!example] 例 1（Example 1）：几何分布的矩估计与 MLE
> 设 $X_1, \dots, X_n$ 是来自几何分布的随机样本，其概率质量函数（pmf）为
> $$f(x) = (1 - p)^{x - 1} p, \qquad x = 1, 2, 3, \dots$$
> 其中 $0 < p < 1$。求 $p$ 的矩估计量与极大似然估计量。

> [!success]- 点击展开完整解答（Example 1）
> **(1) 矩估计量（MM）**
> 计算总体期望：
> $$\begin{aligned}
> \mathrm{E}(X) &= \sum_{k=1}^{\infty} k(1-p)^{k-1} p \\
> &= p\left( \sum_{k=1}^{\infty} (1-p)^{k-1} + \sum_{k=2}^{\infty} (1-p)^{k-1} + \sum_{k=3}^{\infty} (1-p)^{k-1} + \cdots \right) \\
> &= p\left( \frac{1}{p} + \frac{1-p}{p} + \frac{(1-p)^2}{p} + \cdots \right) \\
> &= \frac{1}{p}
> \end{aligned}$$
> 令 $\overline{X}_n = \frac{1}{p}$，解得：
> $$\boxed{\widehat{p}_{\mathrm{MM}} = \frac{1}{\overline{X}_n}}$$
>
> **(2) 极大似然估计量（MLE）**
> 写出似然函数：
> $$L(p) = \prod_{i=1}^n (1-p)^{x_i - 1} p = (1-p)^{\sum_{i=1}^n x_i - n} p^n$$
> 取自然对数，得对数似然函数（$0 < p < 1$）：
> $$\ell(p) = \ln L(p) = n\ln p + \left(\sum_{i=1}^n x_i - n\right)\ln(1-p)$$
> 对 $p$ 求一阶导数并令其等于 $0$：
> $$\ell'(p) = \frac{n}{p} - \frac{\sum_{i=1}^n x_i - n}{1-p} = 0 \implies \widehat{p} = \frac{n}{\sum_{i=1}^n x_i} = \frac{1}{\overline{x}_n}$$
> **检验二阶导数**：
> $$\ell''(p) = -\frac{n}{p^2} - \frac{\sum_{i=1}^n x_i - n}{(1-p)^2}$$
> 对于内点解（即存在至少一个 $x_i > 1$，故 $\sum x_i - n > 0$），恒有 $\ell''(p) < 0$，确为严格极大值点。故：
> $$\boxed{\widehat{p}_{\mathrm{MLE}} = \frac{1}{\overline{X}_n}}$$

---

> [!example] 例 2（Example 2）：泊松分布的矩估计与 MLE
> 设 $X_1, \dots, X_n$ 是来自泊松分布的随机样本，其 pmf 为
> $$f(x) = \frac{\lambda^x}{x!} e^{-\lambda}, \qquad x = 0, 1, 2, 3, \dots$$
> 其中 $\lambda > 0$。求 $\lambda$ 的矩估计量与极大似然估计量。

> [!success]- 点击展开完整解答（Example 2）
> **(1) 矩估计量（MM）**
> $$\mathrm{E}(X) = \sum_{k=0}^{\infty} k \frac{\lambda^k}{k!} e^{-\lambda} = \lambda e^{-\lambda} \sum_{k=1}^{\infty} \frac{\lambda^{k-1}}{(k-1)!} = \lambda e^{-\lambda} \sum_{k=0}^{\infty} \frac{\lambda^k}{k!} = \lambda$$
> 令样本一阶矩等于总体期望，得：
> $$\boxed{\widehat{\lambda}_{\mathrm{MM}} = \overline{X}_n}$$
>
> **(2) 极大似然估计量（MLE）**
> 似然函数为：
> $$L(\lambda) = \prod_{i=1}^n \frac{\lambda^{x_i}}{x_i!} e^{-\lambda} = e^{-n\lambda} \lambda^{\sum_{i=1}^n x_i} \prod_{i=1}^n \frac{1}{x_i!}$$
> 对数似然求导：
> $$\frac{d\ln L(\lambda)}{d\lambda} = -n + \frac{\sum_{i=1}^n x_i}{\lambda} = 0 \implies \widehat{\lambda} = \frac{\sum_{i=1}^n x_i}{n} = \overline{x}_n$$
> 当 $\widehat{\lambda} > 0$ 时，验证二阶导数：
> $$\left.\frac{d^2\ln L(\lambda)}{d\lambda^2}\right|_{\lambda=\widehat{\lambda}} = -\frac{n}{\widehat{\lambda}} < 0$$
> 确为极大值点。因此：
> $$\boxed{\widehat{\lambda}_{\mathrm{MLE}} = \overline{X}_n}$$

---

> [!example] 例 3（Example 3）：正态分布的双参数 MLE
> 设 $X_1, \dots, X_n$ 是来自正态分布 $N(\theta_1, \theta_2)$ 的随机样本，其中 $\theta_1 = \mu, \theta_2 = \sigma^2$，参数空间为
> $$\Omega = \{(\theta_1, \theta_2) : -\infty < \theta_1 < \infty,\; 0 < \theta_2 < \infty\}$$
> 求 $(\theta_1, \theta_2)$ 的极大似然估计量。

> [!success]- 点击展开完整解答（Example 3）
> **第一步：写出联合似然函数与对数似然函数**
> $$L(\theta_1, \theta_2) = \prod_{i=1}^n \frac{1}{\sqrt{2\pi\theta_2}} \exp\left[-\frac{(x_i - \theta_1)^2}{2\theta_2}\right] = \left(\frac{1}{\sqrt{2\pi\theta_2}}\right)^n \exp\left[-\frac{\sum_{i=1}^n (x_i - \theta_1)^2}{2\theta_2}\right]$$
> 取自然对数：
> $$\ln L(\theta_1, \theta_2) = -\frac{n}{2}\ln(2\pi\theta_2) - \frac{\sum_{i=1}^n (x_i - \theta_1)^2}{2\theta_2}$$
>
> **第二步：求偏导数并解得分方程组**
> $$\frac{\partial \ln L}{\partial \theta_1} = \frac{1}{\theta_2}\sum_{i=1}^n (x_i - \theta_1) = 0 \implies \theta_1 = \overline{x}$$
> $$\frac{\partial \ln L}{\partial \theta_2} = -\frac{n}{2\theta_2} + \frac{1}{2\theta_2^2}\sum_{i=1}^n (x_i - \theta_1)^2 = 0$$
> 将 $\theta_1 = \overline{x}$ 代入第二个方程，解得：
> $$\theta_2 = \frac{1}{n}\sum_{i=1}^n (x_i - \overline{x})^2$$
>
> **第三步：二阶条件与结论**
> 经二阶偏导数条件检验，该驻点确实给出极大值。故 $\mu = \theta_1$ 与 $\sigma^2 = \theta_2$ 的极大似然估计量为：
> $$\boxed{\widehat{\theta}_1 = \overline{X}, \qquad \widehat{\theta}_2 = \frac{1}{n}\sum_{i=1}^n (X_i - \overline{X})^2 = V}$$

---

> [!example] 例 4（Example 4）：均匀分布的边界 MLE 与无偏修正
> 设 $X_1, \dots, X_4$ 是来自 $\mathrm{Uniform}(0, \theta)$（$\theta > 0$）的随机样本。求 $\theta$ 的极大似然估计量，并判断其是否无偏。

> [!success]- 点击展开完整解答（Example 4）
> **第一步：写出似然函数（关键：保留支撑约束！）**
> $$L(\theta) = \left(\frac{1}{\theta}\right)^4, \qquad 0 < x_i \le \theta,\; i = 1, 2, 3, 4$$
> 若存在某个 $i$ 使得 $\theta < x_i$ 或 $x_i \le 0$，则 $L(\theta) = 0$。
>
> **第二步：直接由单调性求边界极大值**
> 要使 $L(\theta) = \theta^{-4}$ 最大，在满足 $\theta \ge x_i$（对所有 $i$）的前提下，必须使 $\theta$ **尽可能小**。由于 $\theta$ 不能小于任何样本观测值 $X_i$，故极大似然估计量为样本最大值（第 4 顺序统计量）：
> $$\widehat{\theta} = \max_i (X_i) = Y_4$$
>
> **第三步：求 $Y_4$ 的分布并检验无偏性**
> 由单变量分布函数 $F(x;\theta) = \frac{x}{\theta}$（$0 < x \le \theta$），最大顺序统计量 $Y_4$ 的概率密度为：
> $$g_4(y_4) = \frac{4!}{3!\,1!}\left(\frac{y_4}{\theta}\right)^3 \left(\frac{1}{\theta}\right) = \frac{4y_4^3}{\theta^4}, \qquad 0 < y_4 \le \theta$$
> 计算期望：
> $$\mathrm{E}(Y_4) = \int_0^\theta y_4 \cdot \frac{4y_4^3}{\theta^4}\,dy_4 = \frac{4}{5}\theta \neq \theta$$
> **结论**：$Y_4$ 是 $\theta$ 的**有偏估计量**（低估了真值）。但将其乘以修正系数 $\frac{5}{4}$，可得无偏估计量：
> $$\boxed{\frac{5}{4}Y_4 \text{ 是无偏估计量}}$$

---

#### 💡 矩估计 (MM) vs. 极大似然估计 (MLE) 核心对比

| 比较维度 | 矩估计法 (MM) | 极大似然估计法 (MLE) |
| :--- | :--- | :--- |
| **核心原理** | 令样本矩等于总体矩 | 最大化观测样本出现的联合概率/密度 |
| **对分布的依赖** | 只需知道总体前 $k$ 阶矩（**要求总体矩存在**） | 需要完整写出总体 pdf/pmf 及支撑域 |
| **计算难度** | 通常只需解代数方程，计算简单 | 需对数求导或边界分析，有时需数值优化 |
| **边界问题** | 不涉及支撑集边界 | 支撑依赖参数时（如例 4）求导失效，需直接看单调性 |
| **典型失效/特例** | Cauchy 分布无有限矩 $\implies$ 不存在 | 正态方差与均匀分布上界 MLE 均有偏 |
| **结果是否相同** | 在几何（例 1）、泊松（例 2）、正态（例 3 & 6）中与 MLE 相同，但一般情形下可不同 | 具有优良大样本性质（渐近无偏、相合、渐近有效） |

---

### 7.2.3 估计量的评价标准：无偏性、相合性与有效性

设 $\widehat{\theta} = g(X_1, \dots, X_n)$ 为参数 $\theta$ 的估计量（$g$ 为单值函数）：

> [!important] 三大核心评价标准
> 1. **无偏性（Unbiasedness）**：若对所有 $\theta \in \Theta$ 都有
>    $$\mathrm{E}_\theta(\widehat{\theta}) = \theta$$
>    则称 $\widehat{\theta}$ 为 $\theta$ 的无偏估计量（平均而言没有系统误差）。偏差定义为 $\mathrm{Bias}(\widehat{\theta}) = \mathrm{E}_\theta(\widehat{\theta}) - \theta$。
> 2. **相合性 / 一致性（Consistency）**：若随着样本量 $n \to \infty$，
>    $$\widehat{\theta}_n \xrightarrow{P} \theta$$
>    则称 $\widehat{\theta}_n$ 为相合估计量（样本量越大，估计越接近真值）。
> 3. **有效性（Efficiency）**：设 $\widehat{\theta}_1, \widehat{\theta}_2$ 是 $\theta$ 的两个**无偏**估计量，若对所有 $\theta$ 有
>    $$\mathrm{Var}_\theta(\widehat{\theta}_1) \le \mathrm{Var}_\theta(\widehat{\theta}_2)$$
>    则称 $\widehat{\theta}_1$ 比 $\widehat{\theta}_2$ **更有效（more efficient）**。
>    *(注：若比较含偏估计量，常结合均方误差 $\mathrm{MSE}(\widehat{\theta}) = \mathrm{E}[(\widehat{\theta}-\theta)^2] = \mathrm{Var}(\widehat{\theta}) + [\mathrm{Bias}(\widehat{\theta})]^2$。)*

> [!tip] 重要常用结论（Remark）
> 对来自具有有限方差总体的 i.i.d. 样本，样本均值与样本方差：
> $$\overline{X}_n = \frac{1}{n}\sum_{i=1}^n X_i, \qquad S_n^2 = \frac{1}{n-1}\sum_{i=1}^n (X_i - \overline{X}_n)^2$$
> 分别是总体均值 $\mu$ 与总体方差 $\sigma^2$ 的**无偏且相合**的估计量。

![点估计量的三大评价标准：无偏性、有效性（相对方差）与相合性](../img/chapter7_fig2_bias_variance_consistency.webp)

---

> [!example] 例 3 续（Example 3 continued）：正态 MLE 的无偏性与相合性
> 承接例 3，正态分布 $N(\theta_1, \theta_2)$ 的极大似然估计量为
> $$\widehat{\theta}_1 = \overline{X}, \qquad \widehat{\theta}_2 = \frac{1}{n}\sum_{i=1}^n (X_i - \overline{X})^2$$
> 试判断 $\widehat{\theta}_1, \widehat{\theta}_2$ 是否为 $\theta_1, \theta_2$ 的无偏估计量？是否为相合估计量？

> [!success]- 点击展开完整解答（Example 3 continued）
> **1. 无偏性检验**
> - 对于 $\widehat{\theta}_1 = \widehat{\mu} = \overline{X}$：已知 $\overline{X} \sim N\left(\mu, \frac{\sigma^2}{n}\right)$，故 $\mathrm{E}(\overline{X}) = \mu$，**$\overline{X}$ 是无偏估计量**。
> - 对于 $\widehat{\theta}_2 = \widehat{\sigma^2} = \frac{(n-1)S^2}{n}$：由正态抽样分布性质，$\frac{(n-1)S^2}{\sigma^2} \sim \chi^2(n-1)$，因此
>   $$\mathrm{E}(S^2) = \mathrm{E}\left[\frac{\sigma^2}{n-1} \cdot \frac{(n-1)S^2}{\sigma^2}\right] = \frac{\sigma^2}{n-1}(n-1) = \sigma^2$$
>   即样本方差 $S^2 = \frac{1}{n-1}\sum_{i=1}^n (X_i - \overline{X})^2$ 无偏；进而
>   $$\mathrm{E}(\widehat{\theta}_2) = \frac{n-1}{n}\mathrm{E}(S^2) = \frac{n-1}{n}\sigma^2 \neq \sigma^2$$
>   故 **$\widehat{\theta}_2$ 是 $\sigma^2$ 的有偏估计量**（但渐近无偏）。
>
> **2. 相合性检验**
> 由大数定律（LLN）：
> $$\overline{X}_n \xrightarrow{P} \mu, \qquad \frac{1}{n}\sum_{i=1}^n X_i^2 \xrightarrow{P} \mathrm{E}(X^2) = \mu^2 + \sigma^2$$
> 从而由依概率收敛的连续运算性质：
> $$\widehat{\theta}_2 = \frac{1}{n}\sum_{i=1}^n X_i^2 - \overline{X}_n^2 \xrightarrow{P} (\mu^2 + \sigma^2) - \mu^2 = \sigma^2$$
> **结论**：$\widehat{\theta}_1$ 无偏且相合；$\widehat{\theta}_2$ 有偏，但**两个估计量都是相合估计量**。

---

> [!example] 随堂例题：总体均值估计量的效率对比
> 设 $X_1, \dots, X_n$ 独立同分布，具有均值 $\mu$ 和方差 $\sigma^2$。比较以下两个估计量的有效性：
> $$\widehat{\mu}_1 = X_1, \qquad \widehat{\mu}_2 = \overline{X}$$

> [!success]- 点击展开完整解答（效率对比）
> 两者期望均为 $\mu$，都是无偏估计量。计算各自方差：
> $$\mathrm{Var}(\widehat{\mu}_1) = \sigma^2, \qquad \mathrm{Var}(\widehat{\mu}_2) = \frac{\sigma^2}{n}$$
> 当 $n > 1$ 时，$\frac{\sigma^2}{n} < \sigma^2$，因此 $\overline{X}$ 比 $X_1$ **更有效**（因为 $\overline{X}$ 充分利用了全部 $n$ 个样本的信息，而 $X_1$ 浪费了后 $n-1$ 个样本）。

---

### 7.2.4 充分统计量与 Rao–Blackwell 定理

#### 1. 充分统计量（Sufficient Statistics）

> [!info] 核心思想
> 能否将完整的样本 $(X_1, \dots, X_n)$ 压缩为一个更简洁的统计量 $T$，且**不损失任何关于未知参数 $\theta$ 的信息**？如果可以，$T$ 就被称为 $\theta$ 的**充分统计量**。

> [!important] 定理：Fisher–Neyman 因子分解定理（Factorization Theorem）
> 设样本 $X_1, \dots, X_n$ 的联合 pdf 或 pmf 为 $f(x_1, \dots, x_n \mid \theta)$。统计量 $T(X_1, \dots, X_n)$ 是 $\theta$ 的充分统计量，**当且仅当**存在非负函数 $g$ 和 $h$，使得：
> $$\boxed{f(x_1, \dots, x_n \mid \theta) = g\bigl(T(x_1, \dots, x_n) \mid \theta\bigr)\, h(x_1, \dots, x_n)}$$
> 其中：
> - $g$ 依赖于样本**仅通过 $T$**（且包含参数 $\theta$）；
> - $h$ **完全不依赖参数 $\theta$**。

**实战三步法**：
1. 写出样本的联合 pdf 或 pmf（⚠️ **若有依赖参数的支撑区间，务必写成示性函数 $\mathbf{1}_{\{\cdot\}}$！**）；
2. 将表达式拆分为“含 $\theta$ 部分”与“不含 $\theta$ 部分”；
3. 确认含 $\theta$ 的部分仅通过统计量 $T$ 依赖于样本。

---

> [!example] 随堂例题 A：泊松分布的充分统计量
> 设 $X_1, \dots, X_n \stackrel{\mathrm{i.i.d.}}{\sim} \mathrm{Poisson}(\lambda)$，用因子分解定理找出 $\lambda$ 的充分统计量。

> [!success]- 点击展开完整解答（Poisson 充分统计量）
> 联合 pmf 为：
> $$f(x_1, \dots, x_n \mid \lambda) = \prod_{i=1}^n \frac{e^{-\lambda}\lambda^{x_i}}{x_i!} = \underbrace{e^{-n\lambda}\lambda^{\sum_{i=1}^n x_i}}_{g(T \mid \lambda)} \cdot \underbrace{\prod_{i=1}^n \frac{1}{x_i!}}_{h(x_1,\dots,x_n)}$$
> 取 $g(T \mid \lambda) = e^{-n\lambda}\lambda^T$，$h(x_1,\dots,x_n) = \prod_{i=1}^n \frac{1}{x_i!}$，由因子分解定理知：
> $$\boxed{T = \sum_{i=1}^n X_i \text{ 是 } \lambda \text{ 的充分统计量}}$$

---

> [!example] 随堂例题 B：均匀分布的充分统计量
> 设 $X_1, \dots, X_n \stackrel{\mathrm{i.i.d.}}{\sim} \mathrm{Uniform}(0, \theta)$，用因子分解定理找出 $\theta$ 的充分统计量。

> [!success]- 点击展开完整解答（Uniform 充分统计量）
> 记 $X_{(n)} = \max_i X_i$。由于所有 $0 < x_i < \theta$ 等价于“所有 $x_i > 0$ 且最大值 $X_{(n)} < \theta$”，联合 pdf 写作：
> $$f(x_1, \dots, x_n \mid \theta) = \prod_{i=1}^n \frac{1}{\theta}\mathbf{1}_{\{0 < x_i < \theta\}} = \underbrace{\theta^{-n}\mathbf{1}_{\{X_{(n)} < \theta\}}}_{g(T \mid \theta)} \cdot \underbrace{\prod_{i=1}^n \mathbf{1}_{\{x_i > 0\}}}_{h(x_1,\dots,x_n)}$$
> 取 $g(T \mid \theta) = \theta^{-n}\mathbf{1}_{\{T < \theta\}}$，$h(x_1,\dots,x_n) = \prod_{i=1}^n \mathbf{1}_{\{x_i > 0\}}$，由因子分解定理知：
> $$\boxed{T = X_{(n)} \text{ 是 } \theta \text{ 的充分统计量}}$$

---

#### 2. Rao–Blackwell 定理（条件期望改进法）

> [!important] 定理：Rao–Blackwell 定理
> **前提条件**：
> - $U = U(X_1, \dots, X_n)$ 是 $g(\theta)$ 的一个**无偏估计量**，且方差有限；
> - $T = T(X_1, \dots, X_n)$ 是 $\theta$ 的**充分统计量**。
>
> **改进步骤**：对充分统计量 $T$ 取条件期望，构造新估计量：
> $$U^* = \mathrm{E}_\theta(U \mid T)$$
> *(注：因 $T$ 充分，$U^*$ 的表达式实际上不依赖未知参数 $\theta$，故是合法的统计量！)*
>
> **两大结论**：
> 1. **保持无偏性**：$\mathrm{E}_\theta(U^*) = g(\theta)$；
> 2. **方差绝不增大（通常严格减小）**：$\mathrm{Var}_\theta(U^*) \le \mathrm{Var}_\theta(U)$。
>
> **等号成立条件（无改进情形）**：$\mathrm{Var}_\theta(U^*) = \mathrm{Var}_\theta(U)$ 当且仅当 $U$ 几乎必然已经是 $T$ 的函数。

> [!abstract]- 点击展开定理证明（全期望公式 + 全方差公式）
> 1. **无偏性证明（全期望公式 Law of Total Expectation）**：
>    $$\mathrm{E}(U^*) = \mathrm{E}\bigl[\mathrm{E}(U \mid T)\bigr] = \mathrm{E}(U) = g(\theta)$$
> 2. **方差缩减证明（全方差公式 Law of Total Variance）**：
>    $$\mathrm{Var}(U) = \underbrace{\mathrm{E}\bigl[\mathrm{Var}(U \mid T)\bigr]}_{\ge\, 0} + \mathrm{Var}\bigl[\mathrm{E}(U \mid T)\bigr]$$
>    因为第一项非负，直接得到：
>    $$\mathrm{Var}(U) \ge \mathrm{Var}\bigl[\mathrm{E}(U \mid T)\bigr] = \mathrm{Var}(U^*)$$
> **直观理解**：在 $T$ 取相同值的所有样本上对 $U$ 取平均，彻底抹去了与参数无关的多余随机噪声（即 $\mathrm{E}[\mathrm{Var}(U\mid T)]$），同时完全保留了目标期望。

![Rao-Blackwell 定理改进效果：Uniform(0, theta) 条件期望降方差](../img/chapter7_fig3_rao_blackwell_improvement.webp)

---

> [!example] 例 7（Example 7）：泊松分布数据的 Rao–Blackwell 改进
> - **模型**：$X_1, \dots, X_n \stackrel{\mathrm{i.i.d.}}{\sim} \mathrm{Poisson}(\lambda)$。
> - **已知充分统计量**：$T = \sum_{i=1}^n X_i$。
> - **初始估计量**：$\widehat{\lambda} = X_1$（显然无偏）。
> - **任务**：使用 Rao–Blackwell 化（Rao–Blackwellization）寻找一个方差更小的无偏估计量 $\widetilde{\lambda}$。

> [!success]- 点击展开完整解答（Example 7）
> **Step 1：对充分统计量取条件期望**
> 令 $\widetilde{\lambda} = \mathrm{E}(\widehat{\lambda} \mid T) = \mathrm{E}(X_1 \mid T)$，其中 $T = \sum_{i=1}^n X_i$。
>
> **Step 2：利用可交换性（Exchangeability）计算条件期望**
> 因 $X_1, \dots, X_n$ 独立同分布，对任意可能的取值 $t$，各分量的条件期望完全对称相等：
> $$\mathrm{E}(X_1 \mid T = t) = \mathrm{E}(X_2 \mid T = t) = \cdots = \mathrm{E}(X_n \mid T = t)$$
> 于是：
> $$\mathrm{E}(X_1 \mid T = t) = \frac{1}{n}\sum_{i=1}^n \mathrm{E}(X_i \mid T = t) = \frac{1}{n}\mathrm{E}\left(\sum_{i=1}^n X_i \;\middle|\; T = t\right) = \frac{t}{n}$$
>
> **Step 3：写出改进后的估计量**
> $$\boxed{\widetilde{\lambda} = \frac{T}{n} = \overline{X}_n}$$
>
> **Step 4：比较方差**
> $\overline{X}_n$ 仍无偏，且其方差为：
> $$\mathrm{Var}(\overline{X}_n) = \frac{\lambda}{n} \le \lambda = \mathrm{Var}(X_1)$$
> 当 $n > 1$ 且 $\lambda > 0$ 时不等号严格成立。

---

> [!example] 例 8（Example 8）：均匀分布数据的 Rao–Blackwell 改进
> - **模型**：$X_1, \dots, X_n \stackrel{\mathrm{i.i.d.}}{\sim} \mathrm{Uniform}(0, \theta)$。
> - **已知充分统计量**：$X_{(n)} = \max\{X_1, \dots, X_n\}$。
> - **初始估计量**：$\widehat{\theta} = 2X_1$（因 $\mathrm{E}(X_1)=\theta/2$，故无偏）。
> - **任务**：利用 Rao–Blackwell 化求方差更小的无偏估计量 $\widetilde{\theta}$。

> [!success]- 点击展开完整解答（Example 8）
> **Step 1：对充分统计量 $X_{(n)}$ 取条件期望**
> 定义事件 $A = \{X_1 = X_{(n)}\}$。由于样本连续且 i.i.d.，出现相等值（ties）的概率为 $0$。由对称性，在给定 $X_{(n)} = y$ 时，每个样本成为最大值的概率相等：
> $$P(A \mid X_{(n)} = y) = \frac{1}{n}, \qquad P(A^c \mid X_{(n)} = y) = \frac{n-1}{n}$$
> 分两种情况讨论：
> - **在事件 $A$ 上**：$X_1$ 本身就是最大值，故 $\mathrm{E}(X_1 \mid X_{(n)} = y, A) = y$。
> - **在事件 $A^c$ 上**：最大值是其余 $n-1$ 个样本之一，给定最大值为 $y$ 时，$X_1$ 在 $(0, y)$ 上服从均匀分布，故 $\mathrm{E}(X_1 \mid X_{(n)} = y, A^c) = \frac{y}{2}$。
>
> 应用条件全期望公式：
> $$\mathrm{E}(X_1 \mid X_{(n)} = y) = y \cdot \frac{1}{n} + \frac{y}{2} \cdot \frac{n-1}{n} = \frac{n+1}{2n}\,y$$
> 因此：
> $$\mathrm{E}(\widehat{\theta} \mid X_{(n)} = y) = \mathrm{E}(2X_1 \mid X_{(n)} = y) = 2\,\mathrm{E}(X_1 \mid X_{(n)} = y) = \frac{n+1}{n}\,y$$
>
> **Step 2：写出改进后的估计量**
> $$\boxed{\widetilde{\theta} = \frac{n+1}{n} X_{(n)}}$$
>
> **Step 3：验证无偏性**
> 已知 $\mathrm{Uniform}(0,\theta)$ 的最大顺序统计量满足 $\mathrm{E}(X_{(n)}) = \frac{n}{n+1}\theta$，故：
> $$\mathrm{E}(\widetilde{\theta}) = \frac{n+1}{n}\mathrm{E}(X_{(n)}) = \theta$$
>
> **Step 4：对比与评注**
> 由 Rao–Blackwell 定理，$\widetilde{\theta}$ 的方差不大于 $2X_1$ 的方差，且当 $n > 1$ 时严格更小（事实上 $\mathrm{Var}(\widetilde{\theta}) = \frac{\theta^2}{n(n+2)} \ll \frac{\theta^2}{3}$）。
> **Remark**：对比本讲前面得到的 MLE $X_{(n)}$，MLE 是有偏的，而 Rao–Blackwell 改进直接自然地导出了无偏修正系数 $\frac{n+1}{n}$！

---

## 7.3 区间估计（Interval Estimation）

### 7.3.1 动机、定义与频率学派解释

#### 为什么需要从点估计迈向区间估计？
- **引入例 1（电池寿命精度）**：某厂家测试电池寿命得样本均值 $\overline{x} = 100$ 小时。基于 $n=400$ 节电池的估计显然比 $n=9$ 节电池更精确，但单一数字 $100$ 无法反映这种**抽样不确定性（sampling uncertainty）**。样本均值的标准误 $\mathrm{SE} \propto 1/\sqrt{n}$，样本越大区间越窄。
- **引入例 2（教学方法差异是否有意义）**：两组独立学生的平均成绩分别为 $\overline{x}=82.4$、$\overline{y}=79.6$，点估计差值为 $2.8$。如果 $\mu_X - \mu_Y$ 的置信区间**完全位于 $0$ 以上**，则数据支持正向差异；如果区间**包含 $0$**，则“无差异”也与观测数据合理一致。

> [!important] 定义：精确 $1 - \alpha$ 置信区间（Confidence Interval）
> 设模型含未知参数 $\theta$，关注的目标量为 $g(\theta)$。若由随机样本构造的区间 $[L(X), U(X)]$ 对所有容许的 $\theta$ 满足：
> $$P_\theta\bigl\{L(X) \le g(\theta) \le U(X)\bigr\} = 1 - \alpha$$
> 则称 $[L(X), U(X)]$ 为 $g(\theta)$ 的精确 **$1 - \alpha$ 置信区间**，其中 $1-\alpha$ 称为**置信水平 / 置信系数（confidence coefficient）**。

> [!warning] 高频易错误区：如何正确理解“90% / 95% 置信水平”？
> - **✅ 正确理解（频率学派长期覆盖率）**：总体真值 $\mu$ 是**固定不变的常数**，随样本随机波动的是**区间端点**。如果在相同条件下反复抽样并按此方法构造大量 90% 置信区间，其中约有 90% 的区间会覆盖真值 $\mu$。
> - **❌ 常见误解**：一旦样本已经观测完成、算出了具体区间（如 $[1464.42, 1491.58]$），该区间就已固定（要么包含真值，要么不包含）。**绝对不能说**“固定参数 $\mu$ 落在这个具体观测区间内的概率是 90%”！

![置信区间的频率学派解释：重复抽样的长期覆盖率](../img/chapter7_fig4_ci_frequentist_interpretation.webp)

---

### 7.3.2 枢轴量构造法（Pivotal Quantity Method）

#### 常见对称结构
许多常用置信区间都具有直观的“中心 ± 误差限”形式：
$$\boxed{\text{点估计 (point estimate)} \;\pm\; \text{误差限 (margin of error)}}$$
其中：
$$\text{误差限} = \text{临界值 (critical value)} \times \text{标准误 (standard error)}$$
- $\widehat{g}$：点估计，决定区间的**中心**；
- $\mathrm{SE}(\widehat{g})$：标准误，刻画 $\widehat{g}$ 随样本波动的幅度；
- 临界值：由置信水平 $1-\alpha$ 决定，控制向外延伸多少个标准误。

#### 通用枢轴量三步法（Pivotal Method）
1. **构造枢轴量 $W$**：构造样本与未知参数的函数 $W = W(X_1, \dots, X_n; \theta)$，使得 **$W$ 的分布完全已知且不依赖任何未知参数 $\theta$**。
   *(在标准误差形式中，常取 $Q = \frac{\widehat{g} - g(\theta)}{\mathrm{SE}(\widehat{g})}$。)*
2. **截取中间 $1-\alpha$ 概率区间**：寻找常数 $a < b$（或 $q_L < q_U$），使
   $$P(a < W < b) = 1 - \alpha$$
3. **反解不等式分离出 $\theta$**：将 $a < W(X_1,\dots,X_n;\theta) < b$ 等价变形为
   $$\widehat{\theta}_1(X_1,\dots,X_n) < \theta < \widehat{\theta}_2(X_1,\dots,X_n)$$
   代入观测数据即得 $1-\alpha$ 置信区间 $(\widehat{\theta}_1, \widehat{\theta}_2)$。
   - **一般 $Q$-枢轴公式**：$\bigl[\widehat{g} - q_U\,\mathrm{SE}(\widehat{g}),\; \widehat{g} - q_L\,\mathrm{SE}(\widehat{g})\bigr]$
   - **对称情形**（$q_L = -c,\; q_U = c$）：$\boxed{\widehat{g} \pm c\,\mathrm{SE}(\widehat{g})}$（例如 95% 标准正态枢轴对应 $c = z_{0.025} \approx 1.96$）。

> [!tip] 什么决定了置信区间的宽度？
> - **区间变宽**：置信水平 $1-\alpha$ 越高（临界值变大），或标准误越大（总体方差大/样本量小）；
> - **区间变窄**：估计量越精确（通常是增大样本量 $n$）。

#### 🧭 区间估计公式选择决策树

```mermaid
flowchart TD
    Start["确定目标参数"] --> P1["单总体均值 μ"]
    Start --> P2["两总体均值差 μX - μY"]
    Start --> P3["单正态方差 σ² / σ"]
    Start --> P4["两正态方差比 σ1²/σ2²"]

    P1 --> M1{"总体正态?"}
    M1 -- "是" --> M2{"σ 已知?"}
    M2 -- "已知" --> F1["精确 Z 区间<br>x̄ ± z_(α/2) σ/√n"]
    M2 -- "未知" --> F2["精确 t 区间<br>x̄ ± t_(α/2)(n-1) Sn/√n"]
    M1 -- "否 / 未知" --> M3{"大样本 CLT?"}
    M3 -- "是, σ已知" --> F3["近似 Z 区间<br>x̄ ± z_(α/2) σ/√n"]
    M3 -- "是, σ未知" --> F4["近似 Z 区间<br>x̄ ± z_(α/2) Sn/√n"]

    P2 --> D1{"抽样设计?"}
    D1 -- "配对样本" --> D_Pair["作差 Di=Xi-Yi<br>单样本 t(n-1) 区间"]
    D1 -- "独立样本" --> D2{"方差是否已知?"}
    D2 -- "均已知" --> F5["精确 Z 区间<br>等方差可提公因式 σ"]
    D2 -- "未知" --> D3{"假定方差相等?"}
    D3 -- "相等 (σ1²=σ2²)" --> D4{"小样本正态 / 大样本?"}
    D4 -- "小样本正态" --> F6["合并方差精确 t(n+m-2) 区间"]
    D4 -- "大样本" --> F7["合并方差近似 Z 区间 (Slutsky)"]
    D3 -- "不等 (σ1²≠σ2²)" --> D5{"小样本正态 / 大样本?"}
    D5 -- "小样本正态" --> F8["Welch 近似 t(ν) 区间"]
    D5 -- "大样本" --> F9["近似 Z 区间 (SX²/n + SY²/m)"]

    P3 --> F10["精确 χ²(n-1) 区间<br>(需正态总体, 非对称)"]
    P4 --> F11["精确 F(n1-1, n2-1) 区间<br>(需两独立正态总体, 非对称)"]
```

---

### 7.3.3 单总体均值 $\mu$ 的置信区间

#### 情形 1：正态总体、方差 $\sigma^2$ 已知（精确 $Z$ 区间）

> [!example] 例 9（Example 9）：正态总体均值（方差已知）的置信区间推导
> 设 $X_1, \dots, X_n$ 是来自 $N(\mu, \sigma^2)$ 的随机样本，其中 $\mu$ 未知而 $\sigma$ 已知。已知 $\overline{X}_n$ 是 $\mu$ 的无偏估计量，求 $\mu$ 的 $1-\alpha$ 置信区间。

> [!success]- 点击展开完整解答（Example 9）
> **第一步：构造标准正态枢轴量**
> $$Z = \frac{\sqrt{n}(\overline{X} - \mu)}{\sigma} \sim N(0, 1)$$
>
> **第二步：取双侧临界值**
> 记 $z_{\alpha/2}$ 为上侧 $\alpha/2$ 分位数，满足 $\Phi(z_{\alpha/2}) = 1 - \frac{\alpha}{2}$，则：
> $$P\left(-z_{\alpha/2} \le \frac{\sqrt{n}(\overline{X} - \mu)}{\sigma} \le z_{\alpha/2}\right) = 1 - \alpha$$
>
> **第三步：反解 $\mu$**（因 $\sigma > 0$，不等号方向不变）
> $$-\frac{z_{\alpha/2}\sigma}{\sqrt{n}} \le \overline{X} - \mu \le \frac{z_{\alpha/2}\sigma}{\sqrt{n}} \iff \overline{X} - \frac{z_{\alpha/2}\sigma}{\sqrt{n}} \le \mu \le \overline{X} + \frac{z_{\alpha/2}\sigma}{\sqrt{n}}$$
> 代入观测值，得 $\mu$ 的精确 $1-\alpha$ 置信区间：
> $$\boxed{\left[\overline{x} - z_{\alpha/2}\frac{\sigma}{\sqrt{n}},\;\; \overline{x} + z_{\alpha/2}\frac{\sigma}{\sqrt{n}}\right]} \quad \text{或写作} \quad \overline{x} \pm z_{\alpha/2}\frac{\sigma}{\sqrt{n}}$$

---

> [!example] 例 10（Example 10）：灯泡寿命的 95% 置信区间
> 设 $X$ 表示某厂家生产的 60 瓦灯泡寿命，假定 $X \sim N(\mu, 1296)$。随机抽取 $n = 27$ 只灯泡测试至烧毁，测得样本均值 $\overline{x} = 1478$ 小时。求 $\mu$ 的 95% 置信区间。

> [!success]- 点击展开完整解答（Example 10）
> 已知 $\sigma = \sqrt{1296} = 36$，$n = 27$，95% 置信水平对应 $z_{0.025} \approx 1.96$。
> 代入正态已知方差区间公式：
> $$\overline{x} \pm z_{0.025}\frac{\sigma}{\sqrt{n}} = 1478 \pm 1.96 \times \frac{36}{\sqrt{27}} \approx 1478 \pm 13.58$$
> 因此，95% 置信区间为：
> $$\boxed{[1464.42,\; 1491.58]\ \text{小时 (hours)}}$$

---

#### 情形 2：正态总体、方差 $\sigma^2$ 未知（精确 $t$ 区间）

当总体正态但 $\sigma$ 未知时，用样本标准差 $S_n$ 替换 $\sigma$，枢轴量服从自由度为 $n-1$ 的 $t$ 分布：
$$T = \frac{\sqrt{n}(\overline{X} - \mu)}{S_n} \sim t(n - 1)$$
精确 $1-\alpha$ 置信区间为：
$$\boxed{\overline{x} \pm t_{\alpha/2}(n - 1)\frac{S_n}{\sqrt{n}}}$$
其中 $P\{t(n-1) > t_{\alpha/2}(n-1)\} = \frac{\alpha}{2}$。当 $n$ 很大时，$t(n-1)$ 分布可由标准正态分布 $N(0,1)$ 近似。

![对称枢轴量分布对比：标准正态 N(0,1) 与 t(df) 分布的厚尾特性](../img/chapter7_fig5_normal_vs_t_pivots.webp)

---

#### 情形 3：非正态总体、大样本近似（CLT 区间）

当总体不能假定正态，但满足以下三个条件：
1. 观测值独立同分布（i.i.d.）；
2. 总体方差有限且为正（$0 < \sigma^2 < \infty$）；
3. 样本量 $n$ 足够大，使中心极限定理（CLT）近似成立：$\frac{\overline{X}-\mu}{\sigma/\sqrt{n}} \approx N(0,1)$。

则大样本近似 $1-\alpha$ 置信区间为：
- **$\sigma$ 已知**：$\boxed{\overline{x} \pm z_{\alpha/2}\frac{\sigma}{\sqrt{n}}}$
- **$\sigma$ 未知**（以相合估计量 $S_n$ 替代 $\sigma$）：$\boxed{\overline{x} \pm z_{\alpha/2}\frac{S_n}{\sqrt{n}}}$

---

> [!example] 例 11（Example 11）：美国人每日橙汁消耗量
> 设 $X$ 表示一名美国人每天消耗的橙汁克数。已知总体标准差 $\sigma = 96$。某橙农协会随机抽样 $n = 576$ 名美国人，测得样本均值 $\overline{x} = 133$ 克/天。求 $\mu$ 的近似 90% 置信区间。

> [!success]- 点击展开完整解答（Example 11）
> 题目未假定总体正态，但样本量 $n = 576$ 很大，由中心极限定理（CLT）：
> $$\frac{\sqrt{576}(\overline{X} - \mu)}{96} \approx N(0, 1)$$
> 90% 置信水平对应 $z_{0.05} \approx 1.645$。代入公式：
> $$133 \pm 1.645\left(\frac{96}{\sqrt{576}}\right) = 133 \pm 1.645 \times 4 = 133 \pm 6.58 = [133 - 6.58,\; 133 + 6.58]$$
> 故近似 90% 置信区间为：
> $$\boxed{[126.42,\; 139.58]\ \text{克/天 (grams per day)}}$$

---

### 7.3.4 两总体均值差 $\mu_X - \mu_Y$ 的置信区间

> [!warning] 首要原则：先识别抽样设计！
> **独立样本（Independent Samples）**与**配对样本（Paired Observations）**采用完全不同的统计分析方法。选用公式前必须先确认数据是独立抽样还是配对观测！

#### 一、独立样本的 6 种情形（$X_1,\dots,X_n$ 与 $Y_1,\dots,Y_m$ 独立）

点估计量均为 $\overline{X} - \overline{Y}$，由独立性：
$$\mathrm{E}(\overline{X} - \overline{Y}) = \mu_X - \mu_Y, \qquad \mathrm{Var}(\overline{X} - \overline{Y}) = \frac{\sigma_X^2}{n} + \frac{\sigma_Y^2}{m}$$

1. **情形 1：方差相等且已知**（$\sigma_X^2 = \sigma_Y^2 = \sigma^2$ 已知，两总体正态）
   - 枢轴量：$Z = \frac{\overline{X} - \overline{Y} - (\mu_X - \mu_Y)}{\sigma\sqrt{1/n + 1/m}} \sim N(0,1)$
   - 精确 $1-\alpha$ 区间：
     $$\boxed{(\overline{x} - \overline{y}) \pm z_{\alpha/2}\,\sigma\sqrt{\frac{1}{n} + \frac{1}{m}}}$$

2. **情形 2：方差相等且未知、大样本**（合并方差 + Slutsky 定理）
   - 构造**合并样本方差（Pooled Sample Variance）** $S_p^2$（按各自自由度 $n-1$ 和 $m-1$ 加权平均）：
     $$\boxed{S_p^2 = \frac{(n-1)S_X^2 + (m-1)S_Y^2}{(n-1) + (m-1)} = \frac{(n-1)S_X^2 + (m-1)S_Y^2}{n + m - 2}}$$
   - **为什么这样加权？** 因 $\mathrm{E}(S_X^2) = \mathrm{E}(S_Y^2) = \sigma^2$，故 $\mathrm{E}(S_p^2) = \frac{(n-1)\sigma^2 + (m-1)\sigma^2}{n+m-2} = \sigma^2$，综合利用了两组样本信息且保持无偏。
   - **大样本枢轴**：由 CLT 分子近似正态，且 $S_p \xrightarrow{P} \sigma$，由 **Slutsky 定理**得 $W = \frac{\overline{X}-\overline{Y}-(\mu_X-\mu_Y)}{S_p\sqrt{1/n+1/m}} \approx N(0,1)$。
   - 大样本近似 $1-\alpha$ 区间：
     $$\boxed{(\overline{x} - \overline{y}) \pm z_{\alpha/2}\,S_p\sqrt{\frac{1}{n} + \frac{1}{m}}}$$

3. **情形 3：方差相等且未知、小样本正态**（精确合并 $t$ 区间，要求 $n, m \ge 2$）
   - 推导核心：
     - $Z = \frac{\overline{X}-\overline{Y}-(\mu_X-\mu_Y)}{\sigma\sqrt{1/n+1/m}} \sim N(0,1)$；
     - 独立卡方分布相加：$V = \frac{(n-1)S_X^2 + (m-1)S_Y^2}{\sigma^2} = \frac{(n+m-2)S_p^2}{\sigma^2} \sim \chi^2(n+m-2)$；
     - 正态性保证样本均值与样本方差独立，故 $Z$ 与 $V$ 独立！
   - 精确 $t$ 枢轴量：
     $$T = \frac{Z}{\sqrt{V/(n+m-2)}} = \frac{\overline{X}-\overline{Y}-(\mu_X-\mu_Y)}{S_p\sqrt{1/n+1/m}} \sim t(n + m - 2)$$
   - 精确 $1-\alpha$ 置信区间：
     $$\boxed{(\overline{x} - \overline{y}) \pm t_{\alpha/2}(n + m - 2)\,S_p\sqrt{\frac{1}{n} + \frac{1}{m}}}$$

---

> [!example] 例 12（Example 12）：大型与小型高中数学成绩对比
> 假定大型高中和小型高中的数学测试成绩分别服从 $N(\mu_X, \sigma^2)$ 和 $N(\mu_Y, \sigma^2)$，公共方差 $\sigma^2$ 未知。两组独立样本数据如下：
> - **大型高中**：$n = 9,\; \overline{x} = 81.31,\; S_X^2 = 60.76$
> - **小型高中**：$m = 15,\; \overline{y} = 78.61,\; S_Y^2 = 48.24$
>
> 求 $\mu_X - \mu_Y$ 的 95% 置信区间。

> [!success]- 点击展开完整解答（Example 12）
> **第一步：识别模型与自由度**
> 独立样本、两总体正态、方差相等但未知且为小样本，采用合并两样本 $t$ 区间。
> 自由度：$\nu = n + m - 2 = 9 + 15 - 2 = 22$，查表得 $t_{0.025}(22) \approx 2.074$。
>
> **第二步：计算合并样本方差 $S_p^2$ 与标准误**
> $$S_p^2 = \frac{(n-1)S_X^2 + (m-1)S_Y^2}{n+m-2} = \frac{8(60.76) + 14(48.24)}{22} \approx 52.7927$$
> $$\widehat{\mathrm{SE}} = S_p\sqrt{\frac{1}{9} + \frac{1}{15}} = \sqrt{52.7927 \times \left(\frac{1}{9} + \frac{1}{15}\right)} \approx 3.0636$$
>
> **第三步：计算 95% 置信区间**
> $$(81.31 - 78.61) \pm 2.074 \times 3.0636 \approx 2.70 \pm 6.35$$
> 因此，95% 置信区间为：
> $$\boxed{[-3.65,\; 9.05]}$$
> *(统计解读：该区间包含 $0$，说明在 95% 置信水平下，数据并未提供足够证据表明两类高中的平均数学成绩存在显著差异。)*

---

4. **情形 4：方差不等且已知**（$\sigma_1^2 \neq \sigma_2^2$ 均已知，两总体正态）
   - 枢轴量：$Z = \frac{\overline{X}-\overline{Y}-(\mu_X-\mu_Y)}{\sqrt{\sigma_1^2/n + \sigma_2^2/m}} \sim N(0,1)$
   - 精确 $1-\alpha$ 区间：
     $$\boxed{(\overline{x} - \overline{y}) \pm z_{\alpha/2}\sqrt{\frac{\sigma_1^2}{n} + \frac{\sigma_2^2}{m}}}$$

5. **情形 5：方差不等且未知、大样本**
   - 枢轴量：$W = \frac{\overline{X}-\overline{Y}-(\mu_X-\mu_Y)}{\sqrt{S_X^2/n + S_Y^2/m}} \approx N(0,1)$
   - 近似 $1-\alpha$ 区间：
     $$\boxed{(\overline{x} - \overline{y}) \pm z_{\alpha/2}\sqrt{\frac{S_X^2}{n} + \frac{S_Y^2}{m}}}$$

6. **情形 6：方差不等且未知、小样本正态（Welch 近似 $t$ 区间）**
   - Welch 近似分布：$W = \frac{\overline{X}-\overline{Y}-(\mu_X-\mu_Y)}{\sqrt{S_X^2/n + S_Y^2/m}} \approx t(\nu)$
   - 有效自由度 $\nu$（两种等价写法）：
     $$\nu = \frac{\left(\dfrac{S_X^2}{n} + \dfrac{S_Y^2}{m}\right)^2}{\dfrac{(S_X^2/n)^2}{n-1} + \dfrac{(S_Y^2/m)^2}{m-1}} = \left[\frac{c^2}{n-1} + \frac{(1-c)^2}{m-1}\right]^{-1}, \quad \text{其中 } c = \frac{S_X^2/n}{S_X^2/n + S_Y^2/m}$$
   - 近似 $1-\alpha$ 置信区间：
     $$\boxed{(\overline{x} - \overline{y}) \pm t_{\alpha/2}(\nu)\sqrt{\frac{S_X^2}{n} + \frac{S_Y^2}{m}}}$$

---

#### 二、配对数据（Paired Data）的置信区间

**适用场景**：两次测量天然关联（同一受试者的前后测、配对对象施加两种处理等）。**组对之间独立，但同一对内的 $X_i$ 与 $Y_i$ 相关**，因此不能使用独立样本公式！

**四步化简法**：
1. 观测配对样本 $(X_1, Y_1), \dots, (X_n, Y_n)$；
2. 构造对内差值：$D_i = X_i - Y_i,\; i = 1, \dots, n$；
3. 假定差值独立同正态分布：$D_1, \dots, D_n \stackrel{\mathrm{i.i.d.}}{\sim} N(\mu_D, \sigma_D^2)$，其中 $\mu_D = \mu_X - \mu_Y$；
4. 直接套用**单样本 $t$ 枢轴量**：
   $$T = \frac{\sqrt{n}\{\overline{D}_n - (\mu_X - \mu_Y)\}}{S_D} \sim t(n - 1)$$
   其中 $\overline{D}_n = \frac{1}{n}\sum_{i=1}^n D_i$，$S_D^2 = \frac{1}{n-1}\sum_{i=1}^n (D_i - \overline{D}_n)^2$。
   配对 $1-\alpha$ 置信区间为：
   $$\boxed{\left[\overline{D}_n - t_{\alpha/2}(n-1)\frac{S_D}{\sqrt{n}},\;\; \overline{D}_n + t_{\alpha/2}(n-1)\frac{S_D}{\sqrt{n}}\right]}$$

---

> [!example] 例 13（Example 13）：红绿灯反应时间对比（配对样本）
> 一项实验对比人们对红灯与绿灯的反应时间（单位：秒）。8 名受试者分别对红灯和绿灯做出反应，数据如下表。构造均值差 $\mu_D = \mu_{\mathrm{red}} - \mu_{\mathrm{green}}$ 的 95% 置信区间。
>
> | 受试者 (Subject) | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
> | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
> | **红灯 (Red)** | .34 | .31 | .37 | .32 | .35 | .30 | .36 | .33 |
> | **绿灯 (Green)** | .29 | .28 | .31 | .30 | .30 | .27 | .32 | .29 |

> [!success]- 点击展开完整解答（Example 13）
> **第一步：识别抽样设计并计算对内差值**
> 每组红/绿灯数据均来自同一受试者，属于**配对样本问题**。定义 $D_i = R_i - G_i$，观测差值为：
> $$0.05,\; 0.03,\; 0.06,\; 0.02,\; 0.05,\; 0.03,\; 0.04,\; 0.04$$
>
> **第二步：计算差值的样本均值与样本标准差**
> $$\overline{d} = 0.040, \qquad s_D = \sqrt{\frac{0.0012}{7}} \approx 0.0131$$
>
> **第三步：套用自由度为 $n - 1 = 7$ 的单样本 $t$ 区间**
> 查表得 $t_{0.025}(7) \approx 2.365$，代入公式：
> $$\overline{d} \pm t_{0.025}(7)\frac{s_D}{\sqrt{8}} = 0.040 \pm 2.365 \times \frac{0.0131}{\sqrt{8}} \approx 0.040 \pm 0.011$$
> 因此，95% 置信区间为：
> $$\boxed{(0.029,\; 0.051)\ \text{秒 (seconds)}}$$
> **统计结论**：该区间完全位于 $0$ 的右侧（全为正数），表明人们对红灯的平均反应时间显著长于绿灯。

---

### 7.3.5 方差 $\sigma^2$、标准差 $\sigma$ 与方差比 $\sigma_1^2/\sigma_2^2$ 的置信区间

#### 1. 单正态总体方差 $\sigma^2$ 与标准差 $\sigma$

设 $X_1, \dots, X_n \stackrel{\mathrm{i.i.d.}}{\sim} N(\mu, \sigma^2)$（$\mu, \sigma^2$ 均未知），样本方差 $S^2 = \frac{1}{n-1}\sum_{i=1}^n (X_i - \overline{X})^2$。

- **卡方枢轴量**：
  $$Q = \frac{(n-1)S^2}{\sigma^2} \sim \chi^2(n - 1)$$
- **分位数记号约定（务必注意！）**：本文献中 $\chi_p^2(\nu)$ 表示**下侧 $p$ 分位数（lower-tail $p$ quantile）**，即 $P\{\chi^2(\nu) \le \chi_p^2(\nu)\} = p$。于是：
  $$P\left\{\chi_{\alpha/2}^2(n-1) < \frac{(n-1)S^2}{\sigma^2} < \chi_{1-\alpha/2}^2(n-1)\right\} = 1 - \alpha$$
- **取倒数反解 $\sigma^2$（注意不等号方向反转！）**，得精确 $1-\alpha$ 置信区间：
  $$\boxed{\left(\frac{(n-1)S^2}{\chi_{1-\alpha/2}^2(n-1)},\;\; \frac{(n-1)S^2}{\chi_{\alpha/2}^2(n-1)}\right)}$$
- **总体标准差 $\sigma$ 的精确 $1-\alpha$ 置信区间**（因 $\sqrt{\cdot}$ 在 $(0,\infty)$ 上严格递增，直接对两端开方）：
  $$\boxed{\left(\sqrt{\frac{(n-1)S^2}{\chi_{1-\alpha/2}^2(n-1)}},\;\; \sqrt{\frac{(n-1)S^2}{\chi_{\alpha/2}^2(n-1)}}\right)} = \left(S\sqrt{\frac{n-1}{\chi_{1-\alpha/2}^2(n-1)}},\;\; S\sqrt{\frac{n-1}{\chi_{\alpha/2}^2(n-1)}}\right)$$

> [!warning] 关键条件与特性
> 1. **强依赖正态性**：该精确卡方区间**严格要求总体服从正态分布**，并非分布无关（distribution-free）方法。
> 2. **非对称性**：因为 $\chi^2$ 分布是右偏的，方差和标准差的置信区间通常不以点估计 $S^2$ 或 $S$ 为中心。

#### 2. 两独立正态总体方差比 $\sigma_1^2 / \sigma_2^2$ 与标准差比 $\sigma_1 / \sigma_2$

设两组独立随机样本分别来自 $N(\mu_1, \sigma_1^2)$（样本量 $n_1$）与 $N(\mu_2, \sigma_2^2)$（样本量 $n_2$），样本方差为 $S_1^2, S_2^2$。

- **$F$ 枢轴量**：
  $$F = \frac{S_1^2 / \sigma_1^2}{S_2^2 / \sigma_2^2} \sim F(n_1 - 1,\; n_2 - 1)$$
- 记 $F_p(\nu_1, \nu_2)$ 为 $F$ 分布的**下侧 $p$ 分位数**，则：
  $$P\left\{F_{\alpha/2}(n_1-1, n_2-1) < \frac{S_1^2/\sigma_1^2}{S_2^2/\sigma_2^2} < F_{1-\alpha/2}(n_1-1, n_2-1)\right\} = 1 - \alpha$$
- 反解 $\sigma_1^2 / \sigma_2^2$，得精确 $1-\alpha$ 置信区间：
  $$\boxed{\left(\frac{S_1^2 / S_2^2}{F_{1-\alpha/2}(n_1-1, n_2-1)},\;\; \frac{S_1^2 / S_2^2}{F_{\alpha/2}(n_1-1, n_2-1)}\right)}$$
- **标准差比 $\sigma_1 / \sigma_2$ 的置信区间**：直接对上述区间两端**取平方根**即可。

![非对称枢轴量分布与双侧下分位数：卡方分布与F分布](../img/chapter7_fig6_chisq_f_asymmetric_ci.webp)

---

## 7.4 全章核心易错点与避坑指南

> [!danger] 考场与实战 6 大高频雷区
> 1. **矩估计存在性陷阱**：只要总体矩发散（如 Cauchy 分布），即使样本均值有限，矩估计量也**不存在**。
> 2. **MLE 盲目求导陷阱**：当分布的支撑区间依赖未知参数时（如 $\mathrm{Uniform}(0,\theta)$），切勿直接对 $\ell(\theta)$ 求导令其为 0，必须将支撑条件写成示性函数并分析单调性找边界极值。
> 3. **方差分母 $n$ vs. $n-1$**：正态分布方差的 MLE 和 MM 估计量分母都是 $n$（$\widehat{\sigma}^2 = \frac{1}{n}\sum (X_i-\overline{X})^2$），它**有偏但相合**；无偏样本方差 $S^2$ 分母为 $n-1$。
> 4. **置信水平概率误读**：观测后的具体置信区间不含随机性，95% 指的是“构造方法的长期重复覆盖率”，而非“真值落在此固定区间内的概率”。
> 5. **独立样本与配对样本混淆**：只要两组测量来自同一受试者或配对个体，必须先作差 $D_i = X_i - Y_i$ 转化为单样本 $t$ 区间，严禁套用两独立样本公式。
> 6. **$\chi^2$ 与 $F$ 分位数上下侧记号**：本文献中 $z_{\alpha/2}, t_{\alpha/2}$ 采用**上侧**分位数，而 $\chi_p^2, F_p$ 采用**下侧**分位数！解不等式取倒数后，**较大的分位数（$1-\alpha/2$）在区间下限的分母，较小的分位数（$\alpha/2$）在区间上限的分母**。

---

## 7.5 核心公式与决策速查表（Cheat Sheet）

### 一、常见分布点估计量汇总（MM / MLE / 无偏性 / 充分统计量）

| 分布模型 | 未知参数 | 矩估计 (MM) | 极大似然估计 (MLE) | MLE 是否无偏 | 充分统计量 $T$ | 备注 / Rao–Blackwell 改进 |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| $\mathrm{Geometric}(p)$（$x\ge 1$） | $p$ | $1/\overline{X}_n$ | $1/\overline{X}_n$ | 有偏 | $\sum_{i=1}^n X_i$ | 例 1：MM 与 MLE 相同 |
| $\mathrm{Poisson}(\lambda)$ | $\lambda$ | $\overline{X}_n$ | $\overline{X}_n$ | **无偏** | $\sum_{i=1}^n X_i$ | 例 2 & 例 7：$\mathrm{E}(X_1\mid T)=\overline{X}_n$ |
| $N(\mu, \sigma^2)$ | $\mu$ | $\overline{X}_n$ | $\overline{X}_n$ | **无偏** | $(\overline{X}, S^2)$ | 例 3 & 例 6：无偏且相合 |
| $N(\mu, \sigma^2)$ | $\sigma^2$ | $\frac{1}{n}\sum (X_i-\overline{X})^2$ | $\frac{1}{n}\sum (X_i-\overline{X})^2$ | 有偏（期望 $\frac{n-1}{n}\sigma^2$） | $(\overline{X}, S^2)$ | 相合；无偏修正为 $S^2=\frac{1}{n-1}\sum (X_i-\overline{X})^2$ |
| $\mathrm{Uniform}(0,\theta)$ | $\theta$ | $2\overline{X}_n$ | $X_{(n)} = \max_i X_i$ | 有偏（期望 $\frac{n}{n+1}\theta$） | $X_{(n)}$ | 例 4 & 例 8：RB 改进得无偏 $\frac{n+1}{n}X_{(n)}$ |
| $f(x\mid\theta)=\theta x^{\theta-1}$ | $\theta$ | $\dfrac{\overline{X}}{1-\overline{X}}$ | $-\dfrac{n}{\sum \ln X_i}$ | — | $\prod_{i=1}^n X_i$ | 例 5：$0<\overline{X}<1$ 良定义 |
| $\mathrm{Cauchy}(\theta, 1)$ | $\theta$ | **不存在** | 数值求解 | — | 顺序统计量 | 总体各阶正整数矩均不存在 |

---

### 二、点估计核心定理速查

> [!important] Fisher–Neyman 因子分解定理
> $$f(x_1,\dots,x_n\mid\theta) = g\bigl(T(x_1,\dots,x_n)\mid\theta\bigr)\,h(x_1,\dots,x_n) \iff T \text{ 为 }\theta\text{ 的充分统计量}$$

> [!important] Rao–Blackwell 定理
> 设 $U$ 为 $g(\theta)$ 的无偏估计量（方差有限），$T$ 为充分统计量，令 $U^* = \mathrm{E}_\theta(U\mid T)$，则：
> $$\mathrm{E}_\theta(U^*) = g(\theta), \qquad \mathrm{Var}_\theta(U^*) \le \mathrm{Var}_\theta(U)$$

---

### 三、全章置信区间公式总表（置信水平 $1-\alpha$）

> [!note] 分位数记号提醒
> - $z_{\alpha/2}$ 与 $t_{\alpha/2}(\nu)$：**上侧** $\alpha/2$ 分位数（右尾面积为 $\alpha/2$）。
> - $\chi_p^2(\nu)$ 与 $F_p(\nu_1,\nu_2)$：**下侧** $p$ 分位数（左尾面积为 $p$）。

| 目标参数 | 抽样与分布前提 | 枢轴量与分布 | $1-\alpha$ 置信区间公式 |
| :--- | :--- | :--- | :--- |
| **单总体均值 $\mu$** | 正态总体，$\sigma$ 已知 | $Z = \dfrac{\sqrt{n}(\overline{X}-\mu)}{\sigma} \sim N(0,1)$ | $\overline{x} \pm z_{\alpha/2}\dfrac{\sigma}{\sqrt{n}}$ |
| **单总体均值 $\mu$** | 正态总体，$\sigma$ 未知 | $T = \dfrac{\sqrt{n}(\overline{X}-\mu)}{S_n} \sim t(n-1)$ | $\overline{x} \pm t_{\alpha/2}(n-1)\dfrac{S_n}{\sqrt{n}}$ |
| **单总体均值 $\mu$** | 非正态总体，大样本（CLT） | $Z \approx N(0,1)$ | $\sigma$ 已知：$\overline{x} \pm z_{\alpha/2}\dfrac{\sigma}{\sqrt{n}}$；$\sigma$ 未知：$\overline{x} \pm z_{\alpha/2}\dfrac{S_n}{\sqrt{n}}$ |
| **两均值差 $\mu_X-\mu_Y$** | 独立正态，方差相等且已知 ($\sigma^2$) | $Z = \dfrac{\overline{X}-\overline{Y}-(\mu_X-\mu_Y)}{\sigma\sqrt{1/n+1/m}} \sim N(0,1)$ | $(\overline{x}-\overline{y}) \pm z_{\alpha/2}\,\sigma\sqrt{\dfrac{1}{n}+\dfrac{1}{m}}$ |
| **两均值差 $\mu_X-\mu_Y$** | 独立大样本，方差相等且未知 | $W = \dfrac{\overline{X}-\overline{Y}-(\mu_X-\mu_Y)}{S_p\sqrt{1/n+1/m}} \approx N(0,1)$ | $(\overline{x}-\overline{y}) \pm z_{\alpha/2}\,S_p\sqrt{\dfrac{1}{n}+\dfrac{1}{m}}$ |
| **两均值差 $\mu_X-\mu_Y$** | 独立小样本正态，方差相等且未知 | $T = \dfrac{\overline{X}-\overline{Y}-(\mu_X-\mu_Y)}{S_p\sqrt{1/n+1/m}} \sim t(n+m-2)$ | $(\overline{x}-\overline{y}) \pm t_{\alpha/2}(n+m-2)\,S_p\sqrt{\dfrac{1}{n}+\dfrac{1}{m}}$ |
| **两均值差 $\mu_X-\mu_Y$** | 独立正态，方差不等且已知 ($\sigma_1^2,\sigma_2^2$) | $Z = \dfrac{\overline{X}-\overline{Y}-(\mu_X-\mu_Y)}{\sqrt{\sigma_1^2/n+\sigma_2^2/m}} \sim N(0,1)$ | $(\overline{x}-\overline{y}) \pm z_{\alpha/2}\sqrt{\dfrac{\sigma_1^2}{n}+\dfrac{\sigma_2^2}{m}}$ |
| **两均值差 $\mu_X-\mu_Y$** | 独立大样本，方差不等且未知 | $W = \dfrac{\overline{X}-\overline{Y}-(\mu_X-\mu_Y)}{\sqrt{S_X^2/n+S_Y^2/m}} \approx N(0,1)$ | $(\overline{x}-\overline{y}) \pm z_{\alpha/2}\sqrt{\dfrac{S_X^2}{n}+\dfrac{S_Y^2}{m}}$ |
| **两均值差 $\mu_X-\mu_Y$** | 独立小样本正态，方差不等且未知（Welch） | $W = \dfrac{\overline{X}-\overline{Y}-(\mu_X-\mu_Y)}{\sqrt{S_X^2/n+S_Y^2/m}} \approx t(\nu)$ | $(\overline{x}-\overline{y}) \pm t_{\alpha/2}(\nu)\sqrt{\dfrac{S_X^2}{n}+\dfrac{S_Y^2}{m}}$ |
| **配对均值差 $\mu_D$** | 配对样本，$D_i=X_i-Y_i \sim N(\mu_D,\sigma_D^2)$ | $T = \dfrac{\sqrt{n}(\overline{D}_n-\mu_D)}{S_D} \sim t(n-1)$ | $\overline{d}_n \pm t_{\alpha/2}(n-1)\dfrac{S_D}{\sqrt{n}}$ |
| **单总体方差 $\sigma^2$** | 正态总体（**强依赖正态性**） | $Q = \dfrac{(n-1)S^2}{\sigma^2} \sim \chi^2(n-1)$ | $\left(\dfrac{(n-1)S^2}{\chi_{1-\alpha/2}^2(n-1)},\;\; \dfrac{(n-1)S^2}{\chi_{\alpha/2}^2(n-1)}\right)$ |
| **单总体标准差 $\sigma$** | 正态总体 | 同上（两端取平方根） | $\left(S\sqrt{\dfrac{n-1}{\chi_{1-\alpha/2}^2(n-1)}},\;\; S\sqrt{\dfrac{n-1}{\chi_{\alpha/2}^2(n-1)}}\right)$ |
| **两方差比 $\sigma_1^2/\sigma_2^2$** | 两独立正态总体 | $F = \dfrac{S_1^2/\sigma_1^2}{S_2^2/\sigma_2^2} \sim F(n_1-1, n_2-1)$ | $\left(\dfrac{S_1^2/S_2^2}{F_{1-\alpha/2}(n_1-1,n_2-1)},\;\; \dfrac{S_1^2/S_2^2}{F_{\alpha/2}(n_1-1,n_2-1)}\right)$ |
| **两标准差比 $\sigma_1/\sigma_2$** | 两独立正态总体 | 同上（两端取平方根） | $\left(\sqrt{\dfrac{S_1^2/S_2^2}{F_{1-\alpha/2}(n_1-1,n_2-1)}},\;\; \sqrt{\dfrac{S_1^2/S_2^2}{F_{\alpha/2}(n_1-1,n_2-1)}}\right)$ |

#### 辅助公式
- **合并样本方差**：$S_p^2 = \dfrac{(n-1)S_X^2 + (m-1)S_Y^2}{n + m - 2}$
- **Welch 有效自由度**：$\nu = \dfrac{(S_X^2/n + S_Y^2/m)^2}{\frac{(S_X^2/n)^2}{n-1} + \frac{(S_Y^2/m)^2}{m-1}} = \left[\dfrac{c^2}{n-1} + \dfrac{(1-c)^2}{m-1}\right]^{-1}$，其中 $c = \dfrac{S_X^2/n}{S_X^2/n + S_Y^2/m}$
- **常用标准正态临界值**：90% 对应 $z_{0.05} \approx 1.645$；95% 对应 $z_{0.025} \approx 1.96$；99% 对应 $z_{0.005} \approx 2.576$
