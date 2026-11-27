# Rift Architecture

## 1. What we are building

Rift settles trade payments for businesses in Kenya and Tanzania. A business pays in shillings or from a USD balance, and its supplier gets paid the same day.

Most of this trade runs in both directions. Kenyan firms buy from Tanzanian firms and the other way round. So once a day we add up who owes whom and move only the difference. This netting runs in our backend. The money itself moves on Stellar as USDC: to international suppliers (we start with China) and between our Kenya and Tanzania nodes.

We use four integrations.

| Integration | What we use it for |
| --- | --- |
| Anchor Platform (one per country) | KYB (SEP-12), firm FX quotes (SEP-38), receiving cross-border payments (SEP-31), and paying out through SasaPay and TEMBO |
| DFNS | Passkey wallets for businesses, and policy-controlled wallets for our treasury and nodes |
| CCTP | Moving USDC from Base to Stellar |
| Stellar Wallets Kit | A page where an international buyer pays a Rift business's invoice from their own Stellar wallet |

## 2. System overview

### 2.1 Components

```mermaid
flowchart LR
  subgraph USERS["Users"]
    direction TB
    BIZ["KE and TZ businesses"]
    BUY["International buyers"]
    ANC["Other anchors and wallets"]
  end

  subgraph RIFT["Rift backend"]
    direction TB
    APP["Rift app and API"]
    LEDGER["Ledger and netting engine"]
    PRICE["Pricing service"]
    SETTLE["Settlement service and indexer"]
  end

  subgraph INT["Integrations"]
    direction TB
    SWK["Stellar Wallets Kit"]
    APKE["Anchor Platform - KE node"]
    APTZ["Anchor Platform - TZ node"]
    DFNS["DFNS wallets"]
    CCTP["CCTP from Base"]
  end

  subgraph XLM["Stellar network"]
    direction TB
    BACC[("Business accounts")]
    NODES[("KE and TZ node accounts")]
    TREAS[("Treasury - USDC")]
  end

  subgraph OFF["Local rails"]
    direction TB
    SASA["SasaPay - KES"]
    TEMBO["TEMBO - TZS"]
  end

  SUP["International suppliers"]

  BIZ -->|passkey| APP
  BUY --> SWK
  ANC -->|SEP-31| APKE
  ANC -->|SEP-31| APTZ
  APP --> LEDGER
  PRICE -->|SEP-38| APKE
  PRICE -->|SEP-38| APTZ
  APKE -->|events| LEDGER
  APTZ -->|events| LEDGER
  LEDGER -->|daily cycle| SETTLE
  SETTLE --> DFNS
  DFNS -->|signs| BACC
  DFNS -->|signs| NODES
  DFNS -->|signs| TREAS
  SWK --> BACC
  CCTP --> TREAS
  APKE --- SASA
  APTZ --- TEMBO
  TREAS -->|USDC| SUP
  BACC -->|USDC| SUP
```

### 2.2 How money moves

The numbers follow one daily cycle. Flows without a number can happen at any time.

1. Businesses pay in shillings.
2. The treasury pays international suppliers in USDC.
3. The treasury sends the net amount between countries over SEP-31.
4. The nodes pay local recipients in shillings.
5. The nodes convert what they owe into USDC.
6. The nodes repay the treasury.

