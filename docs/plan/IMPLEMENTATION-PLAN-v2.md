# CollectorCoin Blockchain Project Implementation Plan v2.0

> **Project Type**: Graduation Project
> **Document Version**: v2.0
> **Creation Date**: 2026-01-28
> **Status**: Pending Review
> **Based on**: Actual code inspection results

---

## 1. Project Overview

### 1.1 Business Background

CollectorCoin is a blockchain-based collectibles investment platform that tokenizes physical collectible (e.g., classic cars) restoration projects into dynamic NFTs (dNFTs), enabling decentralized management of the entire investment, restoration, and auction lifecycle.

### 1.2 Project Objectives

| Objective | Description | Acceptance Criteria |
|--------|------|----------|
| NFT Tokenization | Implement dNFT tokenization for collectible projects | Successfully mint dNFT and return tokenId |
| Lifecycle Management | Build complete investment-restoration-auction lifecycle | End-to-end flow demonstrable |
| Workflow Automation | Automate business processes through JBPM | Human Tasks completable by TaskService |
| Transaction Transparency | Ensure transaction transparency and immutability via smart contracts | All events correctly triggered and listenable |
| User Interface | Provide complete web frontend interface | Support operations for all roles |

### 1.3 Technology Stack

| Layer | Technology |
|------|----------|
| Frontend Framework | React 18 + TypeScript |
| State Management | Redux Toolkit |
| UI Component Library | Ant Design |
| Wallet Integration | ethers.js + MetaMask |
| Backend Language | Java 17 (Spring Boot 3.x) |
| Workflow Engine | JBPM 7.x |
| Blockchain Interaction | Web3j 4.x |
| Smart Contracts | Solidity 0.8.20 (ERC-1155) |
| Distributed Storage | IPFS |
| Database | MySQL 8.x |

### 1.4 Launch Criteria

- [ ] End-to-end demo flow complete (approx. 15-20 minutes)
- [ ] All smart contract functions pass unit tests
- [ ] JBPM workflow flows completely from New Listing to Auction Review
- [ ] Event listening latency < 30 seconds
- [ ] NFT metadata conforms to OpenSea standard
- [ ] Frontend supports all role operations (Admin, Investor, Restorer, Buyer)

---

## 2. Current Status Analysis

### 2.1 Project Structure (Current)

```
collectorcoin/
├── server/                              # Spring Boot backend [Partially complete]
│   └── src/main/java/com/collectorcoin/
│       ├── config/
│       │   ├── Web3jConfig.java         ✅ Complete
│       │   └── JbpmConfig.java          ✅ Complete
│       ├── service/
│       │   ├── BlockchainService.java   ✅ Interface defined
│       │   ├── BlockchainServiceImpl.java ⚠️ 4 methods logging only
│       │   ├── BlockchainProxyService.java ⚠️ Missing 4 methods
│       │   ├── BlockchainEventListenerService.java ✅ Complete
│       │   ├── InvestmentProxyService.java ✅ Complete
│       │   ├── NFTMetadataService.java  ✅ Complete
│       │   ├── IPFSService.java         ✅ Complete
│       │   └── WorkflowTaskService.java ⚠️ 3 TODO methods
│       ├── model/
│       │   ├── ProjectListing.java      ✅ Complete
│       │   ├── NFTMetadata.java         ✅ Complete
│       │   └── Attribute.java           ✅ Complete
│       ├── contracts/
│       │   └── CCMarketPlace.java       ✅ Web3j Wrapper
│       └── repository/
│           └── ProjectListingRepository.java ✅ Complete
├── contracts/                           # Solidity smart contracts [Mostly complete]
│   └── contracts/
│       └── CCMarketPlace.sol            ✅ Complete
├── workflows/                           # JBPM workflows [Complete]
│   ├── NewListing.bpmn                  ✅ Complete
│   └── NewListing.bpmn.backup           ✅ Backup
├── frontend/                            # React frontend [❌ Completely missing]
│   └── (does not exist)
└── docs/
    └── plan/
```

### 2.2 Layer Completion Details

#### 2.2.1 Smart Contract Layer - 95% Complete

| File | Status | Notes |
|------|:----:|------|
| `CCMarketPlace.sol` | ✅ | 191 lines, all core functionality implemented |

