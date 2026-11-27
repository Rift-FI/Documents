# Rift Architecture
 
## 1. Overview
 
- Rift settles trade payments for businesses in Kenya and Tanzania. Businesses pay and get paid in local currency (KES, TZS) or from a USD balance.
- Rift's backend nets what businesses owe each other once a day. Only the residual moves, as USDC on Stellar: to international suppliers (starting with China) and between our Kenya and Tanzania nodes.
- Netting runs in Rift's backend. Every movement of money runs on Stellar through four integrations:
| Integration | Role |
| --- | --- |
| **Anchor Platform** (×2) | Kenya and Tanzania nodes: KYB (SEP-12), firm FX quotes (SEP-38), cross-border receive (SEP-31), local payouts via SasaPay and TEMBO |
| **DFNS** | Non-custodial passkey wallets for businesses; policy-controlled wallets for Rift's treasury and nodes |
| **CCTP** | Moves USDC from Base to Stellar (native 1:1) |
| **Stellar Wallets Kit** | Pay-in page where international buyers pay a Rift business's invoice from any Stellar wallet |
 
## 2. Components and trust boundaries
 
```mermaid
flowchart TB
  subgraph USERS["External"]
    BIZ["KE / TZ businesses"]
    SUP["International suppliers<br/>(Stellar USDC address)"]
    BUY["International buyers<br/>(any Stellar wallet)"]
    ANC["Other Stellar anchors / wallets"]
  end
 
  subgraph PARTNERS["Licensed partners (off-chain)"]
    SASA["SasaPay (KES)"]
    TEMBO["TEMBO (TZS)"]
    OTC["On-ramp / OTC partners<br/>(USDC on Base)"]
  end
 
  subgraph RIFT["Rift backend"]
    APP["Rift app + API"]
    LEDGER["Ledger + netting engine"]
    RFQ["Pricing service"]
    SETTLE["Settlement service<br/>+ Stellar indexer"]
  end
 
  subgraph INT["Integrations"]
    APKE["Anchor Platform — KE node"]
    APTZ["Anchor Platform — TZ node"]
    DFNS["DFNS<br/>delegated + org wallets"]
    CCTP["CCTP<br/>(CctpForwarder)"]
    SWK["Stellar Wallets Kit"]
  end
 
  subgraph STELLAR["Stellar network"]
    TREAS[("Rift treasury<br/>USDC")]
    NODES[("KE / TZ node accounts")]
    BACC[("Business accounts<br/>sponsored, CAP-33")]
  end
 
  BIZ -- "passkey (WebAuthn)" --> APP
  APP --> DFNS
  BIZ -- "KES / TZS pay-in" --> SASA & TEMBO
  SASA & TEMBO -- "webhooks" --> LEDGER
  APKE & APTZ <--> LEDGER
  RFQ --> APKE & APTZ
  LEDGER --> SETTLE
  SETTLE -- "signs via DFNS policy" --> TREAS
  TREAS -- "USDC + invoice memo" --> SUP
  TREAS -- "SEP-31 net settlement" --> NODES
  ANC -- "SEP-31" --> APKE & APTZ
  BUY --> SWK -- "USDC to invoice" --> BACC
  BACC -- "USDC payments" --> SUP
  OTC -- "USDC on Base" --> CCTP -- "mint on Stellar" --> TREAS
```
 
| Boundary | Who holds what | Trust assumption |
| --- | --- | --- |
| Businesses | Their own DFNS delegated wallet (passkey on their device) | Rift cannot sign for a business wallet |
| Licensed partners | Local-currency float (KES at SasaPay, TZS at TEMBO) | Regulated PSPs; reconciled daily |
| Rift backend | Ledger, netting, pricing, orchestration | Trusted operator; all settlement is visible on Stellar |
| Rift Stellar accounts | Treasury and node accounts in DFNS org wallets | Every payment passes DFNS Policy Engine rules |
 
## 3. Accounts and keys
 
All Stellar accounts are classic accounts (G-addresses). USDC is Circle's native USDC on Stellar (7 decimals).
 
