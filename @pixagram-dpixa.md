
> 🚀 A robust Pixa blockchain client library that runs in both Node.js and the browser.

---

## Table of Contents

- [Installation](#installation)
- [Quick Start](#quick-start)
- [Core Concepts](#core-concepts)
  - [Client](#client)
  - [Database API](#database-api)
  - [Blockchain](#blockchain)
  - [Broadcast API](#broadcast-api)
  - [Resource Credits API](#resource-credits-api)
  - [Pixamind API](#pixamind-api)
  - [Account By Key API](#account-by-key-api)
- [Working with Assets](#working-with-assets)
- [Cryptography](#cryptography)
  - [Private Keys](#private-keys)
  - [Public Keys](#public-keys)
  - [Signatures](#signatures)
  - [Memo Encryption](#memo-encryption)
  - [Crypto Utilities](#crypto-utilities)
- [Building Transactions](#building-transactions)
- [Operations Reference](#operations-reference)
- [Utilities](#utilities)
- [Serialization](#serialization)
- [Error Handling](#error-handling)
- [Types & Interfaces](#types--interfaces)
- [Constants](#constants)
- [Advanced Usage](#advanced-usage)

---

## Installation

### Via npm

```bash
npm install @pixagram/dpixa
```

### Via yarn

```bash
yarn add @pixagram/dpixa
```

### Via CDN

```html
<script src="https://unpkg.com/@pixagram/dpixa@latest/dist/dpixa.js"></script>
```

### Self-hosted

Download `dist/dpixa.js` from the repository and include it in your HTML:

```html
<script src="dpixa.js"></script>
```

---

## Quick Start

### Browser Usage

```html
<script src="https://unpkg.com/@pixagram/dpixa@latest/dist/dpixa.js"></script>
<script>
  const client = new dpixa.Client([
    "https://api.pixagram.io",
    "https://api.hivekings.com",
    "https://anyx.io"
  ]);

  client.database
    .getDiscussions("trending", { tag: "writing", limit: 5 })
    .then(function(discussions) {
      discussions.forEach(post => {
        console.log(`${post.title} by @${post.author}`);
      });
    });
</script>
```

### Node.js with ES Modules

```js
import { Client } from "@pixagram/dpixa";

const client = new Client([
  "https://api.pixagram.io",
  "https://api.hivekings.com"
]);

async function main() {
  const props = await client.database.getDynamicGlobalProperties();
  console.log(`Current block: ${props.head_block_number}`);
}

main();
```

### Node.js with CommonJS

```js
const { Client, PrivateKey } = require("@pixagram/dpixa");

const client = new Client(["https://api.pixagram.io"]);

// Vote on a post
const key = PrivateKey.fromLogin("username", "password", "posting");

client.broadcast
  .vote(
    {
      voter: "username",
      author: "almost-digital",
      permlink: "dpixa-is-the-best",
      weight: 10000
    },
    key
  )
  .then(result => {
    console.log(`Included in block: ${result.block_num}`);
  });
```

---

## Core Concepts

### Client

The `Client` class is your main entry point to interact with the Pixa blockchain. It manages RPC connections, provides access to various APIs, and handles failover between multiple nodes.

#### Creating a Client

```js
import { Client } from "@pixagram/dpixa";

// Basic initialization with multiple nodes for failover
const client = new Client([
  "https://api.pixagram.io",
  "https://api.hivekings.com",
  "https://anyx.io",
  "https://api.openhive.network"
]);

// With custom options
const clientWithOptions = new Client(["https://api.pixagram.io"], {
  timeout: 30000,              // Request timeout in ms (default: 60000)
  failoverThreshold: 3,        // Retry rounds before giving up
  consoleOnFailover: true,     // Log when failing over to another node
  addressPrefix: "PIX",        // Network address prefix
  chainId: "your-chain-id"    // Custom chain ID
});
```

#### Using Testnet

```js
// Create a client configured for testnet
const testClient = Client.testnet();
```

#### Making Raw RPC Calls

```js
// Direct RPC call to any API
const result = await client.call("database_api", "get_dynamic_global_properties", []);
```

<details>
<summary><strong>📋 Client Options Reference</strong></summary>

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `timeout` | `number` | `60000` | Request timeout in milliseconds. Set to `0` to retry forever. |
| `failoverThreshold` | `number` | `3` | Number of retry rounds across all URLs before failing. Set to `0` for infinite retries. |
| `consoleOnFailover` | `boolean` | `false` | Log failover events to console |
| `addressPrefix` | `string` | `"PIX"` | Network address prefix for key encoding |
| `chainId` | `string` | Main chain ID | Blockchain chain ID (32-byte hex string) |
| `agent` | `http.Agent` | `https.globalAgent` | Custom HTTP agent for keep-alive connections |
| `backoff` | `(tries: number) => number` | Default backoff | Custom retry backoff function returning milliseconds |

</details>

#### Client Properties

```js
// Available API helpers
client.database   // DatabaseAPI - Query blockchain state
client.broadcast  // BroadcastAPI - Send transactions
client.blockchain // Blockchain - Stream blocks and operations
client.rc         // RCAPI - Resource credits
client.keys       // AccountByKeyAPI - Find accounts by key
client.pixamind   // PixamindAPI - Community features
client.transaction // TransactionStatusAPI - Check transaction status

// Network configuration (read-only)
client.chainId        // Buffer - Current chain ID
client.addressPrefix  // string - Address prefix (e.g., "PIX")
client.address        // string | string[] - Configured RPC addresses
client.options        // ClientOptions - Current options

// Mutable
client.currentAddress // string - Currently active RPC node
```

---

### Database API

The `DatabaseAPI` provides methods to query blockchain state, retrieve accounts, blocks, and content.

---

#### `getDynamicGlobalProperties()`

Returns the current state of the blockchain.

**Returns:** `Promise<DynamicGlobalProperties>`

```js
const props = await client.database.getDynamicGlobalProperties();
```

<details>
<summary><strong>📤 Example Response</strong></summary>

```js
{
  id: 0,
  head_block_number: 12345678,
  head_block_id: "00bc614e...",
  time: "2024-01-15T12:30:00",
  current_witness: "witness-name",
  total_pow: 514415,
  num_pow_witnesses: 172,
  virtual_supply: "400000000.000 PIXA",
  current_supply: "380000000.000 PIXA",
  current_pxs_supply: "15000000.000 PXS",
  total_vesting_fund_pixa: "150000000.000 PIXA",
  total_vesting_shares: "300000000000.000000 VESTS",
  total_reward_fund_pixa: "800000.000 PIXA",
  pending_rewarded_vesting_shares: "500000.000000 VESTS",
  pending_rewarded_vesting_pixa: "250.000 PIXA",
  pxs_interest_rate: 1000,  // 10% APR
  pxs_print_rate: 10000,
  maximum_block_size: 65536,
  current_aslot: 12500000,
  recent_slots_filled: "340282366920938463463374607431768211455",
  participation_count: 128,
  last_irreversible_block_num: 12345660,
  vote_power_reserve_rate: 10,
  current_reserve_ratio: 200000000
}
```

</details>

**Use Cases:**
- Check current block height
- Calculate VESTS to PIXA conversion
- Monitor network participation
- Get current witness schedule

```js
// Practical example: Calculate PIXA Power from VESTS
const props = await client.database.getDynamicGlobalProperties();
const totalVestingFund = Asset.fromString(props.total_vesting_fund_pixa);
const totalVestingShares = Asset.fromString(props.total_vesting_shares);

function vestsToPixa(vests) {
  return (vests * totalVestingFund.amount) / totalVestingShares.amount;
}

console.log(`1M VESTS = ${vestsToPixa(1000000).toFixed(3)} PIXA`);
```

---

#### `getChainProperties()`

Returns the median chain properties as voted by witnesses.

**Returns:** `Promise<ChainProperties>`

```js
const chainProps = await client.database.getChainProperties();
```

<details>
<summary><strong>📤 Example Response</strong></summary>

```js
{
  account_creation_fee: "3.000 PIXA",
  maximum_block_size: 65536,
  pxs_interest_rate: 1000  // 10% APR (basis points)
}
```

</details>

**Use Cases:**
- Check minimum account creation fee
- Get current interest rate on PXS

```js
// Calculate actual account creation fee (30x the base fee)
const props = await client.database.getChainProperties();
const baseFee = Asset.fromString(props.account_creation_fee);
const actualFee = baseFee.multiply(30);
console.log(`Account creation costs: ${actualFee}`); // "90.000 PIXA"
```

---

#### `getCurrentMedianHistoryPrice()`

Returns the median PIXA/PXS price feed as reported by witnesses.

**Returns:** `Promise<Price>`

```js
const price = await client.database.getCurrentMedianHistoryPrice();
```

<details>
<summary><strong>📤 Example Response</strong></summary>

```js
{
  base: "0.500 PXS",
  quote: "1.000 PIXA"
}
// This means 1 PIXA = 0.5 PXS
```

</details>

**Use Cases:**
- Calculate USD value of PIXA (PXS is pegged to USD)
- Estimate post payouts

```js
const price = await client.database.getCurrentMedianHistoryPrice();
const priceObj = Price.from(price);

// Convert PIXA to PXS value
const pixaAmount = Asset.fromString("100.000 PIXA");
const pxsValue = priceObj.convert(pixaAmount);
console.log(`100 PIXA ≈ ${pxsValue}`); // "50.000 PXS"
```

---

#### `getConfig()`

Returns the compile-time configuration of the node.

**Returns:** `Promise<{[name: string]: string | number | boolean}>`

```js
const config = await client.database.getConfig();
```

<details>
<summary><strong>📤 Example Response (partial)</strong></summary>

```js
{
  IS_TEST_NET: false,
  PIXA_BLOCKCHAIN_HARDFORK_VERSION: "1.27.0",
  PIXA_BLOCK_INTERVAL: 3,
  PIXA_BLOCKS_PER_DAY: 28800,
  PIXA_BLOCKS_PER_YEAR: 10512000,
  PIXA_CASHOUT_WINDOW_SECONDS: 604800,
  PIXA_CREATE_ACCOUNT_WITH_PIXA_MODIFIER: 30,
  PIXA_MAX_ACCOUNT_NAME_LENGTH: 16,
  PIXA_MAX_MEMO_SIZE: 2048,
  PIXA_MIN_ACCOUNT_NAME_LENGTH: 3,
  PIXA_SAVINGS_WITHDRAW_TIME: 259200,
  PIXA_VESTING_WITHDRAW_INTERVALS: 13,
  PIXA_VOTE_DUST_THRESHOLD: 50000000
  // ... many more
}
```

</details>

---

#### `getState(path)`

Returns the complete state for a URL path (legacy, use specific methods when possible).

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `path` | `string` | URL path like `@username` or `trending/tag` |

**Returns:** `Promise<any>`

```js
// Get state for a user profile
const state = await client.database.getState("@alice");

// Get state for a tag
const tagState = await client.database.getState("trending/photography");
```

---

#### `getBlockHeader(blockNum)`

Returns the header of a specific block (without transactions).

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `blockNum` | `number` | Block number to fetch |

**Returns:** `Promise<BlockHeader>`

```js
const header = await client.database.getBlockHeader(12345678);
```

<details>
<summary><strong>📤 Example Response</strong></summary>

```js
{
  previous: "00bc614d...",
  timestamp: "2024-01-15T12:30:00",
  witness: "witness-name",
  transaction_merkle_root: "0000000000000000000000000000000000000000",
  extensions: []
}
```

</details>

---

#### `getBlock(blockNum)`

Returns a complete block including all transactions.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `blockNum` | `number` | Block number to fetch |

**Returns:** `Promise<SignedBlock>`

```js
const block = await client.database.getBlock(12345678);
```

<details>
<summary><strong>📤 Example Response</strong></summary>

```js
{
  previous: "00bc614d...",
  timestamp: "2024-01-15T12:30:00",
  witness: "witness-name",
  transaction_merkle_root: "abc123...",
  extensions: [],
  witness_signature: "1f4a2b...",
  block_id: "00bc614e...",
  signing_key: "PIX7abc...",
  transaction_ids: ["trx123...", "trx456..."],
  transactions: [
    {
      ref_block_num: 12345,
      ref_block_prefix: 987654321,
      expiration: "2024-01-15T12:31:00",
      operations: [
        ["vote", { voter: "alice", author: "bob", permlink: "post", weight: 10000 }]
      ],
      extensions: [],
      signatures: ["1f5b3c..."]
    }
  ]
}
```

</details>

**Use Cases:**
- Analyze block contents
- Process historical data
- Verify transactions

```js
// Process all transfers in a block
const block = await client.database.getBlock(12345678);

for (const tx of block.transactions) {
  for (const op of tx.operations) {
    const [opType, opData] = op;
    if (opType === "transfer") {
      console.log(`${opData.from} → ${opData.to}: ${opData.amount}`);
    }
  }
}
```

---

#### `getOperations(blockNum, onlyVirtual?)`

Returns all operations from a block, including virtual operations.

**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `blockNum` | `number` | - | Block number |
| `onlyVirtual` | `boolean` | `false` | Return only virtual operations |

**Returns:** `Promise<AppliedOperation[]>`

```js
// Get all operations
const allOps = await client.database.getOperations(12345678);

// Get only virtual operations (rewards, etc.)
const virtualOps = await client.database.getOperations(12345678, true);
```

<details>
<summary><strong>📤 Example Response</strong></summary>

```js
[
  {
    trx_id: "abc123...",
    block: 12345678,
    trx_in_block: 0,
    op_in_trx: 0,
    virtual_op: 0,
    timestamp: "2024-01-15T12:30:00",
    op: ["vote", { voter: "alice", author: "bob", permlink: "post", weight: 10000 }]
  },
  {
    trx_id: "0000000000000000000000000000000000000000",
    block: 12345678,
    trx_in_block: 65535,
    op_in_trx: 0,
    virtual_op: 1,
    timestamp: "2024-01-15T12:30:00",
    op: ["curation_reward", { curator: "alice", reward: "1.234567 VESTS", ... }]
  }
]
```

</details>

---

#### `getAccounts(usernames)`

Returns detailed information for multiple accounts.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `usernames` | `string[]` | Array of account names (max 1000) |

**Returns:** `Promise<ExtendedAccount[]>`

```js
const accounts = await client.database.getAccounts(["alice", "bob", "charlie"]);
```

<details>
<summary><strong>📤 Example Response (single account)</strong></summary>

```js
[
  {
    id: 12345,
    name: "alice",
    owner: {
      weight_threshold: 1,
      account_auths: [],
      key_auths: [["PIX7abc...", 1]]
    },
    active: { /* similar structure */ },
    posting: { /* similar structure */ },
    memo_key: "PIX7xyz...",
    json_metadata: "{\"profile\":{\"name\":\"Alice\"}}",
    posting_json_metadata: "{\"profile\":{\"about\":\"Hello!\"}}",
    proxy: "",
    
    balance: "100.000 PIXA",
    savings_balance: "50.000 PIXA",
    pxs_balance: "25.000 PXS",
    savings_pxs_balance: "10.000 PXS",
    
    vesting_shares: "1000000.000000 VESTS",
    delegated_vesting_shares: "100000.000000 VESTS",
    received_vesting_shares: "50000.000000 VESTS",
    vesting_withdraw_rate: "0.000000 VESTS",
    
    reward_pixa_balance: "1.000 PIXA",
    reward_pxs_balance: "0.500 PXS",
    reward_vesting_balance: "100.000000 VESTS",
    reward_vesting_pixa: "0.050 PIXA",
    
    voting_power: 9800,  // 98%
    voting_manabar: {
      current_mana: "950000000000",
      last_update_time: 1705320600
    },
    
    post_count: 150,
    created: "2020-01-01T00:00:00",
    last_post: "2024-01-14T10:00:00",
    last_vote_time: "2024-01-15T12:00:00",
    
    curation_rewards: 50000,
    posting_rewards: 100000,
    
    witnesses_voted_for: 30
  }
]
```

</details>

**Use Cases:**
- Display user profiles
- Check balances
- Verify account authority

```js
// Get account and display formatted info
const [account] = await client.database.getAccounts(["alice"]);

if (account) {
  console.log(`@${account.name}`);
  console.log(`Balance: ${account.balance}`);
  console.log(`Pixa Power: ${account.vesting_shares}`);
  console.log(`Voting Power: ${(account.voting_power / 100).toFixed(2)}%`);
  console.log(`Posts: ${account.post_count}`);
  
  // Parse profile metadata
  try {
    const meta = JSON.parse(account.posting_json_metadata || account.json_metadata);
    if (meta.profile) {
      console.log(`Name: ${meta.profile.name || 'N/A'}`);
      console.log(`About: ${meta.profile.about || 'N/A'}`);
    }
  } catch (e) {
    // Invalid JSON metadata
  }
} else {
  console.log("Account not found");
}
```

---

#### `getDiscussions(by, query)`

Returns an array of posts/discussions based on sorting method.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `by` | `DiscussionQueryCategory` | Sorting method |
| `query` | `DisqussionQuery` | Query parameters |

**Returns:** `Promise<Discussion[]>`

**Query Parameters:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `tag` | `string` | No | Tag name, or username for `blog`/`feed` |
| `limit` | `number` | Yes | Results to return (max 100) |
| `filter_tags` | `string[]` | No | Tags to exclude |
| `select_authors` | `string[]` | No | Only include these authors |
| `select_tags` | `string[]` | No | Only include these tags |
| `truncate_body` | `number` | No | Truncate body to N bytes (0 = all) |
| `start_author` | `string` | No | Pagination: start from this author |
| `start_permlink` | `string` | No | Pagination: start from this permlink |
| `parent_author` | `string` | No | Filter by parent author |
| `parent_permlink` | `string` | No | Filter by parent permlink |

```js
// Get trending posts in a tag
const trending = await client.database.getDiscussions("trending", {
  tag: "photography",
  limit: 20
});

// Get posts from a user's blog
const blog = await client.database.getDiscussions("blog", {
  tag: "alice",  // For 'blog', tag = username
  limit: 10
});

// Get a user's feed (posts from people they follow)
const feed = await client.database.getDiscussions("feed", {
  tag: "alice",
  limit: 10
});

// Pagination
const page1 = await client.database.getDiscussions("trending", {
  tag: "art",
  limit: 20
});

const page2 = await client.database.getDiscussions("trending", {
  tag: "art",
  limit: 20,
  start_author: page1[page1.length - 1].author,
  start_permlink: page1[page1.length - 1].permlink
});
```

<details>
<summary><strong>📋 Discussion Query Categories</strong></summary>

| Category | Description | Tag Usage |
|----------|-------------|-----------|
| `trending` | Posts sorted by trending algorithm | Tag name |
| `hot` | Hot posts (recent + popular) | Tag name |
| `created` | Newest posts first | Tag name |
| `promoted` | Promoted posts (by spent PXS) | Tag name |
| `active` | Recently active (new comments) | Tag name |
| `blog` | Posts from user's blog | Username |
| `feed` | Posts from followed accounts | Username |
| `comments` | Comments by an author | Username |
| `votes` | Posts sorted by vote count | Tag name |
| `children` | Posts sorted by comment count | Tag name |
| `cashout` | Posts approaching payout | Tag name |

</details>

<details>
<summary><strong>📤 Example Response (single discussion)</strong></summary>

```js
[
  {
    id: 123456,
    author: "alice",
    permlink: "my-awesome-post",
    category: "photography",
    parent_author: "",
    parent_permlink: "photography",
    
    title: "My Awesome Photography Post",
    body: "Here is my post content with **markdown**...",
    json_metadata: "{\"tags\":[\"photography\",\"nature\"],\"image\":[\"https://...\"]}",
    
    created: "2024-01-14T10:00:00",
    last_update: "2024-01-14T10:00:00",
    depth: 0,
    children: 15,
    
    net_rshares: "50000000000000",
    net_votes: 42,
    
    total_payout_value: "0.000 PXS",
    curator_payout_value: "0.000 PXS",
    pending_payout_value: "12.500 PXS",
    
    active_votes: [
      { voter: "bob", weight: 10000, rshares: "1000000000", time: "2024-01-14T10:05:00" }
    ],
    
    author_reputation: 65000000000000,
    
    url: "/photography/@alice/my-awesome-post",
    root_title: "My Awesome Photography Post",
    
    beneficiaries: [],
    max_accepted_payout: "1000000.000 PXS",
    percent_pxs: 10000,
    allow_votes: true,
    allow_curation_rewards: true
  }
]
```

</details>

---

#### `getTransaction(txId)`

Returns a transaction by its ID.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `txId` | `string` | Transaction ID (40-char hex string) |

**Returns:** `Promise<SignedTransaction>`

```js
const tx = await client.database.getTransaction("abc123def456...");
```

<details>
<summary><strong>📤 Example Response</strong></summary>

```js
{
  ref_block_num: 12345,
  ref_block_prefix: 987654321,
  expiration: "2024-01-15T12:31:00",
  operations: [
    ["transfer", {
      from: "alice",
      to: "bob",
      amount: "10.000 PIXA",
      memo: "Payment"
    }]
  ],
  extensions: [],
  signatures: ["1f4a2b3c..."]
}
```

</details>

---

#### `getAccountHistory(account, from, limit, operation_bitmask?)`

Returns account operation history.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `account` | `string` | Account name |
| `from` | `number` | Start index (-1 for most recent) |
| `limit` | `number` | Number of operations (max 1000) |
| `operation_bitmask` | `[number, number]` | Optional: filter by operation types |

**Returns:** `Promise<[[number, AppliedOperation]]>`

```js
// Get last 100 operations
const history = await client.database.getAccountHistory("alice", -1, 100);

// Process results (returns [index, operation] pairs)
for (const [index, op] of history) {
  console.log(`#${index}: ${op.op[0]} at block ${op.block}`);
}
```

**Filtering by Operation Type:**

```js
import { utils } from "@pixagram/dpixa";

const op = utils.operationOrders;

// Create filter for transfer-related operations
const transferFilter = utils.makeBitMaskFilter([
  op.transfer,
  op.transfer_to_vesting,
  op.transfer_to_savings,
  op.transfer_from_savings,
  op.claim_reward_balance
]);

const transfers = await client.database.getAccountHistory(
  "alice",
  -1,
  100,
  transferFilter
);

// Process only transfer operations
for (const [index, operation] of transfers) {
  const [opType, opData] = operation.op;
  console.log(`${opType}: ${JSON.stringify(opData)}`);
}
```

<details>
<summary><strong>📤 Example Response</strong></summary>

```js
[
  [
    12345,  // Operation index
    {
      trx_id: "abc123...",
      block: 12345678,
      trx_in_block: 5,
      op_in_trx: 0,
      virtual_op: 0,
      timestamp: "2024-01-15T12:30:00",
      op: ["transfer", {
        from: "alice",
        to: "bob",
        amount: "10.000 PIXA",
        memo: "Payment"
      }]
    }
  ]
]
```

</details>

---

#### `getVestingDelegations(account, from?, limit?)`

Returns vesting delegations made by an account.

**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `account` | `string` | - | Delegator account name |
| `from` | `string` | `""` | Start from delegatee (for pagination) |
| `limit` | `number` | `1000` | Max results (max 1000) |

**Returns:** `Promise<VestingDelegation[]>`

```js
const delegations = await client.database.getVestingDelegations("alice", "", 100);

for (const d of delegations) {
  console.log(`Delegating ${d.vesting_shares} to @${d.delegatee}`);
}
```

<details>
<summary><strong>📤 Example Response</strong></summary>

```js
[
  {
    id: 12345,
    delegator: "alice",
    delegatee: "bob",
    vesting_shares: "100000.000000 VESTS",
    min_delegation_time: "2024-01-20T12:00:00"
  },
  {
    id: 12346,
    delegator: "alice",
    delegatee: "charlie",
    vesting_shares: "50000.000000 VESTS",
    min_delegation_time: "2024-01-22T08:00:00"
  }
]
```

</details>

---

#### `verifyAuthority(signedTransaction)`

Verifies that a signed transaction has valid signatures.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `signedTransaction` | `SignedTransaction` | Transaction with signatures |

**Returns:** `Promise<boolean>`

```js
const isValid = await client.database.verifyAuthority(signedTx);
console.log(`Transaction is ${isValid ? "valid" : "invalid"}`);
```

---

#### `getVersion()`

Returns the version information of the RPC node.

**Returns:** `Promise<{blockchain_version: string, pixa_revision: string, fc_revision: string}>`

```js
const version = await client.database.getVersion();
console.log(`Node version: ${version.blockchain_version}`);
```

---

### Blockchain

The `Blockchain` helper provides streaming capabilities for real-time blockchain data.

---

#### `getCurrentBlockNum(mode?)`

Returns the current block number.

**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `mode` | `BlockchainMode` | `Irreversible` | Block finality mode |

**Returns:** `Promise<number>`

```js
import { BlockchainMode } from "@pixagram/dpixa";

// Get last irreversible block (confirmed, won't change)
const irreversible = await client.blockchain.getCurrentBlockNum();

// Get head block (may be reversed in case of fork)
const head = await client.blockchain.getCurrentBlockNum(BlockchainMode.Latest);

console.log(`Irreversible: ${irreversible}, Head: ${head}`);
```

---

#### `getCurrentBlockHeader(mode?)`

Returns the current block header.

**Returns:** `Promise<BlockHeader>`

```js
const header = await client.blockchain.getCurrentBlockHeader();
console.log(`Current witness: ${header.witness}`);
```

---

#### `getCurrentBlock(mode?)`

Returns the current full block.

**Returns:** `Promise<SignedBlock>`

```js
const block = await client.blockchain.getCurrentBlock();
console.log(`Block has ${block.transactions.length} transactions`);
```

---

#### `getBlockNumbers(options?)`

Returns an async iterator of block numbers.

**Parameters:**

| Option | Type | Description |
|--------|------|-------------|
| `from` | `number` | Starting block (default: current) |
| `to` | `number` | Ending block (default: infinite) |
| `mode` | `BlockchainMode` | Finality mode |

**Returns:** `AsyncGenerator<number>`

```js
// Stream new block numbers indefinitely
for await (const num of client.blockchain.getBlockNumbers()) {
  console.log(`New block: ${num}`);
}

// Process specific range
for await (const num of client.blockchain.getBlockNumbers({ 
  from: 50000000, 
  to: 50000100 
})) {
  console.log(`Processing block ${num}`);
}

// Get latest blocks (may include reversible)
for await (const num of client.blockchain.getBlockNumbers({
  mode: BlockchainMode.Latest
})) {
  console.log(`Head block: ${num}`);
}
```

---

#### `getBlocks(options?)`

Returns an async iterator of full blocks.

**Returns:** `AsyncGenerator<SignedBlock>`

```js
// Stream all new blocks
for await (const block of client.blockchain.getBlocks()) {
  console.log(`Block #${block.block_id} by @${block.witness}`);
  console.log(`  Transactions: ${block.transactions.length}`);
  
  // Process each transaction
  for (const tx of block.transactions) {
    for (const [opType, opData] of tx.operations) {
      // Handle operations
    }
  }
}

// Start from specific block
for await (const block of client.blockchain.getBlocks({ from: 50000000 })) {
  // Process historical blocks
  if (block.block_id === "target") break;
}
```

---

#### `getOperations(options?)`

Returns an async iterator of all operations (including virtual).

**Returns:** `AsyncGenerator<AppliedOperation>`

```js
// Stream all operations
for await (const appliedOp of client.blockchain.getOperations()) {
  const [opType, opData] = appliedOp.op;
  
  switch (opType) {
    case "transfer":
      console.log(`Transfer: ${opData.from} → ${opData.to}: ${opData.amount}`);
      break;
    case "vote":
      const voteType = opData.weight > 0 ? "upvote" : opData.weight < 0 ? "downvote" : "unvote";
      console.log(`Vote: ${opData.voter} ${voteType} @${opData.author}/${opData.permlink}`);
      break;
    case "curation_reward":  // Virtual operation
      console.log(`Curation reward: ${opData.curator} earned ${opData.reward}`);
      break;
  }
}
```

---

#### Stream Methods (Node.js Streams)

Convert iterators to Node.js readable streams.

**Returns:** `ReadableStream`

```js
// Block number stream
const numStream = client.blockchain.getBlockNumberStream();

// Block stream
const blockStream = client.blockchain.getBlockStream();

// Operations stream
const opStream = client.blockchain.getOperationsStream();

// Use with pipes
const es = require("event-stream");

blockStream
  .pipe(es.map((block, cb) => {
    cb(null, `Block ${block.block_id}\n`);
  }))
  .pipe(process.stdout);
```

---

### Broadcast API

The broadcast API sends transactions to the blockchain and returns a `TransactionConfirmation`.

<details>
<summary><strong>📤 Broadcast Response (TransactionConfirmation)</strong></summary>

```js
{
  id: "trx123abc...",     // Transaction ID
  block_num: 12345678,    // Block number where included
  trx_num: 5,             // Transaction index in block
  expired: false          // Whether transaction expired
}
```

</details>

---

#### Voting on Content

```js
import { Client, PrivateKey } from "@pixagram/dpixa";

const client = new Client(["https://api.pixagram.io"]);
const postingKey = PrivateKey.fromLogin("myuser", "mypassword", "posting");

// Upvote 100%
const result = await client.broadcast.vote({
  voter: "myuser",
  author: "post-author",
  permlink: "post-permlink",
  weight: 10000  // 100% = 10000
}, postingKey);

console.log(`Vote included in block ${result.block_num}`);
```

**Vote Weight Guide:**

| Weight | Meaning |
|--------|---------|
| `10000` | 100% upvote |
| `5000` | 50% upvote |
| `0` | Remove vote |
| `-5000` | 50% downvote |
| `-10000` | 100% downvote |

---

#### Transferring Funds

```js
const activeKey = PrivateKey.fromLogin("myuser", "mypassword", "active");

// Transfer PIXA
await client.broadcast.transfer({
  from: "myuser",
  to: "recipient",
  amount: "10.000 PIXA",
  memo: "Here's your payment!"
}, activeKey);

// Transfer PXS
await client.broadcast.transfer({
  from: "myuser",
  to: "recipient",
  amount: "5.000 PXS",
  memo: "PXS transfer"
}, activeKey);

// Encrypted memo (starts with #)
const memoKey = PrivateKey.fromLogin("myuser", "mypassword", "memo");
const recipientMemoKey = "PIX7abc..."; // Get from recipient's account

const encryptedMemo = Memo.encode(memoKey, recipientMemoKey, "Secret message");

await client.broadcast.transfer({
  from: "myuser",
  to: "recipient",
  amount: "1.000 PIXA",
  memo: encryptedMemo  // "#encoded..."
}, activeKey);
```

---

#### Creating Posts and Comments

```js
const postingKey = PrivateKey.fromLogin("myuser", "mypassword", "posting");

// Create a new post
await client.broadcast.comment({
  parent_author: "",              // Empty for root posts
  parent_permlink: "photography", // Category/tag
  author: "myuser",
  permlink: "my-first-photo-post",
  title: "My First Photography Post",
  body: `
# Hello World!

This is my first post with **markdown** support.

![My Photo](https://example.com/photo.jpg)
  `,
  json_metadata: JSON.stringify({
    tags: ["photography", "nature", "introduction"],
    image: ["https://example.com/photo.jpg"],
    app: "myapp/1.0",
    format: "markdown"
  })
}, postingKey);

// Reply to a post
await client.broadcast.comment({
  parent_author: "originalauthor",
  parent_permlink: "original-post",
  author: "myuser",
  permlink: "re-originalauthor-original-post-20240115",
  title: "",  // Replies typically have no title
  body: "Great post! Thanks for sharing this.",
  json_metadata: JSON.stringify({
    tags: ["photography"],
    app: "myapp/1.0"
  })
}, postingKey);
```

---

#### Custom JSON Operations

```js
// Follow a user
await client.broadcast.customJson({
  required_auths: [],
  required_posting_auths: ["myuser"],
  id: "follow",
  json: JSON.stringify([
    "follow",
    {
      follower: "myuser",
      following: "targetuser",
      what: ["blog"]  // ["blog"] to follow, [] to unfollow
    }
  ])
}, postingKey);

// Reblog/Resteem a post
await client.broadcast.customJson({
  required_auths: [],
  required_posting_auths: ["myuser"],
  id: "follow",
  json: JSON.stringify([
    "reblog",
    {
      account: "myuser",
      author: "post-author",
      permlink: "post-permlink"
    }
  ])
}, postingKey);
```

---

#### Claiming Rewards

```js
const postingKey = PrivateKey.fromLogin("myuser", "mypassword", "posting");

// First, check pending rewards
const [account] = await client.database.getAccounts(["myuser"]);

console.log(`Pending rewards:`);
console.log(`  PIXA: ${account.reward_pixa_balance}`);
console.log(`  PXS: ${account.reward_pxs_balance}`);
console.log(`  VESTS: ${account.reward_vesting_balance}`);

// Claim all rewards
await client.broadcast.claimRewardBalance({
  account: "myuser",
  reward_pixa: account.reward_pixa_balance,
  reward_pxs: account.reward_pxs_balance,
  reward_vests: account.reward_vesting_balance
}, postingKey);
```

---

### Resource Credits API

The RC API helps manage and monitor resource credits (transaction bandwidth).

---

#### `findRCAccounts(usernames)`

Get RC account information for multiple users.

**Returns:** `Promise<RCAccount[]>`

```js
const rcAccounts = await client.rc.findRCAccounts(["alice", "bob"]);

for (const rc of rcAccounts) {
  console.log(`@${rc.account}: ${rc.rc_manabar.current_mana} RC`);
}
```

---

#### `getRCMana(username)` / `getVPMana(username)`

Get calculated mana (regenerated to current time).

**Returns:** `Promise<Manabar>`

```js
// Get RC mana
const rcMana = await client.rc.getRCMana("alice");
console.log(`RC: ${rcMana.current_mana} / ${rcMana.max_mana} (${rcMana.percentage}%)`);

// Get Voting Power mana
const vpMana = await client.rc.getVPMana("alice");
console.log(`VP: ${vpMana.percentage}%`);
```

<details>
<summary><strong>📤 Example Manabar Response</strong></summary>

```js
{
  current_mana: "9500000000000",
  max_mana: "10000000000000",
  percentage: 95  // 95% mana remaining
}
```

</details>

---

### Pixamind API

The Pixamind API provides access to community features and notifications.

---

#### `getRankedPosts(options)`

Get trending, hot, or new posts with community support.

**Returns:** `Promise<Discussion[]>`

```js
const posts = await client.pixamind.getRankedPosts({
  sort: "trending",
  tag: "photography",
  limit: 20
});
```

---

#### `getCommunity(options)`

Get community details.

**Returns:** `Promise<CommunityDetail[]>`

```js
const community = await client.pixamind.getCommunity({
  name: "hive-123456"
});
```

<details>
<summary><strong>📤 Example Response</strong></summary>

```js
{
  id: 1234,
  name: "hive-123456",
  title: "Photography Lovers",
  about: "A community for photography enthusiasts",
  lang: "en",
  type_id: 1,
  is_nsfw: false,
  subscribers: 5000,
  sum_pending: 1500,
  num_pending: 100,
  num_authors: 200,
  created_at: "2021-01-01T00:00:00",
  avatar_url: "https://...",
  description: "Welcome to our community!",
  flag_text: "",
  settings: {},
  team: ["admin1", "mod1", "mod2"],
  admins: ["admin1"]
}
```

</details>

---

#### `getAccountNotifications(options)`

Get notifications for an account.

**Returns:** `Promise<Notifications[]>`

```js
const notifications = await client.pixamind.getAccountNotifications({
  account: "alice",
  limit: 50
});
```

<details>
<summary><strong>📤 Example Response</strong></summary>

```js
[
  {
    id: 12345,
    type: "vote",
    score: 50,
    date: "2024-01-15T12:30:00",
    msg: "@bob voted on your post",
    url: "@alice/my-post"
  },
  {
    id: 12344,
    type: "reply",
    score: 100,
    date: "2024-01-15T12:25:00",
    msg: "@charlie replied to your post",
    url: "@alice/my-post#@charlie/re-alice-my-post"
  }
]
```

</details>

---

### Account By Key API

Find accounts associated with a public key.

---

#### `getKeyReferences(keys)`

Find all accounts that use a specific public key.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `keys` | `(string \| PublicKey)[]` | Array of public keys |

**Returns:** `Promise<AccountsByKey>`

```js
const result = await client.keys.getKeyReferences([
  "PIX7abc123...",
  "PIX7xyz789..."
]);

// result.accounts = [["alice", "alice-alt"], ["bob"]]
```

**Use Case Example:**

```js
// Find account for a key
const key = PrivateKey.fromLogin("user", "pass", "posting").createPublic();
const { accounts } = await client.keys.getKeyReferences([key.toString()]);

if (accounts[0].length > 0) {
  console.log(`Key belongs to: ${accounts[0].join(", ")}`);
} else {
  console.log("Key not found on any account");
}
```

---

## Working with Assets

### Asset Class

The `Asset` class provides a convenient way to work with blockchain tokens.

#### Creating Assets

```js
import { Asset } from "@pixagram/dpixa";

// From string (most common)
const pixa = Asset.fromString("100.000 PIXA");
const pxs = Asset.fromString("50.500 PXS");
const vests = Asset.fromString("1000000.000000 VESTS");

// From number with symbol
const amount = Asset.from(100, "PIXA");  // "100.000 PIXA"

// Using constructor
const asset = new Asset(100.5, "PIXA");  // "100.500 PIXA"

// Validate expected symbol
const validated = Asset.fromString("100.000 PIXA", "PIXA");  // OK
// Asset.fromString("100.000 PXS", "PIXA");  // Throws!
```

#### Asset Properties & Methods

```js
const asset = Asset.fromString("123.456 PIXA");

// Properties
asset.amount;         // 123.456 (number)
asset.symbol;         // "PIXA" (string)
asset.getPrecision(); // 3 (decimal places)

// Arithmetic (returns NEW Asset)
asset.add(10);           // "133.456 PIXA"
asset.subtract(20);      // "103.456 PIXA"
asset.multiply(2);       // "246.912 PIXA"
asset.divide(2);         // "61.728 PIXA"

// Static methods
Asset.min(a, b);    // Returns smaller
Asset.max(a, b);    // Returns larger

// Serialization
asset.toString();  // "123.456 PIXA"
asset.toJSON();    // "123.456 PIXA"
```

<details>
<summary><strong>📋 Asset Symbols Reference</strong></summary>

| Symbol | Description | Precision | Example |
|--------|-------------|-----------|---------|
| `PIXA` | Main token | 3 | `"100.000 PIXA"` |
| `PXS` | Pixa Dollar (stablecoin) | 3 | `"50.500 PXS"` |
| `VESTS` | Vesting shares (Pixa Power) | 6 | `"1000000.000000 VESTS"` |
| `TESTS` | Testnet main token | 3 | `"100.000 TESTS"` |
| `TPS` | Testnet dollar | 3 | `"50.000 TPS"` |

</details>

---

### Price Class

The `Price` class represents an exchange rate between two assets.

```js
import { Price, Asset } from "@pixagram/dpixa";

// Create from Asset instances
const price = new Price(
  Asset.fromString("1.000 PIXA"),   // base
  Asset.fromString("0.500 PXS")     // quote
);
// Means: 1 PIXA = 0.5 PXS

// Create from object
const price2 = Price.from({
  base: "1.000 PIXA",
  quote: "0.500 PXS"
});

// Convert between assets
const pixaAmount = Asset.fromString("100.000 PIXA");
const pxsValue = price.convert(pixaAmount);
console.log(pxsValue.toString());  // "50.000 PXS"

// String representation
console.log(price.toString());  // "1.000 PIXA:0.500 PXS"
```

---

### Helper Functions

#### `getVestingSharePrice(props)`

Calculate the current VESTS to PIXA conversion rate.

**Returns:** `Price`

```js
import { getVestingSharePrice } from "@pixagram/dpixa";

const props = await client.database.getDynamicGlobalProperties();
const vestingPrice = getVestingSharePrice(props);

// Convert VESTS to PIXA
const vests = Asset.fromString("1000000.000000 VESTS");
const pixa = vestingPrice.convert(vests);
console.log(`1M VESTS = ${pixa}`);  // e.g., "500.000 PIXA"
```

#### `getVests(account, subtractDelegated?, addReceived?)`

Calculate effective vesting shares for an account.

**Returns:** `number`

```js
import { getVests } from "@pixagram/dpixa";

const [account] = await client.database.getAccounts(["alice"]);

// Get total effective VESTS
const totalVests = getVests(account, true, true);
// Subtracts delegated, adds received

// Get only owned VESTS (no delegations)
const ownedVests = getVests(account, true, false);

// Get raw VESTS (ignore delegations)
const rawVests = getVests(account, false, false);
```

---

## Cryptography

### Private Keys

#### Creating Private Keys

```js
import { PrivateKey } from "@pixagram/dpixa";

// From username/password (most common method)
const postingKey = PrivateKey.fromLogin("username", "password", "posting");
const activeKey = PrivateKey.fromLogin("username", "password", "active");
const ownerKey = PrivateKey.fromLogin("username", "password", "owner");
const memoKey = PrivateKey.fromLogin("username", "password", "memo");

// From WIF (Wallet Import Format) string
const key = PrivateKey.fromString("5KQwrPbwdL6PhXujxW37FSSQZ1JiwsST4cqQzDeyXtP79zkvFD3");

// From arbitrary seed
const seedKey = PrivateKey.fromSeed("my-secret-seed-phrase");

// From buffer
const bufferKey = PrivateKey.from(someBuffer);
```

<details>
<summary><strong>📋 Key Roles Reference</strong></summary>

| Role | Usage | Required For |
|------|-------|--------------|
| `owner` | Account recovery, changing keys | Changing owner/active/posting keys, account recovery |
| `active` | Financial operations | Transfers, power up/down, witness voting, market orders |
| `posting` | Social operations | Posting, commenting, voting, following |
| `memo` | Private messaging | Encrypting/decrypting private memos |

**Security Note:** Always use the minimum required key. Never use owner key for regular operations.

</details>

#### Using Private Keys

```js
const privateKey = PrivateKey.fromLogin("user", "pass", "posting");

// Get corresponding public key
const publicKey = privateKey.createPublic();
console.log(publicKey.toString());  // "PIX7abc..."

// Sign a message (32-byte hash)
const message = cryptoUtils.sha256(Buffer.from("Hello, World!"));
const signature = privateKey.sign(message);

// Export as WIF string
const wif = privateKey.toString();
console.log(wif);  // "5K..."

// Get shared secret (for memo encryption)
const recipientPubKey = PublicKey.fromString("PIX7xyz...");
const sharedSecret = privateKey.get_shared_secret(recipientPubKey);
```

---

### Public Keys

```js
import { PublicKey, PrivateKey } from "@pixagram/dpixa";

// From string
const pubKey = PublicKey.fromString("PIX7hLHCpMfLeHD4pkpKPrCFRGqPKcqLp4GZrw2NVHHLv9FpT4rQz");

// From private key
const privateKey = PrivateKey.fromLogin("user", "pass", "posting");
const publicKey = privateKey.createPublic();

// Verify a signature
const message = cryptoUtils.sha256(Buffer.from("Hello"));
const signature = privateKey.sign(message);
const isValid = publicKey.verify(message, signature);
console.log(`Signature valid: ${isValid}`);  // true

// Export
const wif = publicKey.toString();  // "PIX7hLHCpM..."
```

---

### Signatures

```js
import { Signature, PrivateKey, cryptoUtils } from "@pixagram/dpixa";

const privateKey = PrivateKey.fromLogin("user", "pass", "active");
const message = cryptoUtils.sha256(Buffer.from("Sign this message"));

// Create signature
const signature = privateKey.sign(message);

// Export signature
const sigString = signature.toString();  // Hex string
const sigBuffer = signature.toBuffer();  // Buffer

// Import signature
const importedSig = Signature.fromString(sigString);
const fromBuffer = Signature.fromBuffer(sigBuffer);

// Recover public key from signature
const recoveredPubKey = signature.recover(message);
```

---

### Memo Encryption

```js
import { Memo, PrivateKey } from "@pixagram/dpixa";

// Get recipient's public memo key from their account
const [recipient] = await client.database.getAccounts(["recipient"]);
const recipientMemoKey = recipient.memo_key;

// Sender's private memo key
const senderPrivate = PrivateKey.fromLogin("sender", "password", "memo");

// Encrypt a memo
const encrypted = Memo.encode(
  senderPrivate,
  recipientMemoKey,
  "This is a secret message!"
);
console.log(encrypted);  // "#JfoiM3FbR3..." (starts with #)

// Decrypt (recipient side)
const recipientPrivate = PrivateKey.fromLogin("recipient", "password", "memo");
const decrypted = Memo.decode(recipientPrivate, encrypted);
console.log(decrypted);  // "This is a secret message!"
```

---

### Crypto Utilities

```js
import { cryptoUtils } from "@pixagram/dpixa";

// Hashing
const sha256 = cryptoUtils.sha256("Hello World");           // Buffer
const doubleSha = cryptoUtils.doubleSha256("Hello");        // sha256(sha256(x))
const ripemd = cryptoUtils.ripemd160("Hello");              // Buffer

// Key encoding
const encoded = cryptoUtils.encodePrivate(keyBuffer);   // WIF string
const decoded = cryptoUtils.decodePrivate("5K...");     // Buffer
const pubEncoded = cryptoUtils.encodePublic(pubKeyBuffer, "PIX");

// Validation
const isWif = cryptoUtils.isWif("5KQwrPbwd...");        // true
const isCanonical = cryptoUtils.isCanonicalSignature(sigBuffer);

// Transaction utilities
const digest = cryptoUtils.transactionDigest(transaction);
const txId = cryptoUtils.generateTrxId(transaction);

// Sign a transaction
const signedTx = cryptoUtils.signTransaction(
  transaction,
  [privateKey1, privateKey2],  // Can use multiple keys
  chainId  // Optional, defaults to main chain
);
```

---

## Building Transactions

For advanced use cases, you can build and sign transactions manually.

```js
import { Client, PrivateKey, cryptoUtils } from "@pixagram/dpixa";

const client = new Client(["https://api.pixagram.io"]);

// Get reference block info
const props = await client.database.getDynamicGlobalProperties();
const refBlockNum = props.head_block_number - 3;
const refBlock = await client.database.getBlock(refBlockNum);

// Build transaction
const transaction = {
  ref_block_num: refBlockNum & 0xFFFF,
  ref_block_prefix: Buffer.from(refBlock.block_id, "hex").readUInt32LE(4),
  expiration: new Date(Date.now() + 60000).toISOString().slice(0, -5),
  operations: [
    ["vote", {
      voter: "myuser",
      author: "post-author",
      permlink: "post-permlink",
      weight: 10000
    }]
  ],
  extensions: []
};

// Sign transaction
const privateKey = PrivateKey.fromLogin("myuser", "password", "posting");
const signedTx = cryptoUtils.signTransaction(
  transaction,
  [privateKey],
  client.chainId
);

// Broadcast
const result = await client.call("condenser_api", "broadcast_transaction_synchronous", [signedTx]);
console.log(`Transaction ID: ${result.id}`);
```

---

## Operations Reference

<details>
<summary><strong>📋 Transfer Operations</strong></summary>

### `transfer`
```js
["transfer", {
  from: "sender",
  to: "recipient",
  amount: "10.000 PIXA",  // or PXS
  memo: "Optional message"
}]
```

### `transfer_to_vesting` (Power Up)
```js
["transfer_to_vesting", {
  from: "sender",
  to: "recipient",  // Can be same or different
  amount: "100.000 PIXA"
}]
```

### `withdraw_vesting` (Power Down)
```js
["withdraw_vesting", {
  account: "user",
  vesting_shares: "1000000.000000 VESTS"  // 0 to cancel
}]
```

### `delegate_vesting_shares`
```js
["delegate_vesting_shares", {
  delegator: "user",
  delegatee: "recipient",
  vesting_shares: "100000.000000 VESTS"  // 0 to undelegate
}]
```

### `recurrent_transfer`
```js
["recurrent_transfer", {
  from: "sender",
  to: "recipient",
  amount: "10.000 PIXA",
  memo: "Monthly payment",
  recurrence: 24,    // Hours between transfers
  executions: 12,    // Number of transfers (0 to cancel)
  extensions: []
}]
```

</details>

<details>
<summary><strong>📋 Content Operations</strong></summary>

### `comment`
```js
["comment", {
  parent_author: "",           // Empty for root post
  parent_permlink: "category", // Category/tag for posts
  author: "user",
  permlink: "my-post",
  title: "Post Title",         // Empty for comments
  body: "Post content...",
  json_metadata: JSON.stringify({
    tags: ["tag1", "tag2"],
    image: ["https://..."],
    app: "myapp/1.0"
  })
}]
```

### `comment_options`
```js
["comment_options", {
  author: "user",
  permlink: "my-post",
  max_accepted_payout: "1000000.000 PXS",
  percent_pxs: 10000,  // 0-10000
  allow_votes: true,
  allow_curation_rewards: true,
  extensions: [
    [0, {
      beneficiaries: [
        { account: "beneficiary1", weight: 1000 }  // 10%
      ]
    }]
  ]
}]
```

### `vote`
```js
["vote", {
  voter: "user",
  author: "post_author",
  permlink: "post_permlink",
  weight: 10000  // -10000 to 10000
}]
```

### `delete_comment`
```js
["delete_comment", {
  author: "user",
  permlink: "my-post"
}]
```

</details>

<details>
<summary><strong>📋 Account Operations</strong></summary>

### `account_create`
```js
["account_create", {
  fee: "3.000 PIXA",
  creator: "existing_user",
  new_account_name: "newuser",
  owner: { weight_threshold: 1, account_auths: [], key_auths: [["PIX...", 1]] },
  active: { weight_threshold: 1, account_auths: [], key_auths: [["PIX...", 1]] },
  posting: { weight_threshold: 1, account_auths: [], key_auths: [["PIX...", 1]] },
  memo_key: "PIX...",
  json_metadata: "{}"
}]
```

### `claim_reward_balance`
```js
["claim_reward_balance", {
  account: "user",
  reward_pixa: "1.000 PIXA",
  reward_pxs: "0.500 PXS",
  reward_vests: "100.000000 VESTS"
}]
```

### `account_witness_vote`
```js
["account_witness_vote", {
  account: "user",
  witness: "witness_name",
  approve: true  // false to remove vote
}]
```

</details>

<details>
<summary><strong>📋 Custom Operations</strong></summary>

### `custom_json`
```js
["custom_json", {
  required_auths: [],
  required_posting_auths: ["user"],
  id: "follow",                 // Operation identifier (max 32 chars)
  json: JSON.stringify([...])   // JSON payload
}]
```

</details>

<details>
<summary><strong>📋 Virtual Operations (Read-Only)</strong></summary>

| Operation | Description |
|-----------|-------------|
| `author_reward` | Author payout |
| `curation_reward` | Curator payout |
| `comment_reward` | Comment/post payout |
| `fill_convert_request` | Conversion completed |
| `fill_vesting_withdraw` | Power down payment |
| `fill_order` | Market order filled |
| `producer_reward` | Witness block reward |
| `interest` | PXS interest payment |
| `return_vesting_delegation` | Delegation returned |

</details>

---

## Utilities

### Operation Bitmask Filter

```js
import { utils } from "@pixagram/dpixa";

const op = utils.operationOrders;

// Create filter for specific operations
const filter = utils.makeBitMaskFilter([
  op.vote,
  op.comment,
  op.transfer,
  op.custom_json
]);

// Use with getAccountHistory
const history = await client.database.getAccountHistory("alice", -1, 100, filter);
```

### Sleep

```js
await utils.sleep(2000);  // Wait 2 seconds
```

### Copy Objects

```js
const copy = utils.copy(originalObject);  // Deep copy
```

### Iterator to Stream

```js
const stream = utils.iteratorStream(client.blockchain.getBlocks());
stream.on("data", (block) => console.log(block));
```

### Build Witness Update

```js
const witnessOp = utils.buildWitnessUpdateOp("mywitness", {
  key: publicKey,
  account_creation_fee: "3.000 PIXA",
  maximum_block_size: 65536,
  pxs_interest_rate: 1000,
  url: "https://mywitness.com"
});
```

---

## Serialization

The `Types` object provides serializers for blockchain data types.

```js
import { Types } from "@pixagram/dpixa";

// Available serializers
Types.String      // String
Types.UInt8       // Unsigned 8-bit integer
Types.UInt16      // Unsigned 16-bit integer
Types.UInt32      // Unsigned 32-bit integer
Types.UInt64      // Unsigned 64-bit integer
Types.Int64       // Signed 64-bit integer
Types.Boolean     // Boolean
Types.Date        // Date string
Types.Asset       // Asset string
Types.PublicKey   // Public key
Types.Authority   // Authority object
Types.Price       // Price object
Types.Operation   // Operation tuple
Types.Transaction // Transaction object

// Compound serializers
Types.Array(itemSerializer)
Types.Optional(valueSerializer)
Types.Object(keySerializers)
Types.FlatMap(keySerializer, valueSerializer)
```

---

## Error Handling

```js
try {
  await client.broadcast.transfer({
    from: "alice",
    to: "bob",
    amount: "10.000 PIXA",
    memo: ""
  }, activeKey);
} catch (error) {
  if (error.message.includes("insufficient")) {
    console.error("Insufficient balance");
  } else if (error.message.includes("authority")) {
    console.error("Wrong key or insufficient authority");
  } else if (error.message.includes("bandwidth")) {
    console.error("Insufficient resource credits");
  } else {
    console.error("Error:", error.message);
  }
}
```

### Retry Pattern

```js
async function withRetry(fn, maxRetries = 3, delay = 1000) {
  for (let i = 0; i < maxRetries; i++) {
    try {
      return await fn();
    } catch (error) {
      if (i === maxRetries - 1) throw error;
      console.log(`Retry ${i + 1}/${maxRetries} in ${delay}ms...`);
      await utils.sleep(delay);
      delay *= 2;
    }
  }
}

const accounts = await withRetry(() => client.database.getAccounts(["alice"]));
```

---

## Types & Interfaces

<details>
<summary><strong>📋 Account Interface</strong></summary>

```typescript
interface Account {
  id: number;
  name: string;
  owner: Authority;
  active: Authority;
  posting: Authority;
  memo_key: string;
  json_metadata: string;
  posting_json_metadata: string;
  proxy: string;
  balance: string | Asset;
  savings_balance: string | Asset;
  pxs_balance: string | Asset;
  vesting_shares: string | Asset;
  delegated_vesting_shares: string | Asset;
  received_vesting_shares: string | Asset;
  reward_pixa_balance: string | Asset;
  reward_pxs_balance: string | Asset;
  reward_vesting_balance: string | Asset;
  voting_power: number;
  voting_manabar: {
    current_mana: string | number;
    last_update_time: number;
  };
  post_count: number;
  created: string;
  last_post: string;
  last_vote_time: string;
  witnesses_voted_for: number;
}
```

</details>

<details>
<summary><strong>📋 SignedBlock Interface</strong></summary>

```typescript
interface SignedBlock {
  previous: string;
  timestamp: string;
  witness: string;
  transaction_merkle_root: string;
  extensions: any[];
  witness_signature: string;
  block_id: string;
  signing_key: string;
  transaction_ids: string[];
  transactions: Transaction[];
}
```

</details>

<details>
<summary><strong>📋 Transaction Interface</strong></summary>

```typescript
interface Transaction {
  ref_block_num: number;
  ref_block_prefix: number;
  expiration: string;
  operations: Operation[];
  extensions: any[];
}

interface SignedTransaction extends Transaction {
  signatures: string[];
}

interface TransactionConfirmation {
  id: string;
  block_num: number;
  trx_num: number;
  expired: boolean;
}
```

</details>

<details>
<summary><strong>📋 Authority Interface</strong></summary>

```typescript
interface AuthorityType {
  weight_threshold: number;
  account_auths: [string, number][];
  key_auths: [string | PublicKey, number][];
}
```

</details>

---

## Constants

```js
import { 
  VERSION,
  DEFAULT_ADDRESS_PREFIX,
  DEFAULT_CHAIN_ID,
  NETWORK_ID
} from "@pixagram/dpixa";

console.log(VERSION);                // Library version string
console.log(DEFAULT_ADDRESS_PREFIX); // "PIX"
console.log(DEFAULT_CHAIN_ID);       // Buffer (32 bytes)
console.log(NETWORK_ID);             // Buffer (network ID for WIF)
```

---

## Advanced Usage

### Custom Backoff Strategy

```js
const client = new Client(["https://api.pixagram.io"], {
  backoff: (tries) => {
    // Exponential backoff with jitter
    const base = Math.min(1000 * Math.pow(2, tries), 30000);
    const jitter = Math.random() * 1000;
    return base + jitter;
  }
});
```

### Connection Pooling (Node.js)

```js
const https = require("https");

const agent = new https.Agent({
  keepAlive: true,
  maxSockets: 10
});

const client = new Client(["https://api.pixagram.io"], {
  agent: agent
});
```

### Building a Vote Bot

```js
async function autoVoter(authors, weight = 10000) {
  const postingKey = PrivateKey.fromLogin("mybot", "password", "posting");
  
  for await (const op of client.blockchain.getOperations()) {
    const [opType, opData] = op.op;
    
    if (opType === "comment" && 
        opData.parent_author === "" &&  // Root post only
        authors.includes(opData.author)) {
      
      try {
        await client.broadcast.vote({
          voter: "mybot",
          author: opData.author,
          permlink: opData.permlink,
          weight: weight
        }, postingKey);
        
        console.log(`Voted on @${opData.author}/${opData.permlink}`);
      } catch (error) {
        console.error(`Vote failed: ${error.message}`);
      }
    }
  }
}

autoVoter(["favorite-author1", "favorite-author2"]);
```

---

## Important Notes

> ⚠️ **WebSocket Removed**: As of v0.7.0, WebSocket support has been removed. Use HTTP(S) URLs.

> 💡 **CORS**: If running your own node, configure proper CORS headers for browser access.

> 🔐 **Security**: Never expose private keys in client-side code. Use minimum required key level.

> 📡 **Node Selection**: Use multiple RPC nodes for reliability with automatic failover.

---

## License

MIT

---

*Share and Enjoy!* 🚀