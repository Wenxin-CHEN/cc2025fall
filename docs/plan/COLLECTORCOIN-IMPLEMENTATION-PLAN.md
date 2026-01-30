# CollectorCoin Blockchain Project Implementation Plan

> **Project Type**: Graduation Project
> **Document Version**: v1.0
> **Created Date**: 2026-01-28
> **Status**: Pending Review

---

## 1. Background and Objectives

### 1.1 Business Background

CollectorCoin is a blockchain-based collectibles investment platform that tokenizes restoration projects for physical collectibles (such as classic cars) into dynamic NFTs (dNFT), enabling decentralized management of the entire investment, restoration, and auction process.

### 1.2 Project Objectives

| Objective | Description | Acceptance Criteria |
|-----------|-------------|---------------------|
| NFT Tokenization | Implement dNFT tokenization for collectibles projects | Successfully mint dNFT and return tokenId |
| Lifecycle Management | Build complete investment-restoration-auction lifecycle | End-to-end process can be demonstrated |
| Workflow Automation | Automate business processes through JBPM | Human Tasks can be completed by TaskService |
| Transaction Transparency | Ensure transaction transparency and immutability through smart contracts | All events trigger correctly and can be monitored |

### 1.3 Launch Criteria

- [ ] End-to-end demo process runs completely (~15-20 minutes)
- [ ] All smart contract functions pass unit tests
- [ ] JBPM workflow flows completely from New Listing to Auction Review
- [ ] Event listening delay < 30 seconds
- [ ] NFT metadata conforms to OpenSea standards

---

## 2. Current Status

### 2.1 Project Structure (Planned)

```
collectorcoin/
├── server/                              # Spring Boot backend
│   └── src/main/java/com/collectorcoin/
│       ├── config/
│       │   └── Web3jConfig.java         # Web3j configuration class
│       ├── service/
│       │   ├── BlockchainService.java   # Blockchain service interface (needs expansion)
│       │   ├── BlockchainServiceImpl.java # Blockchain service implementation (needs expansion)
│       │   ├── BlockchainEventListenerService.java # [NEW] Event listener
│       │   ├── BlockchainProxyService.java # [NEW] Proxy service
│       │   ├── InvestmentProxyService.java # [NEW] Investment proxy
│       │   ├── NFTMetadataService.java  # [NEW] Metadata service
│       │   └── IPFSService.java         # [NEW] IPFS service
│       ├── model/
│       │   ├── ProjectListing.java      # Project entity (needs expansion)
│       │   ├── NFTMetadata.java         # [NEW] NFT metadata model
│       │   └── Attribute.java           # [NEW] Attribute model
│       └── repository/
│           └── ProjectListingRepository.java # Project repository
├── contracts/                           # Solidity smart contracts
│   ├── CCToken.sol                      # Token contract
│   ├── Factory.sol                      # Factory contract
│   ├── ProjectToken.sol                 # Project token contract
│   └── CCMarketPlace.sol                # Marketplace contract (needs major expansion)
├── workflows/                           # JBPM workflows
│   └── NewListing.bpmn                  # New project workflow (needs modification)
└── resources/
    └── application.properties           # Configuration file (needs expansion)
```

### 2.2 Existing Core Files (To Be Created/Expanded)

| File Path | Status | Description |
|-----------|--------|-------------|
| `server/.../BlockchainService.java` | Needs expansion | Add 7 NFT-related methods |
| `server/.../BlockchainServiceImpl.java` | Needs expansion | Implement new interface methods |
| `server/.../ProjectListing.java` | Needs expansion | Add 4 NFT fields |
| `contracts/CCMarketPlace.sol` | Needs major expansion | Add dNFT full lifecycle management |
| `workflows/NewListing.bpmn` | Needs modification | Add 6 Human Task nodes |
| `resources/application.properties` | Needs expansion | Add blockchain/IPFS configuration |

---

## 3. Gaps

### 3.1 Smart Contract Layer Gaps

- [ ] Missing `mintDNFT()` function - mint dynamic NFT
- [ ] Missing `launchDNFT()` function - launch NFT to marketplace
- [ ] Missing `addInvestor()` function - record investor information
- [ ] Missing `updateRestorer()` function - update restorer
- [ ] Missing `markRestorationComplete()` function - mark restoration complete
- [ ] Missing `setItemForSale()` function - set auction price and unpause
- [ ] Missing `transferToWinner()` function - transfer NFT to buyer
- [ ] Missing 8 on-chain event definitions

### 3.2 JBPM Workflow Layer Gaps

- [ ] Missing `WaitForNFTMinting` Human Task node
- [ ] Missing `WaitForInvestmentConfirm` Human Task node
- [ ] Missing `WaitForRestorationAssign` Human Task node
- [ ] Missing `WaitForRestorationComplete` Human Task node
- [ ] Missing `WaitForItemPost` Human Task node
- [ ] Missing `WaitForNFTTransfer` Human Task node
- [ ] Bid Review node position needs adjustment to before Funding

### 3.3 Java Backend Service Layer Gaps

- [ ] Missing `BlockchainEventListenerService` - on-chain event listening service
- [ ] Missing `BlockchainProxyService` - Admin wallet proxy service
- [ ] Missing `InvestmentProxyService` - investment proxy service
- [ ] Missing `NFTMetadataService` - NFT metadata management service
- [ ] Missing `IPFSService` - IPFS interaction service
- [ ] `BlockchainService` interface missing 7 NFT-related methods
- [ ] `ProjectListing` entity missing 4 NFT fields

