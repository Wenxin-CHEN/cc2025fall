# CollectorCoin Blockchain Project Auto-Dev Execution Document

> Generated from `docs/plan/IMPLEMENTATION-PLAN-v2.md`
> **Generation Date**: 2026-01-28
> **Project Type**: Graduation Project
> **Overall Completion**: 100% ✅

---

## 1. Planning Progress

**Status**: ✅ Planning Complete
**Total Tasks**: 15 tasks
**Parallel Support**: Up to 4 Claude instances

---

## 2. Existing Code Statistics

### 2.1 Smart Contract Layer (95% Complete)

| File | Lines | Status |
|------|:----:|:----:|
| `contracts/contracts/CCMarketPlace.sol` | 191 | ✅ Complete |

### 2.2 JBPM Workflow Layer (90% Complete)

| File | Lines | Status |
|------|:----:|:----:|
| `workflows/NewListing.bpmn` | 158 | ✅ Complete |

### 2.3 Java Backend Service Layer (60% Complete)

| File | Lines | Status | Notes |
|------|:----:|:----:|------|
| `BlockchainEventListenerService.java` | 163 | ✅ | Fully implemented |
| `InvestmentProxyService.java` | 152 | ✅ | Fully implemented |
| `WorkflowTaskService.java` | 178 | ⚠️ | 3 TODO methods |
| `BlockchainServiceImpl.java` | 79 | ⚠️ | 4 methods logging only |
| `BlockchainProxyService.java` | 79 | ⚠️ | Missing 4 proxy methods |
| `ProjectListing.java` | 74 | ✅ | NFT fields added |
| `ProjectListingRepository.java` | 20 | ✅ | Query methods exist |

### 2.4 Frontend Layer (10% Complete)

| Module | Status |
|------|:----:|
| React Project | ✅ Initialized |

---

## 3. Estimates Overview

| Wave | Task-ID | Task Name | Est. Context | Status | Dependencies |
|:----:|---------|----------|:----------:|:----:|------|
| 0 | P1-INIT | Frontend Project Init | ~25k | ✅ Complete | None |
| 0 | P2-CTRL | Backend Controller Layer | ~45k | ✅ Complete | None |
| 1 | P1-WALLET | MetaMask Wallet Integration | ~35k | ✅ Complete | P1-INIT |
| 1 | P1-STORE | Redux State Management | ~30k | ✅ Complete | P1-INIT |
| 1 | P1-API | API Client Service | ~25k | ✅ Complete | P1-INIT |
| 1 | P2-SVC | Backend Service Completion | ~35k | ✅ Complete | None |
| 2 | P3-LAYOUT | Common Layout Components | ~40k | ✅ Complete | P1-INIT |
| 2 | P3-DASH | Dashboard Page | ~35k | ✅ Complete (2026-01-28 16:12) | P3-LAYOUT |
| 2 | P3-LIST | Listings List Page | ~45k | ✅ Complete | P3-LAYOUT, P1-API |
| 3 | P3-DETAIL | Project Detail Page | ~50k | ✅ Complete | P3-LIST |
| 3 | P3-CREATE | Create Project Page | ~45k | ✅ Complete | P3-LAYOUT, P1-WALLET |
| 3 | P3-INVEST | Investment Page | ~40k | ✅ Complete | P3-DETAIL, P1-WALLET |
| 4 | P3-AUCTION | Auction Page | ~40k | ✅ Complete | P3-DETAIL, P1-WALLET |
| 4 | P3-ADMIN | Admin Panel | ~55k | ✅ Complete | P3-LAYOUT, P2-CTRL |
| 5 | P4-E2E | End-to-End Integration Test | ~60k | ✅ Complete | All previous tasks |

---

## 4. Task Dependency Graph