**Implemented Features:**
- ✅ `mintDNFT()` - Mint dNFT
- ✅ `launchDNFT()` - List on market
- ✅ `addInvestor()` - Add investor
- ✅ `updateRestorer()` - Update restorer
- ✅ `markRestorationComplete()` - Mark restoration complete
- ✅ `setItemForSale()` - Set auction price
- ✅ `transferToWinner()` - Transfer NFT
- ✅ `updateMetadataURI()` - Update metadata
- ✅ All 8 events defined

#### 2.2.2 JBPM Workflow Layer - 90% Complete

| File | Status | Notes |
|------|:----:|------|
| `NewListing.bpmn` | ✅ | Process definition complete |

**Implemented Features:**
- ✅ Bid Review moved before Funding
- ✅ 6 Human Task wait nodes defined
- ⚠️ WorkflowTaskService helper methods not implemented

#### 2.2.3 Java Backend Service Layer - 60% Complete

| File | Status | Lines | Notes |
|------|:----:|:----:|------|
| `BlockchainEventListenerService.java` | ✅ | 163 | Fully implemented |
| `InvestmentProxyService.java` | ✅ | 152 | Fully implemented |
| `NFTMetadataService.java` | ✅ | 42 | Interface complete |
| `NFTMetadataServiceImpl.java` | ✅ | 88 | Implementation complete |
| `IPFSService.java` | ✅ | 42 | Interface complete |
| `IPFSServiceImpl.java` | ✅ | 145 | Contains Mock mode |
| `BlockchainService.java` | ✅ | 61 | Interface complete |
| `BlockchainServiceImpl.java` | ⚠️ | 79 | 4 methods logging only |
| `BlockchainProxyService.java` | ⚠️ | 79 | Missing 4 proxy methods |
| `WorkflowTaskService.java` | ⚠️ | 178 | 3 TODO methods |
| `ProjectListing.java` | ✅ | 74 | NFT fields added |
| `CCMarketPlace.java` | ✅ | 280 | Web3j Wrapper |

**Missing REST Controllers:**
- ❌ `ListingController` - Project management API
- ❌ `InvestmentController` - Investment API
- ❌ `AuctionController` - Auction API
- ❌ `WorkflowController` - Workflow API
- ❌ `AuthController` - Authentication API

#### 2.2.4 Frontend Layer - 0% Complete

| Module | Status | Notes |
|------|:----:|------|
| React Project | ❌ | Completely nonexistent |
| Page Components | ❌ | No pages |
| MetaMask Integration | ❌ | No wallet connection |
| API Calls | ❌ | No service calls |
| Routing System | ❌ | No route configuration |

---

## 3. Gap Analysis

### 3.1 Frontend Layer Gaps (Largest Gap)

#### 3.1.1 Project Infrastructure
- [ ] React + TypeScript project initialization
- [ ] Route configuration (React Router)
- [ ] State management (Redux Toolkit)
- [ ] API client (Axios)
- [ ] UI component library (Ant Design)
- [ ] Styling solution (Tailwind CSS / SCSS)

#### 3.1.2 Wallet Integration
- [ ] MetaMask connection component
- [ ] Wallet state management
- [ ] Network switching handling
- [ ] Transaction signing flow

#### 3.1.3 Page Components
- [ ] Home (Dashboard)
- [ ] Project list page (Listings)
- [ ] Project detail page (Listing Detail)
- [ ] Create project page (Create Listing)
- [ ] Investment page (Investment)
- [ ] Auction page (Auction)
- [ ] My investments page (My Investments)
- [ ] Admin panel (Admin Panel)

#### 3.1.4 Role Interfaces
- [ ] Admin management interface
- [ ] Investor investment interface
- [ ] Restorer interface
- [ ] Buyer interface

### 3.2 Backend REST API Gaps

- [ ] `GET /api/listings` - Get project list
- [ ] `GET /api/listings/{id}` - Get project details
- [ ] `POST /api/listings` - Create new project
- [ ] `PUT /api/listings/{id}` - Update project
- [ ] `POST /api/listings/{id}/verify` - Verify project
- [ ] `POST /api/listings/{id}/estimate` - Value estimation
- [ ] `POST /api/listings/{id}/invest` - Invest
- [ ] `POST /api/listings/{id}/assign-restorer` - Assign restorer
- [ ] `POST /api/listings/{id}/complete-restoration` - Complete restoration
- [ ] `POST /api/listings/{id}/post-auction` - Post for auction
- [ ] `POST /api/listings/{id}/bid` - Bid
- [ ] `POST /api/listings/{id}/finalize` - Finalize auction
- [ ] `GET /api/workflow/tasks` - Get pending tasks
- [ ] `POST /api/workflow/tasks/{id}/complete` - Complete task