### 3.4 Configuration Layer Gaps

- [ ] Missing blockchain node URL configuration
- [ ] Missing smart contract address configuration
- [ ] Missing Admin wallet private key configuration
- [ ] Missing IPFS API/Gateway configuration
- [ ] Missing NFT metadata base configuration

---

## 4. Design and Integration Plan

### 4.1 Smart Contract Design

#### 4.1.1 CCMarketPlace.sol Extension

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.19;

import "@openzeppelin/contracts/token/ERC1155/ERC1155.sol";
import "@openzeppelin/contracts/access/Ownable.sol";
import "@openzeppelin/contracts/security/Pausable.sol";

contract CCMarketPlace is ERC1155, Ownable, Pausable {

    // ============ State Variables ============
    uint256 private _tokenIdCounter;

    struct DNFTData {
        address projectAddress;
        uint256 valueEstimation;
        uint256 repairEstimation;
        string metadataURI;
        uint8 status;           // 0=Created, 1=Launched, 2=Funded, 3=Restoring, 4=Completed, 5=ForSale, 6=Sold
        address restorer;
        uint256 auctionPrice;
        bool transferable;
        address[] investors;
        mapping(address => uint256) investorAmounts;
    }

    mapping(uint256 => DNFTData) private _dnftData;

    // ============ Events ============
    event DNFTCreated(uint256 indexed tokenId, address indexed projectAddress, address admin);
    event DNFTLaunched(uint256 indexed tokenId);
    event InvestorAdded(uint256 indexed tokenId, address investor, uint256 amount);
    event RestorerUpdated(uint256 indexed tokenId, address restorer);
    event RestorationCompleted(uint256 indexed tokenId);
    event ItemPosted(uint256 indexed tokenId, uint256 price);
    event NFTTransferred(uint256 indexed tokenId, address winner);
    event MetadataUpdated(uint256 indexed tokenId, string metadataURI);

    // ============ Core Functions ============

    /**
     * @dev Mint a new dNFT for a project
     * @param projectAddress The address of the project
     * @param valueEst Value estimation in wei
     * @param repairEst Repair cost estimation in wei
     * @param metadataURI IPFS URI for metadata
     * @return tokenId The ID of the newly minted token
     */
    function mintDNFT(
        address projectAddress,
        uint256 valueEst,
        uint256 repairEst,
        string memory metadataURI
    ) external onlyOwner returns (uint256) {
        uint256 tokenId = _tokenIdCounter++;

        DNFTData storage data = _dnftData[tokenId];
        data.projectAddress = projectAddress;
        data.valueEstimation = valueEst;
        data.repairEstimation = repairEst;
        data.metadataURI = metadataURI;
        data.status = 0; // Created
        data.transferable = false;

        _mint(msg.sender, tokenId, 1, "");

        emit DNFTCreated(tokenId, projectAddress, msg.sender);
        return tokenId;
    }

    /**
     * @dev Launch dNFT in marketplace
     */
    function launchDNFT(uint256 tokenId) external onlyOwner {
        require(_dnftData[tokenId].status == 0, "Invalid status");
        _dnftData[tokenId].status = 1; // Launched
        emit DNFTLaunched(tokenId);
    }

    /**
     * @dev Add investor to dNFT
     */
    function addInvestor(
        uint256 tokenId,
        address investor,
        uint256 amount
    ) external onlyOwner {
        DNFTData storage data = _dnftData[tokenId];
        require(data.status == 1 || data.status == 2, "Not in funding phase");

        if (data.investorAmounts[investor] == 0) {
            data.investors.push(investor);
        }
        data.investorAmounts[investor] += amount;
        data.status = 2; // Funded

        emit InvestorAdded(tokenId, investor, amount);
    }

    /**
     * @dev Update restorer address
     */
    function updateRestorer(uint256 tokenId, address restorer) external onlyOwner {
        require(_dnftData[tokenId].status == 2, "Not funded yet");
        _dnftData[tokenId].restorer = restorer;
        _dnftData[tokenId].status = 3; // Restoring
        emit RestorerUpdated(tokenId, restorer);
    }

    /**
     * @dev Mark restoration as complete
     */
    function markRestorationComplete(uint256 tokenId) external onlyOwner {
        require(_dnftData[tokenId].status == 3, "Not in restoration");
        _dnftData[tokenId].status = 4; // Completed
        emit RestorationCompleted(tokenId);
    }

    /**
     * @dev Set item for sale with price and enable transfer
     */
    function setItemForSale(uint256 tokenId, uint256 price) external onlyOwner {
        require(_dnftData[tokenId].status == 4, "Restoration not complete");
        _dnftData[tokenId].auctionPrice = price;
        _dnftData[tokenId].transferable = true;
        _dnftData[tokenId].status = 5; // ForSale
        emit ItemPosted(tokenId, price);
    }

    /**
     * @dev Transfer NFT to auction winner
     */
    function transferToWinner(uint256 tokenId, address winner) external onlyOwner {
        require(_dnftData[tokenId].status == 5, "Not for sale");
        require(_dnftData[tokenId].transferable, "Transfer not allowed");

        address currentOwner = owner();
        _safeTransferFrom(currentOwner, winner, tokenId, 1, "");
        _dnftData[tokenId].status = 6; // Sold
        _dnftData[tokenId].transferable = false;

        emit NFTTransferred(tokenId, winner);
    }

    /**
     * @dev Update metadata URI
     */
    function updateMetadataURI(uint256 tokenId, string memory newURI) external onlyOwner {
        _dnftData[tokenId].metadataURI = newURI;
        emit MetadataUpdated(tokenId, newURI);
    }

    // ============ View Functions ============

    function getDNFTData(uint256 tokenId) external view returns (
        address projectAddress,
        uint256 valueEstimation,
        uint256 repairEstimation,
        string memory metadataURI,
        uint8 status,
        address restorer,
        uint256 auctionPrice,
        bool transferable
    ) {
        DNFTData storage data = _dnftData[tokenId];
        return (
            data.projectAddress,
            data.valueEstimation,
            data.repairEstimation,
            data.metadataURI,
            data.status,
            data.restorer,
            data.auctionPrice,
            data.transferable
        );
    }

    function getInvestors(uint256 tokenId) external view returns (address[] memory) {
        return _dnftData[tokenId].investors;
    }

    function getInvestorAmount(uint256 tokenId, address investor) external view returns (uint256) {
        return _dnftData[tokenId].investorAmounts[investor];
    }
}
```

### 4.2 Java Backend Service Design

#### 4.2.1 BlockchainService Interface Extension

**File Path**: `server/src/main/java/com/collectorcoin/service/BlockchainService.java`

```java
public interface BlockchainService {

