# Architecture

## 1. Overview

```mermaid
flowchart LR
    U[Member or officer] --> W[tallypot-web]
    W -->|sign with passkey| K[Smart account wallet]
    W -->|read and simulate| R[Stellar RPC]
    W -->|signed call| B[tallypot-backend]
    B -->|sponsored submit| Z[OpenZeppelin Relayer]
    Z --> C[ChipBack contract]
    R --> C
    C --> T[Token contract]
    B -->|poll events| R
    B --> D[(Postgres)]
    B -->|payout alerts| U
```

**Rule:** the contract is the source of truth for money. The backend pays fees,
keeps history, sends payout alerts and sends refunds. It never holds members' money or keys, and it
cannot change what a user signed.

## 2. Components and owners

| Component | Stack | Does | Owner |
|---|---|---|---|
| Contract | Rust, soroban-sdk 30 | Holds funds and enforces every rule | luhrhenz and Kingsman-99 |
| Web | Next.js, TypeScript, stellar-sdk, Smart Account Kit | Passkey sign-up, screens, signing | luhrhenz |
| Backend | Node, TypeScript, Postgres | Fee relay, indexer, payout alerts, refund keeper, names | Kingsman-99 |
| Docs | Markdown | Specification and plan | Everyone |

## 3. Roles

| Role | Can |
|---|---|
| Anyone | Create a group, read everything on-chain, trigger a due refund, send an approved payout once its wait is over |
| Member | Pay into a collection, get a refund if it fails, chip back their share while an approved payout has not been paid |
| Officer (3 to 5 per group) | Add members, open collections, request and approve payouts, replace an officer |

A payout needs two officers: one requests, a different one approves. The approver
cannot be the payee. The money then waits for the period set when the collection was
opened, so members have time to chip back.

The creator names every officer when making the group, and must be one of them. An officer is not automatically a member.

Data, rules and pseudocode are in [ALGORITHM.md](ALGORITHM.md).

## 4. Backend

| Endpoint | Does |
|---|---|
| `POST /relay` | Sponsors the fee for an allowed, signed call |
| `GET /wallets/:address/history` | A wallet's own money in and out, including **Send money** |
| `GET /wallets/:address/groups` | Groups where the address is a member or officer |
| `GET /collections/:id/payouts` | A collection's payouts, which the contract cannot list |
| `GET /status` | How far behind the indexer is |
| `GET /groups/:id/history` | Collections, payments, refunds, chip backs and payouts |
| `POST /notifications/subscribe`, `/unsubscribe` | Adds or removes a phone for payout alerts |
| `GET /notifications/key` | The public key a browser needs to subscribe |
| `POST /groups/:id/join` | Saves a name and address from an invite link |
| `GET /groups/:id/names` | Names for that group, with the invite code |
| `POST /groups/:id/invite`, `/invite/replace`, `/names/remove` | For officers: get the invite code, replace it, remove a name. They prove who they are with their passkey |

Names are labels people type themselves. They are not verified. The first name
saved for an address wins until an officer removes it. The invite code does not prove
who owns an address, so officers check the address with the person before adding them.
Use made-up names in testing.

New wallets get test money through Smart Account Kit, so there is no faucet endpoint.

RPC keeps events for only about 7 days, and alerts must go out while a payout waits, so
the backend needs a host that never puts it to sleep.

The Relayer API key and the private key for alerts live only in backend environment
variables. Never commit them.

## 5. Web screens

1. Create a wallet or sign in with a passkey; get test funds
2. My groups
3. Create a group (name and 3 to 5 officer addresses)
4. Group page: members, collections, officer changes, invite link, and who wants to join.
   A group can have many collections. Only officers can start one, with **Start a new collection**
5. Join: open the invite link, create a wallet and type a name. An officer then adds you
6. Collection page: progress to target, deadline, who has and has not paid,
   **Pay**, **Refund**
7. Payouts: request, approve, cancel, time left to wait, **Chip back**, and **Send** once
   the wait is over
8. My wallet: balance, test money, the latest money in and out, and a box to open a
   collection. Tabs on every page lead to **Home**, **Groups**, **History** and **Menu**,
   which has **Send money**, **My address**, **Alerts** and **Sign out**
9. History: the wallet's own money: paid in, given back, received from payouts, and sent or
   received with **Send money**, with receipts. Test money is not listed. **Activity** on group
   and collection pages shows what everyone did, including payouts asked for and approved

