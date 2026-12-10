# Blockchain Supply Chain Management System (PFE)

A decentralized Supply Chain Management (SCM) platform built as a final-year graduation project (PFE) using **Next.js** and **Solidity**. It addresses traditional supply chain vulnerabilities—such as lack of end-to-end traceability, supplier fraud (price speculation and breached delivery commitments), and product counterfeiting—through immutable on-chain records, automated Smart Contracts, and instant QR-code verification.

## Tech Stack

- **Frontend**: Next.js 14 (App Router), React 18, TypeScript/JavaScript, Redux Toolkit, Tailwind CSS, Framer Motion, Lucide React
- **Forms & Validation**: Formik, Yup
- **Blockchain & Web3**: Solidity (Smart Contracts), Hardhat, Ganache, Ethers.js v6
- **QR Code & Scanning**: `qrcode`, `qr-scanner`, `@zxing/library`
- **Notifications**: Nodemailer

## Key Features

- **Role-Based Access Control (On-Chain)**: Dedicated permissions and workflows enforced by Smart Contracts for every supply chain stakeholder (Suppliers, Manufacturers, Distributors, and End Consumers).
- **End-to-End Immutable Traceability**: Tamper-proof tracking of raw materials and finished products across every lifecycle stage, from manufacturing to final delivery.
- **Anti-Fraud & Commitment Enforcement**: Smart Contract automation preventing unauthorized raw-material price speculation and enforcing agreed delivery deadlines and quantities.
- **Product Authenticity & QR Verification**: Unique on-chain product identifiers paired with built-in QR code generation and browser-based scanning (`qr-scanner` / ZXing) so partners and consumers can verify product origin and authenticity instantly.
- **Automated Status Transitions & Alerts**: Automated validation of critical logistics milestones via Smart Contracts, complemented by email notifications via Nodemailer.

## Quick Start

1. Clone the repository and install dependencies:
   ```bash
   npm install
   ```
2. Start your local Ganache blockchain node and deploy the Smart Contracts:
   ```bash
   npx hardhat run scripts/deploy.js --network ganache
   ```
3. Copy the environment template and configure your RPC URL, deployed Smart Contract addresses, and SMTP credentials:
   ```bash
   cp .env.example .env.local
   ```
4. Run the development server:
   ```bash
   npm run dev
   ```

## Access URLs

-- **Web Application**: `http://localhost:3000`
