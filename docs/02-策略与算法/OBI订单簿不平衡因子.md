# OBI 订单簿不平衡因子

> **文档类型**：策略与算法
> **难度等级**：#难度/中级
> **主题分类**：#主题/理论 #主题/实践
> **状态**：#状态/待完善
> **来源**：实盘经验总结（小红书笔记系列）

---

## 定义

**订单簿不平衡**（Order Book Imbalance, OBI）是经典的高频做市因子。核心原理是：在市场随机性足够的情况下，价格倾向于往**阻力最小**的方向移动。

## 数学表达

### 基础 OBI

$$
OBI = \frac{V_{bid} - V_{ask}}{V_{bid} + V_{ask}}
$$

- $V_{bid}$：买盘（Bid 侧）总挂单量
- $V_{ask}$：卖盘（Ask 侧）总挂单量
- $OBI \in [-1, 1]$
  - $OBI > 0$：买盘压力大，价格倾向上涨
  - $OBI < 0$：卖盘压力大，价格倾向下跌

### 调整后的公允价格

$$
P_{fair} = P_{mid} + c_1 \cdot \overline{OBI}
$$

其中：
- $P_{mid} = \frac{P_{best\_bid} + P_{best\_ask}}{2}$
- $c_1$：Alpha 系数，控制 OBI 影响的放大比例
- $\overline{OBI}$：平滑后的 OBI（滚动窗口均值）

## 实现流程

### 步骤一：数据收集

```
1. 抓取 OrderBook Snapshot
2. 定义 Bucket 大小（如 100 个 Snapshot 为一组）
3. 持续更新滚动窗口
```

### 步骤二：计算 OBI

```python
def compute_obi(orderbook, levels=5):
    """
    计算多档位 OBI

    Args:
        orderbook: 订单簿数据
        levels: 使用的档位数
    """
    bid_volume = sum(orderbook.bids[:levels].quantities)
    ask_volume = sum(orderbook.asks[:levels].quantities)
    return (bid_volume - ask_volume) / (bid_volume + ask_volume)
```

### 步骤三：平滑处理

- 对 Bucket 内的 OBI 做滚动平均
- 避免单个 Snapshot 噪音影响定价

### 步骤四：应用到报价

$$
P_{bid} = P_{fair} - \frac{spread}{2}, \quad P_{ask} = P_{fair} + \frac{spread}{2}
$$

## 参数调优

### Alpha 系数 $c_1$

| $c_1$ 范围 | 效果 | 风险 |
|------------|------|------|
| 太小 | OBI 信号弱，接近纯中性做市 | 逆向选择 |
| 适中 | 有效偏移报价 | 平衡 |
| 太大 | 报价跨盘口 | 需 GTX 保护防止吃单 |

### Bucket 大小

- 太小：噪音大，信号不稳定
- 太大：信号滞后，反应慢
- 推荐：100 个 Snapshot 作为起点

## 注意事项

### 盘口保护

由于只有 Maker 才是 0 费率（或负费率），必须确保限价单不跨盘口：

1. **GTX (Post-Only)**：`time_in_force = GTX`，跨盘口订单被交易所退还
2. **价格钳制**：
   - `bid_price = min(bid_price, best_bid)`
   - `ask_price = max(ask_price, best_ask)`

### 局限性

- 在所有人都用 OBI 作为 Alpha 时，信号会逐渐失效（Alpha Decay）
- 排队顺序上可能打不过大做市商
- 需要结合其他因子（如 [[高频做市定价模型#思路三：Alpha 反转|Alpha 反转]]）使用

## 实测效果

- 回测胜率表现不错（BTCFDUSD 标的）
- 注意：BTCFDUSD 的 Taker 量有特殊性，扩展到 USDT 币对可能无效

## 相关概念

- [[高频做市定价模型]]
- [[FairPrice定价模型]]
- [[逆向选择与成交过滤]]
- [[做市商Rebate与费率]]

## 参考资料

1. Cont, R., Kukanov, A. & Stoikov, S. "The Price Impact of Order Book Events". 2013.
2. Cartea, Á., Jaimungal, S. & Penalva, J. *Algorithmic and High-Frequency Trading*. Cambridge, 2015.

---

**最后更新**：2026-04-09
**来源**：小红书高频做市血泪史系列
