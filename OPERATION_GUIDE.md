# CollectorCoin Platform Operation Guide

## Table of Contents
1. [Environment Setup](#environment-setup)
2. [Starting Services](#starting-services)
3. [User Registration](#user-registration)
4. [User Login](#user-login)
5. [Role Permissions](#role-permissions)
6. [Creating NFT Listings](#creating-nft-listings)
7. [MetaMask Wallet Import](#metamask-wallet-import)
8. [FAQ](#faq)

---

## Environment Setup

### System Requirements
- Node.js v16+
- Java 17+
- Maven 3.8+
- MySQL 8.0+
- MetaMask browser extension

### Database Configuration
```properties
# application.properties
spring.datasource.url=jdbc:mysql://localhost:3306/collectorcoin
spring.datasource.username=root
spring.datasource.password=your_password
```

---

## Starting Services

### 1. Start Hardhat Local Blockchain
```bash
cd contracts
npx hardhat node
```
> Keep terminal running, default address: http://localhost:8545

### 2. Deploy Smart Contracts
```bash
cd contracts
npx hardhat run scripts/deploy.js --network localhost
```
> Record the output contract address and update `blockchain.contract.address` in `application.properties`

### 3. Start Backend Service
```bash
cd server
mvn spring-boot:run
```
> Backend API: http://localhost:8080

### 4. Start Frontend Service
```bash
cd frontend
npm run dev
```
> Frontend page: http://localhost:3000

---

## User Registration

### Steps
1. Visit http://localhost:3000/register
2. Fill in the following information:
   - **Username**: Unique identifier
   - **Email**: Optional
   - **Password**: Login password
3. Click **Register** button

### After Registration
The system will automatically:
- Generate a new Ethereum wallet
- Transfer **1 ETH** from the main wallet to your wallet (configurable)
- Encrypt and store password using BCrypt
- Assign default role as **USER**

### ⚠️ Important
**Please save your private key!** You can use it to import your wallet into MetaMask.

### Configure Initial ETH Amount
```properties
# application.properties
user.initial.eth=1.0
```

---

## User Login

### Steps
1. Visit http://localhost:3000/login
2. Enter username and password
3. Click **Login** button

### After Login
- Username and role badge displayed in top right corner
- Sidebar shows wallet address and ETH balance
- Click **Logout** to sign out

### JWT Authentication
The system uses JWT (JSON Web Token) for authentication:
- Token validity: 24 hours
- Token stored in browser localStorage
- All API requests automatically include Token

---

## Role Permissions

### Role Types
| Role | Description | Accessible Pages |
|------|------|------------|
| **ADMIN** | Administrator | All pages |
| **OWNER** | Collection owner | Dashboard, Listings, Create Listing, My Items |
| **RESTORER** | Restorer | Dashboard, Listings, Restoration Tasks |
| **INVESTOR** | Investor | Dashboard, Listings, My Investments |
| **BUYER** | Buyer | Dashboard, Listings, My Purchases |
| **USER** | Regular user | Dashboard, Listings |

### Administrator Account
```
Username: Tulip
Password: mmoo20031003
Role: ADMIN
```

### Set User Role (Database)
```sql
UPDATE users SET role = 'OWNER' WHERE username = 'xxx';
```

---

## Creating NFT Listings

### Prerequisites
- Logged into system
- MetaMask connected to Localhost:8545 network

### Steps
1. Click **Create New Listing** button on the page
2. Fill in NFT information:
   - **Name**: NFT name
   - **Description**: NFT description
   - **Price**: Price (ETH)
   - **Upload Image**: Upload image
3. Click **Submit**

### Processing Flow
1. Image uploaded to IPFS (currently in mock mode)
2. Create Listing record
3. Trigger workflow (currently in simplified mode)
4. NFT awaits minting

---

## MetaMask Wallet Import

### Add Localhost Network
1. Open MetaMask
2. Click network dropdown → **Add Network**
3. Fill in information:
   - **Network Name**: Localhost 8545
   - **RPC URL**: http://localhost:8545
   - **Chain ID**: 31337
   - **Currency Symbol**: ETH
4. Click Save

### Import Registration-Generated Wallet
1. In MetaMask, click avatar → **Import Account**
2. Select **Private Key**
3. Paste the private key displayed during registration
4. Click **Import**

### Import Administrator Wallet (Optional)
Administrator wallet (Hardhat Account #0):
```
Address: 0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266
Private Key: 0xac0974bec39a17e36ba4a6b4d238ff944bacb478cbed5efcae784d7bf4f2ff80
```

---

## FAQ

### Q: Registration fails with "Wallet address already exists"
**A**: Each wallet address can only be bound to one user. The system now auto-generates wallets, so this issue shouldn't occur.

### Q: Login failure
**A**: Check if username and password are correct. If password is forgotten, you'll need to re-register.

### Q: MetaMask cannot connect
**A**:
1. Ensure Hardhat node is running
2. Ensure MetaMask network is switched to Localhost 8545
3. Refresh page and retry

### Q: ETH balance is 0
**A**:
- Check if Hardhat node is running
- Administrator wallet needs sufficient ETH
- Check backend logs to confirm transfer succeeded

### Q: Creating Listing fails
**A**:
1. Ensure MetaMask is connected
2. Check if network is correct
3. View backend logs for detailed error information

---

## Technical Architecture

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   React         │────▶│  Spring Boot    │────▶│   MySQL         │
│  Frontend       │     │  Backend        │     │   Database      │
│  (localhost:3000)│     │ (localhost:8080)│     │                 │
└─────────────────┘     └────────┬────────┘     └─────────────────┘
                                 │
                                 ▼
                        ┌─────────────────┐
                        │  Hardhat Node   │
                        │ (localhost:8545)│
                        │  Smart Contracts│
                        └─────────────────┘
```

---

## Contact

For questions, please contact the development team.
