# Agent 交易会议 - 杭州站总结

> 日期：2026-05-30 14:00-16:30
> 地点：杭州拱墅区运河七区二楼
> 主办方：123X / HyperTrend
> 参与者：十八、Peter、张成等

---

## 一、知识体系梳理

### 1. AI Agent 交易框架（HyperTrend 分享）

**核心观点：AI 不是替你下单，而是替你扫描战场、管理交易工作流。**

交易员面临的真实问题不是"没有信号"，而是"信号太多"。AI Agent 的定位不是预测涨跌，而是建立系统化的交易决策流程。

**Agent 交易工作流（OAPR 模型）：**

| 阶段 | 英文 | 核心动作 |
|------|------|---------|
| 观察 | Observe | 监测市场结构、宏观事件、美股走势、BTC/ETH、DXY/利率/Funding/OI、链上数据、Twitter/Telegram 情绪 |
| 分析 | Analyze | 分析信号强度，验证交易想法：成交量确认？OI 是否增长？Funding 是否过热？CVD 是否支持？BTC 是否支持方向？ |
| 计划 | Plan | 制定交易计划，检查止损位置是否合理、盈亏比是否合理 |
| 执行 | Execute | 检查执行条件后下单 |
| 复盘 | Review | 事后回顾总结 |

**低级 Agent vs 高级 Agent：**
- 低级：问"BTC 会涨吗？""现在能买吗？""给我一个合约信号"
- 高级：观察市场结构 → 分析信号强度 → 制定交易计划 → 检查执行条件 → 事后回顾

**AI 可以输出的维度：**
- 当前是 Risk-on 还是 Risk-off？
- BTC 是否还在涨势/跌势趋势？
- DXY / 利率 / Funding / OI 有无异常？
- 链上筹码分布异常？
- 今天适不适合交易？
- 当前最适合什么类型的策略？

---

### 2. Perp DEX 生态与套利机会（Variety Labs 分享）

**核心观点：Perps on Everything — 万物皆可永续合约。**

#### 2.1 CEX & DEX 交易策略

| 维度 | 内容 |
|------|------|
| 交易品种 | XAUT/PAXG（黄金代币）、USD/GBP/JPY、ETH/BNB/SOL、AUD/NZD、BTC/ETH、OP 等 |
| 核心策略 | 资费率(Funding Rate)套利、网格交易(Grid Trading)、马丁格尔(Martingale) |
| 关键套利方向 | Web2 与 Web3 之间的价差套利（如外汇黄金 vs 链上黄金代币） |

#### 2.2 Variational 平台 — RWA 永续合约

**Variational Summer 计划：90 天内上线 100+ 流动性 RWA 市场**

三阶段路线图：
1. **Existing Perps Liquidity** — 现有加密永续合约流动性
2. **TradFi On-Chain** — 传统金融资产上链（Phase 2）
3. **Universal Coverage** — 全面覆盖

Phase 2 即将上线的市场：
- 个股：Coinbase、Intel、Nvidia、Rivian
- 指数：Netherlands 25、China A50
- 大宗商品：Soybeans（大豆）、Natural Gas（天然气）

核心逻辑：将传统金融资产（股票、指数、商品）搬上链做 24/7 永续合约交易，在 off-hours（非交易时段）接入外部做市商，把 23/5 的 CFD 变成 24/7 市场。

#### 2.3 Perp DEX Tier List（来自 perpdexterlist.com）

| Tier | 平台 |
|------|------|
| S | Vertices |
| A | Ostium、Paradex、PerpetualsXYZ、Kye、RISEX、TradeXYZ、Tread、Variational |
| B | Lighter、Jupiter、HYENA、Hibachi、GrvI、Extended、Ethereal |
| C | Edgex、dYdX、Dreamcraft、Based、Avantis、Aster、Apex、OIExchange、Hyperliquid |

#### 2.4 相关项目/工具