```mermaid
flowchart LR
  subgraph LOCAL["Local currency - off-chain"]
    direction TB
    PAYER["Paying businesses"]
    SASA["SasaPay - KES float"]
    TEMBO["TEMBO - TZS float"]
    RCPT["Local recipients"]
  end

  subgraph BASE["Base"]
    direction TB
    ONR["On-ramp partners"]
    RB["Rift USDC on Base"]
  end

  CCTP["CCTP burn and mint"]

  subgraph XLM["Stellar - Rift accounts"]
    direction TB
    TREAS[("Treasury")]
    KEN[("KE node")]
    TZN[("TZ node")]
    KED[("KE anchor distribution")]
    TZD[("TZ anchor distribution")]
    FEE[("Fee and sponsor account")]
    BACC[("Business accounts")]
  end

  subgraph OUT["External on Stellar"]
    direction TB
    SUP["International suppliers"]
    BUY["International buyers"]
    ANC["Other anchors"]
  end

  PAYER -->|1 KES or TZS pay-in| SASA
  PAYER -->|1 KES or TZS pay-in| TEMBO
  TREAS -->|2 USDC with invoice memo| SUP
  TREAS -->|3 SEP-31 net settlement| KED
  TREAS -->|3 SEP-31 net settlement| TZD
  SASA -->|4 KES payout| RCPT
  TEMBO -->|4 TZS payout| RCPT
  SASA -->|5 convert residual| ONR
  TEMBO -->|5 convert residual| ONR
  ONR -->|USDC| CCTP
  RB -->|treasury funding| CCTP
  CCTP -->|mint| TREAS
  KEN -->|6 repay by T+2| TREAS
  TZN -->|6 repay by T+2| TREAS
  BUY -->|invoice payment| BACC
  BACC -->|USDC payment| SUP
  ANC -->|SEP-31| KED
  ANC -->|SEP-31| TZD
  FEE -.->|reserves and fee bumps| BACC
```

### 2.3 Who holds what

| Party | Holds | What you have to trust |
| --- | --- | --- |
| Businesses | Their own DFNS wallet, signed with a passkey on their device | Nothing about Rift. We cannot sign for a business wallet. |
| SasaPay and TEMBO | The shilling float | They are licensed payment providers. We reconcile against their statements every day. |
| Rift backend | The ledger, netting, pricing and settlement logic | That we net correctly. Every settlement payment is visible on Stellar. |
| Rift's Stellar accounts | The USDC treasury and node balances | Keys sit in DFNS, and every payment has to pass our DFNS policy rules. |

## 3. Accounts and keys

Every account is a normal Stellar account (a G-address). We use Circle's USDC on Stellar.

| Account | Wallet type | Who signs | Limits |
| --- | --- | --- | --- |
| Treasury | DFNS organisation wallet | Settlement service; a person approves anything over $10K | Amount limit, velocity limit, and a whitelist of suppliers and node accounts |
| KE node, TZ node | DFNS organisation wallets | Node operator | Same rules. Can only pay the treasury and whitelisted accounts. |
| Anchor distribution accounts | DFNS organisation wallets, one per Anchor Platform | Our business server | Receive SEP-31 payments |
| Fee and sponsor account | DFNS organisation wallet | Settlement service | Holds XLM only |
| Business accounts | DFNS delegated wallets | The business, with its passkey | Optional second signer |

**Businesses never need XLM.** We create each business account and its USDC trustline with sponsored reserves (CAP-33), so we pay the reserves. We wrap each business payment in a fee-bump transaction (CAP-15), so we pay the fee as well.

**Approving large payments.** DFNS policies do not apply to delegated wallets, because only the business controls them. So our app handles approval: a payment over the business's limit (default $10K) needs a second person at the business to approve it before we ask for a signature. A business that wants this enforced by the network can add its finance officer as a second signer on the account (`SetOptions`, medium threshold 2). After that, every payment needs both signatures.

**Recovery.** Businesses use DFNS recovery credentials. We never hold a business's recovery key.

### How transactions get signed

DFNS holds the keys. We build every transaction ourselves with the Stellar SDK.

Treasury and node payments have one signer. We send these through DFNS's sign-and-broadcast endpoint, so the policy rules see the full payment before it is signed.

Some transactions need more than one signature: sponsored account setup, fee bumps, and payments with a second approver. For these we compute the transaction hash and ask each signer's DFNS key to sign it (`POST /keys/{keyId}/signatures`, `kind: Hash`). DFNS returns the signature and does not broadcast. We attach the signatures, check them, and submit to Stellar ourselves.

When a key signs a hash, DFNS cannot see the payment details. So our app shows the business the recipient, amount and memo before the passkey prompt. Signature requests on our own keys go through a `Wallets:Sign` policy.

| Transaction | Source account | Signatures needed |
| --- | --- | --- |
| Create a business account and USDC trustline (sponsored) | Fee and sponsor account | Sponsor key and the new business key |
| Business payment | Business account | Business key, then the fee account signs the fee bump |
| Business payment with second approver | Business account | Both business signers, then the fee account signs the fee bump |
| Treasury or node payment | Treasury or node | One, after policy approval |