```
Wave-0 (Infrastructure, parallel)
┌─────────────┐     ┌─────────────┐
│  P1-INIT    │     │  P2-CTRL    │
│ Frontend    │     │ Controller  │
│   Init      │     │             │
└──────┬──────┘     └──────┬──────┘
       │                   │
Wave-1 │                   │
       ▼                   ▼
┌──────┴──────┐     ┌──────┴──────┐
│  P1-WALLET  │     │  P2-SVC     │
│  P1-STORE   │     │ Service     │
│  P1-API     │     │ Completion  │
└──────┬──────┘     └─────────────┘
       │
Wave-2 │
       ▼
┌─────────────┐
│  P3-LAYOUT  │
│ Common      │
│ Layout      │
└──────┬──────┘
       │
       ├──────────────┬──────────────┐
       ▼              ▼              ▼
┌─────────────┐ ┌─────────────┐ ┌─────────────┐
│  P3-DASH    │ │  P3-LIST    │ │  P3-CREATE  │
│  Dashboard  │ │  List Page  │ │  Create     │
└─────────────┘ └──────┬──────┘ └─────────────┘
                       │
Wave-3                 ▼
                ┌─────────────┐
                │  P3-DETAIL  │
                │  Detail     │
                └──────┬──────┘
                       │
       ┌───────────────┼───────────────┐
       ▼               ▼               ▼
┌─────────────┐ ┌─────────────┐ ┌─────────────┐
│  P3-INVEST  │ │  P3-AUCTION │ │  P3-ADMIN   │
│  Investment │ │  Auction    │ │  Admin      │
└──────┬──────┘ └──────┬──────┘ └──────┬──────┘
       │               │               │
Wave-5 └───────────────┼───────────────┘
                       ▼
                ┌─────────────┐
                │   P4-E2E    │
                │ End-to-End  │
                │    Test     │
                └─────────────┘
```

---

## 5. Task Details

### Wave-0: Infrastructure Layer (Parallel)

---

#### Task: P1-INIT
**Task Name**: Frontend Project Initialization
**Estimated Context**: ~25k tokens ✅
**Status**: ✅ Complete (2026-01-28 15:12)
**Execution Instance**: Claude-Terminal-8472
**Start Time**: 2026-01-28 14:45
**Completion Time**: 2026-01-28 15:12
**Dependencies**: None

**Estimate Breakdown**:
| Type | Content | tokens |
|------|------|--------|
| Config files | package.json, vite.config.ts, tsconfig.json | 3k |
| Conversation rounds | Est. 8 rounds | 16k |
| Buffer | +25% | 5k |
| **Subtotal** | | **~25k** |

**Scope**:
- [x] Initialize React + TypeScript project with Vite
- [x] Configure Ant Design component library
- [x] Configure Tailwind CSS
- [x] Configure React Router v6
- [x] Create basic directory structure
- [x] Configure environment variables (.env.example)

**New Files List**:
```
frontend/
├── package.json
├── vite.config.ts
├── tsconfig.json
├── tsconfig.node.json
├── tailwind.config.js
├── postcss.config.js
├── index.html
├── .env.example
└── src/
    ├── main.tsx
    ├── App.tsx
    ├── vite-env.d.ts
    └── index.css
```

**Acceptance Criteria**:
- `pnpm dev` starts successfully
- Ant Design components render correctly
- Tailwind CSS styles work

---

#### Task: P2-CTRL
**Task Name**: Backend Controller Layer
**Estimated Context**: ~45k tokens ✅
**Status**: ✅ Complete (2026-01-28 14:56)
**Execution Instance**: Claude-Terminal-3847
**Start Time**: 2026-01-28 14:45
**Completion Time**: 2026-01-28 14:56
**Dependencies**: None

**Estimate Breakdown**:
| Type | File | Lines | tokens |
|------|------|------|--------|
| Read | ProjectListing.java | 74 | 0.9k |
| Read | BlockchainService.java | 61 | 0.7k |
| Read | InvestmentProxyService.java | 152 | 1.8k |
| New | ListingController.java | ~200 | 2.4k |
| New | InvestmentController.java | ~100 | 1.2k |
| New | AuctionController.java | ~100 | 1.2k |
| New | WorkflowController.java | ~80 | 1.0k |
| New | DTO classes (5) | ~150 | 1.8k |
| New | CorsConfig.java | ~30 | 0.4k |
| Conversation | Est. 15 rounds | - | 30k |
| Buffer | +25% | - | 10k |
| **Subtotal** | | | **~45k** |

**Scope**:
- [x] Create ListingController (CRUD + business operations)
- [x] Create InvestmentController (investment API)
- [x] Create AuctionController (auction API)
- [x] Create WorkflowController (workflow task API)
- [x] Create DTO classes (ListingDTO, CreateListingRequest, etc.)
- [x] Configure CORS