| Account | Custody | Signs | Controls |
| --- | --- | --- | --- |
| Treasury | DFNS org wallet | Settlement service, with approval above threshold | Policy Engine: `TransactionAmountLimit`, `TransactionVelocity`, `RecipientWhitelist` (known suppliers and node accounts), approval quorum above $10K |
| KE node / TZ node | DFNS org wallets | Node operator | Same policies; can only pay the treasury and whitelisted accounts |
| Anchor distribution accounts | DFNS org wallets (one per Anchor Platform) | Anchor Platform business server | Receive SEP-31 payments |
| Fee and sponsor account | DFNS org wallet | Settlement service | Pays fee bumps (CAP-15) and sponsors reserves (CAP-33); holds XLM only |
| Business accounts | DFNS **delegated** wallets | The business, with its passkey | Optional second signer (finance officer) via Stellar multisig |
 
- **No XLM for businesses.** Rift creates each business account and its USDC trustline inside a sponsorship sandwich (`BeginSponsoringFutureReserves` / `EndSponsoringFutureReserves`, CAP-33), so Rift pays the base and trustline reserves. Business payments are wrapped in fee-bump transactions (CAP-15) paid from the fee account. Both are built with the Stellar SDK and submitted through DFNS's Broadcast API.
- **Large-payment approval.** DFNS policies don't apply to delegated wallets, because the business alone controls them. So:
  - Rift's app enforces maker-checker: a payment above the business's limit (default $10K) needs a second user to approve in the app before a signature is requested.
  - Businesses that want this enforced on-chain add the finance officer's DFNS key as a second signer with `SetOptions` (medium threshold 2). Then every payment needs both signatures.
- **Recovery.** DFNS delegated recovery credentials. Rift never holds a business's recovery key.
## 4. Integrations
 
### 4.1 Anchor Platform (KE and TZ nodes)
 
| | |
| --- | --- |
| Role | One Anchor Platform per country node, for local-currency receive and payout |
| SEP-1 | `stellar.toml` per node on Rift's domain |
| SEP-10 | Authentication for partner anchors, wallets and business accounts |
| SEP-12 | KYB for every business; a business can't transact until SEP-12 status is `ACCEPTED` |
| SEP-38 | Firm quotes from Rift's pricing service (`POST /quote`, short `expires_at`) |
| SEP-31 (receive) | Other anchors and Rift's own treasury send USDC; the node pays out KES / TZS via SasaPay / TEMBO |
| Rift builds | Business server: SEP-12 customer callbacks, pricing endpoint, and the payout adapter (`notify_onchain_funds_received` → partner payout → `notify_offchain_funds_sent`) |
 
### 4.2 DFNS
 
| | |
| --- | --- |
| Role | Business wallets (delegated, passkey) and Rift's treasury, node and fee wallets (org, policy-controlled) |
| Rift builds | Delegated registration and login, wallet creation, sponsored account and trustline setup, fee-bumped payments, Policy Engine configuration |
 
### 4.3 CCTP
 
| | |
| --- | --- |
| Role | Move USDC from Base to the Stellar treasury, 1:1 native |
| Flow | `depositForBurn` on Base with destination domain 27 (Stellar). `mintRecipient` and `destinationCaller` are set to Circle's `CctpForwarder`, with the treasury as forward recipient in hook data. The treasury holds a USDC trustline. |
| Used for | (1) Treasury funding; (2) node repayments when the on-ramp partner delivers USDC on Base; (3) existing customers moving Base balances |
| Precision | Stellar USDC has 7 decimals, CCTP messages use 6. We send whole 6-decimal amounts. |
 
### 4.4 Stellar Wallets Kit
 
| | |
| --- | --- |
| Role | Invoice pay-in page for international buyers paying a Rift business |
| Flow | Buyer connects Freighter, LOBSTR, xBull or another supported wallet and pays USDC directly to the business's account, with the invoice reference as memo |
 
## 5. Backend services
 