## 4. Integrations

### 4.1 Anchor Platform

We run one Anchor Platform per country.

| SEP | How we use it |
| --- | --- |
| SEP-1 | A `stellar.toml` for each node on our domain |
| SEP-10 | Login for partner anchors, wallets and business accounts |
| SEP-12 | KYB. A business cannot transact until its status is `ACCEPTED`. |
| SEP-38 | Firm quotes for incoming SEP-31 payments, priced by our pricing service |
| SEP-31 | Receive only. Another anchor, or our own treasury, sends USDC and the node pays out shillings. |

We build the business server that sits behind Anchor Platform. It handles the KYB callbacks, serves prices, and runs payouts: when USDC arrives it calls `notify_onchain_funds_received`, pays out through SasaPay or TEMBO, then calls `notify_offchain_funds_sent`.

### 4.2 DFNS

We use delegated wallets for businesses and organisation wallets for our own accounts. On our side we build the registration and login flow, wallet creation, sponsored account setup, fee-bumped payments, signature collection, and the policy configuration.

### 4.3 CCTP

We burn USDC on Base with Stellar as the destination (domain 27). Following Circle's guidance for Stellar, we set both `mintRecipient` and `destinationCaller` to Circle's `CctpForwarder`, which forwards the minted USDC to our treasury. The treasury holds a USDC trustline.

We use it for three things: funding the treasury, node repayments when our on-ramp partner delivers USDC on Base, and existing customers moving their Base balances over.

Stellar USDC has 7 decimals and CCTP messages carry 6, so we only send amounts with 6 decimals or fewer.

### 4.4 Stellar Wallets Kit

An international buyer opens an invoice link, connects Freighter, LOBSTR, xBull or another supported wallet, and pays USDC straight to the business's account. The invoice reference goes in the memo.

## 5. Backend

| Service | What it does |
| --- | --- |
| Ledger | Double-entry books for each business and node, in USD and shillings |
| Netting engine | Records what businesses owe, closes one cycle a day at 15:00 EAT, and works out the net amount per node and the international payments |
| Pricing service | Prices KES/USD and TZS/USD. It serves both the SEP-38 quotes and the quotes a business sees in our app. |
| Settlement service | Turns a closed cycle into Stellar payments, gets them signed and submits them. It is safe to retry. |
| Indexer | Reads our accounts on Stellar, matches every payment to the ledger, and reports volume |

We accept an obligation only if all of these hold:

- the payer has passed KYB
- the payer's node is active
- the payer has paid in enough, or has enough USD balance
- the amount is within the payer's daily limit
- a second person has approved it, if it is over the single-payment limit

### 5.1 Planned interfaces

These are the interfaces we will build for the Stellar integration. Names may change during the build.

| Interface | Called by | What it does |
| --- | --- | --- |
| Quote endpoint | Anchor Platform (SEP-38) and our app | Returns a firm price, fee and expiry time |
| SasaPay and TEMBO webhooks | The payment providers | Check the provider's signature, then credit the business's pay-in against its quote and the provider's receipt number |
| Submit obligation | Our app | Records a payment the business wants to make, and accepts it, holds it for approval, or rejects it |
| Approve obligation | Our app (second approver) | Releases an obligation that was held |
| Close cycle | Scheduler, daily | Fixes the net amount per node and the list of international payments |
| Build and submit settlement | Settlement service | Creates the Stellar payments for a closed cycle, gets them signed through DFNS and submits them |
| Record repayment | Indexer | Marks a node's repayment once it lands on Stellar |
| Mark overdue | Scheduler, at T+2 | Suspends a node that has not repaid |
| Volume report | Indexer | Totals business payment volume with transaction hashes |

### 5.2 Planned storage

**In our database (Postgres).** These tables are new for the Stellar integration. Settled records are never edited.