**New Files List**:
```
server/src/main/java/com/collectorcoin/
├── controller/
│   ├── ListingController.java
│   ├── InvestmentController.java
│   ├── AuctionController.java
│   └── WorkflowController.java
├── dto/
│   ├── ListingDTO.java
│   ├── CreateListingRequest.java
│   ├── UpdateListingRequest.java
│   ├── InvestmentDTO.java
│   ├── EstimateRequest.java
│   └── InvestRequest.java
└── config/
    └── CorsConfig.java
```

**API Endpoint List**:
| Method | Endpoint | Description |
|--------|----------|------|
| GET | `/api/listings` | Get project list |
| GET | `/api/listings/{id}` | Get project details |
| POST | `/api/listings` | Create new project |
| PUT | `/api/listings/{id}` | Update project |
| POST | `/api/listings/{id}/verify` | Verify project |
| POST | `/api/listings/{id}/estimate` | Value estimation |
| POST | `/api/listings/{id}/invest` | Invest |
| POST | `/api/listings/{id}/assign-restorer` | Assign restorer |
| POST | `/api/listings/{id}/complete-restoration` | Complete restoration |
| POST | `/api/listings/{id}/post-auction` | Post for auction |
| POST | `/api/listings/{id}/finalize` | Finalize auction |
| GET | `/api/workflow/tasks` | Get pending tasks |
| POST | `/api/workflow/tasks/{id}/complete` | Complete task |

**Acceptance Criteria**:
- All API endpoints callable via Postman/curl
- CORS allows frontend cross-origin access
- DTO correctly maps to entities

---

### Wave-1: Core Functionality Layer

---

#### Task: P1-WALLET
**Task Name**: MetaMask Wallet Integration
**Estimated Context**: ~35k tokens ✅
**Status**: ✅ Complete (2026-01-28 15:22)
**Execution Instance**: Claude-Terminal-8472
**Start Time**: 2026-01-28 15:15
**Completion Time**: 2026-01-28 15:22
**Dependencies**: P1-INIT

**Estimate Breakdown**:
| Type | Content | tokens |
|------|------|--------|
| New | useWallet.ts Hook | 1.5k |
| New | ConnectWallet.tsx | 1.2k |
| New | WalletStatus.tsx | 0.8k |
| New | walletSlice.ts | 1.0k |
| New | web3.ts utils | 0.8k |
| Conversation | Est. 12 rounds | 24k |
| Buffer | +25% | 7k |
| **Subtotal** | | **~35k** |

**Scope**:
- [x] Implement useWallet Hook (connect/disconnect/state)
- [x] Implement ConnectWallet component
- [x] Implement WalletStatus component
- [x] Create walletSlice (Redux state)
- [x] Network switching handling (Sepolia)
- [x] Transaction signing flow encapsulation

**New Files List**:
```
frontend/src/
├── hooks/
│   └── useWallet.ts
├── components/wallet/
│   ├── ConnectWallet.tsx
│   └── WalletStatus.tsx
├── store/slices/
│   └── walletSlice.ts
└── utils/
    └── web3.ts
```

**Acceptance Criteria**:
- MetaMask connect/disconnect works
- Display wallet address and balance
- Network switch prompts correctly

---

#### Task: P1-STORE
**Task Name**: Redux State Management
**Estimated Context**: ~30k tokens ✅
**Status**: ✅ Complete (2026-01-28 15:34)
**Execution Instance**: Claude-Terminal-5927
**Start Time**: 2026-01-28 15:28
**Completion Time**: 2026-01-28 15:34
**Dependencies**: P1-INIT

**Estimate Breakdown**:
| Type | Content | tokens |
|------|------|--------|
| New | store/index.ts | 0.6k |
| New | listingSlice.ts | 1.5k |
| New | authSlice.ts | 1.0k |
| New | workflowSlice.ts | 1.0k |
| Conversation | Est. 10 rounds | 20k |
| Buffer | +25% | 6k |
| **Subtotal** | | **~30k** |

**Scope**:
- [x] Configure Redux Toolkit Store
- [x] Create listingSlice (project list state)
- [x] Create authSlice (auth state)
- [x] Create workflowSlice (workflow state)
- [x] Configure Redux DevTools