| Service | Responsibility |
| --- | --- |
| Ledger | Double-entry ledger per business and per node, in USD and local currency |
| Netting engine | Records obligations, closes one cycle per day (15:00 EAT) and computes the net position per node plus the international leg |
| Pricing service | Prices KES/USD and TZS/USD. Backs Anchor Platform's SEP-38 endpoint and the in-app quotes, with the same expiry rules. |
| Settlement service | Builds Stellar transactions from the cycle result, gets them signed through DFNS, submits them and retries idempotently. Every payment carries a memo linking it to the cycle and invoice. |
| Indexer | Reads Rift's accounts from Stellar RPC / Horizon, reconciles every on-chain payment against the ledger, and produces volume reports |
 
Obligation rules:
 
- Payer has SEP-12 status `ACCEPTED`.
- Payer's node is active.
- The amount is covered by confirmed pre-funding or the payer's USD balance.
- The amount is within the payer's daily limit.
- Above the single-payment limit, a second approver has approved.
### 5.1 Interfaces
 
```ts
// Pricing — backs Anchor Platform's SEP-38 endpoint and in-app quotes
POST /rfq/quotes { sell_asset, buy_asset, sell_amount | buy_amount, context }
  -> { quote_id, price, total_price, fee, sell_amount, buy_amount, expires_at }
 
// Pay-in confirmation (§7)
POST /webhooks/sasapay | /webhooks/tembo   // signature-verified
  -> credit_prefund(business_id, quote_id, psp_receipt_id, amount_local, amount_usd)
 
// Obligations
POST /obligations { payer_id, payee, amount_usd, invoice_ref, quote_id }
  -> { obligation_id, status: "accepted" | "pending_approval" | "rejected", reason? }
POST /obligations/{id}/approve            // second approver, passkey-authenticated
 
// Netting cycle
close_cycle(cycle_id) -> { net_per_node: Map<node_id, usd>, intl_payouts: Payout[] }
 
// Settlement on Stellar
build_batch(cycle_id) -> StellarPayment[]   // { from, to, asset: USDC, amount, memo, kind }
submit(batch)         -> { tx_hash, status }[]   // signed through DFNS, retried idempotently
record_repayment(cycle_id, node_id, tx_hash)
mark_overdue(cycle_id, node_id)              // runs at T+2 if not repaid; suspends node
 
// Indexer
ingest(from_ledger, to_ledger)               // matches Rift account payments by memo
volume_report(from, to) -> { total_usd, payments: { tx_hash, kind, amount }[] }
```
 
Anchor Platform integration points:
 
- SEP-12 customer callbacks to the business server
- the pricing callback behind SEP-38
- JSON-RPC: `notify_onchain_funds_received`, `notify_offchain_funds_sent`
### 5.2 Storage design
 
**Off-chain (Postgres, double-entry).** Settled records are append-only.
 
| Table | Key fields | Invariant |
| --- | --- | --- |
| `businesses` | id, stellar_account, node_id, kyb_status, sep12_customer_id, single_limit, daily_limit, approver_user_id | No obligations unless `kyb_status = ACCEPTED` |
| `nodes` | id, country, stellar_account, cycle_cap, status | `cycle_cap ≤ treasury balance` |
| `quotes` | id, business_id, pair, price, fee, sell_amount, buy_amount, expires_at, status | Firm, used once; expired quotes can't be credited |
| `prefunds` | id, business_id, cycle_id, quote_id, psp, **psp_receipt_id (unique)**, amount_local, amount_usd | One credit per PSP receipt (idempotent) |
| `obligations` | id, cycle_id, payer_id, payee, amount_usd, quote_id, invoice_ref, status, approved_by | Sum of a payer's accepted obligations ≤ its pre-funding + USD balance |
| `cycles` | id, closes_at, due_at, state | `Open → Closed → Settled → Repaid`, or `Overdue` |
| `net_positions` | cycle_id, node_id, net_usd | Sum across nodes + international leg = 0 |
| `settlements` | id, cycle_id, kind, from, to, amount, memo, **stellar_tx_hash (unique)**, status | Created only for a `Closed` cycle; each one matched on-chain by the indexer |
| `ledger_entries` | id, account, debit, credit, currency, ref | Debits = credits per transaction |
 
