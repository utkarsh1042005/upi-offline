<img width="908" height="811" alt="image" src="https://github.com/user-attachments/assets/46fcc8db-cdf8-4e9d-98d2-6d8fc54336f3" />


# UPI Offline Mesh

A Spring Boot project that simulates offline UPI payments using a decentralized mesh network.  
Encrypted payment packets travel across nearby virtual devices and are settled once a bridge node gains internet access.

---

## Features

- Offline payment simulation
- Mesh/Gossip-based packet propagation
- RSA + AES hybrid encryption
- Idempotent transaction settlement
- Replay & tamper protection
- Transaction ledger and balance tracking
- Interactive dashboard UI

---

## Tech Stack

- Java 17
- Spring Boot
- Spring Data JPA
- H2 Database
- HTML / CSS / JavaScript

---

## How It Works

1. A sender creates a payment while offline.
2. The payment packet is encrypted.
3. Nearby devices forward the packet using gossip routing.
4. A bridge device with internet uploads the packet.
5. The backend validates and settles the transaction.

---

## Running the Project

### Windows

```bash
.\mvnw.cmd spring-boot:run
```

### Mac/Linux

```bash
./mvnw spring-boot:run
```

Open in browser:

```text
http://localhost:8080
```

---

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Dashboard |
| GET | `/api/accounts` | Account balances |
| GET | `/api/transactions` | Transaction history |
| POST | `/api/demo/send` | Inject payment packet |
| POST | `/api/mesh/gossip` | Run gossip round |
| POST | `/api/mesh/flush` | Upload bridge packets |
| POST | `/api/mesh/reset` | Reset mesh |

---

## Core Concepts

### Mesh Routing
Simulates device-to-device packet transfer without internet connectivity.

### Hybrid Encryption
Uses RSA-OAEP + AES-GCM for secure packet transmission.

### Idempotency
Prevents duplicate settlements using packet hashing and atomic checks.

### Replay Protection
Old or tampered packets are automatically rejected.

---

## Future Improvements

- Real Bluetooth / WiFi Direct communication
- PostgreSQL integration
- Redis-based distributed idempotency
- Android client support
- Real-time bridge discovery

---

## Project Highlights

- Simulated distributed payment routing
- Exactly-once transaction settlement
- Concurrent duplicate packet handling
- Secure encrypted offline transaction flow
  