### 3.3 Backend Service Layer Gaps

#### BlockchainProxyService Missing Methods:
- [ ] `updateRestorer(tokenId, restorer)`
- [ ] `markRestorationComplete(tokenId)`
- [ ] `setItemForSale(tokenId, price)`
- [ ] `transferToWinner(tokenId, winner)`

#### BlockchainServiceImpl Methods to Improve:
- [ ] `updateNFTRestorer()` - Currently logging only
- [ ] `markRestorationComplete()` - Currently logging only
- [ ] `setNFTAuctionLive()` - Currently logging only
- [ ] `transferNFTToWinner()` - Currently logging only

#### WorkflowTaskService Methods to Implement:
- [ ] `findTaskByNameAndListing(taskName, listingId)`
- [ ] `findListingByProject(projectAddress)`
- [ ] `findListingByTokenId(tokenId)`

### 3.4 Configuration Layer Gaps

- [ ] Frontend environment variable configuration
- [ ] CORS cross-origin configuration
- [ ] JWT authentication configuration (optional)

---

## 4. Design Solution

### 4.1 System Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           Frontend (React)                               │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐      │
│  │ Dashboard│ │ Listings │ │ Invest   │ │ Auction  │ │ Admin    │      │
│  └────┬─────┘ └────┬─────┘ └────┬─────┘ └────┬─────┘ └────┬─────┘      │
│       │            │            │            │            │             │
│  ┌────┴────────────┴────────────┴────────────┴────────────┴─────┐      │
│  │                    Redux Store + API Client                   │      │
│  └────┬─────────────────────────────────────────────────────────┘      │
│       │                                                                 │
│  ┌────┴─────┐                                                          │
│  │ MetaMask │ ←── Wallet Connection                                    │
│  └──────────┘                                                          │
└───────┬─────────────────────────────────────────────────────────────────┘
        │ REST API + WebSocket
        ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                        Backend (Spring Boot)                             │
│  ┌──────────────────────────────────────────────────────────────┐      │
│  │                     REST Controllers                          │      │
│  │  ListingController │ InvestmentController │ AuctionController │      │
│  └────────────────────────────┬─────────────────────────────────┘      │
│                               │                                         │
│  ┌────────────────────────────┴─────────────────────────────────┐      │
│  │                      Service Layer                            │      │
│  │  BlockchainService │ WorkflowTaskService │ NFTMetadataService │      │
│  └────────────────────────────┬─────────────────────────────────┘      │
│                               │                                         │
│  ┌────────────────────────────┴─────────────────────────────────┐      │
│  │              BlockchainProxyService (Admin Wallet)            │      │
│  │                    BlockchainEventListenerService             │      │
│  └────────────────────────────┬─────────────────────────────────┘      │
└───────────────────────────────┼─────────────────────────────────────────┘
                                │
        ┌───────────────────────┼───────────────────────┐
        ▼                       ▼                       ▼
┌──────────────┐       ┌──────────────┐       ┌──────────────┐
│   MySQL DB   │       │  JBPM Engine │       │   Ethereum   │
│              │       │              │       │  (Sepolia)   │
└──────────────┘       └──────────────┘       └──────┬───────┘
                                                     │
                                              ┌──────┴───────┐
                                              │ CCMarketPlace│
                                              │   Contract   │
                                              └──────────────┘