    // ============ Existing Methods ============
    // ... (retain existing methods)

    // ============ New NFT Methods ============

    /**
     * Mint a new dNFT for a project
     * @param projectAddress Project contract address
     * @param valueEst Value estimation in wei
     * @param repairEst Repair cost estimation in wei
     * @param metadataURI IPFS metadata URI
     * @return tokenId The minted token ID
     */
    Long mintDNFT(String projectAddress, BigInteger valueEst,
                  BigInteger repairEst, String metadataURI);

    /**
     * Launch dNFT in marketplace
     * @param tokenId The token ID to launch
     */
    void launchDNFT(Long tokenId);

    /**
     * Add investor information to NFT
     * @param tokenId The token ID
     * @param investorAddress Investor wallet address
     * @param amount Investment amount in wei
     */
    void addNFTInvestor(Long tokenId, String investorAddress, BigInteger amount);

    /**
     * Update NFT status
     * @param tokenId The token ID
     * @param status New status code (0-6)
     */
    void updateNFTStatus(Long tokenId, int status);

    /**
     * Update restorer address
     * @param tokenId The token ID
     * @param restorerAddress Restorer wallet address
     */
    void updateNFTRestorer(Long tokenId, String restorerAddress);

    /**
     * Set NFT for auction with price
     * @param tokenId The token ID
     * @param auctionPrice Auction price in wei
     */
    void setNFTAuctionLive(Long tokenId, BigInteger auctionPrice);

    /**
     * Update NFT metadata URI
     * @param tokenId The token ID
     * @param newURI New IPFS metadata URI
     */
    void updateNFTMetadataURI(Long tokenId, String newURI);

    /**
     * Transfer NFT to auction winner
     * @param tokenId The token ID
     * @param winnerAddress Winner wallet address
     */
    void transferNFTToWinner(Long tokenId, String winnerAddress);
}
```

#### 4.2.2 BlockchainProxyService (Admin Wallet Proxy)

**File Path**: `server/src/main/java/com/collectorcoin/service/BlockchainProxyService.java`

```java
@Service
public class BlockchainProxyService {

    private static final Logger logger = LoggerFactory.getLogger(BlockchainProxyService.class);

    @Value("${blockchain.admin.private-key}")
    private String adminPrivateKey;

    @Value("${blockchain.node.url}")
    private String nodeUrl;

    @Value("${blockchain.contract.marketplace.address}")
    private String marketplaceAddress;

    private Web3j web3j;
    private Credentials adminCredentials;

    @PostConstruct
    public void init() {
        web3j = Web3j.build(new HttpService(nodeUrl));
        adminCredentials = Credentials.create(adminPrivateKey);
        logger.info("BlockchainProxyService initialized with admin address: {}",
            adminCredentials.getAddress());
    }

    /**
     * Execute contract function as admin (admin pays gas)
     */
    public TransactionReceipt executeAsAdmin(Function function) throws Exception {
        String encodedFunction = FunctionEncoder.encode(function);

        BigInteger nonce = web3j.ethGetTransactionCount(
            adminCredentials.getAddress(), DefaultBlockParameterName.LATEST)
            .send().getTransactionCount();

        BigInteger gasPrice = web3j.ethGasPrice().send().getGasPrice();
        BigInteger gasLimit = BigInteger.valueOf(500000);

        RawTransaction rawTx = RawTransaction.createTransaction(
            nonce, gasPrice, gasLimit, marketplaceAddress, encodedFunction);

        byte[] signedTx = TransactionEncoder.signMessage(rawTx, adminCredentials);
        String hexValue = Numeric.toHexString(signedTx);

        EthSendTransaction ethSendTx = web3j.ethSendRawTransaction(hexValue).send();

        if (ethSendTx.hasError()) {
            throw new RuntimeException("Transaction failed: " + ethSendTx.getError().getMessage());
        }

        String txHash = ethSendTx.getTransactionHash();
        logger.info("Transaction sent: {}", txHash);

        // Wait for receipt
        TransactionReceipt receipt = waitForReceipt(txHash);
        logger.info("Transaction confirmed in block: {}", receipt.getBlockNumber());

        return receipt;
    }

