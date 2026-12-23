# ChipBack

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
check it. If it goes to the wrong wallet, a single member chipping back leaves 290, and
the payout fails.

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
| Contract | On testnet, 77 tests, not audited |
| Web app | Live at [chipback.vercel.app](https://chipback.vercel.app). Passkey sign-up works there; paying waits for the relay to switch to the new contract. Payout and chip back screens are being built |
| Backend | Fee relay is online and in review; it still allows only the old contract. Indexer, alerts and automatic refunds are not started |

Version 1 runs on testnet with test money only. The product was first called Tallypot,
so the repositories and the contract crate still use that name.

## Documents

- [ALGORITHM.md](ALGORITHM.md): rules and pseudocode that all code follows
- [ARCHITECTURE.md](ARCHITECTURE.md): components, owners, risks, build plan,
  submission checklist

Update these documents with every finished build.

## For the team, open now

- Switch the fee relay to the new contract, allow `chip_back` and `execute_payout`, and
  keep it awake
- Try sign-up on real phones, iPhone and Android
- Does anyone belong to a group that collects money and would try it? We want 10 or
  more real people
- Confirm one repository for the submission, and pick a license