```

### 4.2 Frontend Design

#### 4.2.1 Project Structure

```
frontend/
├── public/
│   ├── index.html
│   └── favicon.ico
├── src/
│   ├── components/           # Common components
│   │   ├── common/
│   │   │   ├── Header.tsx
│   │   │   ├── Footer.tsx
│   │   │   ├── Sidebar.tsx
│   │   │   └── Loading.tsx
│   │   ├── wallet/
│   │   │   ├── ConnectWallet.tsx
│   │   │   └── WalletStatus.tsx
│   │   ├── listing/
│   │   │   ├── ListingCard.tsx
│   │   │   ├── ListingForm.tsx
│   │   │   └── ListingDetail.tsx
│   │   ├── investment/
│   │   │   ├── InvestForm.tsx
│   │   │   └── InvestorList.tsx
│   │   └── auction/
│   │       ├── BidForm.tsx
│   │       └── AuctionStatus.tsx
│   ├── pages/                # Page components
│   │   ├── Dashboard.tsx
│   │   ├── Listings.tsx
│   │   ├── ListingDetail.tsx
│   │   ├── CreateListing.tsx
│   │   ├── Investment.tsx
│   │   ├── Auction.tsx
│   │   ├── MyInvestments.tsx
│   │   └── AdminPanel.tsx
│   ├── store/                # Redux state management
│   │   ├── index.ts
│   │   ├── slices/
│   │   │   ├── authSlice.ts
│   │   │   ├── listingSlice.ts
│   │   │   ├── walletSlice.ts
│   │   │   └── workflowSlice.ts
│   │   └── api/
│   │       └── apiSlice.ts
│   ├── services/             # API services
│   │   ├── api.ts
│   │   ├── listingService.ts
│   │   ├── investmentService.ts
│   │   └── auctionService.ts
│   ├── hooks/                # Custom Hooks
│   │   ├── useWallet.ts
│   │   ├── useContract.ts
│   │   └── useWorkflow.ts
│   ├── utils/                # Utility functions
│   │   ├── format.ts
│   │   ├── constants.ts
│   │   └── web3.ts
│   ├── types/                # TypeScript types
│   │   ├── listing.ts
│   │   ├── investment.ts
│   │   └── auction.ts
│   ├── App.tsx
│   ├── index.tsx
│   └── routes.tsx
├── package.json
├── tsconfig.json
├── vite.config.ts
└── .env.example
```

#### 4.2.2 Page Design

| Page | Route | Role | Description |
|------|------|------|----------|
| Dashboard | `/` | All | Platform overview, statistics |
| Listings | `/listings` | All | Project list, filter/search |
| Listing Detail | `/listings/:id` | All | Project details, status display |
| Create Listing | `/listings/create` | Admin | Create new project |
| Investment | `/invest/:id` | Investor | Investment operation page |
| Auction | `/auction/:id` | Buyer | Auction bidding page |
| My Investments | `/my-investments` | Investor | My investment records |
| Admin Panel | `/admin` | Admin | Admin panel, task handling |
| Restorer Panel | `/restorer` | Restorer | Restoration task management |

#### 4.2.3 Core Component Design

**ConnectWallet.tsx** - Wallet connection component
```typescript
interface WalletState {
  address: string | null;
  chainId: number | null;
  isConnected: boolean;
  balance: string;
}

// Features: Connect MetaMask, display address, switch network
```

**ListingCard.tsx** - Project card component
```typescript
interface ListingCardProps {
  id: number;
  title: string;
  description: string;
  imageUrl: string;
  status: ListingStatus;
  valueEstimation: number;
  fundingProgress: number;
}
```

**InvestForm.tsx** - Investment form component
```typescript
interface InvestFormProps {
  listingId: number;
  minAmount: number;
  maxAmount: number;
  onSubmit: (amount: number) => Promise<void>;
}
```

### 4.3 REST API Design

#### 4.3.1 Listing API

| Method | Endpoint | Description | Request Body | Response |
|--------|----------|------|--------------|----------|
| GET | `/api/listings` | Get list | - | `List<ListingDTO>` |
| GET | `/api/listings/{id}` | Get details | - | `ListingDTO` |
| POST | `/api/listings` | Create project | `CreateListingRequest` | `ListingDTO` |
| PUT | `/api/listings/{id}` | Update project | `UpdateListingRequest` | `ListingDTO` |
| POST | `/api/listings/{id}/verify` | Verify (approve) | - | `ListingDTO` |
| POST | `/api/listings/{id}/reject` | Verify (reject) | `{reason}` | `ListingDTO` |
| POST | `/api/listings/{id}/estimate` | Value estimation | `{valueEst, repairEst}` | `ListingDTO` |

#### 4.3.2 Investment API

| Method | Endpoint | Description | Request Body | Response |
|--------|----------|------|--------------|----------|
| POST | `/api/listings/{id}/invest` | Invest | `{amount, walletAddress}` | `InvestmentDTO` |
| GET | `/api/investments/my` | My investments | - | `List<InvestmentDTO>` |

#### 4.3.3 Restoration API

| Method | Endpoint | Description | Request Body | Response |
|--------|----------|------|--------------|----------|
| POST | `/api/listings/{id}/assign-restorer` | Assign restorer | `{restorerAddress}` | `ListingDTO` |
| POST | `/api/listings/{id}/complete-restoration` | Complete restoration | - | `ListingDTO` |

#### 4.3.4 Auction API

| Method | Endpoint | Description | Request Body | Response |
|--------|----------|------|--------------|----------|
| POST | `/api/listings/{id}/post-auction` | Post for auction | `{price}` | `ListingDTO` |
| POST | `/api/listings/{id}/bid` | Bid | `{amount, walletAddress}` | `BidDTO` |
| POST | `/api/listings/{id}/finalize` | Finalize auction | `{winnerAddress}` | `ListingDTO` |

#### 4.3.5 Workflow API

| Method | Endpoint | Description | Request Body | Response |
|--------|----------|------|--------------|----------|
| GET | `/api/workflow/tasks` | Pending tasks | - | `List<TaskDTO>` |
| POST | `/api/workflow/tasks/{id}/complete` | Complete task | `{data}` | `TaskDTO` |

### 4.4 Backend Completion Design

#### 4.4.1 ListingController.java (New)

```java
@RestController
@RequestMapping("/api/listings")
public class ListingController {

