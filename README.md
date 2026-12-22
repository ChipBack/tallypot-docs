# Tallypot

**All-or-nothing group collections on Stellar.**

## What we are building

A web app for groups that collect money for one purpose: a class reunion, a
church project, an estate repair, a club trip.

1. An officer opens a collection: an amount per member, a target and a deadline.
2. Members pay into a smart contract.
3. **Target reached:** two officers can spend it.
4. **Target missed:** everyone gets their money back.

Members sign up with a fingerprint or face (a passkey) and pay no network fees.

**Example.** A class set of 40 needs 300 for a hall. The amount is 10 each, the
target 300, the deadline two weeks away. The page shows who has paid. If 30 or
more pay, the treasurer requests payment to the hall and the chairperson
approves it. If only 22 pay, all 22 are refunded.

Version 1 runs on testnet with test money only.

## Documents

- [ALGORITHM.md](ALGORITHM.md): rules and pseudocode that all code follows
- [ARCHITECTURE.md](ARCHITECTURE.md): components, owners, risks, build plan,
  submission checklist

If code and these docs disagree, fix one of them in the same pull request.

## For the team, open now

- **23 December:** prove passkey sign-up with sponsored fees works
  ([ARCHITECTURE.md, section 6](ARCHITECTURE.md#6-passkey-wallets-check-these-first))
- Does anyone belong to a group that collects money and would try it?
- Confirm one repository for the submission, and pick a license
