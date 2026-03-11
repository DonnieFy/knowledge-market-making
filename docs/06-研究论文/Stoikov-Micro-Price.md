# Stoikov - The Micro-Price: A High Frequency Estimator of Future Prices

> **作者**：Sasha Stoikov
> **难度等级**：#难度/高级
> **主题分类**：#主题/理论 #主题/研究
> **状态**：#状态/完成
> **笔记来源**：个人精读笔记（非原文翻译，按独立行文逻辑重构）

---

## 论文信息

- **标题**：The Micro-Price: A High Frequency Estimator of Future Prices
- **作者**：Sasha Stoikov
- **类型**：学术论文

## 核心问题

中间价 $M_t$ 不是资产的合理价格。**什么才是？**

## 核心定义：Micro-Price

基于当前订单簿信息，对未来无穷远处价格的合理估计：

$$P^{micro}_t = \lim_{\tau \to \infty} \mathbb{E}[M_\tau | \mathcal{F}_t] \tag{1}$$

其中 $\mathcal{F}_t$ 是 $t$ 时刻的 $\sigma$-流（已知信息集合）。

---

## General Framework

### 有限步估计

先去掉极限，考虑有限远的估计：

$$P_t^i = \mathbb{E}[M_{\tau_i} | \mathcal{F}_t], \quad \tau_i > t \tag{2}$$

导出 $P_t^i$ 的性质后，再取极限即可。

### Theorem 1：Martingale 性质

> 在概率空间 $(\Omega, \mathcal{F}, \mathbb{P})$ 及 $\sigma$-流 $\forall s < t,\ \mathcal{F}_s \subset \mathcal{F}_t \subset \mathcal{F}$ 中，**若中间价的变化 $M_t - M_s$ 与中间价 $M_t$ 本身相互独立**，则 $P_t^i$ 是 filtration $\mathcal{F}_t$ 下的 martingale。

**证明**：

用条件期望的 linearity 展开 Eq.(2)，令 $\tau_0 = t$，记 $\{\tau_1 < \tau_2 < \ldots\}$ 为中间价变化的时间点：

$$\tau_i = \inf\{u > \tau_{i-1} \mid M_u - M_{u^-} \neq 0\} \tag{4}$$

$$P_t^i = \mathbb{E}[M_t | \mathcal{F}_t] + \sum_{k=1}^{i} \mathbb{E}[(M_{\tau_k} - M_{\tau_{k-1}}) | \mathcal{F}_t] \tag{3}$$

对 $s < t$ 两边取 $\mathcal{F}_s$ 条件期望，利用 iterated conditioning：

$$\mathbb{E}[P_t^i | \mathcal{F}_s] = \mathbb{E}[M_s | \mathcal{F}_s] + \mathbb{E}[(M_t - M_s) | \mathcal{F}_s] + \sum_{k=1}^{i} \mathbb{E}[(M_{\tau_k} - M_{\tau_{k-1}}) | \mathcal{F}_s] = P_s^i \quad \text{Q.E.D.} \tag{6}$$

### 递推结构

定义修正项：

$$g_t^k = \mathbb{E}[(M_{\tau_k} - M_{\tau_{k-1}}) | \mathcal{F}_t] \tag{7}$$

利用 iterated conditioning 可得递推关系：

$$g_t^{k+1} = \mathbb{E}[g_{\tau_1}^k | \mathcal{F}_t] \tag{8}$$

因此 martingale 可表示为简洁的递推形式：

$$\boxed{\begin{aligned}
P_t^i &= M_t + \sum_{k=1}^{i} g_t^k \\
g_t^1 &= \mathbb{E}[(M_{\tau_1} - M_t) | \mathcal{F}_t] \\
g_t^{i+1} &= \mathbb{E}[g_{\tau_1}^i | \mathcal{F}_t]
\end{aligned}} \tag{9}$$

### 关键洞察

