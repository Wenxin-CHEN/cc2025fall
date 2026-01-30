# CollectorCoin Complete Usage Guide

> **Version**: 2.0
> **Last Updated**: 2026-01-30
> **Demo Duration**: Approximately 25-35 minutes
> **Test Status**: ✅ Full workflow verified (including Restorer Bidding)

---

## Important Configuration Notice

**Demo Mode Configuration** (`server/src/main/resources/application.properties`):

```properties
# Recommended: Use Demo mode (no actual on-chain contract calls)
blockchain.enabled=false

# Or: Enable real blockchain interaction (requires proper contract configuration)
# blockchain.enabled=true
```

> ⚠️ **Warning**: If `blockchain.enabled=true`, ensure smart contracts are properly deployed and tokenId is correctly synced, otherwise you may encounter `ERC1155InsufficientBalance` errors when finalizing auctions.

---

## Table of Contents

1. [Environment Setup](#1-environment-setup)
2. [Starting All Services](#2-starting-all-services)
3. [MetaMask Wallet Configuration](#3-metamask-wallet-configuration)
4. [User Registration and Login](#4-user-registration-and-login)
5. [Complete Business Workflow Demo](#5-complete-business-workflow-demo)
   - 5.1 Create Listing + Owner Estimation (Owner Operation)
   - 5.2 Verify Project (Admin Operation)
   - 5.3 Value Assessment + Mint NFT (Admin Operation)
   - 5.4 Launch to Market (Admin Operation)
   - 5.5 Restorer Bidding (Restorer Operation)
   - 5.6 Select Restorer (Admin Operation)
   - 5.7 Investment (Investor Operation)
   - 5.8 Complete Restoration (Restorer Operation)
   - 5.9 Start Auction (Admin Operation)
   - 5.10 Place Auction Bid (Buyer Operation)
   - 5.11 Finalize Auction + Transfer NFT (Admin Operation)
6. [View Results](#6-view-results)
7. [CCToken Information](#7-cctoken-information)

---

## 1. Environment Setup

### 1.1 System Requirements

| Software | Version | Description |
|------|------|------|
| Java | 17+ | Backend runtime environment |
| Node.js | 18+ | Frontend and smart contracts |
| MySQL | 8.0+ | Database |
| pnpm | Latest | Frontend package manager |
| MetaMask | Latest | Browser wallet extension |

### 1.2 Create Database

```sql
-- Execute in MySQL
CREATE DATABASE IF NOT EXISTS collectorcoin
    CHARACTER SET utf8mb4
    COLLATE utf8mb4_unicode_ci;
```

---

## 2. Starting All Services

### 2.1 Start Hardhat Local Blockchain

Open **Terminal 1**:

```bash
cd contracts
npx hardhat node
```

> ✅ Success when you see "Started HTTP and WebSocket JSON-RPC server at http://127.0.0.1:8545/"

### 2.2 Deploy Smart Contracts

Open **Terminal 2**:

```bash
cd contracts
npx hardhat run scripts/deploy.js --network localhost
```

> ✅ Record the output contract address, e.g.: `0x5FbDB2315678afecb367f032d93F642f64180aa3`

### 2.3 Update Contract Address Configuration

Edit `server/src/main/resources/application.properties`:

```properties
blockchain.contract.marketplace.address=your_contract_address
```

### 2.4 Start Backend Service

Open **Terminal 3**:

```bash
cd server
mvn spring-boot:run
```

> ✅ Success when you see "Started CollectorCoinApplication"
>
> Backend address: http://localhost:8080

### 2.5 Start Frontend Service

Open **Terminal 4**:

```bash
cd frontend
pnpm dev
```

> ✅ Success when you see "VITE ready"
>
> Frontend address: http://localhost:3000

---

## 3. MetaMask Wallet Configuration

### 3.1 Add Local Network

1. Open MetaMask extension
2. Click network dropdown → **Add Network** → **Add network manually**
3. Fill in the following information:

| Field | Value |
|------|-----|
| Network Name | Localhost 8545 |
| RPC URL | http://localhost:8545 |
| Chain ID | 31337 |
| Currency Symbol | ETH |

4. Click **Save**

### 3.2 Import Test Accounts

Hardhat provides 20 pre-funded accounts, each with 10000 ETH.

**Admin Account (Account #0)**:
```
Address: 0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266
Private Key: 0xac0974bec39a17e36ba4a6b4d238ff944bacb478cbed5efcae784d7bf4f2ff80
```

**Investor Account (Account #1)**:
```
Address: 0x70997970C51812dc3A010C7d01b50e0d17dc79C8
Private Key: 0x59c6995e998f97a5a0044966f0945389dc9e86dae88c7a8412f4603b6b78690d
```

**Restorer Account (Account #2)**:
```
Address: 0x3C44CdDdB6a900fa2b585dd299e03d12FA4293BC
Private Key: 0x5de4111afa1a4b94908f83103eb1f1706367c2e68ca870fc3fb9a804cdab365a
```

**Buyer Account (Account #3)**:
```
Address: 0x90F79bf6EB2c4f870365E785982E1f101E93b906
Private Key: 0x7c852118294e51e653712a81e05800f419141751be58f605c371e15141b007a6
```

**Import Method**:
1. MetaMask → Click avatar → **Import Account**
2. Select **Private Key**
3. Paste private key → **Import**

---

## 4. User Registration and Login

### 4.1 Create Admin Account (First Time Use)

> ⚠️ **For first-time use, there are no pre-configured Admin users in the database, manual creation is required!**

**Method 1: Register then upgrade role via database**

1. First register a regular user
2. Use MySQL to upgrade to ADMIN:

```sql
-- Connect to database
mysql -u root -p123456 collectorcoin

-- Upgrade user to ADMIN
UPDATE users SET role = 'ADMIN' WHERE username = 'your_username';

-- Verify
SELECT id, username, role FROM users;
```

**Method 2: Use existing test account**

If users already exist in the database, you can use:
- Username: `testadmin` (or your registered username)
- Password: Password set during registration

### 4.2 Register New User

1. Visit http://localhost:3000/register
2. Fill in:
   - Username (unique)
   - Password
3. Click **Register**

> ✅ After successful registration, the system automatically generates an Ethereum wallet for the user

### 4.3 Login to System

1. Visit http://localhost:3000/login
2. Enter username and password
3. Click **Login**

> ✅ After login, the left sidebar displays user information and wallet balance

---

## 5. Complete Business Workflow Demo

### Workflow Overview

```
Owner Submit → Verify → Estimate (Mint NFT) → Launch → Restorer Bid → Select Restorer → Invest → [Auto Assign] → Complete → Auction → Transfer NFT
      ↓           ↓            ↓                 ↓           ↓              ↓            ↓          ↓           ↓         ↓        ↓
   PENDING → VERIFIED → ESTIMATED → LAUNCHED → (bidding) →    FUNDING   → FUNDING → RESTORING →   RESTORED → AUCTION → SOLD
```

**Key Changes**:
- Owner must provide their own estimates during submission (for Admin reference)
- Restorers must bid, Admin selects lowest price
- Restorer is **automatically assigned** when funding target is reached
- Uses CCToken (CCT) for investments and transactions, ETH only for gas fees

---

### 5.1 Create Listing + Owner Estimation (Owner Operation)

**Actor**: Owner or Admin

**Steps**:

1. Login to system
2. Click **Create Listing** in left menu or **Create New Listing** button on homepage
3. Fill in project information:

| Field | Example Value | Description |
|------|--------|------|
| Title | 1965 Ford Mustang Fastback | Project title |
| Description | Classic muscle car, needs full restoration. | Project description |
| VIN (Optional) | 5F09A123456 | Vehicle Identification Number |
| Image | Upload a car image | Project image |
| **Estimated Final Value (CCT)** | 5.0 | Owner's estimate of final value |
| **Estimated Repair Cost (CCT)** | 1.5 | Owner's estimate of repair cost |

4. Click **Create Listing**

> ✅ Upon success, redirects to Listings page, status is **PENDING**
>
> ⚠️ Owner's estimates are for Admin reference only, Admin will provide final estimates during assessment phase

---

### 5.2 Verify Project (Admin Operation)

**Actor**: Admin

**Steps**:

1. Click **Admin Panel** in left menu
2. Find the newly created Listing with PENDING status
3. Click **Verify** button

> ✅ Upon success, status changes to **VERIFIED**

---

### 5.3 Value Assessment + Mint NFT (Admin Operation)

**Actor**: Admin

**Steps**:

1. In Admin Panel, find Listing with VERIFIED status
2. Click **Estimate** button
3. Reference Owner's submitted estimates, fill in final estimates:

| Field | Example Value | Description |
|------|--------|------|
| Value (CCT) | 5.0 | Project final value (reference Owner's estimate) |
| Repair Cost (CCT) | 1.5 | Repair cost (reference Owner's estimate) |

4. Click **OK**

> ✅ System automatically executes:
> - Generate NFT metadata
> - Upload to IPFS (Mock mode)
> - Call smart contract `mintDNFT()` to mint NFT
> - Status changes to **ESTIMATED**
> - NFT badge shows **Minted**

**Backend log will display**:
```
[DEMO MODE] Mock dNFT minted with tokenId: 1001
```

---

### 5.4 Launch to Market (Admin Operation)

**Actor**: Admin

**Steps**:

1. In Admin Panel, find Listing with ESTIMATED status
2. Click **Launch** button

> ✅ System calls `launchDNFT()` to launch NFT to market
> - Status changes to **LAUNCHED**
> - NFT badge shows **Launched**

**Restorers can now start bidding!**

---

### 5.5 Restorer Bidding (Restorer Operation)

**Actor**: Restorer (restorer role user)

**Steps**:

1. Login with restorer account
2. Click **Listings** in left menu
3. Find project with LAUNCHED status
4. Click **Bid** button (or enter detail page)
5. Fill in bid information:

| Field | Example Value | Description |
|------|--------|------|
| Bid Amount (CCT) | 1.2 | Restorer's acceptable repair fee |

6. Click **Submit Bid**

> ✅ Bid is recorded, multiple restorers can bid
>
> 💡 **Bidding Strategy**: Lower bids are more likely to be selected

---

### 5.6 Select Restorer (Admin Operation)

**Actor**: Admin

**Steps**:

1. Click **Admin Panel** in left menu
2. Find Listing with LAUNCHED status that has bids
3. View all restorer bids (sorted by price ascending)
4. Click **Select** button next to the lowest bid

> ✅ System executes:
> - Selected bid status changes to SELECTED
> - Other bids status changes to REJECTED
> - Listing's fundingTarget is set to selected bid amount
> - Status changes to **FUNDING**
>
> ⚠️ **Note**: Restorer is not officially assigned yet, must wait until funding target is reached for auto-assignment

---

### 5.7 Investment (Investor Operation)

**Actor**: Investor (or any logged-in user)

**Steps**:

1. Click **Listings** in left menu
2. Find project with FUNDING status
3. Click project card to enter detail page
4. Or click **Invest** button directly
5. After entering investment page:

| Field | Example Value |
|------|--------|
| Investment Amount (CCT) | 0.5 |

6. Click **Invest**

> ✅ System calls `addInvestor()` to record investment
>
> 💡 **Auto-Assignment Mechanism**: When total investment reaches fundingTarget:
> - Status automatically changes to **FUNDED**
> - System automatically calls `updateRestorer()` to assign restorer
> - Status changes to **RESTORING**

**Multiple investments are allowed, all investors will be recorded in NFT metadata**

---

### 5.8 Complete Restoration (Restorer Operation)

**Actor**: Admin or Restorer

**Steps**:

1. Click **Restorer Panel** in left menu
2. Find project with RESTORING status
3. Click **Complete** button

> ✅ System calls `markRestorationComplete()` to mark restoration complete
> - Status changes to **RESTORED**

---

### 5.9 Start Auction (Admin Operation)

**Actor**: Admin

**Steps**:

1. Click **Admin Panel** in left menu
2. Find Listing with RESTORED status
3. Click **Start Auction** button
4. Enter auction price:

| Field | Example Value |
|------|--------|
| Auction Price (CCT) | 8.0 |

5. Click **OK**

> ✅ System calls `setItemForSale()` to set auction price and unlock NFT transfer
> - Status changes to **AUCTION**

---

### 5.10 Place Auction Bid (Buyer Operation)

**Actor**: Any logged-in user

**Steps**:

1. Click **Listings** in left menu
2. Find project with AUCTION status
3. Click to enter detail page, or click **Bid** button
4. Enter auction page:

| Field | Example Value |
|------|--------|
| Bid Amount (CCT) | 8.5 |

5. Click **Place Bid**

> ✅ Bid is recorded, multiple bids allowed

---

### 5.11 Finalize Auction + Transfer NFT (Admin Operation)

**Actor**: Admin

**Steps**:

1. Click **Admin Panel** in left menu
2. Find Listing with AUCTION status
3. Click **Finalize** button
4. Enter winner wallet address:

```
0x90F79bf6EB2c4f870365E785982E1f101E93b906
```

5. Click **OK**

> ✅ System executes:
> - Calls `redistributeFunds()` to distribute returns to investors
> - Calls `transferToWinner()` to transfer NFT to winner
> - Status changes to **SOLD**

---

## 6. View Results

### 6.1 View Listing Status

- Visit **Listings** page to view all project statuses
- Status flow: PENDING → VERIFIED → ESTIMATED → LAUNCHED → FUNDING → RESTORING → RESTORED → AUCTION → SOLD

### 6.2 View Backend Logs

Backend console displays all blockchain operation logs:

```
[DEMO MODE] Mock dNFT minted with tokenId: 1001
[DEMO MODE] Mock dNFT launched: 1001
[DEMO MODE] Mock investor 0x70997970C51812dc3A010C7d01b50e0d17dc79C8 added to token 1001
[DEMO MODE] Mock restorer 0x3C44CdDdB6a900fa2b585dd299e03d12FA4293BC set for token 1001
[DEMO MODE] Mock restoration complete for token 1001
[DEMO MODE] Mock auction live for token 1001 at price 8000000000000000000
[DEMO MODE] Mock token 1001 transferred to 0x90F79bf6EB2c4f870365E785982E1f101E93b906
```

### 6.3 View My Assets

| Page | Description |
|------|------|
| My Items | Listings I created |
| My Investments | My investment records |
| My Purchases | NFTs I purchased |

---

## FAQ

### Q: Page displays blank or fails to load?
**A**: Check if backend service is running properly, view browser console for errors.

### Q: Login fails with "Invalid username or password"?
**A**:
1. Confirm username and password are correct
2. If user doesn't exist, register first
3. **Note**: Built-in Admin account (Tulip) may have incorrect password encoding, recommend registering new user and upgrading to ADMIN via database

### Q: Button clicks have no response?
**A**: Check if current user role has permission to perform the operation. Regular USER role cannot access Admin Panel.

### Q: Status not updating?
**A**: Refresh page, or check backend logs for errors.

### Q: 500 error or "ERC1155InsufficientBalance" when finalizing auction?
**A**: This is because `blockchain.enabled=true` but on-chain NFT wasn't minted correctly. Solution:
1. Edit `server/src/main/resources/application.properties`
2. Set `blockchain.enabled=false`
3. Restart backend service
4. Create a new listing to test

### Q: MetaMask cannot connect?
**A**:
1. Ensure Hardhat node is running
2. Ensure MetaMask network is switched to Localhost 8545
3. Refresh page and retry

### Q: How to view backend logs?
**A**: Backend logs display in the terminal window running `mvn spring-boot:run`, containing all API calls and blockchain operation details.

---

## Role Permissions Quick Reference

| Operation | ADMIN | OWNER | INVESTOR | RESTORER | BUYER |
|------|-------|-------|----------|----------|-------|
| Create Listing | ✅ | ✅ | ❌ | ❌ | ❌ |
| Verify Project | ✅ | ❌ | ❌ | ❌ | ❌ |
| Estimate + Mint NFT | ✅ | ❌ | ❌ | ❌ | ❌ |
| Launch to Market | ✅ | ❌ | ❌ | ❌ | ❌ |
| Restorer Bidding | ❌ | ❌ | ❌ | ✅ | ❌ |
| Select Restorer | ✅ | ❌ | ❌ | ❌ | ❌ |
| Invest | ✅ | ✅ | ✅ | ✅ | ✅ |
| Complete Restoration | ✅ | ❌ | ❌ | ✅ | ❌ |
| Start Auction | ✅ | ❌ | ❌ | ❌ | ❌ |
| Place Bid | ✅ | ✅ | ✅ | ✅ | ✅ |
| Finalize Auction | ✅ | ❌ | ❌ | ❌ | ❌ |

---

## Test Accounts Summary

> ⚠️ **Recommended**: Register new user and upgrade to ADMIN via database, rather than using built-in accounts

| Role | Creation Method | Description |
|------|----------|------|
| Admin | Register + Database upgrade | `UPDATE users SET role='ADMIN' WHERE username='xxx';` |
| Investor | Use Hardhat address | 0x70997970C51812dc3A010C7d01b50e0d17dc79C8 |
| Restorer | Use Hardhat address | 0x3C44CdDdB6a900fa2b585dd299e03d12FA4293BC |
| Buyer | Use Hardhat address | 0x90F79bf6EB2c4f870365E785982E1f101E93b906 |

---

## Quick Test Script

If you want to quickly verify system functionality, use PowerShell to run the following commands:

```powershell
# Login
$result = Invoke-RestMethod -Uri "http://localhost:8080/api/users/login" -Method Post -Body '{"username":"your_username","password":"your_password"}' -ContentType "application/json"
$TOKEN = $result.token
Write-Host "Login successful, role: $($result.role)"

# View all listings
$headers = @{Authorization="Bearer $TOKEN"}
Invoke-RestMethod -Uri "http://localhost:8080/api/listings" -Headers $headers
```

---

**Good luck with your demo!** 🎓

---

## Change Log

- **v2.0 (2026-01-30)**:
  - Added CCToken (ERC-20) as platform currency
  - Added Owner estimation feature (ownerValueEstimation, ownerRepairEstimation)
  - Added Restorer Bidding system
  - Added auto-assign restorer when funding target reached
  - Updated business workflow diagram and step descriptions
  - Updated role permissions quick reference

- **v1.1 (2026-01-30)**:
  - Added Demo mode configuration instructions
  - Fixed Admin account creation instructions
  - Added FAQ solutions
  - Added quick test script

---

## 7. CCToken Information

### 7.1 What is CCToken?

CCToken (CCT) is the native ERC-20 token of the CollectorCoin platform, used for:
- Project investments
- Restorer bidding
- Auction bidding
- Revenue distribution

**ETH is only used for gas fees (transaction fees)**

### 7.2 CCToken Contract Information

| Property | Value |
|------|-----|
| Name | Collector Coin Token |
| Symbol | CCT |
| Decimals | 18 decimals |
| Initial Supply | 1,000,000 CCT |
| Contract File | `contracts/contracts/CCToken.sol` |

### 7.3 CCToken Functions

```solidity
// Mint new tokens (Owner only)
function mint(address to, uint256 amount) external onlyOwner

// Burn tokens (Owner only)
function burn(address from, uint256 amount) external onlyOwner

// Investment transfer (Owner only, for proxy investment)
function transferForInvestment(address investor, address projectWallet, uint256 amount) external onlyOwner
```

### 7.4 Deploy CCToken

CCToken will be automatically deployed in the deployment script:

```bash
cd contracts
npx hardhat run scripts/deploy.js --network localhost
```

After deployment, the CCToken contract address will be output and needs to be updated in the backend configuration.
