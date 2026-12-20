# MilestonePay

MilestonePay 是一个里程碑托管支付项目（Milestone Escrow Payment），面向 Solana 生态的任务与服务交付场景：付款方将资金锁定在托管账户中，按预先约定的里程碑分阶段释放给交付方，降低单方违约风险。

## 项目组成

- **Anchor 托管程序**：使用 Anchor 框架编写的 Solana 托管（escrow）程序，负责里程碑的创建、资金锁定、验收确认、按里程碑释放以及争议/超时退款等核心状态机逻辑。
- **前端**：Web 前端提供里程碑创建、资金托管、交付提交、验收与释放的可视化流程，并连接 Solana 钱包完成签名。
- **测试网计划**：先在 Solana 测试网（devnet/testnet）部署 Anchor 程序并完成端到端测试，验证托管、释放与退款路径后，再评估主网部署与审计安排。

## 与 Solana Grant 申请的一致性

本仓库为 MilestonePay 的 Solana Grant 申请配套公开仓库，项目范围、里程碑与技术路线与 Grant 申请内容保持一致：Anchor 托管程序 + 前端 + 测试网计划。

## 状态

项目处于早期开发阶段，后续代码、测试网部署信息与里程碑进度将在本仓库持续更新。