| Table | Holds | Rule we enforce |
| --- | --- | --- |
| `businesses` | Stellar account, node, KYB status, limits, approver | No obligations until KYB is accepted |
| `nodes` | Country, Stellar account, cycle cap, status | The cap can never exceed the treasury balance |
| `quotes` | Pair, price, fee, amounts, expiry | Used once. An expired quote cannot be credited. |
| `prefunds` | Business, quote, provider receipt number, amounts | One credit per receipt number |
| `obligations` | Payer, payee, USD amount, invoice, status | A payer's accepted obligations cannot exceed what it has paid in plus its USD balance |
| `cycles` | Close time, due time, state | Moves through Open, Closed, Settled, Repaid (or Overdue) |
| `net_positions` | Net USD per node per cycle | Everything in a cycle sums to zero |
| `settlements` | Type, from, to, amount, memo, Stellar transaction hash | One row per on-chain payment. Each is matched by the indexer. |
| `ledger_entries` | Debits and credits | Debits equal credits |

**On Stellar.** What we keep on-chain is the state of each account.

| Account | Signers | Trustlines | Reserves paid by |
| --- | --- | --- | --- |
| Treasury, nodes, anchor distribution | One DFNS key | USDC | Rift |
| Fee and sponsor account | One DFNS key | None | Rift |
| Business account | The business's DFNS key, plus an optional second signer | USDC | Rift (sponsored) |

**Memos.** Each settlement payment carries a text memo in the form `R{cycle}:{invoice}`, for example `R1042:INV-88213`. Stellar text memos are limited to 28 bytes. SEP-31 payments use the memo the receiving anchor gives us.

## 6. One cycle, step by step

```mermaid
sequenceDiagram
  autonumber
  participant B as KE business
  participant R as Rift backend
  participant P as SasaPay
  participant T as Treasury
  participant S as CN supplier
  participant A as Anchor Platform TZ
  participant N as KE node

  B->>R: Log in with passkey (KYB done via SEP-12)
  B->>R: Request firm quote from pricing service
  R-->>B: quote_id, rate, expires_at
  B->>P: Pay KES with quote reference before expiry
  P->>R: Webhook - receipt confirmed
  R->>R: Credit pay-in against quote and receipt
  B->>R: Submit obligation (supplier, USD amount, invoice)
  Note over R: Daily cycle close at 15:00 EAT - net per node and international leg
  R->>T: Settlement batch, approved by DFNS policy
  T->>S: USDC with invoice memo
  T->>A: SEP-31 payment for the KE to TZ net
  A->>A: Pay TZ recipients in TZS via TEMBO
  N->>T: Repay residual in USDC by T+2
```

**Example (illustrative numbers)**

| Who pays whom | USD |
| --- | --- |
| Kenyan importers to Tanzanian suppliers | 250,000 |
| Tanzanian importers to Kenyan suppliers | 240,000 |
| Kenyan importers to Chinese suppliers | 100,000 |
| Tanzanian importers to Chinese suppliers | 60,000 |
| Total trade | 650,000 |

Kenya and Tanzania owe each other 490,000 in total, but the difference is only 10,000. The treasury sends that 10,000 to the Tanzania node over SEP-31. The other 480,000 is settled locally: each node pays its own country's suppliers from the shillings its own importers paid in.

The 160,000 owed to Chinese suppliers goes out from the treasury in USDC.

So the treasury pays out 170,000 on Stellar for 650,000 of trade. The Kenya node repays 110,000 and the Tanzania node repays 60,000.

## 7. How we confirm a shilling pay-in

Stellar cannot see M-Pesa or a bank transfer. Someone has to say "this business has paid", and in our system that is the country node. It is a trusted oracle, so we limit what a wrong or dishonest confirmation can cost.

The flow:

1. The business pays shillings to the node's SasaPay or TEMBO collection account and quotes its reference.
2. The provider sends us a signed webhook.
3. We check the signature, the amount and the reference. Then we credit the business's pay-in in our ledger, tied to its quote and the provider's receipt number.
4. Only then can the business's payments be included in a cycle. The treasury never pays out against money that has not been confirmed.

The limits:

- Each node has a cap per cycle. It starts at $10,000 and can never be more than the treasury holds. A false confirmation cannot cost more than the cap.
- The service that credits pay-ins cannot sign treasury payments. Treasury payments over $10K need a person to approve them in DFNS.
- Every day we match credited pay-ins against the provider's statement, and Stellar payments against our ledger. If anything does not match, that node's next cycle is paused and we are alerted.
- Every credit points to a provider receipt, and every Stellar payment carries a memo that points to a cycle and an invoice. An auditor can follow any payment end to end.

