# MyToken DApp

A full-stack decentralized application (DApp) built with Solidity and vanilla JavaScript. It allows users to interact with a custom ERC-20 token smart contract directly from the browser using MetaMask.

---

## Project Structure

```
Week12/
├── MyToken.sol      # Solidity smart contract
├── index.html       # Frontend DApp interface
└── README.md        # Project documentation
```

---

## Smart Contract — MyToken.sol

A custom ERC-20 token contract deployed on the Ethereum Sepolia testnet.

### Token Details
| Property | Value |
|----------|-------|
| Name | MyToken |
| Symbol | MTK |
| Decimals | 18 |
| Initial Supply | 10,000 MTK |

### Features
- **Transfer** — Send tokens to any address
- **Approve & TransferFrom** — Delegate spending to another address
- **Mint** — Owner can create new tokens
- **Burn** — Any holder can destroy their tokens
- **Pause / Unpause** — Owner can freeze all transfers globally

### Access Control
- `onlyOwner` — Mint, Pause, Unpause are restricted to the contract deployer
- `notPaused` — Transfer and TransferFrom are blocked when contract is paused

---

## Frontend — index.html

A single-file DApp built with HTML, CSS, and JavaScript using the **ethers.js v5** library.

### Sections

#### Read Functions (free, no gas)
| Card | Description |
|------|-------------|
| Token Info | Fetches name, symbol, decimals, total supply, owner, and paused status |
| Check Balance | Returns token balance of any wallet address |
| Check Allowance | Returns approved spending amount between two addresses |
| Contract State | Shows whether the contract is paused or active |

#### Write Functions (requires gas)
| Card | Description |
|------|-------------|
| Transfer Tokens | Send MTK tokens to another address |
| Approve Spender | Allow another address to spend your tokens |
| Transfer From | Move tokens from an approved address |

#### Owner-Only Functions
| Card | Description |
|------|-------------|
| Mint Tokens | Create new tokens and send to an address |
| Burn Tokens | Destroy tokens from your own balance |
| Pause Controls | Pause or unpause all token transfers |

---

## Prerequisites

- [MetaMask](https://metamask.io) browser extension installed
- Sepolia testnet ETH (for gas fees)
- Contract deployed on Sepolia testnet

---

## Setup & Deployment

### 1. Get Sepolia Test ETH
Visit any of these faucets and paste your MetaMask wallet address:
- [Google Faucet](https://cloud.google.com/application/web3/faucet/ethereum/sepolia)
- [Alchemy Faucet](https://sepoliafaucet.com)
- [Chainlink Faucet](https://faucets.chain.link/sepolia)

### 2. Deploy the Contract
1. Go to [remix.ethereum.org](https://remix.ethereum.org)
2. Create a new file and paste `MyToken.sol`
3. Compile with Solidity version `^0.8.0`
4. In the Deploy tab, set Environment to **Injected Provider - MetaMask**
5. Make sure MetaMask is on **Sepolia** network
6. Enter `10000` as the `initialSupply` constructor argument
7. Click **Deploy** and confirm in MetaMask
8. Copy the deployed contract address from the Deployed Contracts section

### 3. Configure the Frontend
Open `index.html` and update the contract address:

```js
const CONTRACT_ADDRESS = "0xYOUR_DEPLOYED_CONTRACT_ADDRESS";
```

### 4. Run the DApp
Simply open `index.html` in any browser — no server or build tools required.

---

## How to Use

1. Open `index.html` in your browser
2. Click **"Connect MetaMask"** and approve the connection
3. Use the **Read** cards to query contract data (no gas needed)
4. Use the **Write** cards to send transactions (MetaMask will prompt for confirmation)
5. Owner-only functions will only work if your connected wallet is the contract deployer

---

## Technology Stack

| Tool | Purpose |
|------|---------|
| Solidity `^0.8.0` | Smart contract language |
| ethers.js v5 | Ethereum JavaScript library |
| MetaMask | Wallet & transaction signing |
| Remix IDE | Contract compilation & deployment |
| HTML/CSS/JS | Frontend interface |
| Sepolia Testnet | Ethereum test network |

---

## Network

| Property | Value |
|----------|-------|
| Network | Ethereum Sepolia Testnet |
| Chain ID | 11155111 |
| Currency | SepoliaETH (test only, no real value) |

---

## License

This project is licensed under the MIT License.