`kind` is one of: `intl_payout`, `net_sep31`, `repayment`.
 
**On-chain (Stellar account state):**
 
| Account | Signers / thresholds | Trustlines | Reserves |
| --- | --- | --- | --- |
| Treasury, nodes, anchor distribution | Single DFNS org key; policy enforced in DFNS | USDC | Rift-funded |
| Fee and sponsor account | Single DFNS org key | none (XLM only) | Rift-funded |
| Business account | DFNS delegated key; optional second signer, medium threshold 2 | USDC | Sponsored by Rift (CAP-33) |
 
**Memo format** (text, at most 28 bytes): `R{cycle}:{invoice_ref}`, for example `R1042:INV-88213`. SEP-31 payments use the memo the receiving anchor issues, stored in `settlements.memo`.
 
## 6. End-to-end cycle
 
```mermaid
sequenceDiagram
  participant B as KE business
  participant R as Rift backend
  participant PSP as SasaPay
  participant T as Treasury (DFNS)
  participant S as CN supplier
  participant APTZ as Anchor Platform TZ
  participant N as KE node (DFNS)
 
  B->>R: Login with passkey; KYB done via SEP-12
  B->>R: Request firm quote (SEP-38)
  R-->>B: quote_id, rate, expires_at
  B->>PSP: Pay KES with quote reference (before expires_at)
  PSP->>R: Webhook: receipt confirmed
  R->>R: credit_prefund (quote_id, receipt)
  B->>R: Submit obligation (supplier, USD amount, invoice), approved in app
  Note over R: 15:00 EAT cycle close: net per node + international leg
  R->>T: Settlement batch (DFNS policy approval)
  T->>S: USDC + invoice memo
  T->>APTZ: SEP-31: KE→TZ net in USDC
  APTZ->>APTZ: Pay TZ recipients in TZS via TEMBO
  N->>T: Repay residual in USDC by T+2
```
 
**Worked example (illustrative)**
 
| Payer → payee | USD |
| --- | --- |
| KE importers → TZ suppliers | 250,000 |
| TZ importers → KE suppliers | 240,000 |
| KE importers → CN suppliers | 100,000 |
| TZ importers → CN suppliers | 60,000 |
| **Total trade** | **650,000** |
 
- KE↔TZ: 490,000 of trade nets to 10,000, paid by the treasury to the TZ node via SEP-31.
- China: 160,000 paid by the treasury in USDC to suppliers' Stellar addresses.
- Treasury pays out 170,000 in total. The KE node repays 110,000 (100,000 China + 10,000 net) and the TZ node repays 60,000.
- The remaining 480,000 of KE↔TZ trade settles locally from each node's local-currency float, without crossing a border.
## 7. Fiat pay-in confirmation (the node as trusted oracle)
 
A pay-in is confirmed to Rift's ledger through `credit_prefund`. Stellar payments are only released against confirmed pay-ins.
 
1. The business pays KES to the KE node's SasaPay collection account with the quote reference.
2. SasaPay's signed webhook reaches the business server. Rift checks the signature, amount and reference, then credits pre-funding linked to the `quote_id` and the PSP receipt ID.
3. The node is therefore a trusted oracle: Stellar cannot see M-Pesa or bank rails. We limit what that trust can cost:
   - **Exposure cap per node per cycle.** It starts at $10,000 and can never exceed the treasury's USDC balance, so a false credit can't cost more than the cap.
   - **Separation of duties.** The service that credits pre-funding can't sign treasury payments. Treasury payouts above the threshold need DFNS policy approval.
   - **Daily reconciliation.** Credited pre-funding is matched against the PSP statement, and the Stellar payouts against the ledger (via the indexer). Any mismatch pauses that node's next cycle and raises an alert.
   - **Audit trail.** Every on-chain settlement memo links to a cycle and invoice, and every credit links to a PSP receipt.
## 8. Node repayment and failure handling
 
Residuals are paid from Rift's own treasury, and nodes repay the treasury. No outside capital is involved.
 