| 情况 | 修正项 | 含义 |
|------|--------|------|
| $\mathcal{F}_t$ 与未来价格变化无关 | $g_t^k = 0,\ \forall k$ | Micro-Price = Mid Price |
| $\mathcal{F}_t$ 包含预测信息 | $g_t^k \neq 0$ | Micro-Price 修正 Mid Price |

> **核心解释**：中间价之所以不是好的微观价格，是因为它没有利用与未来收益相关的信息，等于将微观结构建模在 naive 的风险中性测度上（50% up/down）。当你拥有与未来回报相关的变量（高频因子）时，Micro-Price 保证修正后的价格仍是 $\mathcal{F}_t$ 下的 martingale。

---

## A Simple Example：订单不平衡

### 因子定义

$$I_t = I(Q_t^a, Q_t^b) = \frac{Q_t^b}{Q_t^b + Q_t^a} \in (0, 1) \tag{10}$$

- $I_t \to 0$：价格下行压力增大
- $I_t \to 1$：价格上行压力增大

### Weighted Mid Price 的 Naive 修正

$$W_t = I_t P_t^a + (1 - I_t) P_t^b = M_t + I_t - \frac{1}{2} \tag{11}$$

### Theorem 2：WMP 成为 Martingale 的条件

$W_t = P_t^{micro}$ 当且仅当以下**极强假设**同时成立：

1. 最优买卖 spread 固定为 **1 tick**
2. 订单不平衡 $I_t$ 在 $[0, 1]$ 区间为**布朗运动** (a.s.)
3. $I_{\tau_1^-} = 1$ 时，$M_{\tau_1} - M_{\tau_1^-} = +1$，且 $I_{\tau_1}$ 以 0.5 概率取 $\epsilon$ 或 $1 - \epsilon$
4. $I_{\tau_1^-} = 0$ 时，$M_{\tau_1} - M_{\tau_1^-} = -1$，且 $I_{\tau_1}$ 以 0.5 概率取 $1 - \epsilon$ 或 $\epsilon$

**证明**：代入 Eq.(8) 得一阶修正：

$$g^1(I_t) = \mathbb{E}[(M_{\tau_1} - M_t) | I_t] = I_t - \frac{1}{2} \quad \text{(Brownian hitting time)} \tag{12}$$

二阶修正：

$$g^2(I_t) = \mathbb{E}[g^1(I_{\tau_1}) | I_t] = \frac{1}{2}\epsilon - \frac{1}{2}(1 - \epsilon) - \frac{1}{2} \tag{13}$$

令 $\epsilon \to 0$，二阶及更高阶修正为 0，$P_t^{micro} = W_t$。

### 结论

> 这些假设在现实中**基本不成立**，因此 Weighted Mid Price 是一个 **bad correction**。这个反面例子恰恰彰显了 Micro-Price 框架的优越性——它不依赖这些不合理的假设，通过 Finite State Markov Model，可以用任何 private alpha 构造真正的 Micro-Price。

---

## 符号速查表

| 符号 | 含义 |
|------|------|
| $M_t$ | $t$ 时刻中间价 |
| $P_t^{micro}$ | Micro-Price |
| $\mathcal{F}_t$ | $t$ 时刻 $\sigma$-流（已知信息） |
| $\tau_i$ | 第 $i$ 次中间价变化的时刻 |
| $g_t^k$ | 第 $k$ 阶修正项 |
| $I_t$ | 订单不平衡因子 |
| $Q_t^a, Q_t^b$ | Ask 和 Bid 侧挂单量 |
| $W_t$ | Weighted Mid Price |

## 相关概念

- [[Donk-Mid-Price模型]]
- [[深层订单簿建模（下）]]
- [[订单簿动力学]]
- [[市场微观结构]]
- [[Microprice定价]]
- [[订单流失衡]]

---

**最后更新**：2026-03-02
**阅读状态**：精读
**推荐指数**：⭐⭐⭐⭐⭐
**归档人**：AI Agent