    private TransactionReceipt waitForReceipt(String txHash) throws Exception {
        int attempts = 0;
        int maxAttempts = 40; // ~2 minutes with 3s interval

        while (attempts < maxAttempts) {
            EthGetTransactionReceipt receiptResponse =
                web3j.ethGetTransactionReceipt(txHash).send();

            if (receiptResponse.getTransactionReceipt().isPresent()) {
                return receiptResponse.getTransactionReceipt().get();
            }

            Thread.sleep(3000);
            attempts++;
        }

        throw new RuntimeException("Transaction receipt not found after " + maxAttempts + " attempts");
    }

    public Web3j getWeb3j() {
        return web3j;
    }

    public String getMarketplaceAddress() {
        return marketplaceAddress;
    }
}
```

#### 4.2.3 BlockchainEventListenerService (Event Listener)

**File Path**: `server/src/main/java/com/collectorcoin/service/BlockchainEventListenerService.java`

```java
@Service
public class BlockchainEventListenerService {

    private static final Logger logger = LoggerFactory.getLogger(BlockchainEventListenerService.class);

    @Autowired
    private Web3j web3j;

    @Autowired
    private TaskService taskService;

    @Autowired
    private ProjectListingRepository projectListingRepository;

    @Value("${blockchain.contract.marketplace.address}")
    private String marketplaceAddress;

    private Disposable subscription;

    @PostConstruct
    public void startListening() {
        logger.info("Starting blockchain event listener...");

        EthFilter filter = new EthFilter(
            DefaultBlockParameterName.LATEST,
            DefaultBlockParameterName.LATEST,
            marketplaceAddress
        );

        subscription = web3j.ethLogFlowable(filter)
            .subscribe(
                this::handleLog,
                error -> {
                    logger.error("Event listener error: {}", error.getMessage());
                    reconnect();
                }
            );

        logger.info("Blockchain event listener started");
    }

    private void handleLog(Log log) {
        String eventSignature = log.getTopics().get(0);

        // Route to appropriate handler based on event signature
        if (eventSignature.equals(DNFT_CREATED_SIGNATURE)) {
            handleDNFTCreated(log);
        } else if (eventSignature.equals(INVESTOR_ADDED_SIGNATURE)) {
            handleInvestorAdded(log);
        } else if (eventSignature.equals(RESTORER_UPDATED_SIGNATURE)) {
            handleRestorerUpdated(log);
        } else if (eventSignature.equals(RESTORATION_COMPLETED_SIGNATURE)) {
            handleRestorationCompleted(log);
        } else if (eventSignature.equals(ITEM_POSTED_SIGNATURE)) {
            handleItemPosted(log);
        } else if (eventSignature.equals(NFT_TRANSFERRED_SIGNATURE)) {
            handleNFTTransferred(log);
        }
    }

    private void handleDNFTCreated(Log log) {
        Long tokenId = extractTokenId(log);
        String projectAddress = extractProjectAddress(log);

        ProjectListing listing = projectListingRepository.findByProjectAddress(projectAddress);
        if (listing != null) {
            listing.setNftTokenId(tokenId);
            listing.setNftMinted(true);
            projectListingRepository.save(listing);

            completeWaitTask(listing.getProcessId(), "WaitForNFTMinting",
                Map.of("tokenId", tokenId));
        }
    }

    /**
     * Complete a waiting Human Task
     */
    private void completeWaitTask(Long processInstanceId, String taskName, Map<String, Object> results) {
        try {
            List<TaskSummary> tasks = taskService.getTasksByStatusByProcessInstanceId(
                processInstanceId,
                Arrays.asList(Status.Ready, Status.Reserved),
                "en-UK"
            );

            TaskSummary task = tasks.stream()
                .filter(t -> t.getName().equals(taskName))
                .findFirst()
                .orElse(null);

            if (task != null) {
                taskService.claim(task.getId(), "system");
                taskService.start(task.getId(), "system");
                taskService.complete(task.getId(), "system", results);
                logger.info("Completed task {} for process {}", taskName, processInstanceId);
            } else {
                logger.warn("Task {} not found for process {}", taskName, processInstanceId);
            }
        } catch (Exception e) {
            logger.error("Failed to complete task {}: {}", taskName, e.getMessage());
        }
    }

    private void reconnect() {
        logger.info("Attempting to reconnect event listener...");
        if (subscription != null && !subscription.isDisposed()) {
            subscription.dispose();
        }
        try {
            Thread.sleep(5000);
            startListening();
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }

    @PreDestroy
    public void stopListening() {
        if (subscription != null && !subscription.isDisposed()) {
            subscription.dispose();
            logger.info("Blockchain event listener stopped");
        }
    }
}
```

#### 4.2.4 NFTMetadataService

**File Path**: `server/src/main/java/com/collectorcoin/service/NFTMetadataService.java`

```java
@Service
public class NFTMetadataService {

    @Autowired
    private IPFSService ipfsService;

    @Value("${nft.metadata.base.image.url}")
    private String baseImageUrl;

