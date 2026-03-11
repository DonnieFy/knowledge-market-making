# Fair Price 定价模型

> **文档类型**：策略与算法
> **难度等级**：#难度/高级
> **主题分类**：#主题/理论 #主题/实践
> **状态**：#状态/完成
> **来源**：做市实践经验总结

---

## 概述

本文提出 FairSpread + FairPrice 的完整定价框架，涵盖波动率估计、多层 Imbalance、VAM 定价及理论约束条件。模型具有较强泛化能力，可通过推广关联到 BSE 模型。

## 前提：做市商获利点与定价值域

做市商利润来自买卖价差。定价模型的**首要考量**是值域和收敛值：

| 检查项 | 合格标准 |
|--------|----------|
| 定价值域 | 不应依赖 `if placebid > bestbid` 或 `if placeask < bestask` 的边界保险 |
| 成交方向 | 买应低于当时 ASK，卖应高于当时 BID |
| 边界依赖 | 仅在长尾模型中允许，否则说明定价失效 |

> ⚠️ 若成交记录中买的是当时 ASK、卖的是当时 BID，本质是在给其他做市商送利润。

---

## FairSpread 模型

### 波动率估计

$$\text{Vol} = \sum_{i=1}^{n-1} w_{i+1} |p_{i+1} - p_i|$$

#### 等权形式（短窗口）

$$\text{Vol} = w \sum_{i=1}^{n-1} |p_{i+1} - p_i|$$

#### 自递增权重形式（长窗口）

定义权重序列，满足概率公理（Non-negativity + Normativity + Listability）：

$$\{a_i\}_1^n = \{a_i = a_1 r^{i-1} \mid a_1 = 1\}, \quad \{m_i\}_1^n = \left\{\frac{a_i}{\sum a}\right\}_1^n, \quad \{w_i\}_1^n = \{m_i\}_n^1$$

此时：

$$\text{Vol} = W P^T$$

> 通过此方式可实现**短暂性价差预测**。

---

## Imbalance 体系

### 单层 Imbalance

标准形式：

$$\text{Im} = \frac{\nu_b}{\nu_b + \nu_a}, \quad 1 - \text{Im} = \frac{\nu_a}{\nu_b + \nu_a}$$

映射到 $[-1, 1]$：

$$\text{Im} = \left(\frac{\nu_b}{\nu_b + \nu_a} - 0.5\right) \in [-1, 1]$$

### 多层 Microprice Imbalance

$$\Im = \sum w_i \log \frac{\sum_{j: p_j^b \geqslant p_b^*(1-d_i)} q_j^b}{\sum_{k: p_k^a \leqslant p_a^*(1+d_i)} q_k^a}$$

### Imbalance 成立的理论约束

一个不平衡度应满足：

$$\frac{\sum p_b}{\sum p_a} \iint_{D \in [0, \frac{t\sigma}{\sqrt{2\pi}}]} \Im(\omega)\, d\Omega - \varepsilon = \frac{1}{2n} \sum_{i=1}^n (p_i^b + p_i^a)$$

等价形式：

$$\iint_{D \in [0, \frac{t\sigma}{\sqrt{2\pi}}]} \Im(\omega)\, d\Omega - \frac{S_{p_a} \varepsilon}{S_{p_b}} = \frac{S_{p_a}}{S_{p_b} \cdot 2n} \sum_{i=1}^n (p_i^b + p_i^a)$$

由回归原理 $\varepsilon \to 0$，简化为：

$$\boxed{2n \iint_{D \in [0, \frac{t\sigma}{\sqrt{2\pi}}]} \Im(\omega)\, d\Omega = \frac{S_{p_a}}{S_{p_b}} \sum_{i=1}^n (p_i^b + p_i^a) + \varepsilon}$$

---

## FairPrice 定价

### Microprice（最一般定义）

$$p_{\text{micro}} = \frac{p_a \nu_b + p_b \nu_a}{\nu_b + \nu_a}$$

### VAM（Volume-Adjusted Mid）

$$p_{\text{vam}} = \frac{B_{\text{fair}} + A_{\text{fair}}}{2}$$

其中 $B_{\text{fair}}$ 和 $A_{\text{fair}}$ 由 FairPrice 公式给出。

### Alpha 迭代序列

$$\{\alpha(1 - \alpha)^i\}_1^n$$

> Alpha 的具体定义方式影响定价精度，此处不展开。

### VAM Spread

$$\delta_{\text{vam}} = \beta \log \frac{p_{\text{micro}}}{p_{\text{vam}}}$$

### FairPrice 通用公式

$$\boxed{X_{\text{fair}} = \sum_{j=1}^n \frac{f_X(p_j, q_j)}{\sum_{i=1}^n g_X(q_i)}}$$

其中：
- $f_X$：价格-数量映射函数（可设计为线性或非线性）
- $g_X$：数量归一化函数（可设计为线性或非线性）
- 函数选择取决于**运行效率 vs 模型精度**的权衡

---

## 模型总结

| 组件 | 作用 | 核心公式 |
|------|------|----------|
| **FairSpread** | 波动率驱动的价差预测 | $\text{Vol} = WP^T$ |
| **多层 Imbalance** | 多档订单簿不平衡度量 | $\Im = \sum w_i \log(\ldots)$ |
| **FairPrice** | 通用公平价格估计 | $X_{\text{fair}} = \sum \frac{f_X}{\sum g_X}$ |
| **VAM Spread** | 实际报价价差 | $\delta_{\text{vam}} = \beta \log(p_{\text{micro}} / p_{\text{vam}})$ |

> **隐含扩展**：通过推广可推导出 BSE 模型的关联形式。

## 相关概念

- [[Donk-Mid-Price模型]]
- [[Stoikov-Micro-Price]]
- [[深层订单簿建模（下）]]
- [[订单簿动力学]]
- [[订单流失衡]]
- [[市场微观结构]]

---

**最后更新**：2026-03-02
**归档人**：AI Agent