| 项目 | 定位 |
|------|------|
| **TREADFI** | 面向中国的"链上彭博终端"，聚合多交易所的 OEMS（订单执行管理系统），支持 MM/Arb/Algo/Farm 策略 |
| **HIBACHI** | 链上外汇交易平台（Beta），支持 EURUSD 25X 杠杆，展示 Funding Rate/Spread |
| **Variational** | RWA 永续合约协议，把传统资产搬上链交易 |
| **ARC** | 正在加大稳定币合作 |
| **Hyperliquid** | 主流 Perp DEX，实盘展示中使用 |

#### 2.5 相关性分析工具

Variety Labs 展示了加密货币相关性矩阵（Correlation Matrix），涵盖 BTC、ETH、USDT、XRP、SOL、BNB、DOGE 等主流币种，用于构建对冲和配对交易策略。

---

### 3. 黄金量化交易（第三位分享者 — 德普外汇平台方向）

**核心观点：撸毛工作室转型方案 — 用闲置算力和基础设施做外汇黄金量化。**

#### 3.1 为什么选外汇黄金（XAU/USD）而非币圈黄金（PAXG）？

| 关键维度 | 外汇黄金 (XAU/USD) | 币圈黄金代币 (PAXG) |
|----------|-------------------|-------------------|
| 市场流动性 | 全球日均超万亿美元，深度流动性池，大额订单无障碍成交 | 依赖单一交易所，市场深度有限，大额进出极易造成价格剧烈波动 |
| 资金监管 | FCA、ASIC 等顶级金融机构严格监管，客户资金隔离存放 | 无统一全球监管框架，资产安全高度依赖交易所信誉与技术，平台风险不可忽视 |
| 量化策略适配 | 原生支持 MT4/MT5 EA 及多种 API，毫秒级执行 | 接口标准不统一，交易延迟高，缺乏专业回测工具 |
| 综合运营体验 | 24 小时连续交易，成本透明，点差稳定 | 交易时段受限于交易所，且常伴随网络拥堵 |

#### 3.2 平台选择：德普外汇

- 多重监管：FCA（英国）、ASIC（澳大利亚）、CYSEC（塞浦路斯）
- MT4/MT5 专业交易终端，完美适配 EA 智能交易
- ECN 级交易成本，黄金点差低至 0.0 点起
- 毫秒级订单执行，系统延迟低至 40 毫秒
- USDT 入金通道，实现加密资产与外汇保证金交易的资金互通

#### 3.3 转型四步走

1. **基础设施转型** — 获取 USDT，准备资金通道
2. **渠道与接口打通** — 接入交易平台 API
3. **启用自动策略** — 部署 EA 量化策略
4. **风控与效果评估** — 持续监控与优化

#### 3.4 AI 量化策略收益预期

| 风格 | 月收益目标 | 说明 |
|------|----------|------|
| 保守 | <10% | 普通大众，自动跟单 |
| 进阶 | 20%-30% | 进阶自营交易者 |
| 激进 | 更高 | 高风险高回报 |

实盘展示：MT4 黄金 (XAUUSD) 图表显示上涨趋势中的量化交易执行，多账户资金曲线年化约 115.67%。

---

### 4. 主办方 HyperTrend

- 定位：链上数据分析 → 信用定级（On-Chain Credit）
- 产品：HTU 积分/通证体系（DTV 奖励机制）
- 未来方向：跟单、理财、信用借贷
- 数据分析能力：链上数据分析、回测验证、持仓分析、期货合约对比、风控管理

### 5. 其他信息

- **CDAA**（Chartered Digital Asset Analysts）：数字资产分析师认证体系，由 HKCDAA 推动
- **预测市场**：Yes or No 类型，策略是观测聪明钱、跟着聪明钱，可关注博主 Rika
- **天然气期货**（Gas Quant）：可关注的品种方向

---

## 二、需关注的机会

### 高优先级

| 机会 | 类型 | 关注理由 | 时间窗口 |
|------|------|---------|---------|
| **黄金量化交易（XAU/USD）** | 量化策略 | 流动性充足、监管成熟、MT4/MT5 EA 生态完善，年化可观；已加分享人微信 | 6 月当面交流后启动 |
| **Perp DEX 套利** | DeFi 套利 | Funding Rate 套利 + 新平台积分/空投预期，Variational Summer 即将启动 | 近期关注，90 天内上线 100+ RWA 市场 |
| **Web2/Web3 黄金价差套利** | 跨市场套利 | XAU/USD vs XAUT/PAXG 价差，24h vs 受限交易时段带来的定价差异 | 持续存在 |