    @Value("${nft.metadata.external.base.url}")
    private String externalBaseUrl;

    public NFTMetadata createMetadata(ProjectListing listing) {
        NFTMetadata metadata = new NFTMetadata();
        metadata.setName("CollectorCoin dNFT #" + listing.getId());
        metadata.setDescription(listing.getDescription());
        metadata.setImage(baseImageUrl);
        metadata.setExternalUrl(externalBaseUrl + listing.getId());

        List<Attribute> attributes = new ArrayList<>();
        attributes.add(new Attribute("VIN", listing.getVin()));
        attributes.add(new Attribute("Status", "CREATED"));
        attributes.add(Attribute.withNumber("Value Estimation", listing.getValueEstimation()));
        attributes.add(new Attribute("Investor Count", "0"));

        metadata.setAttributes(attributes);
        return metadata;
    }

    public String uploadToIPFS(NFTMetadata metadata) throws Exception {
        String json = new ObjectMapper().writeValueAsString(metadata);
        return ipfsService.upload(json);
    }
}
```

#### 4.2.5 IPFSService

**File Path**: `server/src/main/java/com/collectorcoin/service/IPFSService.java`

```java
@Service
public class IPFSService {

    private static final Logger logger = LoggerFactory.getLogger(IPFSService.class);

    @Value("${ipfs.api.url}")
    private String ipfsApiUrl;

    @Value("${ipfs.gateway.url}")
    private String ipfsGatewayUrl;

    @Value("${ipfs.enabled:true}")
    private boolean enabled;

    private final RestTemplate restTemplate = new RestTemplate();

    public String upload(String content) throws Exception {
        if (!enabled) {
            logger.warn("IPFS disabled, returning mock URI");
            return "ipfs://mock-hash";
        }

        HttpHeaders headers = new HttpHeaders();
        headers.setContentType(MediaType.MULTIPART_FORM_DATA);

        MultiValueMap<String, Object> body = new LinkedMultiValueMap<>();
        body.add("file", new ByteArrayResource(content.getBytes()) {
            @Override
            public String getFilename() {
                return "metadata.json";
            }
        });

        HttpEntity<MultiValueMap<String, Object>> request = new HttpEntity<>(body, headers);
        ResponseEntity<Map> response = restTemplate.postForEntity(
            ipfsApiUrl + "/add", request, Map.class);

        String hash = (String) response.getBody().get("Hash");
        logger.info("Uploaded to IPFS: {}", hash);
        return "ipfs://" + hash;
    }

    public String fetch(String ipfsUri) {
        String hash = ipfsUri.replace("ipfs://", "");
        return restTemplate.getForObject(ipfsGatewayUrl + hash, String.class);
    }
}
```

#### 4.2.6 Data Models

**NFTMetadata.java** - `server/src/main/java/com/collectorcoin/model/NFTMetadata.java`

```java
@Data
public class NFTMetadata {
    private String name;
    private String description;
    private String image;
    @JsonProperty("external_url")
    private String externalUrl;
    private List<Attribute> attributes;
    private List<String> investors;
    private List<String> history;
}
```

**Attribute.java** - `server/src/main/java/com/collectorcoin/model/Attribute.java`

```java
@Data
@AllArgsConstructor
@NoArgsConstructor
public class Attribute {
    @JsonProperty("trait_type")
    private String traitType;
    private String value;
    @JsonProperty("display_type")
    private String displayType;

    public Attribute(String traitType, String value) {
        this.traitType = traitType;
        this.value = value;
    }

    public static Attribute withNumber(String traitType, Object value) {
        Attribute attr = new Attribute();
        attr.setTraitType(traitType);
        attr.setValue(String.valueOf(value));
        attr.setDisplayType("number");
        return attr;
    }
}
```

#### 4.2.7 ProjectListing Entity Extension

**File Path**: `server/src/main/java/com/collectorcoin/model/ProjectListing.java`

```java
@Entity
@Table(name = "project_listing")
public class ProjectListing {

    // ============ Existing Fields ============
    // ... (retain existing fields)

    // ============ New NFT Fields ============

    @Column(name = "nft_token_id")
    private Long nftTokenId;

    @Column(name = "nft_metadata_uri")
    private String nftMetadataUri;

    @Column(name = "nft_minted")
    private Boolean nftMinted = false;

    @Column(name = "nft_launched")
    private Boolean nftLaunched = false;

    // Getters and Setters
    public Long getNftTokenId() { return nftTokenId; }
    public void setNftTokenId(Long nftTokenId) { this.nftTokenId = nftTokenId; }

    public String getNftMetadataUri() { return nftMetadataUri; }
    public void setNftMetadataUri(String nftMetadataUri) { this.nftMetadataUri = nftMetadataUri; }

    public Boolean getNftMinted() { return nftMinted; }
    public void setNftMinted(Boolean nftMinted) { this.nftMinted = nftMinted; }

