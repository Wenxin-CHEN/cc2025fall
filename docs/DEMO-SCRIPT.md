# CollectorCoin Demo Script

> **Version**: 1.0
> **Date**: 2026-01-28
> **Demo Duration**: Approximately 15 minutes

---

## Demo Overview

This demo showcases the complete dNFT lifecycle on the CollectorCoin platform.

---

## Prerequisites

### Environment Requirements

- Java 17+
- Node.js 18+
- MySQL 8.0+
- MetaMask wallet (Sepolia testnet)

### Start Services

```bash
# 1. Start MySQL
docker-compose up -d mysql

# 2. Start backend service
cd server && mvn spring-boot:run

# 3. Start frontend service (new terminal)
cd frontend && pnpm dev

# 4. Start IPFS (optional)
docker-compose up -d ipfs
```

### Access URLs

| Service | URL |
|------|------|
| Frontend | http://localhost:3000 |
| Backend API | http://localhost:8080/api |
| IPFS Gateway | http://localhost:8081 |

---

## Demo Flow

### Part 1: Project Creation (3 minutes)

**Step 1.1: Create New Project**

```
Demo Points:
- Fill in project title: Vintage 1965 Ford Mustang
- Fill in valuation: $50,000
- Fill in restoration budget: $15,000
- Upload project image
```

**Step 1.2: Project Review**

```
Demo Points:
- Admin reviews project details
- Confirms valuation reasonableness
- Approves project for next stage
```

### Part 2: NFT Minting (3 minutes)

**Step 2.1: Upload Metadata to IPFS**

```
Demo Points:
- System auto-generates NFT metadata
- Metadata uploaded to IPFS
- Obtain IPFS CID
```

**Step 2.2: Mint dNFT**

```
Demo Points:
- Call smart contract mintDNFT()
- Show MetaMask transaction confirmation
- View Etherscan transaction record
```

**Step 2.3: Launch NFT**

```
Demo Points:
- Call launchDNFT()
- NFT enters investable market state
```

### Part 3: Investment Flow (3 minutes)

**Step 3.1: Investor Participation**

```
Demo Points:
- Investor connects wallet
- Select investment amount: 5 ETH
- Confirm investment transaction
```

### Part 4: Restoration Flow (3 minutes)

**Step 4.1: Assign Restorer**

```
Demo Points:
- Admin selects restorer
- Call updateRestorer()
```

**Step 4.2: Complete Restoration**

```
Demo Points:
- Restorer submits completion report
- Call markRestorationComplete()
```

### Part 5: Auction and Transfer (3 minutes)

**Step 5.1: Post Auction**

```
Demo Points:
- Set auction price: 75,000 USD
- Call setItemForSale()
```

**Step 5.2: Transfer to Winner**

```
Demo Points:
- Auction ends, determine winner
- Call transferToWinner()
- Show NFT ownership transfer
```

---

## Demo Data

### Test Accounts

| Role | Address |
|------|------|
| Admin | 0xAdmin... |
| Investor | 0xInvestor... |
| Restorer | 0xRestorer... |
| Winner | 0xWinner... |

### Contract Addresses

| Contract | Address |
|------|------|
| CCMarketPlace | See .env configuration |

---

## FAQ

**Q: What if transaction fails?**
A: Check if Gas fees are sufficient, confirm network connection is stable.

**Q: IPFS upload fails?**
A: Check if IPFS node is running, or use Mock mode.