    @GetMapping
    public List<ListingDTO> getListings();

    @GetMapping("/{id}")
    public ListingDTO getListing(@PathVariable Long id);

    @PostMapping
    public ListingDTO createListing(@RequestBody CreateListingRequest request);

    @PostMapping("/{id}/verify")
    public ListingDTO verifyListing(@PathVariable Long id);

    @PostMapping("/{id}/estimate")
    public ListingDTO estimateListing(@PathVariable Long id,
                                       @RequestBody EstimateRequest request);

    @PostMapping("/{id}/invest")
    public InvestmentDTO invest(@PathVariable Long id,
                                @RequestBody InvestRequest request);
}
```

#### 4.4.2 BlockchainProxyService Completion Methods

```java
// Methods to add
public TransactionReceipt updateRestorer(BigInteger tokenId, String restorer);
public TransactionReceipt markRestorationComplete(BigInteger tokenId);
public TransactionReceipt setItemForSale(BigInteger tokenId, BigInteger price);
public TransactionReceipt transferToWinner(BigInteger tokenId, String winner);
```

#### 4.4.3 WorkflowTaskService Completion Methods

```java
// Methods to implement
private Long findTaskByNameAndListing(String taskName, Long listingId) {
    // Query JBPM RuntimeDataService for tasks
}

private Long findListingByProject(String projectAddress) {
    return projectListingRepository.findByProjectAddress(projectAddress).getId();
}