### 中优先级

| 机会 | 类型 | 关注理由 |
|------|------|---------|
| Variational Phase 2 RWA Perps | 新市场 | 股票/指数/商品永续合约上链，China A50、Natural Gas 等新品种 |
| TREADFI 交易终端 | 工具 | 聚合多交易所的 OEMS，支持专业策略执行 |
| 新 Perp DEX 平台早期参与 | 空投 | Tier List 中 S/A 级平台（Vertices、Ostium、Paradex 等）的早期使用积分 |
| HyperTrend 信用体系 | 平台 | 链上信用评级 → 跟单/理财/借贷，早期参与有积分激励 |

---

## 三、待实践的可行路径

### 路径 A：黄金量化交易（重点）

```
当前 ──→ 6月面谈 ──→ 开户试水 ──→ 部署策略 ──→ 稳定运行
```

1. **6 月：当面深度交流**
   - 了解德普平台的具体开户流程、USDT 入金细节
   - 确认 EA 策略的具体参数、回撤控制逻辑
   - 了解多账户管理方案
   - 核实年化 115% 数据的真实性和时间跨度

2. **验证阶段**
   - 小资金开户测试（建议 $500-1000）
   - 先用保守策略（目标月收益 <10%）验证系统稳定性
   - 观察至少 1-2 个月的实盘数据
   - 重点关注：最大回撤、盈亏比、胜率

3. **关键问题清单（面谈时确认）**
   - [ ] EA 策略的底层逻辑是什么？趋势跟踪/均值回归/套利？
   - [ ] 极端行情（如黄金闪崩）的风控机制？
   - [ ] 资金安全：隔离账户？保险？
   - [ ] USDT 入金的合规路径？
   - [ ] 跟单 vs 自己部署 EA 的区别和成本？
   - [ ] 历史回测数据能否提供？

### 路径 B：Perp DEX 套利（重点）

```
调研 ──→ 选平台 ──→ 小资金试跑 ──→ 策略优化 ──→ 扩大规模
```

1. **即刻：平台调研**
   - 访问 perpdexterlist.com 深入了解各平台
   - 重点关注 S/A tier：Vertices、Ostium、Paradex、Variational
   - 研究 Variational Summer 计划的具体参与方式

2. **Funding Rate 套利入门**
   - 策略逻辑：在 Funding Rate 为正时做空收利息，在为负时做多收利息
   - 同时在 CEX 开反向头寸对冲，赚取 Funding Rate 差
   - 关注 XAUT/PAXG 等黄金代币的 Funding Rate

3. **新平台积分+空投策略**
   - 在早期阶段使用新 Perp DEX 平台（尤其是还未发币的）
   - 积累交易量获取积分，等待未来空投
   - 结合 Funding Rate 套利，做到"套利+空投"双收

4. **工具准备**
   - 注册 TREADFI 账号，用作多平台聚合交易终端
   - 关注 HIBACHI 的外汇交易功能上线进度

### 路径 C：关注与学习

- 关注博主 **Rika**，学习预测市场 + 聪明钱跟踪策略
- 关注 **HyperTrend** 的链上信用评级产品发展
- 关注 **天然气期货**（Gas Quant）方向

---

## 四、行动清单

- [ ] **6 月**：约分享人当面交流黄金量化交易细节
- [ ] **本周**：访问 perpdexterlist.com，筛选 2-3 个目标 Perp DEX 平台
- [ ] **本周**：研究 Variational 平台和 Variational Summer 参与方式
- [ ] **本周**：关注 Rika 博主（Twitter/Telegram）
- [ ] **近期**：注册 TREADFI 交易终端体验
- [ ] **近期**：了解 HIBACHI 外汇交易平台进度
- [ ] **持续**：监控 XAU/USD 与 XAUT/PAXG 之间的价差变化
