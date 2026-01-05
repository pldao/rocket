# Sovereign SDK 与 Hyperliquid 性能调研报告

## 摘要

本报告基于 2026 年 1 月的最新数据，对 Sovereign Labs 的 Sovereign SDK 以及 Hyperliquid 项目进行了全面调研。重点涵盖项目概述、性能指标（TPS/UOPS）、技术架构、比较分析以及开源替代方案。Sovereign SDK 是一个开源工具包，用于构建高性能 sovereign rollups，支持实时交易和自定义模块；Hyperliquid 是一个专为永续合约优化的 Layer 1 区块链，以极高 TPS 和低延迟著称。报告旨在为区块链开发者提供清晰参考，帮助评估在构建链上订单簿（如 DEX）项目时的技术选择。

报告数据来源于官方文档、GitHub 仓库、X 平台讨论以及第三方分析报告（如 TheBlockBeats、Mint Ventures 等）。所有性能指标均为当前主网或测试网数据，实际表现可能因配置而异。

## 1. Sovereign SDK 项目概述

### 1.1 项目简介
Sovereign SDK 是 Sovereign Labs 开发的开源工具包，用于构建可定制、高性能的区块链，特别是 sovereign rollups。它强调主权性：开发者完全控制应用逻辑，避免共享排序器或中心化依赖。项目活跃开发中，GitHub 仓库有约 450 stars 和 155 forks，最近提交日期为 2026 年 1 月 3 日。官网：sovereign.xyz；文档：docs.sovereign.xyz。

### 1.2 主要特性
- **实时性能**：软确认中位数约 1.2 ms，p99 < 10 ms。
- **Gasless 交易**：通过 Paymaster 模块实现，赞助方支付用户费用。
- **内置桥接**：集成 Hyperlane，支持跨链通信。
- **钱包兼容**：支持 Phantom、Privy、Metamask 等。
- **高度可定制**：调整交易延迟、添加自定义钩子、定义独特地址类型。
- **可观测性**：内置 InfluxDB 和 Grafana。
- **模块化设计**：预置模块如 Bank（代币管理）、Paymaster、Hyperlane 等。

### 1.3 架构概述
- **编程语言**：主要 Rust（95.6%），辅以 TypeScript。
- **模块系统**：sov-modules-api 等接口，支持业务逻辑复用。
- **全节点实现**：包括数据库（JMT/NOMT Merkle 树）、API、软确认排序器。
- **适配器**：zkVM（Risc0/SP1）、DA 层（Celestia/Bitcoin）。
  整体设计支持实时软确认和高吞吐，适合游戏、DeFi 等应用。

### 1.4 性能指标
- **吞吐量**：> 30,000 UOPS（用户操作每秒）。
- **延迟**：软确认中位数 1.2 ms，p99 < 10 ms。
- **早期数据**：超过 4,500 TPS（已更新为更高 UOPS）。

### 1.5 上手指南
1. 克隆仓库：https://github.com/Sovereign-Labs/sovereign-sdk。
2. 使用 Rollup Starter 模板：https://github.com/Sovereign-Labs/rollup-starter。
3. 参考文档“Running Starter”部分，使用 Cargo 构建示例。

## 2. Hyperliquid 项目概述

### 2.1 项目简介
Hyperliquid 是一个专注于永续合约（perpetual futures）的去中心化交易所（DEX），运行在自定义 Layer 1 区块链上。核心是完全链上订单簿模型，提供 CEX-like 体验（如限价单、市场单）。使用 HyperEVM 执行环境，订单簿存储在链状态机中，支持杠杆交易、风险管理和清算。官网：hyperliquid.xyz。

### 2.2 主要特性
- **高频交易支持**：链上匹配引擎，避免 off-chain 依赖。
- **零 gas 机制**：部分交易免费用，提升用户体验。
- **跨链桥接**：支持无缝资产转移。
- **风险引擎**：自动化清算和保险基金。

### 2.3 架构概述
- **共识机制**：HyperBFT（基于 HotStuff/LibraBFT 的变体）。
- **执行引擎**：HyperCore，专为订单簿优化。
- **其他**：集成 DA 层（如 Celestia），MEV 保护和批处理拍卖。

### 2.4 性能指标
- **吞吐量**：≈ 200,000 orders/sec（订单每秒，主网实际支持）。
- **区块时间**：0.07 秒，支持亚秒级最终性。
- **延迟**：中位数 0.2 秒，p99 0.9 秒。
- **理论上限**：部分报告称可达 2M TPS，但主网稳定在 200k 左右。

## 3. Sovereign SDK 与 Hyperliquid 的性能比较

Hyperliquid 在整体吞吐量和最终确认上更胜一筹，适合极端高频场景；Sovereign SDK 在软确认延迟上更优，强调灵活性。

