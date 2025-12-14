<div align="center">

# 🚀 Tormentor DEX - Decentralized Exchange on IOTA

![IOTA](https://img.shields.io/badge/IOTA-1F2A3D?style=for-the-badge&logo=iota&logoColor=white)
![Smart Contracts](https://img.shields.io/badge/Smart_Contracts-FF6B35?style=for-the-badge&logo=ethereum&logoColor=white)
![Web3](https://img.shields.io/badge/Web3-4FC08D?style=for-the-badge&logo=web3dotjs&logoColor=white)

**A cutting-edge decentralized exchange built on the IOTA ecosystem**

</div>

---

## 📋 Table of Contents
- [About](#about)
- [Architecture](#architecture)
- [Features](#features)
- [Technologies Used](#technologies-used)
- [Setup Instructions](#setup-instructions)
- [Developer](#developer)
- [Contributing](#contributing)
- [License](#license)

---

## 💡 About

Tormentor DEX represents a next-generation decentralized exchange platform built specifically for the IOTA blockchain ecosystem. This project bridges traditional finance and decentralized finance by offering seamless token swapping, liquidity provision, and trading capabilities with unmatched efficiency and low transaction costs.

Built with modern web technologies and robust smart contracts, Tormentor DEX delivers a secure, transparent, and user-friendly trading experience.

---

## 🔧 Architecture

This project follows a modular architecture with two main repositories:

### [tormentor-dex.smartcontract](./tormentor-dex.smartcontract/)
Contains the Move-based smart contracts that power the core DEX functionality. This repository handles:
- Token swapping mechanisms
- Liquidity pool management
- Automated market maker (AMM) algorithms
- Security protocols and access controls
- Fee distribution systems

### [tormentor-dex.frontend](./tormentor-dex.frontend/)
The web-based user interface built with Next.js, featuring:
- Intuitive dashboard for trading activities
- Real-time market data visualization
- Wallet integration for IOTA ecosystem
- Responsive design for all device sizes
- Analytics and portfolio tracking

---

## ✨ Features

### Smart Contract Features
- 🔐 **Secure Swaps**: Trustless token exchanges with minimal slippage
- 💧 **IOTA Optimized**: Designed specifically for IOTA's feeless microtransactions
- 📊 **Dynamic Fees**: Adaptive fee structures based on market conditions
- 🔒 **Multi-signature Support**: Enhanced security for sensitive operations

### Frontend Features
- 🎨 **Modern UI**: Sleek, intuitive interface with smooth animations
- 📈 **Real-time Data**: Live price feeds and trading analytics
- 👛 **Wallet Integration**: Seamless connection with IOTA wallets
- 📱 **Responsive Design**: Perfect experience on mobile and desktop
- 🌐 **Multi-language**: Support for international users

---

## 🛠 Technologies Used

### Backend (Smart Contracts)
- **Move Language**: Secure smart contract programming language
- **IOTA Network**: Tangle-based distributed ledger technology
- **Rust**: Core infrastructure components

### Frontend
- **Next.js 14**: React-based framework with server-side rendering
- **TypeScript**: Type-safe development
- **Tailwind CSS**: Utility-first styling framework
- **Web3.js/Ethers.js**: Blockchain interaction libraries
- **React Query**: State management for blockchain data
- **Chart.js**: Interactive data visualization

### Development Tools
- **Git**: Version control system
- **ESLint**: Code linting and formatting
- **Jest**: Testing framework

---

## 🚀 Setup Instructions

### Prerequisites
- Node.js (v18 or higher)
- IOTA wallet (Firefly or compatible)
- Rust and Move tools (for smart contracts)

### Frontend Setup
```bash
# Navigate to the frontend directory
cd tormentor-dex.frontend

# Install dependencies
npm install

# Copy environment variables
cp .env.example .env.local

# Start development server
npm run dev
```

### Smart Contract Setup
```bash
# Navigate to the smart contract directory
cd tormentor-dex.smartcontract

# Build the Move contracts
move build

# Run tests
move test

# Deploy to IOTA network (requires IOTA node connection)
move publish
```

### Environment Variables
Create a `.env.local` file in the frontend directory with:

```env
NEXT_PUBLIC_IOTA_NODE_URL=https://api.lb-iot01.stardust-mainnet.iota.cafe
NEXT_PUBLIC_CONTRACT_ADDRESS=your_contract_address_here
NEXT_PUBLIC_WALLET_CONNECT_PROJECT_ID=your_project_id
```

---

## 👨‍💻 Developer

<div align="center">

### Nur Wahid Azhar

**Blockchain Developer & Smart Contract Engineer**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/nur-wahid-azhar-675163a6/)
[![Portfolio](https://img.shields.io/badge/Portfolio-FF5722?style=for-the-badge&logo=google-chrome&logoColor=white)](https://porto-ku.excitech.id/user?id=nur.wahid.azhar)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/nur-wahid-azhar)

**Passionate about building the future of decentralized finance on emerging blockchain platforms.**

</div>

---

## 🤝 Contributing

Contributions are what make the open-source community such an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Development Guidelines
- Follow the existing code style and patterns
- Write comprehensive tests for new features
- Document any changes to the API
- Ensure all tests pass before submitting

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.

---

<div align="center">

### 🎯 Built with ❤️ for the IOTA Community

**Tormentor DEX** - Empowering decentralized finance on IOTA

[![Made with Move](https://img.shields.io/badge/Made_With-Move-1F2A3D?style=for-the-badge&logo=data:image/svg+xml;base64,iVBORw0KGgoAAAANSUhEUgAAAA4AAAAOCAYAAAAfSC3RAAAABHNCSVQICAgIfAhkiAAAAAlwSFlzAAAN1wAADdcBQiibeAAAABl0RVh0U29mdHdhcmUAd3d3Lmlua3NjYXBlLm9yZ5vuPBoAAAAxSURBVBiVY2AYBcQgwMDAwMDEyMjIwMTIyMjAyMjIwMTIyMjIwMTIyMjIwMTIyMjIwAAADMAkEQvgJp4AAAAASUVORK5CYII=)](https://move-language.github.io/move/)

</div>