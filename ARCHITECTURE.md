# Architecture

## 1. Overview

```mermaid
flowchart LR
    U[Member or officer] --> W[tallypot-web]
    W -->|sign with passkey| K[Smart account wallet]
    W -->|read and simulate| R[Stellar RPC]
    W -->|signed call| B[tallypot-backend]
    B -->|sponsored submit| Z[OpenZeppelin Relayer]
    Z --> C[Tallypot contract]
    R --> C
    C --> T[Token contract]
    B -->|poll events| R
    B --> D[(Postgres)]
```

**Rule:** the contract is the source of truth for money. The backend pays fees,
keeps history and sends refunds. It never holds members' money or keys, and it
cannot change what a user signed.

## 2. Components and owners

| Component | Stack | Does | Owner |
|---|---|---|---|
| Contract | Rust, soroban-sdk 30 | Holds funds and enforces every rule | Rust developer |
| Web | Next.js, TypeScript, stellar-sdk, Smart Account Kit | Passkey sign-up, screens, signing | Frontend developer |
| Backend | Node, TypeScript, Postgres | Fee relay, test funds, indexer, refund keeper, names | Backend developer |
| Docs | Markdown | Specification and plan | Everyone |

## 3. Roles

| Role | Can |
|---|---|
| Anyone | Create a group, read everything on-chain, trigger a due refund |
| Member | Pay into a collection, get a refund if it fails |
| Officer (3 to 5 per group) | Add members, open collections, request and approve payouts, replace an officer |

A payout needs two officers: one requests, a different one approves. The approver
cannot be the payee. An officer is not automatically a member.

Data, rules and pseudocode are in [ALGORITHM.md](ALGORITHM.md).

## 4. Backend

| Endpoint | Does |
|---|---|
| `POST /relay` | Sponsors the fee for an allowed, signed call |
| `POST /faucet` | Sends testnet funds to a new wallet, once per address |
| `GET /wallets/:address/groups` | Groups where the address is a member or officer |
| `GET /groups/:id/history` | Collections, payments, refunds and payouts |
| `POST /groups/:id/join` | Saves a name and address from an invite link |
| `GET /groups/:id/names` | Names for that group, with the invite code |

Names are labels people type themselves. They are not verified. The first name
saved for an address wins. Use made-up names in testing.

RPC keeps events for only about 7 days, so the indexer must run continuously.

The Relayer API key and the faucet's secret key live only in backend environment
variables. Never commit them.

## 5. Web screens

1. Create a wallet or sign in with a passkey; get test funds
2. My groups
3. Create a group (name and 3 to 5 officer addresses)
4. Group page: members, collections, officer changes, invite link
5. Join from an invite link
6. Collection page: progress to target, deadline, who has and has not paid,
   **Pay**, **Refund**
7. Payouts: request, approve, cancel
8. My wallet: balance, and send money out

Screen 8 matters: without it, a refund is stuck inside the demo wallet.

## 6. Passkey wallets: check these first

Passkey sign-up with sponsored fees is the riskiest part. Prove it on 23 December:

- Create a wallet with a passkey on testnet and call a contract from it, with the
  fee paid by the relayer. The wallet's own deployment must be sponsored too.
- Smart Account Kit needs an account WASM hash and a WebAuthn verifier address.
  Get both from the kit's repository.
- A passkey is tied to the website's domain. Deploy the web app to its final
  address early; passkeys made on `localhost` will not work there.
- The hosted testnet relayer needs an API key.

References: [Smart Account Kit](https://github.com/stellar/smart-account-kit),
[OpenZeppelin Relayer](https://developers.stellar.org/docs/tools/openzeppelin-relayer).

**If this does not work by the end of 24 December**, use ordinary wallets through
Stellar Wallets Kit and let users pay their own testnet fees.

## 7. Security

| Risk | Handling |
|---|---|
| Someone acts as another user | `require_auth` on the acting address |
| One officer takes the money | Two-officer rule, enforced in the contract |
| Officers run off with an unfinished collection | Money is locked until the target is met |
| One officer blocks everything | Only the requester can cancel; two officers can replace a third |
| One collection drains another | Each collection has its own balance |
| Double payment or double refund | Payment record checked first |
| Old request approved later | Requests expire after 14 days |
| Relay abused | Allow list and rate limits |

Known limits of version 1:

- A lost passkey means a lost wallet. Officers can be replaced, but a member's
  funds in that wallet cannot be recovered.
- If too few officers can sign, money in a funded collection is stuck. Failed
  collections stay refundable.
- A creator can name three addresses they control. Members should check who the
  officers are before paying.
- A collection cannot be cancelled early. It runs to its deadline.
- Tokens sent straight to the contract, without `pay`, are not credited.
- Anyone can call the contract with any token; the web app's choice of token is
  not a contract rule.
- Addresses, amounts, titles and notes are public.
- Testnet only. Not audited.

## 8. Build plan

| Date | Rust | Frontend | Backend |
|---|---|---|---|
| 23 Dec | Groups, members, collections, pay | Passkey spike | Relay spike (with frontend) |
| 24 Dec | Refunds, payouts, officer change, tests, **deploy to testnet** | Create group, group page | Faucet, indexer |
| 25 Dec | Fixes | Collection page, pay, refund | Refund keeper |
| 26 Dec | Security pass | Payouts, join, wallet screen | History, names |
| 27 Dec | **Feature freeze**: both paths end to end on testnet | | |
| 28 Dec | README, contract ID, transaction hashes, **submit** | | |
| 29 Dec | Buffer only | | |

Web and backend can start now, using the signatures in
[ALGORITHM.md](ALGORITHM.md) and mock data.

If time runs short, cut in this order: names and invite links, the automatic
refund keeper (the **Refund** button still works), history, then passkeys.

## 9. Submission checklist

Taken from the hackathon's Details page.

- [ ] A public repository with the **full source code** and a clear README: what
      it does, who it is for, how to run it. **Plan:** put all code in one
      repository before submitting (team to confirm).
- [ ] An open-source license (team to choose)
- [ ] "How to run" with setup steps, environment variables (no secrets) and one
      start command, or a live link
- [ ] Contract IDs or transaction hashes on Stellar
- [ ] Anything unfinished or mocked is labelled
- [ ] Only work done during the hackathon
- [ ] Everyone on the team has read the Official Rules on who can enter

A demo video is optional.

Scoring, out of 100: working product 30, innovation 25, market fit 25, code
quality 20. Anything judges cannot confirm counts as not done.

Deadline: **29 December**. Third-party listings give 20:00 UTC; confirm it.