private Long findListingByTokenId(Long tokenId) {
    return projectListingRepository.findByNftTokenId(tokenId).getId();
}
```

---

## 5. Implementation Steps

### 5.1 Overall Sequence

```
Phase-1 (Frontend Foundation) → Phase-2 (Backend API) → Phase-3 (Frontend Pages) → Phase-4 (Integration Testing)
```

### 5.2 Phase-1: Frontend Infrastructure (Highest Priority)

| Step | Task | Est. Lines | Dependencies |
|------|------|:--------:|------|
| P1-1 | Initialize React + Vite + TypeScript project | 50 | None |
| P1-2 | Configure Ant Design + Tailwind CSS | 30 | P1-1 |
| P1-3 | Configure Redux Toolkit | 80 | P1-1 |
| P1-4 | Configure React Router | 50 | P1-1 |
| P1-5 | Implement MetaMask connection Hook | 100 | P1-1 |
| P1-6 | Implement API client (Axios) | 60 | P1-1 |
| P1-7 | Create common layout components | 150 | P1-2 |

### 5.3 Phase-2: Backend API Completion

| Step | Task | Est. Lines | Dependencies |
|------|------|:--------:|------|
| P2-1 | Create ListingController | 200 | None |
| P2-2 | Create InvestmentController | 100 | None |
| P2-3 | Create AuctionController | 100 | None |
| P2-4 | Create WorkflowController | 80 | None |
| P2-5 | Complete BlockchainProxyService | 60 | None |
| P2-6 | Complete BlockchainServiceImpl | 40 | P2-5 |
| P2-7 | Complete WorkflowTaskService | 50 | None |
| P2-8 | Configure CORS | 20 | None |

### 5.4 Phase-3: Frontend Page Development

| Step | Task | Est. Lines | Dependencies |
|------|------|:--------:|------|
| P3-1 | Dashboard page | 150 | P1-7 |
| P3-2 | Listings list page | 200 | P1-7 |
| P3-3 | ListingDetail detail page | 250 | P3-2 |
| P3-4 | CreateListing create page | 200 | P1-7 |
| P3-5 | Investment page | 180 | P3-3 |
| P3-6 | Auction page | 180 | P3-3 |
| P3-7 | AdminPanel management page | 250 | P1-7 |
| P3-8 | MyInvestments page | 150 | P1-7 |

### 5.5 Phase-4: Integration Testing

| Step | Task | Dependencies |
|------|------|------|
| P4-1 | Frontend-backend integration | P2-8, P3-8 |
| P4-2 | End-to-end flow testing | P4-1 |
| P4-3 | Issue fixing | P4-2 |
| P4-4 | Demo script preparation | P4-3 |

---

## 6. Testing and Acceptance

### 6.1 End-to-End Acceptance Criteria

| Stage | Operation | Acceptance Criteria |
|:----:|------|----------|
| 1 | Create new project | ✅ Frontend form submission, database record created |
| 2 | Verify details | ✅ Admin approve/reject |
| 3 | Value estimation | ✅ On-chain mint dNFT, return tokenId |
| 4 | Bid Review | ✅ dNFT listed on market |
| 5 | Funding | ✅ Investment transaction on-chain success |
| 6 | Assign restorer | ✅ Restorer address written to NFT |
| 7 | Restoration complete | ✅ NFT status updated |
| 8 | Post auction | ✅ Set price, NFT transferable |
| 9 | Auction bidding | ✅ Bid record successful |
| 10 | Finalize auction | ✅ NFT transferred to buyer |

---

## 7. Risks and Dependencies

### 7.1 Risk Assessment

| Risk | Impact | Probability | Mitigation |
|------|:----:|:----:|----------|
| Long frontend development cycle | High | High | Use Ant Design to accelerate |
| MetaMask integration issues | Medium | Medium | Reference official documentation |
| Frontend-backend integration issues | Medium | Medium | Define clear API contract |
| CORS cross-origin issues | Low | High | Configure in advance |

### 7.2 External Dependencies

| Dependency | Type | Notes |
|--------|------|------|
| Infura | Service | Ethereum node |
| IPFS | Service | Distributed storage |
| Sepolia | Network | Test network |
| MetaMask | Plugin | Wallet connection |

---

## 8. Milestones

| Milestone | Stage | Acceptance Criteria |
|--------|------|----------|
| M1 | Phase-1 Complete | Frontend project runnable, wallet connectable |
| M2 | Phase-2 Complete | All backend APIs callable |
| M3 | Phase-3 Complete | All pages developed |
| M4 | Phase-4 Complete | End-to-end flow working |

---

## 9. Appendix

### 9.1 Estimated New Code Lines

| Module | File | Lines |
|------|------|:----:|
| **Frontend** | | |
| | Project config | 200 |
| | Common components | 400 |
| | Page components | 1500 |
| | Redux Store | 300 |
| | API services | 200 |
| | Hooks | 200 |
| **Frontend Subtotal** | | **2800** |
| **Backend** | | |
| | Controllers | 500 |
| | Service completion | 150 |
| | Configuration | 30 |
| **Backend Subtotal** | | **680** |
| **Total** | | **~3500** |

### 9.2 File List

**Files to Create:**

```
frontend/                        # Entire frontend project (new)
├── src/
│   ├── components/             # ~15 component files
│   ├── pages/                  # ~8 page files
│   ├── store/                  # ~5 state files
│   ├── services/               # ~4 service files
│   ├── hooks/                  # ~3 Hook files
│   └── types/                  # ~3 type files

server/src/main/java/.../
├── controller/
│   ├── ListingController.java      # New
│   ├── InvestmentController.java   # New
│   ├── AuctionController.java      # New
│   └── WorkflowController.java     # New
└── dto/
    ├── ListingDTO.java             # New
    ├── InvestmentDTO.java          # New
    └── CreateListingRequest.java   # New
```

**Files to Modify:**

```
server/src/main/java/.../
├── service/
│   ├── BlockchainProxyService.java   # Add 4 methods
│   ├── BlockchainServiceImpl.java    # Improve 4 methods
│   └── WorkflowTaskService.java      # Implement 3 methods
└── repository/
    └── ProjectListingRepository.java # Add query methods
```

### 9.3 Current Completion Summary

| Module | Completion | Notes |
|------|:------:|------|
| Smart Contracts | 95% | Mostly complete |
| JBPM Workflow | 90% | Mostly complete |
| Backend Services | 60% | Missing Controllers |
| Frontend | 0% | Completely missing |
| **Overall** | **~40%** | |

---

**Document Writing Complete** ✅

> This document is based on actual code inspection results from 2026-01-28
