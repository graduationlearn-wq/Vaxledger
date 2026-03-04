# 💉 VaccineChain — Blockchain-Based Vaccine Supply Chain for Rural India

![Hyperledger Fabric](https://img.shields.io/badge/Hyperledger_Fabric-2.x-blue?style=for-the-badge&logo=hyperledger)
![Java](https://img.shields.io/badge/Chaincode-Java-orange?style=for-the-badge&logo=java)
![Node.js](https://img.shields.io/badge/Backend-Node.js-green?style=for-the-badge&logo=node.js)
![React](https://img.shields.io/badge/Frontend-React-61DAFB?style=for-the-badge&logo=react)
![MongoDB](https://img.shields.io/badge/OffChain-MongoDB-47A248?style=for-the-badge&logo=mongodb)
![Docker](https://img.shields.io/badge/DevOps-Docker-2496ED?style=for-the-badge&logo=docker)
![Python](https://img.shields.io/badge/ML-Python-3776AB?style=for-the-badge&logo=python)

---

## 📌 Problem Statement

Rural areas in India often experience vaccine shortages or delays due to inefficient distribution networks, lack of real-time visibility, and susceptibility to counterfeit products. This project designs and implements a **blockchain-based solution** to track vaccine supply chains end-to-end — ensuring **authenticity**, **accountability**, and **timely delivery** from manufacturer to patient.

---

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                        VaccineChain Network                          │
│                                                                       │
│  ┌─────────────┐    Channel 1     ┌──────────────────────────────┐   │
│  │Manufacturer │◄────────────────►│  Central Gov Distributor     │   │
│  └─────────────┘                  └──────────────────────────────┘   │
│                                              │                        │
│                                         Channel 2                     │
│                                              │                        │
│                                   ┌──────────▼──────────┐            │
│                                   │  State Distributors  │            │
│                                   └──────────┬──────────┘            │
│                                              │                        │
│                                         Channel 2                     │
│                                              │                        │
│                                   ┌──────────▼──────────┐            │
│                                   │   Rural Clinics      │            │
│                                   └─────────────────────┘            │
│                                                                       │
│  ┌──────────────────────────────────────────────────────────────┐    │
│  │          Channel 3 (Audit) — Regulators & NGOs (Read-Only)   │    │
│  └──────────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 🔧 Tech Stack

| Layer | Technology | Purpose |
|---|---|---|
| **Blockchain** | Hyperledger Fabric 2.x | Permissioned private network |
| **Chaincode** | Java | Smart contract logic |
| **Backend API** | Node.js + Express | REST API gateway to Fabric |
| **Frontend** | React + Tailwind CSS | Dashboard & audit UI |
| **Off-chain DB** | MongoDB | IoT temperature logs, metadata |
| **IoT Simulation** | Python | Mock temperature sensor data |
| **QR Encryption** | Python (Logistic Map) | Chaotic visual QR authentication |
| **ML Predictor** | Python + scikit-learn | Shortage prediction (7-day forecast) |
| **Auth** | Fabric CA + JWT | Identity & access management |
| **DevOps** | Docker + Docker Compose | Network orchestration |

---

## ✨ Key Features

### 🔗 1. Immutable Chain of Custody
Every vaccine batch transfer — from manufacturer → distributor → clinic — is recorded as an on-chain transaction. Ownership, timestamps, and GPS location are cryptographically sealed and tamper-proof.

### 🌡️ 2. Real-Time Cold Chain Monitoring
IoT sensors (simulated via Python scripts) log temperature readings off-chain to MongoDB. Any cold chain violation (e.g., temperature exceeds 8°C) triggers an on-chain alert event and flags the batch as compromised.

### 🔲 3. Chaotic QR Visual Encryption
Each vaccine batch is assigned a unique QR code encrypted using a **logistic map chaotic function**. The QR cannot be cloned or forged without the correct chaotic seed. Scanning verifies both the batch authenticity and chain of custody in real time.

### 🤖 4. ML-Based Shortage Prediction
A scikit-learn regression model monitors on-chain stock levels across clinics and **predicts shortages 7 days in advance**, triggering automated redistribution recommendations before a stockout occurs.

### 📊 5. Real-Time Audit Dashboard
A React dashboard gives regulators and NGOs a read-only, real-time view of:
- Complete chain of custody per batch
- Temperature violation incidents
- Delivery SLA breaches
- Predicted shortage hotspots on a map

### 🔐 6. Quantum-Resistant Crypto Layer (Simulated)
A cryptographic abstraction layer demonstrates integration of **ML-KEM (CRYSTALS-Kyber)** for node authentication, future-proofing the network against quantum attacks.

---

## 📁 Project Structure

```
vaccine-supply-chain/
│
├── network/                        # Hyperledger Fabric network config
│   ├── configtx.yaml               # Channel & consortium configuration
│   ├── crypto-config.yaml          # MSP & identity definitions
│   └── docker-compose.yaml         # Peer, orderer, CA containers
│
├── chaincode/                      # Java smart contracts
│   └── vaccine-contract/
│       └── src/main/java/
│           ├── VaccineContract.java     # Core chaincode logic
│           ├── VaccineBatch.java        # Data model
│           └── AlertManager.java        # Automated alert triggers
│
├── backend/                        # Node.js REST API
│   ├── server.js                   # Entry point
│   ├── routes/
│   │   └── vaccine.routes.js       # API route definitions
│   ├── controllers/
│   │   └── vaccine.controller.js   # Business logic
│   └── fabric/
│       └── gateway.js              # Fabric SDK connection
│
├── qr-encryption/                  # Chaotic QR module
│   ├── chaotic_qr.py               # Logistic map encryption
│   └── verify_qr.py                # QR verification logic
│
├── ml-predictor/                   # Shortage prediction model
│   ├── train_model.py              # Model training
│   ├── predict.py                  # Inference script
│   └── data/
│       └── sample_stock_data.csv   # Synthetic training data
│
├── frontend/                       # React dashboard
│   ├── public/
│   └── src/
│       ├── App.jsx
│       ├── components/
│       │   ├── BatchTracker.jsx
│       │   ├── TemperatureChart.jsx
│       │   ├── ShortageMap.jsx
│       │   └── AuditLog.jsx
│       └── pages/
│           ├── Dashboard.jsx
│           └── BatchDetail.jsx
│
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites
- Docker & Docker Compose
- Node.js v18+
- Java JDK 11+
- Python 3.9+
- Hyperledger Fabric binaries v2.x

### 1. Clone the Repository
```bash
git clone https://github.com/YOUR_USERNAME/vaccine-supply-chain.git
cd vaccine-supply-chain
```

### 2. Start the Fabric Network
```bash
cd network
docker-compose up -d
```

### 3. Deploy Chaincode
```bash
cd chaincode/vaccine-contract
./gradlew build
# Follow Fabric chaincode lifecycle commands in /network/README.md
```

### 4. Start the Backend API
```bash
cd backend
npm install
npm start
```

### 5. Start the Frontend
```bash
cd frontend
npm install
npm run dev
```

### 6. Run the ML Predictor
```bash
cd ml-predictor
pip install -r requirements.txt
python predict.py
```

---

## 🌐 Network Channels

| Channel | Participants | Purpose |
|---|---|---|
| `manufacturer-distributor` | Manufacturer + Central Gov | Batch creation & initial transfer |
| `distributor-clinic` | State Distributor + Clinics | Last-mile delivery tracking |
| `audit-channel` | Regulators, NGOs (read-only) | Transparency & compliance |

---

## 🔐 Security Design

- **Fabric MSP** — Each organization has its own Certificate Authority (CA) issuing identities
- **TLS** — All peer-to-peer communication encrypted in transit
- **Chaotic QR** — Logistic map encryption prevents QR cloning/forgery
- **ML-KEM Layer** — Quantum-resistant key encapsulation abstraction
- **JWT Auth** — Backend API secured with short-lived JWT tokens

---

## 📈 Roadmap

- [x] Network architecture & channel design
- [x] Core chaincode (batch creation, transfer, alerts)
- [x] Chaotic QR encryption module
- [x] ML shortage predictor
- [x] React audit dashboard
- [ ] Live IoT hardware integration (Raspberry Pi)
- [ ] Mobile app for clinic workers (React Native)
- [ ] IPFS integration for vaccine certificate storage

---

## 🤝 Use Case Flow

```
1. Manufacturer creates a vaccine batch on-chain
   └── BatchID, quantity, manufacture date, expiry, temp requirements

2. Batch transferred to Central Distributor
   └── Ownership transfer recorded, QR code generated & encrypted

3. State Distributor receives batch, scans QR
   └── QR verified on-chain, cold chain status checked

4. Rural Clinic receives batch, scans QR
   └── Final delivery confirmed, stock levels updated on-chain

5. ML Predictor monitors stock levels
   └── Shortage alert triggered 7 days before stockout

6. Regulator views audit dashboard
   └── Full chain of custody, temperature logs, SLA compliance
```

---

## 👤 Author

Built as a portfolio project demonstrating enterprise blockchain architecture, healthcare supply chain design, and advanced security integration.

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.
