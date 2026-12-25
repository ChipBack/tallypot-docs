# ChipBack

> **Looking for the whole project?** All of ChipBack's code is together in
> [ChipBack/chipback](https://github.com/ChipBack/chipback). Start there.
> This repository has the history of the documents.

**Group money that no treasurer can run off with.**

## What we are building

A web app for groups that collect money again and again: clubs, class associations,
unions, estates, churches.

1. An officer opens a collection: an amount per member, a target, a deadline and how
   long payouts must wait.
2. Members pay into a smart contract on Stellar.
3. **Target missed:** everyone gets their money back.
4. **Target reached:** two officers can spend it, but each payout waits first.
5. **Chip back:** during the wait, any member who paid can take back their share of
   what is left.

Members sign up with a fingerprint or face (a passkey) and pay no network fees.

**Example.** A class set of 40 needs 300 for a hall. The amount is 10 each, the target
300 and the wait 3 days. If only 22 pay, all 22 are refunded. If 30 pay, the treasurer
requests 300 to the hall and the chairperson approves it. Members then have 3 days to
check it. If it goes to the wrong wallet, a single member chipping back leaves 290. The
payout can no longer be sent, and the other 29 are refunded without doing anything.

## What is different

- The group chooses who to pay later. The payee is not fixed when members pay.
- Members can still leave after the target is met, at the moment it matters: when their
  money is about to be spent.
- Two officers can replace a third who leaves or turns dishonest.

Letting members exit before a decision takes effect is an idea some DAOs already use.
We bring it to everyday group collections.

## Status

| Part | Status |
|---|---|
| Contract | On testnet, 89 tests, not audited. The [newest version](https://stellar.expert/explorer/testnet/contract/CAEGFIRFOOPXOEFP5E5WOBNH33TCVQEI2C5BJ5YFSISTJDBGOJJVFZMX) closes a collection when chip backs take it below its target. There, one member chipped back and [the others were refunded within a minute](https://github.com/ChipBack/tallypot-contracts#testnet-deployment). The live app uses it |
| Web app | Live at [chipback.vercel.app](https://chipback.vercel.app). Signing up with a passkey and [paying with no network fee](https://stellar.expert/explorer/testnet/tx/ebfcce447cdb262fc4834b61967385d8b15dfe528e265244f27dec3c033c234d) work there, on iPhone and Android too. The collection page, payouts, refunds, chip back and sending money out are also live, [tested on testnet](https://github.com/ChipBack/tallypot-web/pull/7) in Chrome and [on real phones](ARCHITECTURE.md#5-web-screens). The group screens are live too, and a group was [created on the live site](https://stellar.expert/explorer/testnet/tx/ffe7725fdcc8577acf38b0bd3be64056ee89d35b2a035fa16684342357104738). People join with an invite link and type their name, and an officer adds them, [tested on testnet](https://github.com/ChipBack/tallypot-web/pull/22) |
| Backend | The fee relay and the indexer are [online](https://chipback-backend.onrender.com/status), with history and payouts. Payout alerts are live. On 24 December [an approved payout](https://stellar.expert/explorer/testnet/tx/1da56fb1885f1eb1d4f0b3db3ac67a4fb6635b7456525145c693bfd6e2fd6d88) sent them to our own iPhones, Android phones and computer. When a target is missed, it [sends the refunds by itself](https://stellar.expert/explorer/testnet/tx/80ace3a8bff85509dbf71410e9837895bcd9461ba98678654ae8ac44b5b184e4). |

Version 1 runs on testnet with test money only. The product was first called Tallypot,
so the repositories and the contract crate still use that name.

## Documents

- [ALGORITHM.md](ALGORITHM.md): rules and pseudocode that all code follows
- [ARCHITECTURE.md](ARCHITECTURE.md): components, owners, risks, build plan,
  submission checklist

Update these documents with every finished build.

## For the team, open now

- Move the backend to a host that keeps it awake
- Does anyone belong to a group that collects money and would try it? We want 10 or
  more real people

## License

[MIT](LICENSE)