| 指标                  | Hyperliquid                          | Sovereign SDK                        |
|-----------------------|--------------------------------------|--------------------------------------|
| **吞吐量**           | ≈ 200,000 orders/sec                | > 30,000 UOPS                       |
| **确认延迟**         | 中位数 0.2 秒，p99 0.9 秒           | 软确认中位数 1.2 ms，p99 < 10 ms    |
| **区块时间/最终性**   | 亚秒级                              | 依赖 DA 层                          |
| **优化场景**         | 高频订单匹配、永续合约              | 通用 rollup 构建                    |

**原因分析**：Hyperliquid 的专用设计（HyperBFT + HyperCore）更极端；Sovereign SDK 作为工具包，更注重自定义而非峰值性能。

## 4. Hyperliquid 的高 TPS 技术实现

Hyperliquid 的性能源于 Diem/Libra 遗产的自定义优化。

### 4.1 共识机制：HyperBFT
- 基于 HotStuff/LibraBFT，支持线性通信和快速区块确认（0.07 秒）。
- 减少节点消息交换，实现子秒级最终性。

### 4.2 执行引擎：HyperCore
- 专为链上订单簿优化，支持并行处理和零 gas 订单。
- 集成 HyperEVM，提供 EVM 兼容但低开销执行。

### 4.3 其他优化
- 双层架构：共识与执行分离。
- DA 集成：如 Celestia，减轻主链负担。
- MEV 保护：批处理拍卖减少提取价值。
- 硬件扩展：支持理论百万级 TPS。

**来源共识**：官方文档、Mint Ventures 和 X 讨论确认这些技术实现 200k TPS。

## 5. Solana 与 Hyperliquid 的 TPS 比较

Solana TPS ≈ 1,500-3,000（峰值），远低于 Hyperliquid 的 200k。尽管两者均继承 Diem/Libra 技术，但差异显著。

### 5.1 关键原因
- **专用 vs 通用**：Hyperliquid 专注 DEX，Solana 支持多应用导致状态膨胀。
- **共识差异**：HyperBFT 更高效；Solana 的 Tower BFT + PoH 引入计算开销。
- **主网挑战**：Solana 易拥堵（历史停机）；Hyperliquid 节点优化更好。
- **执行层**：HyperCore 针对订单簿；Solana 的 Sealevel VM 更泛化。

**来源共识**：Messari、Blockhead 和 X 讨论强调 Hyperliquid 的极端定制优于 Solana 的通用模型。

## 6. 开源替代方案

无完全匹敌 Hyperliquid 的开源项目，但以下接近或潜力更高。

| 项目          | 开源情况   | 性能指标                     | 适合场景                  | 与 Hyperliquid 比较       |
|---------------|------------|------------------------------|---------------------------|---------------------------|
| **Drift Protocol** (Solana) | 完全开源 | ~2,000-3,000 TPS            | 订单簿 + AMM perp DEX    | 接近 CEX 体验，但 TPS 低 |
| **Sei Network** | 完全开源 | 目标 200k+ TPS (Giga 升级)  | 高频订单簿 perp          | 最有潜力匹配/超过        |
| **Solana**     | 完全开源 | ~1,500-3,000 TPS            | 多 perp DEX              | 生态成熟，但非极端优化   |
| **Aptos**      | 完全开源 | ~16,000-20,000 TPS          | 通用，但 perp 弱         | TPS 高，生态不足         |
| **dYdX v4**    | 完全开源 | ~1,000-2,000 TPS            | 全链上订单簿 perp        | 去中心化强，性能较低     |

**推荐**：Drift 为当前最佳；Sei 的 Giga 升级（2026 Q1）最具潜力。

## 7. 构建类似项目的可行性与步骤

构建链上订单簿（如 Hyperliquid 风格）项目可行，使用 Sovereign SDK 适合自定义 rollup。

### 7.1 可行性
- 优势：开源框架支持高 TPS。
- 挑战：gas 成本、安全审计（5-20 万美元）。
- 时间/成本：MVP 3-6 个月，预算数万美元。

### 7.2 实施步骤
1. **规划**：分析功能，定义范围（1-2 周）。
2. **技术栈**：选择 Sovereign SDK 或 EVM 链（1 周）。
3. **核心开发**：订单簿合约、风险引擎（4-8 周）。
4. **前端**：React + Web3.js（2-4 周）。
5. **集成优化**：性能调优、桥接（2 周）。
6. **测试审计**：单元测试、第三方审计（4-6 周）。
7. **部署**：测试网到主网（1-2 周）。

**建议**：从小 MVP 开始，参考 dYdX v4 开源代码。

## 附录
- **数据来源**：官方文档、GitHub、X 平台、TheBlockBeats、Mint Ventures 等。
- **更新日期**：2026 年 1 月 5 日。
- **联系**：如需进一步细节，请提供具体查询。