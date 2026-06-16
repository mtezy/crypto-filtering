# Crypto Detection Keywords

Keywords untuk `isCryptoRelated()` filter. Dipake buat routing follow alerts ke channel crypto vs non-crypto.

---

## Strong Signals — 1 match = crypto ✅

### Core Crypto Terms
```
crypto
cryptocurrency
blockchain
web3
web 3
defi
decentralized finance
nft
non-fungible token
dao
decentralized autonomous organization
dex
decentralized exchange
cex
centralized exchange
amm
automated market maker
token
tokenomics
protocol
smart contract
solidity
move (language)
rust (crypto context → combined check)
```

### L1/L2 Chains
```
ethereum, eth
solana, sol
bitcoin, btc
polygon, matic
arbitrum, arb
optimism, op
avalanche, avax
binance smart chain, bsc
polkadot, dot
cosmos, atom
sui
aptos
near, near protocol
base
zksync, zk sync
starknet, starknet
scroll
linea
mantle
celestia, tia
monad
berachain
sei
injective, inj
wormhole
layerzero
hyperlane
eigenlayer
karak
symbiotic
movement
fuel
aleo
ironfish
minima
```

### L2/Rollup Terms
```
layer2, layer 2, l2
rollup
zero-knowledge, zk, zk-proof
optimistic rollup
modular blockchain
data availability, da
```

### DeFi Primitives
```
staking
yield
farming
liquidity, lp
airdrop
launchpad
ido, ico, ieo
bridge
cross-chain, crosschain
interoperability
oracle
validator
node
```

### Wallets/Infra
```
wallet
metamask
phantom
backpack
rabby
trust wallet
ledger
trezor
rainbow wallet
argent
safe (multisig)
gnosis safe
```

### Token Types
```
memecoin, meme coin, meme token
stablecoin
algorithmic stablecoin
wrapped token
pegged
usdc, usdt, dai, frax, lusd, crvusd
weth, wbtc
governance token
utility token
security token
social token
creator token
fan token
```

### DeFi Categories
```
lending
borrowing
perps, perpetuals
options
derivatives
synthetic, synths
rwa, real world assets
depin, decentralized physical infrastructure
desci, decentralized science
socialfi, social fi
gamefi, game fi
metaverse
prediction market
insurance (crypto)
yield aggregator
liquid staking, lst
restaking
points (crypto rewards)
```

### NFT Specific
```
nft collection
nft marketplace
pfp, profile picture (crypto)
digital art (crypto)
generative art (crypto)
mint, minting (nft)
opensea
blur
magic eden
tensor
rarible
```

### Trading/MEV
```
mev
sandwich
arbitrage (crypto)
market making (crypto)
orderbook
limit order
slippage
impermanent loss
```

---

## Medium Signals — need ≥2 matches ⚠️

### Trading Terms (ambiguous, bisa tradisional)
```
swap
trade, trading
market, marketplace
exchange
pool
vault
treasury
governance
voting
snapshot (governance)
multisig, multi-sig
on-chain, onchain
off-chain
decentralized
trustless
permissionless
```

### Mining (bisa bitcoin atau traditional)
```
mining
miner
hash
proof of work, pow
proof of stake, pos
```

### General Tech (ambiguous)
```
consensus
distributed
immutable
ledger
peer-to-peer, p2p
```

---

## Domain Signals — auto crypto 🏷️

Domain extension yang strong crypto indicator:

```
.fi
.xyz
.io
.gg
.network
.eth
.crypto
.nft
.dao
.solana
.arb
.avax
```

---

## Non-Crypto Exclusion — skip crypto track ❌

### AI/ML Dominated (tanpa crypto keyword)
```
artificial intelligence, ai (standalone)
machine learning, ml
gpt, chatgpt
llm, large language model
ai agent (non-crypto)
ai wrapper
prompt engineering
diffusion model
stable diffusion
midjourney
```

### Traditional SaaS
```
crm
erp
project management
team collaboration
productivity tool
saas (non-crypto)
b2b saas
enterprise software
```

### E-commerce
```
shopify
dropshipping
amazon fba
woocommerce
ecommerce, e-commerce
retail
```

### Traditional Gaming (non-web3)
```
minecraft
roblox
fortnite
steam
valorant
league of legends
gaming (standalone, without token/nft)
```

### Traditional Finance
```
stock, stocks
forex
tradingview
traditional finance
tradfi
banking
fintech (non-crypto)
```

### Social Media / Content
```
youtube, youtuber
twitch, streamer
tiktok
instagram, ig
influencer
podcast
newsletter
blog
```

### Other Non-Crypto
```
health, wellness
fitness
coaching
consulting
agency
marketing (non-crypto)
real estate (non-tokenized)
education, edtech
```

---

## Person Signals — likely bukan project 👤

### Roles (exclude dari project detection)
```
founder, co-founder
ceo, chief
cto, chief technology officer
cmo
coo
dev, developer
engineer
builder (solo)
architect
designer
artist
creator
trader
investor
vc, venture capital
partner at
working at
building (solo project)
student
enthusiast
degen
anon
```

### Personal Descriptors
```
husband, wife
dad, mom, father, mother
i'm, im, i am
my, mine
portfolio (personal)
dm for
collab (personal)
opinions are my own
```

---

## Bio @mention Patterns — buat founder→project resolution 🔍

Patterns yang mengindikasikan project affiliation:

```
Founder @ProjectName
Co-founder @ProjectName
CEO @ProjectName
Building @ProjectName
Founder of @ProjectName
Core @ProjectName
Contributor @ProjectName
Team @ProjectName
```

Extract dengan regex: `/[@＠]([a-zA-Z0-9_]{1,15})/g`

---

## Combined Scoring Algorithm

```
function isCryptoRelated(userData):
  text = name + username + bio + website + location + businessLabel
  text = normalize(text)

  // PHASE 1: Auto-exclude
  if dominated by non-crypto exclusion keywords → return FALSE

  // PHASE 2: Strong signals
  strongMatches = count strong signal keywords in text
  domainMatch = website matches crypto domain pattern
  bioMentionsCrypto = bio has @crypto_project or @chain_handle

  if strongMatches >= 1 OR domainMatch OR bioMentionsCrypto → return TRUE

  // PHASE 3: Medium signals
  mediumMatches = count medium signal keywords in text
  
  if mediumMatches >= 2 → return TRUE
  
  // PHASE 4: Context signal
  if mediumMatches >= 1 AND (smartFollTag is crypto OR VC is crypto-focused) → return TRUE

  // PHASE 5: Default
  return FALSE  // conservative — route to non-crypto
```

---

## Stats Tracking

Vars to track per cycle:
- `filterStats.cryptoDetected` — berapa yang di-route ke crypto
- `filterStats.nonCryptoDetected` — berapa yang di-route ke non-crypto  
- `filterStats.founderResolved` — berapa founder yang resolve ke project
- `filterStats.skippedPerson` — berapa person yang di-skip (<1000 followers, non-project)
- `filterStats.ambiguous` — berapa yang masuk default (no strong signals)

---

## Notes

- Keywords case-insensitive matching
- Strip punctuation sebelum matching
- Bio mention handles diperlakukan sebagai strong signal untuk crypto jika handle-nya sendiri adalah crypto project
- Domain `.io` signal kuat tapi `.com`/`.org`/`.net` netral — gak menambah atau mengurangi score
- "gaming" standalone = traditional. "gaming" + "token/nft/crypto" = gamefi ✅
- "ai" standalone = skip. "ai" + "crypto/blockchain/web3" = ✅