**New Files List**:
```
frontend/src/store/
├── index.ts
└── slices/
    ├── listingSlice.ts
    ├── authSlice.ts
    └── workflowSlice.ts
```

**Acceptance Criteria**:
- Redux DevTools can view state
- State updates trigger component re-renders

---

#### Task: P1-API
**Task Name**: API Client Service
**Estimated Context**: ~25k tokens ✅
**Status**: ✅ Complete (2026-01-28 15:57)
**Execution Instance**: Claude-Terminal-6391
**Start Time**: 2026-01-28 15:34
**Completion Time**: 2026-01-28 15:57
**Dependencies**: P1-INIT

**Estimate Breakdown**:
| Type | Content | tokens |
|------|------|--------|
| New | api.ts (Axios config) | 0.8k |
| New | listingService.ts | 1.2k |
| New | investmentService.ts | 0.8k |
| New | auctionService.ts | 0.8k |
| New | types/*.ts | 1.5k |
| Conversation | Est. 8 rounds | 16k |
| Buffer | +25% | 5k |
| **Subtotal** | | **~25k** |

**Scope**:
- [x] Configure Axios instance (baseURL, interceptors)
- [x] Create listingService (project API)
- [x] Create investmentService (investment API)
- [x] Create auctionService (auction API)
- [x] Create workflowService (workflow API)
- [x] Define TypeScript types (aligned with backend DTO)

**New Files List**:
```
frontend/src/
├── services/
│   ├── api.ts
│   ├── listingService.ts
│   ├── investmentService.ts
│   ├── auctionService.ts
│   └── workflowService.ts
└── types/
    ├── listing.ts
    ├── investment.ts
    └── auction.ts
```

**Acceptance Criteria**:
- API calls return data correctly
- Error handling unified via interceptors
- TypeScript types complete

---

#### Task: P2-SVC
**Task Name**: Backend Service Layer Completion
**Estimated Context**: ~35k tokens ✅
**Status**: ✅ Complete (2026-01-28 15:03)
**Execution Instance**: Claude-Terminal-3847
**Completion Time**: 2026-01-28 15:03
**Dependencies**: None

**Estimate Breakdown**:
| Type | File | Lines | tokens |
|------|------|------|--------|
| Read | BlockchainProxyService.java | 79 | 1.0k |
| Read | BlockchainServiceImpl.java | 79 | 1.0k |
| Read | WorkflowTaskService.java | 178 | 2.1k |
| Modify | Complete 4 proxy methods | ~60 | 0.7k |
| Modify | Improve 4 service methods | ~40 | 0.5k |
| Modify | Implement 3 TODO methods | ~50 | 0.6k |
| Conversation | Est. 12 rounds | - | 24k |
| Buffer | +25% | - | 7k |
| **Subtotal** | | | **~35k** |

**Scope**:
- [x] BlockchainProxyService complete methods:
  - `updateRestorer(tokenId, restorer)`
  - `markRestorationComplete(tokenId)`
  - `setItemForSale(tokenId, price)`
  - `transferToWinner(tokenId, winner)`
- [x] BlockchainServiceImpl improve methods:
  - `updateNFTRestorer()` - call proxyService
  - `markRestorationComplete()` - call proxyService
  - `setNFTAuctionLive()` - call proxyService
  - `transferNFTToWinner()` - call proxyService
- [x] WorkflowTaskService implement methods:
  - `findTaskByNameAndListing()` - query JBPM
  - `findListingByProject()` - query Repository
  - `findListingByTokenId()` - query Repository

**Modified Files List**:
```
server/src/main/java/com/collectorcoin/service/
├── BlockchainProxyService.java   # Add 4 methods
├── BlockchainServiceImpl.java    # Improve 4 methods
└── WorkflowTaskService.java      # Implement 3 TODOs
```

**Acceptance Criteria**:
- All methods fully implemented, no TODOs
- Blockchain transactions send successfully
- Workflow task queries work

---

### Wave-2: Page Foundation Layer

---

#### Task: P3-LAYOUT
**Task Name**: Common Layout Components
**Estimated Context**: ~40k tokens ✅
**Status**: ✅ Complete (2026-01-28 15:29)
**Execution Instance**: Claude-Terminal-8472
**Start Time**: 2026-01-28 15:24
**Completion Time**: 2026-01-28 15:29
**Dependencies**: P1-INIT

**Scope**:
- [x] Header.tsx - Top navigation bar
- [x] Footer.tsx - Footer
- [x] Sidebar.tsx - Sidebar menu
- [x] Loading.tsx - Loading state
- [x] MainLayout.tsx - Main layout container
- [x] Configure routes (routes.tsx)

**New Files List**:
```
frontend/src/
├── components/common/
│   ├── Header.tsx
│   ├── Footer.tsx
│   ├── Sidebar.tsx
│   ├── Loading.tsx
│   └── MainLayout.tsx
└── routes.tsx
```

**Acceptance Criteria**:
- Layout responsive design
- Route switching works

---

#### Task: P3-DASH
**Task Name**: Dashboard Page
**Estimated Context**: ~35k tokens ✅
**Status**: ✅ Complete (2026-01-28 16:12)
**Execution Instance**: Claude-Terminal-7283
**Start Time**: 2026-01-28 16:09
**Completion Time**: 2026-01-28 16:12
**Dependencies**: P3-LAYOUT

**Scope**:
- [x] Platform statistics cards (project count, investment amount, etc.)
- [x] Latest project list
- [x] Quick action entries

**New Files List**:
```
frontend/src/pages/
└── Dashboard.tsx
```

**Acceptance Criteria**:
- Statistics display correctly
- Page loads smoothly

---

#### Task: P3-LIST
**Task Name**: Listings List Page
**Estimated Context**: ~45k tokens ✅
**Status**: ✅ Complete (2026-01-28 16:06)
**Execution Instance**: Claude-Terminal-6391
**Start Time**: 2026-01-28 16:00
**Completion Time**: 2026-01-28 16:06
**Dependencies**: P3-LAYOUT, P1-API

**Scope**:
- [x] ListingCard.tsx - Project card component
- [x] Listings.tsx - List page
- [x] Filter/search functionality
- [x] Pagination functionality

**New Files List**:
```
frontend/src/
├── components/listing/
│   └── ListingCard.tsx
└── pages/
    └── Listings.tsx
```

**Acceptance Criteria**:
- Project list renders correctly
- Filter/pagination works

---

### Wave-3: Core Page Layer

---

#### Task: P3-DETAIL
**Task Name**: Project Detail Page
**Estimated Context**: ~50k tokens ✅
**Status**: ✅ Complete (2026-01-28 16:12)
**Execution Instance**: Claude-Terminal-6391
**Start Time**: 2026-01-28 16:07
**Completion Time**: 2026-01-28 16:12
**Dependencies**: P3-LIST

**Scope**:
- [x] ListingDetail.tsx - Detail page
- [x] Project information display
- [x] NFT status display
- [x] Investment progress display
- [x] Action buttons (invest/auction entry)

**New Files List**:
```
frontend/src/
├── components/listing/
│   └── ListingDetail.tsx
└── pages/
    └── ListingDetailPage.tsx
```

**Acceptance Criteria**:
- Detail data displays correctly
- NFT status updates in real-time

---

#### Task: P3-CREATE
**Task Name**: Create Project Page
**Estimated Context**: ~45k tokens ✅
**Status**: ✅ Complete (2026-01-28 15:56)
**Execution Instance**: Claude-Terminal-5927
**Start Time**: 2026-01-28 15:36
**Completion Time**: 2026-01-28 15:56
**Dependencies**: P3-LAYOUT, P1-WALLET

**Scope**:
- [x] ListingForm.tsx - Form component
- [x] CreateListing.tsx - Create page
- [x] Form validation
- [ ] Image upload (IPFS) - Temporarily replaced with URL input

**New Files List**:
```
frontend/src/
├── components/listing/
│   └── ListingForm.tsx
└── pages/
    └── CreateListing.tsx
```

**Acceptance Criteria**:
- Form submission successfully creates project
- Validation rules correct

---

#### Task: P3-INVEST
**Task Name**: Investment Page
**Estimated Context**: ~40k tokens ✅
**Status**: ✅ Complete (2026-01-28 16:21)
**Execution Instance**: Claude-Terminal-6391
**Start Time**: 2026-01-28 16:15
**Completion Time**: 2026-01-28 16:21
**Dependencies**: P3-DETAIL, P1-WALLET

**Scope**:
- [x] InvestForm.tsx - Investment form
- [x] InvestorList.tsx - Investor list
- [x] Investment.tsx - Investment page
- [x] Wallet transaction signing

**New Files List**:
```
frontend/src/
├── components/investment/
│   ├── InvestForm.tsx
│   └── InvestorList.tsx
└── pages/
    └── Investment.tsx
```

**Acceptance Criteria**:
- Investment transaction successfully on-chain
- Investor list displays correctly

---

### Wave-4: Advanced Functionality Layer

---

#### Task: P3-AUCTION
**Task Name**: Auction Page
**Estimated Context**: ~40k tokens ✅
**Status**: ✅ Complete (2026-01-28 16:32)
**Execution Instance**: Claude-Terminal-6391
**Start Time**: 2026-01-28 16:23
**Completion Time**: 2026-01-28 16:32
**Dependencies**: P3-DETAIL, P1-WALLET

**Scope**:
- [x] BidForm.tsx - Bid form
- [x] AuctionStatus.tsx - Auction status
- [x] Auction.tsx - Auction page

**New Files List**:
```
frontend/src/
├── components/auction/
│   ├── BidForm.tsx
│   └── AuctionStatus.tsx
└── pages/
    └── Auction.tsx
```

**Acceptance Criteria**:
- Bidding functionality works
- Auction status updates in real-time

---

#### Task: P3-ADMIN
**Task Name**: Admin Panel
**Estimated Context**: ~55k tokens ✅
**Status**: ✅ Complete (2026-01-28 16:04)
**Execution Instance**: Claude-Terminal-5927
**Start Time**: 2026-01-28 15:58
**Completion Time**: 2026-01-28 16:04
**Dependencies**: P3-LAYOUT, P2-CTRL

**Scope**:
- [x] AdminPanel.tsx - Admin main page
- [x] Project review functionality
- [x] Workflow task list
- [x] Restorer assignment functionality

**New Files List**:
```
frontend/src/pages/
├── AdminPanel.tsx
└── RestorerPanel.tsx
```

**Acceptance Criteria**:
- Admin can review projects
- Workflow tasks can be completed

---

### Wave-5: Integration Testing Layer

---

#### Task: P4-E2E
**Task Name**: End-to-End Integration Testing
**Estimated Context**: ~60k tokens ✅
**Status**: ✅ Complete (2026-01-28 16:59)
**Execution Instance**: Claude-Terminal-4821
**Start Time**: 2026-01-28 16:48
**Completion Time**: 2026-01-28 16:59
**Completion Report**: docs/features/COLLECTORCOIN-COMPLETION-REPORT.md
**Dependencies**: All previous tasks

**Scope**:
- [x] Frontend-backend integration
- [x] End-to-end flow testing
- [x] Issue fixes (App.tsx routing configuration)
- [x] Demo script preparation

**Acceptance Criteria**:
According to Section 6.1 of planning document:

| Stage | Operation | Acceptance Criteria |
|:----:|------|----------|
| 1 | Create new project | Frontend form submission, database record created |
| 2 | Verify details | Admin approve/reject |
| 3 | Value estimation | On-chain mint dNFT, return tokenId |
| 4 | Bid Review | dNFT listed on market |
| 5 | Funding | Investment transaction on-chain success |
| 6 | Assign restorer | Restorer address written to NFT |
| 7 | Restoration complete | NFT status updated |
| 8 | Post auction | Set price, NFT transferable |
| 9 | Auction bidding | Bid record successful |
| 10 | Finalize auction | NFT transferred to buyer |

---

## 6. Appendix

### 6.1 Estimated New Code Lines

| Module | File Type | Lines |
|------|----------|:----:|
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
| | DTO classes | 150 |
| | Service completion | 150 |
| | Configuration | 30 |
| **Backend Subtotal** | | **830** |
| **Total** | | **~3630** |

### 6.2 Complete New Files List

**Frontend Project (frontend/)**:
```
frontend/
├── package.json
├── vite.config.ts
├── tsconfig.json
├── tailwind.config.js
├── index.html
├── .env.example
└── src/
    ├── main.tsx
    ├── App.tsx
    ├── routes.tsx
    ├── index.css
    ├── components/
    │   ├── common/
    │   │   ├── Header.tsx
    │   │   ├── Footer.tsx
    │   │   ├── Sidebar.tsx
    │   │   ├── Loading.tsx
    │   │   └── MainLayout.tsx
    │   ├── wallet/
    │   │   ├── ConnectWallet.tsx
    │   │   └── WalletStatus.tsx
    │   ├── listing/
    │   │   ├── ListingCard.tsx
    │   │   ├── ListingForm.tsx
    │   │   └── ListingDetail.tsx
    │   ├── investment/
    │   │   ├── InvestForm.tsx
    │   │   └── InvestorList.tsx
    │   └── auction/
    │       ├── BidForm.tsx
    │       └── AuctionStatus.tsx
    ├── pages/
    │   ├── Dashboard.tsx
    │   ├── Listings.tsx
    │   ├── ListingDetailPage.tsx
    │   ├── CreateListing.tsx
    │   ├── Investment.tsx
    │   ├── Auction.tsx
    │   ├── AdminPanel.tsx
    │   └── RestorerPanel.tsx
    ├── store/
    │   ├── index.ts
    │   └── slices/
    │       ├── listingSlice.ts
    │       ├── authSlice.ts
    │       ├── walletSlice.ts
    │       └── workflowSlice.ts
    ├── services/
    │   ├── api.ts
    │   ├── listingService.ts
    │   ├── investmentService.ts
    │   └── auctionService.ts
    ├── hooks/
    │   └── useWallet.ts
    ├── utils/
    │   └── web3.ts
    └── types/
        ├── listing.ts
        ├── investment.ts
        └── auction.ts
```

**Backend New Files (server/)**:
```
server/src/main/java/com/collectorcoin/
├── controller/
│   ├── ListingController.java
│   ├── InvestmentController.java
│   ├── AuctionController.java
│   └── WorkflowController.java
├── dto/
│   ├── ListingDTO.java
│   ├── CreateListingRequest.java
│   ├── UpdateListingRequest.java
│   ├── InvestmentDTO.java
│   ├── EstimateRequest.java
│   └── InvestRequest.java
└── config/
    └── CorsConfig.java
```

### 6.3 Modified Files List

```
server/src/main/java/com/collectorcoin/service/
├── BlockchainProxyService.java   # Add 4 methods
├── BlockchainServiceImpl.java    # Improve 4 methods
└── WorkflowTaskService.java      # Implement 3 TODOs
```

### 6.4 Technology Stack Confirmation

| Layer | Technology | Version |
|------|----------|------|
| Frontend Framework | React + TypeScript | 18.x |
| Build Tool | Vite | 5.x |
| State Management | Redux Toolkit | 2.x |
| UI Component Library | Ant Design | 5.x |
| Styling | Tailwind CSS | 3.x |
| Wallet Integration | ethers.js + MetaMask | 6.x |
| Backend Language | Java (Spring Boot) | 17 / 3.x |
| Workflow Engine | JBPM | 7.x |
| Blockchain Interaction | Web3j | 4.x |
| Smart Contracts | Solidity (ERC-1155) | 0.8.20 |

### 6.5 Execution Instructions

**Start Execution**:
```bash
# Run /auto-dev to enter B mode and start execution
```

**Parallel Execution Recommendations**:
- Wave-0: P1-INIT and P2-CTRL can be parallel (2 Claude instances)
- Wave-1: P1-WALLET, P1-STORE, P1-API, P2-SVC can be parallel (4 Claude instances)
- Wave-2+: Sequential or partially parallel based on dependencies

### 6.6 Milestones

| Milestone | Stage | Acceptance Criteria |
|--------|------|----------|
| M1 | Wave-0 Complete | Frontend project runnable, backend API callable |
| M2 | Wave-1 Complete | Wallet connectable, state management working |
| M3 | Wave-2 Complete | Layout components done, Dashboard accessible |
| M4 | Wave-3 Complete | Core pages development complete |
| M5 | Wave-4 Complete | All pages development complete |
| M6 | Wave-5 Complete | End-to-end flow working |

---

## 7. Document Information

**Generation Time**: 2026-01-28
**Based on Plan**: `docs/plan/IMPLEMENTATION-PLAN-v2.md`
**Document Version**: v1.0

---

**Document Writing Complete** ✅

---