- **Why default risk is low.** Payouts happen only after the payers' local currency has reached the node's PSP account. A late repayment means a conversion delay or a PSP problem, not a missing borrower.
- **Due time.** T+2 after the cycle closes.
- **Cycle states.** `Open → Closed → Settled → Repaid`, or `Overdue`.
- **If a repayment is overdue:**
  - The node is suspended: no new obligations for its businesses and no new advances. The other node keeps running.
  - The on-call engineer is alerted, the PSP balance is checked, and the conversion is rerouted to a second on-ramp partner.
  - Rift's own capital bears the loss. Businesses already paid are unaffected.
- **Exposure is capped by:** the per-node cycle cap; treasury policy (velocity and amount limits); and a minimum treasury buffer kept above the largest single cycle.
- **Recovery.** When repayment lands the cycle moves to `Repaid`. The node is reinstated only after reconciliation.
## 9. FX risk between the SEP-38 quote and settlement
 
| Window | Who bears it | Control |
| --- | --- | --- |
| Quote issued → funds received | Nobody | Firm quote with a short `expires_at`. Late funds mean the quote expires (SEP-31 status `expired`) and the business gets a new one. |
| Funds received → cycle close | Rift (node) | Obligation locked in USD at the quote. The payee's currency amount is also locked at submission. |
| Cycle close → node converts to USDC (≤ T+2) | Rift (node) | Only the residual is converted (170,000 of 650,000 in the example). Quote spread covers the expected move. Per-node cap. Same-day conversion with partners. |
 
Businesses carry no FX risk after their quote is locked. Rift's exposure is capped by the daily cycle, the per-node cap and the fact that only the residual is converted.
 
## 10. Stellar features used
 
| Feature | Use |
| --- | --- |
| Native USDC (classic asset, trustlines) | Every settlement payment |
| Sponsored reserves (CAP-33) | Business accounts, trustlines and optional extra signers, with no XLM for businesses |
| Fee-bump transactions (CAP-15) | Rift pays network fees for business payments |
| Multisig (`SetOptions` thresholds) | Optional on-chain second approver for business accounts |
| Memos | Link every payment to a cycle and invoice. SEP-31 payments use the memo the receiving anchor issues. |
| SEP-1, 10, 12, 31, 38 | Via Anchor Platform |
| Stellar RPC / Horizon | Submission, indexing, reconciliation, monitoring |
 
## 11. On-chain footprint and volume measurement
 
**Rift's on-chain footprint:**
 
- the treasury account
- the KE and TZ node accounts
- both anchor distribution accounts
- the fee and sponsor account
- every sponsored business account (CAP-33)
**Business payment volume** is the total USDC value of business payments settled on Stellar through these accounts.
 
**Counted:**
 
- treasury payouts to international suppliers on a business's behalf (each with an invoice memo)
- payments from business accounts to external addresses
- payments into business accounts from external accounts (including Wallets Kit pay-ins)
- SEP-31 payments from external anchors to Rift's nodes
**Not counted:**
 
- transfers between Rift accounts (treasury ↔ nodes, KE↔TZ net settlement, repayments)
- CCTP mints
- sponsorship and fee operations
## 12. Security and monitoring
 
- **Threat model.** STRIDE. Covers the node oracle, the treasury and node keys, DFNS policies, Anchor Platform endpoints and webhooks, and the settlement service.
- **Monitoring.** Alerts on:
  - treasury outflows above the threshold or to non-whitelisted addresses
  - balance below the buffer
  - overdue repayments
  - ledger vs on-chain mismatches
  - failed or stuck SEP-31 transactions
  - signer or threshold changes on Rift accounts
- **Key management.** All Rift keys live in DFNS (MPC) under Policy Engine rules. Business keys are delegated to the business's passkey.
## 13. Open source
 
These are published under an open-source licence:
 
- the Stellar settlement adapter (DFNS signing, fee bumps, sponsorship and memo conventions)
- the indexer and volume report
- the Anchor Platform business-server adapters for SasaPay and TEMBO
- integration docs
 