Screen 8 matters: without it, a refund is stuck inside the demo wallet.

Opening the app plays a 3D splash of about 3 seconds, which a tap skips: chips fall into a
pile, and the last one gives back its white share and becomes the logo. It is drawn away
from the page's own thread, and never shows on links to a collection or an alert.

All screens are live. The theft story passed through them in Chrome:
[two officers approve taking everything](https://stellar.expert/explorer/testnet/tx/88e91a2b92ff2eee83e5d59f945aa7c663e68efbf2e7f28b338bf70412f8415f),
[a member chips back](https://stellar.expert/explorer/testnet/tx/929b9a5c5af2f81c58f16c0c8e91b2b0abcf46c407caf4290cbac29fc08bc3a7),
[the payout fails](https://stellar.expert/explorer/testnet/tx/560b2161a75dd27401383898f49d628ac45114dd4f3938dbcd14e72954aa9367).
In a group made in the app, [an officer was replaced](https://stellar.expert/explorer/testnet/tx/ccdd48b5518580b6ae71e0da63a92bc6b24bf2483d0634b825542a9eb150302d).

**Proven on real phones on 24 December**, on the live site: 4 wallets paid 5 XLM each. Two
officers [approved taking all 20](https://stellar.expert/explorer/testnet/tx/b2a539619d7283d8ce65df6e01fdfb78946e9c5525583727385497bf0c2a3443), and one member
[chipped back](https://stellar.expert/explorer/testnet/tx/63cfc56d72a830b097f3dcaf16ac749b64248e483d0b991ce21f898dacd90a1d). That closed the collection, so the
payout could never be sent. 65 seconds later the other three had
[all](https://stellar.expert/explorer/testnet/tx/84432176b23ca31e558762bb496bc59ef6fe074dcbc2e40dbe2282363bb882a1) [their](https://stellar.expert/explorer/testnet/tx/d2141849d2765d54166858a9e7fbe849983575a771d4cc79f3d931e6212870cb) [money](https://stellar.expert/explorer/testnet/tx/2caf627745b5b41982e984ef1fd4915a769a1d8db5b3b411a84507a63dca0c3f) back without doing anything.

The invite code is in the part of the link after the `#`, which browsers never send to a
server. Each device remembers it, and only devices that have it can load the names. The app
always shows a name beside the address, and says that nobody checks names. Without a code, or
when the backend is away, people see addresses and can still send theirs to an officer.

On an iPhone, an app on the Home Screen does not share storage with Safari, where links open.
To see names there, people paste the invite into the box on **My groups**.

The contract cannot list payouts, so the collection page reads the newest 1,000 of the whole
contract. An older one can be missing from the list, but never the approved one.

## 6. Passkey wallets

The web app's permanent address is https://chipback.vercel.app. Passkeys depend on it, so
it must not change.

**Proven on 23 December** in Chrome with a simulated passkey: the relay paid to create a
wallet, and a member [paid into a collection](https://stellar.expert/explorer/testnet/tx/6ffcf0145bec04348716f12d4f6ff042effe5a312419d6b87c82e2309548b344)
with no network fee. We are keeping passkeys. It also works on
the live site with a real iPhone and a real Android phone: both created a wallet and paid
([first](https://stellar.expert/explorer/testnet/tx/b21f9e6255f24c207de2bddaa012205eb563d706e96f71a5061b5415a99a33f2), [second](https://stellar.expert/explorer/testnet/tx/f6c76104c496f0da568beae451a63224b1c30706c7fde45dedaf5d65a7725dc6)). Desktop Safari and
Firefox are not tested yet.

- A wallet opens anywhere its passkey is: another browser, another phone, or an iPhone's
  Home Screen. The app looks up how the wallet was created, on the network for the first 7
  days and in a public index after that. The kit checks the answer before it opens anything.
  Tested on the live site between [two Chrome browsers](https://stellar.expert/explorer/testnet/tx/dcb30bb42dab1e35741f91880b002b2f288a959832d0f9f713cc3ad73223e1d2), not yet between real phones.
- Smart Account Kit needs an account WASM hash and a WebAuthn verifier address.
  Get both from the kit's repository.
- A passkey is tied to the website's domain. Passkeys made on `localhost`
  or on a Vercel preview will not work on the live site.
- The hosted testnet relayer needs an API key.

References: [Smart Account Kit](https://github.com/stellar/smart-account-kit),
[OpenZeppelin Relayer](https://developers.stellar.org/docs/tools/openzeppelin-relayer).

## 7. Security

| Risk | Handling |
|---|---|
| Someone acts as another user | `require_auth` on the acting address |
| One officer takes the money | Two-officer rule, enforced in the contract |
| Two officers take a funded pot together | Every payout waits, and members can chip back before it is paid |
| A payout goes ahead after an officer was replaced | It fails if the requester or approver is no longer an officer |
| Officers run off with an unfinished collection | Money is locked until the target is met |
| One officer blocks everything | Only the requester can cancel; two officers can replace a third |
| One collection drains another | Each collection has its own balance |
| Double payment or double refund | Payment record checked first |
| Old request approved later | Requests expire after 14 days |
| A payment gets stuck and is sent twice | The app keeps a record of it on the device and sends no second one until the network shows how the first ended, about 3 minutes at most |
| Relay abused | Allow list and rate limits |

Known limits of version 1:

- Subscribing to alerts needs no signature, and an address can have 10 devices. Someone
  could fill them before the member subscribes, which blocks that member's alerts.
- An iPhone only gets alerts if ChipBack is on its Home Screen. Members
  who made a wallet in Safari sign in there with the same passkey.
- After a chip back, officers can still ask for what is left while the others still add up
  to the target. Below the target, our [contract](https://stellar.expert/explorer/testnet/contract/CAEGFIRFOOPXOEFP5E5WOBNH33TCVQEI2C5BJ5YFSISTJDBGOJJVFZMX)
  closes the collection and everyone gets their share back
  ([tested on testnet](https://github.com/ChipBack/tallypot-contracts#testnet-deployment)).
  The live app has used it since 24 December. Groups made before that are on the first
  contract, and the app does not show them.
- The record of a stuck **Send money** is on one device. Another device with the same wallet does
  not know about it, so the app says not to try again there before a given time.
- IDs count up, so if two people create a group or start a collection in the same few
  seconds, one of them can be refused. Nothing changes then, and they can try again.
- If nobody reacts during the wait, the payout goes ahead. Alerts help, but the contract
  cannot send them.
- Members who chip back can sink an honest payout. Officers then request a smaller one.
- A share is part of what is left. After earlier spending it is less than the member
  paid, including for members who paid late.
- An officer can add wallets they own and pay the shortfall to reach the target. They
  must use real money, and spending still needs a second officer.
- If the payee cannot receive the token, the payout stays open until it is cancelled or
  expires.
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

| Date | Contract | Web | Backend |
|---|---|---|---|
| 23 Dec | **Done:** all functions, chip back, testnet deploy | **Done:** passkey sign-up and a payment with no fee | Fee relay online |
| 24 Dec | Fixes only | Collection page, payouts, **chip back**, group screens | Indexer, payout alerts |
| 25 Dec | | Fixes, opening a wallet on another device | Always-on hosting, refund keeper |
| 26 Dec | | Phone alerts, real phones | Fixes |
| 27 Dec | **Feature freeze** | Test with a real group on testnet | |
| 28 Dec | README, transaction hashes, demo video, **submit** | | |
| 29 Dec | Buffer only | | |

If time runs short, cut in this order: names and invite links, the automatic refund
keeper (the **Refund** button still works), then history. Keep payouts, chip back and
alerts: they are what makes this different.

## 9. Submission checklist

Taken from the hackathon's Details page.

- [x] A public repository with the **full source code** and a clear README: what
      it does, who it is for, how to run it:
      [chipback](https://github.com/ChipBack/chipback). It holds a copy of the four
      repositories, so bring later changes over before submitting
- [x] An open-source license: MIT
- [x] "How to run" with setup steps, environment variables (no secrets) and one
      start command, or a live link
- [x] Contract IDs or transaction hashes on Stellar
- [ ] Anything unfinished or mocked is labelled
- [ ] Only work done during the hackathon
- [ ] Everyone on the team has read the Official Rules on who can enter

A demo video is optional.

Scoring, out of 100: working product 30, innovation 25, market fit 25, code
quality 20. Anything judges cannot confirm counts as not done.

Deadline: **29 December**. Third-party listings give 20:00 UTC; confirm it.
