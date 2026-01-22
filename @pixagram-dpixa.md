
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
- [Working with Assets](#working-with-assets)
- [Cryptography](#cryptography)
  - [Private Keys](#private-keys)
  - [Public Keys](#public-keys)
  - [Signatures](#signatures)
  - [Memo Encryption](#memo-encryption)
- [Operations](#operations)
- [Utilities](#utilities)
- [API Reference](#api-reference)
- [Types & Interfaces](#types--interfaces)

---

## Installation

### Via npm

```bash
npm install @pixagram/dpixa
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

client.broadcast.vote({
  voter: "username",
  author: "some-author",
  permlink: "some-post",
  weight: 10000  // 100% upvote
}, key).then(result => {
  console.log(`Included in block: ${result.block_num}`);
});
```

---

## Core Concepts

### Client

The `Client` class is your main entry point to interact with the Pixa blockchain. It manages RPC connections, provides access to various APIs, and handles failover between multiple nodes.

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
const client = new Client(["https://api.pixagram.io"], {
  timeout: 30000,              // Request timeout in ms (default: 60000)
  failoverThreshold: 3,        // Retry rounds before giving up
  consoleOnFailover: true,     // Log when failing over to another node
  addressPrefix: "PIX",        // Network address prefix
  chainId: "your-chain-id"     // Custom chain ID
});
```

<details>
<summary><strong>📋 Client Options Reference</strong></summary>

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `timeout` | `number` | `60000` | Request timeout in milliseconds |
| `failoverThreshold` | `number` | `3` | Number of retry rounds before failing |
| `consoleOnFailover` | `boolean` | `false` | Log failover events to console |
| `addressPrefix` | `string` | `"PIX"` | Network address prefix |
| `chainId` | `string` | Main chain ID | Blockchain chain ID |
| `agent` | `http.Agent` | `https.globalAgent` | Custom HTTP agent for keep-alive |
| `backoff` | `function` | Default backoff | Custom retry backoff function |

</details>

#### Client Properties

```js
// Access different APIs
client.database   // DatabaseAPI - Query blockchain state
client.broadcast  // BroadcastAPI - Send transactions
client.blockchain // Blockchain - Stream blocks and operations
client.rc         // RCAPI - Resource credits
client.keys       // AccountByKeyAPI - Find accounts by key
client.pixamind   // PixamindAPI - Community features

// Network configuration
client.chainId        // Buffer - Current chain ID
client.addressPrefix  // string - Address prefix (e.g., "PIX")
client.currentAddress // string - Currently active RPC node
```

#### Using Testnet

```js
// Create a client configured for testnet
const testClient = Client.testnet();
```

---

### Database API

The `DatabaseAPI` provides methods to query blockchain state, retrieve accounts, blocks, and content.

#### Getting Global Properties

```js
// Get current blockchain state
const props = await client.database.getDynamicGlobalProperties();

console.log({
  currentBlock: props.head_block_number,
  currentWitness: props.current_witness,
  totalVestingFund: props.total_vesting_fund_pixa,
  totalVestingShares: props.total_vesting_shares
});
```

#### Fetching Accounts

```js
// Get multiple accounts at once
const accounts = await client.database.getAccounts(["alice", "bob", "charlie"]);

accounts.forEach(account => {
  console.log(`@${account.name}: ${account.balance} | ${account.vesting_shares}`);
});
```

#### Getting Discussions (Posts)

```js
// Get trending posts
const trending = await client.database.getDiscussions("trending", {
  tag: "photography",
  limit: 10
});

// Get posts from a specific author's blog
const blog = await client.database.getDiscussions("blog", {
  tag: "alice",  // For 'blog' and 'feed', tag is the username
  limit: 20
});

// Paginate through results
const page2 = await client.database.getDiscussions("trending", {
  tag: "photography",
  limit: 10,
  start_author: trending[9].author,
  start_permlink: trending[9].permlink
});
```

<details>
<summary><strong>📋 Discussion Query Categories</strong></summary>

| Category | Description |
|----------|-------------|
| `trending` | Posts sorted by trending algorithm |
| `hot` | Hot posts |
| `created` | Newest posts |
| `promoted` | Promoted posts |
| `active` | Recently active posts |
| `blog` | Posts from an author's blog (tag = username) |
| `feed` | Posts from accounts a user follows (tag = username) |
| `comments` | Comments by an author |
| `votes` | Posts sorted by votes |
| `children` | Posts sorted by number of comments |
| `cashout` | Posts approaching payout |

</details>

#### Getting Blocks

```js
// Get a specific block header
const header = await client.database.getBlockHeader(12345678);

// Get a full block with transactions
const block = await client.database.getBlock(12345678);

console.log(`Block ${block.block_id} by @${block.witness}`);
console.log(`Transactions: ${block.transactions.length}`);
```

#### Account History

```js
import { utils } from "@pixagram/dpixa";

// Get last 100 operations for an account
const history = await client.database.getAccountHistory("alice", -1, 100);

// Filter specific operation types
const op = utils.operationOrders;
const transferFilter = utils.makeBitMaskFilter([
  op.transfer,
  op.transfer_to_vesting,
  op.transfer_to_savings,
  op.transfer_from_savings
]);

const transfers = await client.database.getAccountHistory(
  "alice", -1, 100, transferFilter
);
```

#### Vesting Delegations

```js
// Get delegations made by an account
const delegations = await client.database.getVestingDelegations(
  "alice",  // delegator
  "",       // start from (for pagination)
  100       // limit
);

delegations.forEach(d => {
  console.log(`${d.delegator} → ${d.delegatee}: ${d.vesting_shares}`);
});
```

---

### Blockchain

The `Blockchain` helper provides streaming capabilities for real-time blockchain data.

#### Streaming Blocks

```js
// Stream all new blocks
for await (const block of client.blockchain.getBlocks()) {
  console.log(`New block #${block.block_id}`);
  
  for (const tx of block.transactions) {
    console.log(`  Transaction with ${tx.operations.length} operations`);
  }
}

// Start from a specific block
for await (const block of client.blockchain.getBlocks({ from: 50000000 })) {
  // Process historical blocks
}

// Stream only irreversible blocks (default)
for await (const block of client.blockchain.getBlocks({
  mode: BlockchainMode.Irreversible
})) {
  // These blocks are confirmed and won't be reversed
}

// Stream latest blocks (may include reversible)
import { BlockchainMode } from "@pixagram/dpixa";

for await (const block of client.blockchain.getBlocks({
  mode: BlockchainMode.Latest
})) {
  // Faster but may include blocks that get reversed
}
```

#### Streaming Operations

```js
// Stream all operations from the blockchain
for await (const op of client.blockchain.getOperations()) {
  const [opName, opData] = op.op;
  
  if (opName === "transfer") {
    console.log(`${opData.from} sent ${opData.amount} to ${opData.to}`);
  }
  
  if (opName === "vote") {
    console.log(`${opData.voter} voted on @${opData.author}/${opData.permlink}`);
  }
}
```

#### Using Node.js Streams

```js
const es = require("event-stream");
const util = require("util");

const stream = client.blockchain.getBlockStream();

stream
  .pipe(es.map((block, callback) => {
    callback(null, util.inspect(block, { colors: true }) + "\n");
  }))
  .pipe(process.stdout);
```

#### Getting Current Block Info

```js
// Get current block number
const blockNum = await client.blockchain.getCurrentBlockNum();

// Get current block header
const header = await client.blockchain.getCurrentBlockHeader();

// Get full current block
const block = await client.blockchain.getCurrentBlock();
```

---

### Broadcast API

The `BroadcastAPI` is used to send transactions to the blockchain.

#### Voting

```js
import { Client, PrivateKey } from "@pixagram/dpixa";

const client = new Client(["https://api.pixagram.io"]);
const key = PrivateKey.fromLogin("myusername", "mypassword", "posting");

// Upvote (100%)
const result = await client.broadcast.vote({
  voter: "myusername",
  author: "post-author",
  permlink: "post-permlink",
  weight: 10000  // 100% = 10000, 50% = 5000, etc.
}, key);

// Downvote (100%)
await client.broadcast.vote({
  voter: "myusername",
  author: "post-author",
  permlink: "post-permlink",
  weight: -10000
}, key);

// Remove vote
await client.broadcast.vote({
  voter: "myusername",
  author: "post-author",
  permlink: "post-permlink",
  weight: 0
}, key);
```

#### Transferring Funds

```js
const activeKey = PrivateKey.fromLogin("myusername", "mypassword", "active");

await client.broadcast.transfer({
  from: "myusername",
  to: "recipient",
  amount: "1.000 PIXA",
  memo: "Thanks for your help!"
}, activeKey);
```

#### Creating Posts and Comments

```js
const postingKey = PrivateKey.fromLogin("myusername", "mypassword", "posting");

// Create a new post
await client.broadcast.comment({
  parent_author: "",           // Empty for root posts
  parent_permlink: "general",  // Category/community
  author: "myusername",
  permlink: "my-first-post",
  title: "My First Post",
  body: "Hello, Pixa blockchain!",
  json_metadata: JSON.stringify({
    tags: ["introduction", "hello"],
    app: "myapp/1.0"
  })
}, postingKey);

// Reply to a post
await client.broadcast.comment({
  parent_author: "someauthor",
  parent_permlink: "some-post",
  author: "myusername",
  permlink: "re-someauthor-some-post",
  title: "",
  body: "Great post! Thanks for sharing.",
  json_metadata: JSON.stringify({ app: "myapp/1.0" })
}, postingKey);
```

#### Custom JSON Operations

```js
// Follow someone
await client.broadcast.customJson({
  required_auths: [],
  required_posting_auths: ["myusername"],
  id: "follow",
  json: JSON.stringify([
    "follow",
    {
      follower: "myusername",
      following: "targetuser",
      what: ["blog"]
    }
  ])
}, postingKey);

// Unfollow
await client.broadcast.customJson({
  required_auths: [],
  required_posting_auths: ["myusername"],
  id: "follow",
  json: JSON.stringify([
    "follow",
    {
      follower: "myusername",
      following: "targetuser",
      what: []  // Empty array to unfollow
    }
  ])
}, postingKey);
```

#### Claiming Rewards

```js
await client.broadcast.claimRewardBalance({
  account: "myusername",
  reward_pixa: "1.000 PIXA",
  reward_pxs: "0.500 PXS",
  reward_vests: "100.000000 VESTS"
}, postingKey);
```

---

## Working with Assets

The `Asset` class provides a convenient way to work with blockchain tokens.

### Creating Assets

```js
import { Asset } from "@pixagram/dpixa";

// From string
const pixa = Asset.fromString("100.000 PIXA");
const pxs = Asset.fromString("50.500 PXS");
const vests = Asset.fromString("1000.000000 VESTS");

// From number with symbol
const amount = Asset.from(100, "PIXA");

// Using constructor
const asset = new Asset(100.5, "PIXA");
```

### Asset Operations

```js
const a = Asset.fromString("10.000 PIXA");
const b = Asset.fromString("5.000 PIXA");

// Arithmetic
const sum = a.add(b);        // 15.000 PIXA
const diff = a.subtract(b);  // 5.000 PIXA
const product = a.multiply(2); // 20.000 PIXA
const quotient = a.divide(2);  // 5.000 PIXA

// Comparison
const min = Asset.min(a, b); // 5.000 PIXA
const max = Asset.max(a, b); // 10.000 PIXA

// Properties
console.log(a.amount);     // 10
console.log(a.symbol);     // "PIXA"
console.log(a.getPrecision()); // 3

// Conversion
console.log(a.toString()); // "10.000 PIXA"
console.log(a.toJSON());   // "10.000 PIXA"
```

### Price Pairs

The `Price` class represents an exchange rate between two assets.

```js
import { Price, Asset } from "@pixagram/dpixa";

// Create a price (1 PIXA = 0.5 PXS)
const price = new Price(
  Asset.fromString("1.000 PIXA"),
  Asset.fromString("0.500 PXS")
);

// Or from an object
const price2 = Price.from({
  base: "1.000 PIXA",
  quote: "0.500 PXS"
});

// Convert between assets
const pixaAmount = Asset.fromString("100.000 PIXA");
const pxsValue = price.convert(pixaAmount); // 50.000 PXS
```

### Getting Vesting Share Price

```js
import { getVestingSharePrice, getVests } from "@pixagram/dpixa";

const props = await client.database.getDynamicGlobalProperties();

// Get the current VESTS to PIXA conversion rate
const vestingPrice = getVestingSharePrice(props);

// Get effective vesting shares for an account
const accounts = await client.database.getAccounts(["alice"]);
const effectiveVests = getVests(accounts[0], true, true);
// Parameters: (account, subtractDelegated, addReceived)
```

<details>
<summary><strong>📋 Asset Symbols</strong></summary>

| Symbol | Description | Precision |
|--------|-------------|-----------|
| `PIXA` | Main token | 3 |
| `PXS` | Pixa Dollar (stablecoin) | 3 |
| `VESTS` | Vesting shares (Pixa Power) | 6 |
| `TESTS` | Testnet token | 3 |
| `TPS` | Testnet dollar | 3 |

</details>

---

## Cryptography

### Private Keys

The `PrivateKey` class handles ECDSA (secp256k1) private keys.

#### Creating Private Keys

```js
import { PrivateKey } from "@pixagram/dpixa";

// From username/password (most common)
const postingKey = PrivateKey.fromLogin("username", "password", "posting");
const activeKey = PrivateKey.fromLogin("username", "password", "active");
const ownerKey = PrivateKey.fromLogin("username", "password", "owner");
const memoKey = PrivateKey.fromLogin("username", "password", "memo");

// From WIF string
const key = PrivateKey.fromString("5KQwrPbwdL6PhXujxW37FSSQZ1JiwsST4cqQzDeyXtP79zkvFD3");

// From seed
const seedKey = PrivateKey.fromSeed("my-secret-seed-phrase");

// From Buffer
const bufferKey = PrivateKey.from(someBuffer);
```

#### Using Private Keys

```js
const privateKey = PrivateKey.fromLogin("user", "pass", "posting");

// Get the corresponding public key
const publicKey = privateKey.createPublic();

// Sign a message
const message = Buffer.from("Hello, World!");
const signature = privateKey.sign(cryptoUtils.sha256(message));

// Export as WIF
const wif = privateKey.toString();
```

<details>
<summary><strong>📋 Key Roles</strong></summary>

| Role | Usage |
|------|-------|
| `owner` | Account recovery, changing other keys |
| `active` | Transfers, power up/down, witness voting |
| `posting` | Posting, commenting, voting on content |
| `memo` | Encrypting/decrypting private memos |

</details>

### Public Keys

The `PublicKey` class handles ECDSA (secp256k1) public keys.

```js
import { PublicKey, PrivateKey } from "@pixagram/dpixa";

// From WIF string
const pubKey = PublicKey.fromString("PIX7hLHCpMfLeHD4pkpKPrCFRGqPKcqLp4GZrw2NVHHLv9FpT4rQz");

// From private key
const privateKey = PrivateKey.fromLogin("user", "pass", "posting");
const publicKey = privateKey.createPublic();

// Verify a signature
const message = cryptoUtils.sha256(Buffer.from("Hello"));
const isValid = publicKey.verify(message, signature);

// Export
console.log(publicKey.toString()); // "PIX7hLHCpM..."
```

### Signatures

```js
import { Signature, PrivateKey, cryptoUtils } from "@pixagram/dpixa";

const privateKey = PrivateKey.fromLogin("user", "pass", "active");
const message = cryptoUtils.sha256(Buffer.from("Sign this message"));

// Create signature
const signature = privateKey.sign(message);

// Export signature
const sigString = signature.toString();

// Import signature
const importedSig = Signature.fromString(sigString);

// Recover public key from signature
const recoveredPubKey = signature.recover(message);
```

### Memo Encryption

Encrypt and decrypt private memos between users.

```js
import { Memo, PrivateKey } from "@pixagram/dpixa";

// Sender's private memo key
const senderPrivate = PrivateKey.fromLogin("sender", "password", "memo");

// Recipient's public memo key (from their account)
const recipientPublic = "PIX7hLHCpMfLeHD4..."; // Get from account.memo_key

// Encrypt a memo
const encrypted = Memo.encode(
  senderPrivate,
  recipientPublic,
  "This is a secret message!"
);

console.log(encrypted); // "#JfoiM3FbR3..."

// Decrypt (recipient side)
const recipientPrivate = PrivateKey.fromLogin("recipient", "password", "memo");
const decrypted = Memo.decode(recipientPrivate, encrypted);

console.log(decrypted); // "This is a secret message!"
```

### Crypto Utilities

```js
import { cryptoUtils } from "@pixagram/dpixa";

// Hashing
const sha256Hash = cryptoUtils.sha256("Hello World");
const doubleSha = cryptoUtils.doubleSha256("Hello World");
const ripemd = cryptoUtils.ripemd160("Hello World");

// Key encoding/decoding
const encoded = cryptoUtils.encodePrivate(keyBuffer);
const decoded = cryptoUtils.decodePrivate(wifString);

// Check if string is WIF format
const isWif = cryptoUtils.isWif("5KQwrPbwd...");

// Transaction utilities
const txDigest = cryptoUtils.transactionDigest(transaction);
const txId = cryptoUtils.generateTrxId(transaction);

// Sign a transaction
const signedTx = cryptoUtils.signTransaction(transaction, [privateKey]);

// Check signature validity
const isCanonical = cryptoUtils.isCanonicalSignature(signatureBuffer);
```

---

## Operations

Operations are the building blocks of transactions. Here are the most common ones:

### Transfer Operations

```js
// Basic transfer
const transfer = [
  "transfer",
  {
    from: "alice",
    to: "bob",
    amount: "10.000 PIXA",
    memo: "Payment for services"
  }
];

// Power up (transfer to vesting)
const powerUp = [
  "transfer_to_vesting",
  {
    from: "alice",
    to: "alice",  // Can be different account
    amount: "100.000 PIXA"
  }
];

// Power down (withdraw vesting)
const powerDown = [
  "withdraw_vesting",
  {
    account: "alice",
    vesting_shares: "1000.000000 VESTS"
  }
];

// Transfer to savings
const toSavings = [
  "transfer_to_savings",
  {
    from: "alice",
    to: "alice",
    amount: "50.000 PIXA",
    memo: "Emergency fund"
  }
];

// Recurrent transfer (recurring payment)
const recurring = [
  "recurrent_transfer",
  {
    from: "alice",
    to: "bob",
    amount: "10.000 PIXA",
    memo: "Monthly subscription",
    recurrence: 24,     // Hours between payments
    executions: 12      // Number of payments
  }
];
```

### Content Operations

```js
// Create post/comment
const comment = [
  "comment",
  {
    parent_author: "",
    parent_permlink: "general",
    author: "alice",
    permlink: "my-post",
    title: "My Post Title",
    body: "Post content here...",
    json_metadata: JSON.stringify({ tags: ["tag1", "tag2"] })
  }
];

// Set post options (beneficiaries, payout settings)
const commentOptions = [
  "comment_options",
  {
    author: "alice",
    permlink: "my-post",
    max_accepted_payout: "1000000.000 PXS",
    percent_pxs: 10000,  // 100% PXS
    allow_votes: true,
    allow_curation_rewards: true,
    extensions: [
      [0, {
        beneficiaries: [
          { account: "charity", weight: 1000 }  // 10%
        ]
      }]
    ]
  }
];

// Delete comment
const deleteComment = [
  "delete_comment",
  {
    author: "alice",
    permlink: "my-post"
  }
];
```

### Voting Operations

```js
// Vote on content
const vote = [
  "vote",
  {
    voter: "alice",
    author: "bob",
    permlink: "great-post",
    weight: 10000  // -10000 to 10000
  }
];

// Vote for witness
const witnessVote = [
  "account_witness_vote",
  {
    account: "alice",
    witness: "trusted-witness",
    approve: true
  }
];

// Set witness proxy
const witnessProxy = [
  "account_witness_proxy",
  {
    account: "alice",
    proxy: "proxy-account"
  }
];
```

### Account Operations

```js
// Update account
const accountUpdate = [
  "account_update",
  {
    account: "alice",
    owner: undefined,  // Don't change
    active: undefined,
    posting: undefined,
    memo_key: "PIX...",
    json_metadata: JSON.stringify({ profile: { name: "Alice" } })
  }
];

// Delegate vesting shares
const delegate = [
  "delegate_vesting_shares",
  {
    delegator: "alice",
    delegatee: "bob",
    vesting_shares: "1000.000000 VESTS"
  }
];

// Claim reward balance
const claimRewards = [
  "claim_reward_balance",
  {
    account: "alice",
    reward_pixa: "1.000 PIXA",
    reward_pxs: "0.500 PXS",
    reward_vests: "100.000000 VESTS"
  }
];
```

<details>
<summary><strong>📋 All Operation Types</strong></summary>

| Operation | Description |
|-----------|-------------|
| `vote` | Vote on content |
| `comment` | Create/edit post or comment |
| `transfer` | Transfer tokens |
| `transfer_to_vesting` | Power up |
| `withdraw_vesting` | Power down |
| `limit_order_create` | Create market order |
| `limit_order_cancel` | Cancel market order |
| `feed_publish` | Publish price feed (witnesses) |
| `convert` | Convert PXS to PIXA |
| `account_create` | Create new account |
| `account_update` | Update account keys/metadata |
| `witness_update` | Update witness properties |
| `account_witness_vote` | Vote for witness |
| `account_witness_proxy` | Set witness voting proxy |
| `custom` | Custom operation |
| `custom_json` | Custom JSON operation |
| `comment_options` | Set comment options |
| `set_withdraw_vesting_route` | Set power down destination |
| `claim_account` | Claim discounted account creation |
| `create_claimed_account` | Use claimed account token |
| `request_account_recovery` | Request account recovery |
| `recover_account` | Recover account |
| `change_recovery_account` | Change recovery account |
| `escrow_transfer` | Create escrow |
| `escrow_dispute` | Dispute escrow |
| `escrow_release` | Release escrow |
| `escrow_approve` | Approve escrow |
| `transfer_to_savings` | Transfer to savings |
| `transfer_from_savings` | Transfer from savings |
| `cancel_transfer_from_savings` | Cancel pending transfer |
| `decline_voting_rights` | Permanently decline voting |
| `delegate_vesting_shares` | Delegate VESTS |
| `claim_reward_balance` | Claim rewards |
| `create_proposal` | Create DAO proposal |
| `update_proposal_votes` | Vote on proposals |
| `remove_proposal` | Remove proposal |
| `recurrent_transfer` | Recurring transfer |
| `collateralized_convert` | Instant conversion with collateral |

</details>

---

## Utilities

### Sleep

```js
import { utils } from "@pixagram/dpixa";

// Wait for 2 seconds
await utils.sleep(2000);
```

### Copy Objects

```js
// Deep copy a JSON-serializable object
const copy = utils.copy(originalObject);
```

### Bitmask Filter

```js
// Create a bitmask filter for account history
const op = utils.operationOrders;

const filter = utils.makeBitMaskFilter([
  op.transfer,
  op.vote,
  op.comment
]);

// Use with getAccountHistory
const history = await client.database.getAccountHistory("alice", -1, 100, filter);
```

### Iterator to Stream

```js
// Convert async iterator to Node.js readable stream
const iterator = client.blockchain.getBlocks();
const stream = utils.iteratorStream(iterator);

stream.on("data", (block) => {
  console.log(block);
});
```

### Wait for Event

```js
import { EventEmitter } from "events";

const emitter = new EventEmitter();

// Returns a promise that resolves when event fires
const result = await utils.waitForEvent(emitter, "myEvent");
```

### Build Witness Update Operation

```js
// Helper to build witness_set_properties operation
const witnessOp = utils.buildWitnessUpdateOp("mywitness", {
  key: publicKey,
  account_creation_fee: "3.000 PIXA",
  maximum_block_size: 65536,
  pxs_interest_rate: 1000,  // 10%
  url: "https://mywitness.com"
});
```

### Retrying Fetch

```js
// Fetch with automatic retry and failover
const { response, currentAddress } = await utils.retryingFetch(
  "https://api.pixagram.io",
  ["https://api.pixagram.io", "https://backup.api.io"],
  { /* fetch options */ },
  30000,  // timeout
  3,      // failover threshold
  true,   // console on failover
  (tries) => Math.min(tries * 1000, 10000)  // backoff function
);
```

---

## API Reference

<details>
<summary><strong>DatabaseAPI Methods</strong></summary>

| Method | Parameters | Returns | Description |
|--------|------------|---------|-------------|
| `getDynamicGlobalProperties()` | - | `DynamicGlobalProperties` | Get blockchain state |
| `getChainProperties()` | - | `ChainProperties` | Get witness-voted properties |
| `getCurrentMedianHistoryPrice()` | - | `Price` | Get median PIXA/PXS price |
| `getState(path)` | `path: string` | `any` | Get state for URL path |
| `getConfig()` | - | `object` | Get server config |
| `getBlockHeader(blockNum)` | `blockNum: number` | `BlockHeader` | Get block header |
| `getBlock(blockNum)` | `blockNum: number` | `SignedBlock` | Get full block |
| `getOperations(blockNum, onlyVirtual?)` | `blockNum: number, onlyVirtual?: boolean` | `AppliedOperation[]` | Get block operations |
| `getAccounts(usernames)` | `usernames: string[]` | `ExtendedAccount[]` | Get account info |
| `getDiscussions(by, query)` | `by: string, query: DisqussionQuery` | `Discussion[]` | Get posts |
| `getTransaction(txId)` | `txId: string` | `SignedTransaction` | Get transaction |
| `getAccountHistory(account, from, limit, filter?)` | Multiple | `AppliedOperation[]` | Get account history |
| `getVestingDelegations(account, from?, limit?)` | Multiple | `VestingDelegation[]` | Get delegations |
| `verifyAuthority(stx)` | `stx: SignedTransaction` | `boolean` | Verify transaction |
| `getVersion()` | - | `object` | Get node version |

</details>

<details>
<summary><strong>Blockchain Methods</strong></summary>

| Method | Parameters | Returns | Description |
|--------|------------|---------|-------------|
| `getCurrentBlockNum(mode?)` | `mode?: BlockchainMode` | `number` | Get current block number |
| `getCurrentBlockHeader(mode?)` | `mode?: BlockchainMode` | `BlockHeader` | Get current block header |
| `getCurrentBlock(mode?)` | `mode?: BlockchainMode` | `SignedBlock` | Get current block |
| `getBlockNumbers(options?)` | `options?: BlockchainStreamOptions` | `AsyncIterator<number>` | Stream block numbers |
| `getBlocks(options?)` | `options?: BlockchainStreamOptions` | `AsyncIterator<SignedBlock>` | Stream blocks |
| `getOperations(options?)` | `options?: BlockchainStreamOptions` | `AsyncIterator<AppliedOperation>` | Stream operations |
| `getBlockNumberStream(options?)` | `options?: BlockchainStreamOptions` | `ReadableStream` | Block number stream |
| `getBlockStream(options?)` | `options?: BlockchainStreamOptions` | `ReadableStream` | Block stream |
| `getOperationsStream(options?)` | `options?: BlockchainStreamOptions` | `ReadableStream` | Operation stream |

</details>

<details>
<summary><strong>RCAPI Methods</strong></summary>

| Method | Parameters | Returns | Description |
|--------|------------|---------|-------------|
| `findRCAccounts(usernames)` | `usernames: string[]` | `RCAccount[]` | Get RC account data |
| `getResourceParams()` | - | `RCParams` | Get resource parameters |
| `getResourcePool()` | - | `RCPool` | Get resource pool |
| `getRCMana(username)` | `username: string` | `Manabar` | Get RC mana |
| `getVPMana(username)` | `username: string` | `Manabar` | Get VP mana |
| `calculateRCMana(rc_account)` | `rc_account: RCAccount` | `Manabar` | Calculate RC mana |
| `calculateVPMana(account)` | `account: Account` | `Manabar` | Calculate VP mana |

</details>

<details>
<summary><strong>PixamindAPI Methods</strong></summary>

| Method | Parameters | Returns | Description |
|--------|------------|---------|-------------|
| `getRankedPosts(options)` | `options: PostsQuery` | `Discussion[]` | Get ranked posts |
| `getAccountPosts(options)` | `options: AccountPostsQuery` | `Discussion[]` | Get account posts |
| `getCommunity(options)` | `options: CommunityQuery` | `CommunityDetail[]` | Get community info |
| `listAllSubscriptions(account)` | `account: string` | `Discussion[]` | List subscriptions |
| `getAccountNotifications(options?)` | `options?: AccountNotifsQuery` | `Notifications[]` | Get notifications |
| `listCommunities(options)` | `options: ListCommunitiesQuery` | `CommunityDetail[]` | List communities |

</details>

<details>
<summary><strong>AccountByKeyAPI Methods</strong></summary>

| Method | Parameters | Returns | Description |
|--------|------------|---------|-------------|
| `getKeyReferences(keys)` | `keys: (string \| PublicKey)[]` | `AccountsByKey` | Find accounts by key |

</details>

---

## Types & Interfaces

<details>
<summary><strong>Account Interface</strong></summary>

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
  savings_pxs_balance: string | Asset;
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
  
  // ... and more
}
```

</details>

<details>
<summary><strong>DynamicGlobalProperties Interface</strong></summary>

```typescript
interface DynamicGlobalProperties {
  id: number;
  head_block_number: number;
  head_block_id: string;
  time: string;
  current_witness: string;
  
  total_pow: number;
  num_pow_witnesses: number;
  
  virtual_supply: string | Asset;
  current_supply: string | Asset;
  current_pxs_supply: string | Asset;
  
  total_vesting_fund_pixa: string | Asset;
  total_vesting_shares: string | Asset;
  total_reward_fund_pixa: string | Asset;
  
  pending_rewarded_vesting_shares: string | Asset;
  pending_rewarded_vesting_pixa: string | Asset;
  
  pxs_interest_rate: number;
  pxs_print_rate: number;
  
  maximum_block_size: number;
  current_reserve_ratio: number;
  vote_power_reserve_rate: number;
  
  // ... and more
}
```

</details>

<details>
<summary><strong>Discussion Interface</strong></summary>

```typescript
interface Discussion {
  id: number;
  author: string;
  permlink: string;
  category: string;
  parent_author: string;
  parent_permlink: string;
  
  title: string;
  body: string;
  json_metadata: string;
  
  created: string;
  last_update: string;
  depth: number;
  children: number;
  
  net_rshares: string;
  abs_rshares: string;
  vote_rshares: string;
  net_votes: number;
  
  total_payout_value: string | Asset;
  curator_payout_value: string | Asset;
  pending_payout_value: string | Asset;
  
  active_votes: any[];
  replies: string[];
  author_reputation: number;
  
  url: string;
  root_title: string;
  
  beneficiaries: BeneficiaryRoute[];
  max_accepted_payout: string;
  percent_pxs: number;
  allow_votes: boolean;
  allow_curation_rewards: boolean;
}
```

</details>

<details>
<summary><strong>SignedBlock Interface</strong></summary>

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
<summary><strong>Transaction Interface</strong></summary>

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
<summary><strong>Authority Interface</strong></summary>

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

console.log(VERSION);               // Library version
console.log(DEFAULT_ADDRESS_PREFIX); // "PIX"
console.log(DEFAULT_CHAIN_ID);       // Buffer with chain ID
console.log(NETWORK_ID);             // Network ID for WIF encoding
```

---

## Bundling

For optimal bundling with webpack or browserify:

```js
// Pre-bundled (recommended for most users)
const dpixa = require("@pixagram/dpixa");

// For deduplication of dependencies
const dpixa = require("@pixagram/dpixa/lib/index-browser");

// If providing your own polyfills
const dpixa = require("@pixagram/dpixa/lib/index");
```

---

## Important Notes

> ⚠️ **WebSocket Support Removed**: As of version 0.7.0, WebSocket support has been removed. Use HTTP(S) URLs instead of `wss://` URLs.

> 💡 **CORS Headers**: If running your own node, ensure proper CORS headers are set for browser access.

> 🔐 **Security**: Never expose private keys in client-side code. Use secure key management practices.

---

## License

MIT

---

*Share and Enjoy!* 🚀