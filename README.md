# 🚀 Move On Sui

这是一个基于 **Sui Network** 开发的全栈去中心化应用 (DApp)。它实现了在 Sui Testnet 上部署 Move 智能合约，并通过 React 前端进行链上数据交互（创建与修改对象）。

## 🛠 技术栈1

-   **Smart Contract**: Move 语言 (Sui Move 2024)
-   **Frontend**: React + Vite + Radix UI
-   **SDK**: `@mysten/dapp-kit`, `@mysten/sui`
-   **Tools**: Sui CLI (v1.68.0+), pnpm

## 💡 功能演示
1. Connect Wallet: 使用 Sui Wallet (Testnet) 连接应用。

2. Create Greeting: 调用合约 new 函数，在链上创建一个包含 "Hello world!" 的共享对象。

3. Update Text: 输入自定义文字并签名交易，通过 update_text 函数实时修改链上对象状态。

## 📦 项目结构

```text
.
├── move/hello-world    # Sui Move 智能合约
│   ├── sources/        # 合约源代码 (.move)
│   ├── Move.toml       # 合约依赖配置
│   └── Published.toml  # 记录已发布的 Package ID
└── ui/                 # React 前端应用
    ├── src/            # 前端业务逻辑
    ├── src/constants.ts # 合约地址配置文件
    └── package.json    # 前端依赖配置 
```

## 🚀 快速开始

1. 环境准备
确保你已安装 Sui CLI 并配置好 Testnet 环境：
```
sui --version
sui client active-env # 应返回 testnet
sui client balance    # 确保有足够的 Testnet SUI
```

2. 合约部署
进入合约目录并发布到测试网：
```
cd move/hello-world
sui move build
sui client publish --gas-budget 100000000
```

发布成功后，记录输出的 Package ID。

3. 前端配置
进入 UI 目录，配置合约地址并启动：
```
cd ../../ui
pnpm install
```

4. 运行应用

```pnpm dev```

访问 http://localhost:5173 开始交互！