## 8. If a node does not repay

The treasury is Rift's own money. There is no pool and no outside lender, so a late repayment is a loss to us and to nobody else.

The risk is smaller than a normal loan. The treasury only pays out after the paying businesses' shillings have reached the node's provider account. So a node that is late has the money. What has gone wrong is the conversion to dollars, or the provider.

Nodes must repay within two days of the cycle closing (T+2).

```mermaid
stateDiagram-v2
  direction LR
  [*] --> Open
  Open --> Closed: daily close at 3pm EAT
  Closed --> Settled: treasury payouts confirmed on Stellar
  Settled --> Repaid: nodes repay by T+2
  Settled --> Overdue: not repaid at T+2, node suspended
  Overdue --> Repaid: late repayment and reconciliation
  Repaid --> [*]
```

If a node is late:

1. We suspend it. Its businesses cannot submit new payments and it gets no new advances. The other node carries on.
2. Our on-call engineer is alerted. We check the provider balance and route the conversion through a second on-ramp partner.
3. When the repayment lands, we reconcile and then switch the node back on.

Suppliers who were already paid are not affected. Our exposure is limited by the per-node cap, the treasury's DFNS limits, and a buffer we keep in the treasury above the largest single cycle.

## 9. FX risk between the quote and settlement

A business gets a firm quote before it pays in. Quotes for incoming SEP-31 payments (SEP-38) and quotes inside our app come from the same pricing service and follow the same rules.

| Period | Who carries the FX risk | How it is limited |
| --- | --- | --- |
| From the quote until the money arrives | Nobody | The quote is firm and expires quickly. If a pay-in arrives late, the quote is void and the business gets a new one. A late SEP-31 payment becomes `expired`. |
| From money arriving until the cycle closes | Rift | The business's obligation is fixed in USD at the quoted rate. The supplier's amount is fixed too. |
| From cycle close until the node converts (at most T+2) | Rift | We only convert the net amount: 170,000 out of 650,000 in the example. The quote includes a spread. Nodes convert the same day where they can. The per-node cap limits the total. |

Once a business has a quote, it carries no FX risk. We carry it, for at most two days, on the net amount only.

## 10. Stellar features we use

| Feature | Why |
| --- | --- |
| USDC and trustlines | Every settlement payment |
| Sponsored reserves (CAP-33) | Business accounts and trustlines without the business holding XLM |
| Fee-bump transactions (CAP-15) | We pay network fees for business payments |
| Multisig | Optional second approver on a business account |
| Memos | Tie each payment to a cycle and an invoice |
| SEP-1, 10, 12, 31, 38 | Through Anchor Platform |
| Stellar RPC and Horizon | Submitting, indexing, reconciling and monitoring |

## 11. Our accounts on Stellar and how we count volume

Our footprint is:

- the treasury account
- the Kenya and Tanzania node accounts
- the two anchor distribution accounts
- the fee and sponsor account
- every business account we sponsor

Business payment volume is the USDC value of business payments settled through these accounts.

We count:

- treasury payments to international suppliers on behalf of a business
- payments from a business account to an outside address
- payments into a business account from an outside account
- SEP-31 payments from other anchors to our nodes

We do not count:

- transfers between our own accounts (treasury to nodes, the net settlement, repayments)
- CCTP mints
- sponsorship and fee transactions

## 12. Security and monitoring

We will write a STRIDE threat model covering the node's oracle role, treasury and node keys, DFNS policies, the Anchor Platform endpoints and webhooks, and the settlement service.

We will alert on:

- treasury payments over the limit or to an address not on the whitelist
- the treasury balance falling below its buffer
- late repayments
- any difference between our ledger and Stellar
- SEP-31 transactions that fail or get stuck
- any change to signers or thresholds on our accounts

All of our keys are held in DFNS. Business keys are controlled by the business's passkey.

## 13. Open source

We will publish:

- our Stellar settlement code (DFNS signing, fee bumps, sponsorship, memo format)
- the indexer and volume report
- the SasaPay and TEMBO adapters for Anchor Platform
- integration docs