    public Boolean getNftLaunched() { return nftLaunched; }
    public void setNftLaunched(Boolean nftLaunched) { this.nftLaunched = nftLaunched; }
}
```

### 4.3 Configuration File Design

**File Path**: `server/src/main/resources/application.properties`

```properties
# ============ Blockchain Configuration ============
blockchain.node.url=https://sepolia.infura.io/v3/${INFURA_API_KEY}
blockchain.contract.marketplace.address=${MARKETPLACE_CONTRACT_ADDRESS}
blockchain.admin.private-key=${ADMIN_WALLET_PRIVATE_KEY}
blockchain.chain.id=11155111

# ============ IPFS Configuration ============
ipfs.api.url=http://localhost:5001/api/v0
ipfs.gateway.url=https://ipfs.io/ipfs/
ipfs.enabled=true

# ============ NFT Metadata Configuration ============
nft.metadata.base.image.url=ipfs://QmDefaultImageHash/default.jpg
nft.metadata.external.base.url=https://collectorcoin.com/listing/

# ============ Event Listener Configuration ============
blockchain.event.listener.retry.max=3
blockchain.event.listener.retry.delay=5000
```

**Environment Variable Descriptions**:

| Variable Name | Required | Description | Read Location |
|---------------|----------|-------------|---------------|
| `INFURA_API_KEY` | Yes | Infura API Key | `blockchain.node.url` |
| `MARKETPLACE_CONTRACT_ADDRESS` | Yes | Marketplace contract address | `blockchain.contract.marketplace.address` |
| `ADMIN_WALLET_PRIVATE_KEY` | Yes | Admin wallet private key | `blockchain.admin.private-key` |

---

## 5. Implementation Steps

### 5.1 Implementation Sequence Overview

```
Gate-0 (Infrastructure) → Wave-1 (Smart Contracts) → Wave-2 (Backend Services) → Wave-3 (Workflow Integration) → Wave-4 (End-to-End Testing)
```

### 5.2 Detailed Step Checklist

#### Gate-0: Infrastructure Preparation (Serial)

| Step | Task | Dependencies | Parallel |
|------|------|--------------|----------|
| G0-1 | Set up Spring Boot project skeleton | None | No |
| G0-2 | Configure Web3j dependencies and beans | G0-1 | No |
| G0-3 | Configure JBPM dependencies and runtime | G0-1 | No |
| G0-4 | Configure MySQL database connection | G0-1 | No |
| G0-5 | Deploy local IPFS node or configure Pinata | None | Yes |
| G0-6 | Create Sepolia testnet Admin wallet | None | Yes |

#### Wave-1: Smart Contract Development (Partially Parallel)

| Step | Task | Dependencies | Parallel |
|------|------|--------------|----------|
| W1-1 | Write CCMarketPlace.sol contract | G0-6 | No |
| W1-2 | Write contract unit tests | W1-1 | No |
| W1-3 | Deploy contract to Sepolia testnet | W1-2 | No |
| W1-4 | Generate Java Wrapper using Web3j | W1-3 | No |
| W1-5 | Verify contract events can be monitored | W1-3 | No |

#### Wave-2: Backend Service Development (Partially Parallel)

| Step | Task | Dependencies | Parallel |
|------|------|--------------|----------|
| W2-1 | Implement BlockchainProxyService | W1-4 | No |
| W2-2 | Implement IPFSService | G0-5 | Yes |
| W2-3 | Implement NFTMetadataService | W2-2 | No |
| W2-4 | Extend BlockchainService interface | W2-1 | No |
| W2-5 | Implement BlockchainServiceImpl | W2-4 | No |
| W2-6 | Implement BlockchainEventListenerService | W2-5 | No |
| W2-7 | Implement InvestmentProxyService | W2-5 | Yes |
| W2-8 | Extend ProjectListing entity | G0-4 | Yes |

#### Wave-3: JBPM Workflow Integration (Serial)

| Step | Task | Dependencies | Parallel |
|------|------|--------------|----------|
| W3-1 | Backup existing NewListing.bpmn | None | No |
| W3-2 | Add 6 Human Task nodes | W3-1 | No |
| W3-3 | Adjust Bid Review node position | W3-2 | No |
| W3-4 | Configure TaskService integration | W3-3 | No |
| W3-5 | Test workflow node transitions | W3-4 | No |

#### Wave-4: End-to-End Testing (Serial)

| Step | Task | Dependencies | Parallel |
|------|------|--------------|----------|
| W4-1 | Write integration test cases | W3-5 | No |
| W4-2 | Execute complete process test | W4-1 | No |
| W4-3 | Fix discovered issues | W4-2 | No |
| W4-4 | Prepare demonstration script | W4-3 | No |

---

## 6. Testing and Acceptance

### 6.1 Smart Contract Testing

**Test File Path**: `contracts/test/CCMarketPlace.test.js`

**Test Command**:
```bash
npx hardhat test test/CCMarketPlace.test.js
```

**Test Case List**:

| Test Case | Description |
|-----------|-------------|
| `should mint dNFT successfully` | Verify minting functionality |
| `should launch dNFT` | Verify launch functionality |
| `should add investor` | Verify adding investor |
| `should update restorer` | Verify updating restorer |
| `should mark restoration complete` | Verify marking restoration complete |
| `should set item for sale` | Verify setting auction |
| `should transfer to winner` | Verify transferring NFT |
| `should emit correct events` | Verify event triggering |
| `should reject unauthorized calls` | Verify permission control |

### 6.2 Java Backend Testing

**Test File Paths**:
- `server/src/test/java/.../BlockchainServiceTest.java`
- `server/src/test/java/.../EventListenerServiceTest.java`
- `server/src/test/java/.../IPFSServiceTest.java`

**Test Commands**:
```bash
mvn test -Dtest=BlockchainServiceTest
mvn test -Dtest=EventListenerServiceTest
mvn test -Dtest=IPFSServiceTest
```

### 6.3 JBPM Workflow Testing

**Test File Path**: `server/src/test/java/.../WorkflowIntegrationTest.java`

**Test Command**:
```bash
mvn test -Dtest=WorkflowIntegrationTest
```

### 6.4 End-to-End Acceptance Criteria

| Phase | Acceptance Criteria | Pass Condition |
|-------|---------------------|----------------|
| 1 | Create new project | ✅ Database record created successfully |
| 2 | Detail verification | ✅ Verification passed/return to edit |
| 3 | Value estimation | ✅ Mint dNFT on-chain, return tokenId |
| 4 | Bid Review | ✅ dNFT launched on marketplace, status queryable |
| 5 | Funding | ✅ Investment transaction successful on-chain |
| 6 | Investor update | ✅ NFT metadata includes investor information |
| 7 | Assign restorer | ✅ Restorer address written to NFT |
| 8 | Restoration complete | ✅ NFT status updated to "restoration complete" |
| 9 | List item | ✅ Set price, NFT transferable |
| 10 | Auction | ✅ Auction bid recorded successfully |
| 11 | Auction review | ✅ Funds distributed correctly |
| 12 | NFT transfer | ✅ NFT ownership transferred to buyer |

---

## 7. Risks and Dependencies

### 7.1 Risk Assessment

| Risk | Impact | Probability | Mitigation Measures |
|------|--------|-------------|---------------------|
| BPMN modification breaks existing process | Critical | Medium | Complete backup, test environment verification, keep rollback plan |
| Event listener failure | Critical | Medium | Heartbeat detection, automatic reconnection, alert system |
| Asynchronous state inconsistency | Critical | Medium | State machine management, timeout detection, manual intervention interface |
| Human Task not found | High | Medium | Task query retry mechanism, delayed matching, log recording |
| Gas fees too high | Medium | Low | Batch operations, use testnet |
| IPFS upload failure | Medium | Low | Retry mechanism, backup gateway |
| Private key leakage | Critical | Low | Environment variable storage, prohibit hardcoding, access control |

### 7.2 External Dependencies

| Dependency | Type | Description |
|------------|------|-------------|
| Infura | External Service | Ethereum node provider |
| IPFS | External Service | Distributed storage |
| Sepolia Testnet | External Service | Ethereum test network |
| OpenZeppelin | Code Library | Smart contract security library |
| Web3j | Code Library | Java blockchain interaction library |
| JBPM | Code Library | Workflow engine |

### 7.3 Internal Dependencies (Critical Path)

```
CCMarketPlace.sol → Web3j Wrapper → BlockchainProxyService → BlockchainServiceImpl → EventListenerService → JBPM Integration
```

---

## 8. Milestones

| Milestone | Phase | Acceptance Criteria |
|-----------|-------|---------------------|
| M1 | Gate-0 Complete | Project skeleton set up, all dependencies configured correctly |
| M2 | Wave-1 Complete | Smart contracts deployed to testnet, all functions callable |
| M3 | Wave-2 Complete | Backend services all implemented, unit tests passed |
| M4 | Wave-3 Complete | JBPM workflow integration complete, Human Tasks can be completed |
| M5 | Wave-4 Complete | End-to-end process runs through, demonstration ready |

---

## 9. Appendix

### 9.1 Required Context File List

| File | Description |
|------|-------------|
| `Requirements Document.md` | Complete requirements specification |
| `DOCUMENTATION-GUIDELINES.md` | Documentation writing specification |
| `Web3j Official Documentation` | https://docs.web3j.io/ |
| `JBPM User Guide` | https://docs.jbpm.org/ |
| `OpenSea Metadata Standards` | https://docs.opensea.io/docs/metadata-standards |
| `Solidity Official Documentation` | https://docs.soliditylang.org/ |

### 9.2 Estimated Modified Lines

| File | Type | Estimated Lines |
|------|------|-----------------|
| `CCMarketPlace.sol` | New/Extended | ~250 lines |
| `BlockchainEventListenerService.java` | New | ~200 lines |
| `BlockchainProxyService.java` | New | ~150 lines |
| `BlockchainServiceImpl.java` | Extended | ~100 lines |
| `InvestmentProxyService.java` | New | ~80 lines |
| `NFTMetadataService.java` | New | ~60 lines |
| `IPFSService.java` | New | ~80 lines |
| `NFTMetadata.java` | New | ~30 lines |
| `Attribute.java` | New | ~40 lines |
| `ProjectListing.java` | Extended | ~30 lines |
| `NewListing.bpmn` | Modified | ~100 lines |
| `application.properties` | Extended | ~20 lines |
| **Total** | - | **~1140 lines** |

### 9.3 Single File Constraint

All files are controlled within 500 lines, no splitting required.

---

## 10. Parallel Planning (Gate/Wave Structure)

### 10.1 Gate-0: Infrastructure Preparation

| Task ID | Scope | Dependencies | Required Documentation | Estimated Lines |
|---------|-------|--------------|------------------------|-----------------|
| G0-1 | Spring Boot project skeleton | None | Spring Boot official documentation | 50 |
| G0-2 | Web3j configuration | G0-1 | Web3j documentation | 30 |
| G0-3 | JBPM configuration | G0-1 | JBPM user guide | 40 |
| G0-4 | MySQL configuration | G0-1 | - | 20 |
| G0-5 | IPFS node deployment | None | IPFS documentation | - |
| G0-6 | Admin wallet creation | None | MetaMask documentation | - |

**File Lock**: None

### 10.2 Wave-1: Smart Contract Development

| Task ID | Scope | Dependencies | Required Documentation | Core Code Entry | Estimated Lines |
|---------|-------|--------------|------------------------|-----------------|-----------------|
| W1-1 | Write CCMarketPlace.sol | G0-6 | Solidity documentation, OpenZeppelin | `contracts/CCMarketPlace.sol` | 250 |
| W1-2 | Contract unit testing | W1-1 | Hardhat documentation | `contracts/test/CCMarketPlace.test.js` | 150 |
| W1-3 | Deploy to Sepolia | W1-2 | Hardhat deployment documentation | `contracts/scripts/deploy.js` | 30 |
| W1-4 | Generate Web3j Wrapper | W1-3 | Web3j CLI documentation | `server/.../contracts/CCMarketPlace.java` | auto-generated |
| W1-5 | Event monitoring verification | W1-3 | Web3j events documentation | - | - |

**File Lock**: `contracts/CCMarketPlace.sol` (serial)

### 10.3 Wave-2: Backend Service Development

| Task ID | Scope | Dependencies | Core Code Entry | Estimated Lines | Parallel |
|---------|-------|--------------|-----------------|-----------------|----------|
| W2-1 | BlockchainProxyService | W1-4 | `service/BlockchainProxyService.java` | 150 | No |
| W2-2 | IPFSService | G0-5 | `service/IPFSService.java` | 80 | Yes |
| W2-3 | NFTMetadataService | W2-2 | `service/NFTMetadataService.java` | 60 | No |
| W2-4 | BlockchainService interface extension | W2-1 | `service/BlockchainService.java` | 50 | No |
| W2-5 | BlockchainServiceImpl | W2-4 | `service/BlockchainServiceImpl.java` | 100 | No |
| W2-6 | EventListenerService | W2-5 | `service/BlockchainEventListenerService.java` | 200 | No |
| W2-7 | InvestmentProxyService | W2-5 | `service/InvestmentProxyService.java` | 80 | Yes |
| W2-8 | ProjectListing extension | G0-4 | `model/ProjectListing.java` | 30 | Yes |

**File Lock**: `BlockchainService.java` → `BlockchainServiceImpl.java` (serial)

### 10.4 Wave-3: JBPM Workflow Integration

| Task ID | Scope | Dependencies | Core Code Entry | Estimated Lines | Parallel |
|---------|-------|--------------|-----------------|-----------------|----------|
| W3-1 | Backup NewListing.bpmn | None | `workflows/NewListing.bpmn` | - | No |
| W3-2 | Add Human Task nodes | W3-1 | `workflows/NewListing.bpmn` | 80 | No |
| W3-3 | Adjust Bid Review position | W3-2 | `workflows/NewListing.bpmn` | 20 | No |
| W3-4 | TaskService integration | W3-3, W2-6 | `service/BlockchainEventListenerService.java` | 50 | No |
| W3-5 | Workflow testing | W3-4 | `test/WorkflowIntegrationTest.java` | 100 | No |

**File Lock**: `NewListing.bpmn` (high risk, must be serial)

### 10.5 Wave-4: End-to-End Testing

| Task ID | Scope | Dependencies | Core Code Entry | Estimated Lines |
|---------|-------|--------------|-----------------|-----------------|
| W4-1 | Integration test cases | W3-5 | `test/E2EIntegrationTest.java` | 200 |
| W4-2 | Complete process testing | W4-1 | - | - |
| W4-3 | Issue fixing | W4-2 | As needed | - |
| W4-4 | Demonstration script preparation | W4-3 | `docs/DEMO-SCRIPT.md` | 50 |

**File Lock**: None

---

## 11. Submission and Review Checklist

### 11.1 Outline Completeness Check

- [x] Background and Objectives: Clarify business purpose, launch criteria
- [x] Current Status: Precise to file/class/function/component/route
- [x] Gaps: List items, no general statements
- [x] Design and Integration Plan: API contract, data tables, modules/components, ENV/configuration
- [x] Implementation Steps: In executable order, marked parallel/serial
- [x] Testing and Acceptance: Test file paths, commands
- [x] Risks and Dependencies: External services/data/permissions
- [x] Milestones: Phases and acceptance criteria
- [x] Appendix: Required files, modified lines, single file constraint

### 11.2 Technical Specification Check

- [x] Smart contract event definitions complete (8 events)
- [x] BlockchainService interface method definitions (7 new methods)
- [x] ProjectListing entity extension fields (4 new fields)
- [x] Configuration file variable definitions (with required notes)
- [x] Human Task node definitions (6 wait tasks)

### 11.3 Parallel Planning Check

- [x] Gate/Wave structure complete
- [x] Each Task includes: ID, scope, dependencies, core code entry, estimated lines
- [x] Critical path and file locks clear
- [x] No "optional/case-by-case" ambiguous wording

### 11.4 Code Specifications

- [x] Code comment language: English
- [x] Variable/method naming: English, camelCase
- [x] Log output: English

---

**Documentation Complete** ✅

> This document is written according to `DOCUMENTATION-GUIDELINES.md` specification and can directly guide implementation.
