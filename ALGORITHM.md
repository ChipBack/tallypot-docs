# Algorithms and pseudocode

This is the specification for version 1. All code follows it.

## The idea

- A **group** has 3 to 5 officers and a list of members. Only members can pay, so an officer
  who wants to pay must also be added as a member.
- An officer opens a **collection**: an amount per member, a target and a deadline.
- **Target missed:** every payer gets their money back.
- **Target reached:** two officers can spend the money, but each payout waits first,
  and until it is paid any payer can **chip back** their share of what is left.
- **Too many chip back:** if the payers still in no longer add up to the target, the
  collection **closes** and everyone still in gets a share of what is left.

## Collection status

Status is worked out from the data, never stored.

```
status(c):
    if c.total >= c.target:
        if still_in(c) * c.amount >= c.target:
                             return Funded    # spendable; payers can chip back
        return Closed                         # refundable, never spendable again
    if now <= c.deadline:    return Open      # locked: no spending, no refunds
    return Failed                             # refundable, never spendable

still_in(c) = c.total / c.amount - c.left     # payers who have not got money back
```

`total` is everything ever paid in, and `left` counts everyone who got money back.
Neither goes down, and `Failed` and `Closed` accept no payments. So a funded collection
can only become closed, and `Failed` and `Closed` are final. Closing counts payments and
not the balance, because honest spending lowers the balance too.

## Constants

```
MIN_OFFICERS = 3            MAX_OFFICERS = 5
MAX_MEMBERS_PER_CALL = 20   MAX_PAGE = 20
MAX_TEXT = 64               # group name, collection title, payout note
MAX_DURATION = 90 days      # longest collection
REQUEST_TTL = 14 days       # payout and officer-change requests, and how long an
                            # approved payout can be paid once its wait is over
MAX_NOTICE = 14 days        # longest wait before a payout
min_notice                  # shortest wait, set once when the contract is deployed
TTL_THRESHOLD = 30 days     TTL_EXTEND_TO = 120 days    # in ledgers
```

## Errors

```
GroupNotFound, CollectionNotFound, PayoutNotFound, ProposalNotFound,
NotOfficer, NotMember, BadOfficerList, BadAmount, BadDeadline, TooLong, TooMany,
AlreadyPaid, CollectionClosed, NotRefundable, NotPaid, AlreadyRefunded,
NotFunded, InsufficientBalance, BadPayee, PayoutNotPending, RequestExpired,
ApproverNotAllowed, BadNotice, PayoutAlreadyLive, PayoutNotApproved,
PayoutNotReady, NoLivePayout, AlreadyLeft
```

## Storage

| Key | Value | Storage |
|---|---|---|
| `NextGroupId`, `NextCollectionId`, `NextPayoutId` | u32 | instance |
| `MinNotice` | seconds | instance |
| `Group(gid)` | name, token, officers, member_count | persistent |
| `Member(gid, address)` | true | persistent |
| `MemberAt(gid, index)` | address | persistent |
| `Collection(cid)` | group_id, title, amount, target, deadline, notice, total, balance, left, approved_payout | persistent |
| `Payment(cid, address)` | paid_at, refunded, chipped_back (amount or none) | persistent |
| `Payout(pid)` | collection_id, payee, amount, note, requested_by, approved_by, payable_at, expires_at, status | persistent |
| `OfficerChange(gid, proposer)` | old, new, expires_at | persistent |

Amounts are `i128` in the token's smallest unit. Times are ledger timestamps in
seconds. `MemberAt` lets anyone page through the members, so "who has not paid"
can be read from the contract alone.

## Helpers

```
save(key, value):     persistent.set(key, value); persistent.extend_ttl(key)
every write:          instance.extend_ttl()
require_officer(group, who):
    who.require_auth()
    if who not in group.officers: fail NotOfficer
live_payout(c):       # approved, and not yet paid, failed, cancelled or expired
    c.approved_payout is set and now <= Payout(c.approved_payout).expires_at
```

Use checked arithmetic everywhere.

## Deploying

```
__constructor(min_notice):
    if min_notice == 0 or min_notice > MAX_NOTICE: fail BadNotice
    MinNotice = min_notice
```

Testnet uses 60 seconds so the wait can be shown. A real deployment should use at
least one day.

## Groups

### create_group(creator, name, token, officers) -> gid

```
creator.require_auth()
if length(name) > MAX_TEXT: fail TooLong
if count(officers) not in MIN_OFFICERS..MAX_OFFICERS: fail BadOfficerList
if officers has duplicates or creator not in officers: fail BadOfficerList
gid = NextGroupId; NextGroupId = gid + 1
save Group(gid) = {name, token, officers, member_count: 0}
emit GroupCreated(gid, creator, token, officers)
return gid
```

### add_members(officer, gid, addresses)

```
group = Group(gid) or fail GroupNotFound; require_officer(group, officer)
if count(addresses) > MAX_MEMBERS_PER_CALL: fail TooMany
for a in addresses:
    if Member(gid, a) exists: continue
    save Member(gid, a) = true
    save MemberAt(gid, group.member_count) = a
    group.member_count += 1
    emit MemberAdded(gid, a)
save Group(gid) = group
```

Keep the batch small enough for Stellar's per-transaction limits. Lower
`MAX_MEMBERS_PER_CALL` if the test with 20 does not fit.

## Collections

### open_collection(officer, gid, title, amount, target, deadline, notice) -> cid

```
group = Group(gid) or fail GroupNotFound; require_officer(group, officer)
if length(title) > MAX_TEXT: fail TooLong
if amount <= 0 or target < amount: fail BadAmount
if deadline <= now or deadline > now + MAX_DURATION: fail BadDeadline
if notice not in MinNotice..MAX_NOTICE: fail BadNotice
cid = NextCollectionId; NextCollectionId = cid + 1
save Collection(cid) = {gid, title, amount, target, deadline, notice,
                        total: 0, balance: 0, left: 0, approved_payout: none}
emit CollectionOpened(gid, cid, title, amount, target, deadline, notice)
return cid
```

`notice` is how long an approved payout must wait. It never changes, so members can
see it before they pay.

The web app warns if `target > amount * member_count`, because the target cannot
be reached without more members.

### pay(member, cid)

```
member.require_auth()
c = Collection(cid) or fail CollectionNotFound
if Member(c.group_id, member) missing: fail NotMember
if status(c) in (Failed, Closed): fail CollectionClosed
if Payment(cid, member) exists: fail AlreadyPaid

save Payment(cid, member) = {paid_at: now, refunded: false,
                              chipped_back: none}              # record first
c.total += c.amount; c.balance += c.amount; save c
token(group.token).transfer(member -> this contract, c.amount)
emit Paid(cid, member, c.amount, now)
```

A funded collection still accepts late payments.

### refund(cid, member)

No signature is needed: the money can only go to the person who paid it, so the
backend or anyone else may send this for them.

```
c = Collection(cid) or fail CollectionNotFound
if status(c) not in (Failed, Closed): fail NotRefundable
p = Payment(cid, member) or fail NotPaid
if p.refunded: fail AlreadyRefunded
if p.chipped_back is set: fail AlreadyLeft

share = c.balance / still_in(c)                 # rounds down; last one out takes the rest
p.refunded = true; save p                                      # record first
c.balance -= share; c.left += 1; save c
token(group.token).transfer(this contract -> member, share)
emit Refunded(cid, member, share)
```

Nothing is ever spent from a failed collection, so there a share is the full payment.

One payer per call, so one payer whose transfer fails cannot block the others.

### chip_back(member, cid) -> amount

Lets a payer leave before the money is spent. The member must sign: nobody else can
take them out.

```
member.require_auth()
c = Collection(cid) or fail CollectionNotFound
if status(c) != Closed and not live_payout(c): fail NoLivePayout
p = Payment(cid, member) or fail NotPaid
if p.refunded: fail AlreadyRefunded
if p.chipped_back is set: fail AlreadyLeft

share = c.balance / still_in(c)                 # rounds down; last one out takes the rest
p.chipped_back = share; save p                  # record first
c.balance -= share; c.left += 1; save c
token(group.token).transfer(this contract -> member, share)
emit ChippedBack(cid, member, share)
if this closed the collection: emit CollectionClosed(cid, c.balance)
return share
```

- It works from approval until the money is sent, including after the wait is over. It also
  works once the collection is closed, so nobody is refused for tapping a moment too late.
- A share is never more than the member paid. After earlier spending it is less, and
  that includes members who paid late.
- Someone who left cannot pay into that collection again.

## Payouts

### request_payout(officer, cid, payee, amount, note) -> pid

```
c = Collection(cid) or fail CollectionNotFound
require_officer(Group(c.group_id), officer)
if status(c) == Closed: fail CollectionClosed
if status(c) != Funded: fail NotFunded
if amount <= 0: fail BadAmount
if amount > c.balance: fail InsufficientBalance
if payee == this contract: fail BadPayee
if length(note) > MAX_TEXT: fail TooLong
pid = NextPayoutId; NextPayoutId = pid + 1
save Payout(pid) = {cid, payee, amount, note, requested_by: officer,
                    approved_by: none, payable_at: none,
                    expires_at: now + REQUEST_TTL, status: Pending}
emit PayoutRequested(cid, pid, officer, payee, amount, note, expires_at)
return pid
```

A request does not reserve money. The balance is checked again at approval and at
payment.

### approve_payout(officer, pid)

Starts the wait. No money moves yet.

```
p = Payout(pid) or fail PayoutNotFound
c = Collection(p.collection_id); group = Group(c.group_id)
require_officer(group, officer)
if status(c) == Closed: fail CollectionClosed
if p.status != Pending: fail PayoutNotPending
if now > p.expires_at: fail RequestExpired
if officer == p.requested_by or officer == p.payee: fail ApproverNotAllowed
if p.requested_by not in group.officers: fail NotOfficer
if p.amount > c.balance: fail InsufficientBalance
if live_payout(c): fail PayoutAlreadyLive                      # one at a time

p.status = Approved; p.approved_by = officer
p.payable_at = now + c.notice
p.expires_at = p.payable_at + REQUEST_TTL; save p
c.approved_payout = pid; save c
emit PayoutApproved(p.collection_id, pid, officer, p.payable_at, p.expires_at)
```

### execute_payout(pid) -> status

Anyone can call it once the wait is over. No signature is needed: two officers have
signed, and the money can only go to the payee.

```
p = Payout(pid) or fail PayoutNotFound
if p.status != Approved: fail PayoutNotApproved
if now < p.payable_at: fail PayoutNotReady
if now > p.expires_at: fail RequestExpired

c = Collection(p.collection_id); group = Group(c.group_id)
can_pay = status(c) == Funded and p.amount <= c.balance
          and p.requested_by in group.officers and p.approved_by in group.officers
p.status = Executed if can_pay else Failed; save p             # state first
c.approved_payout = none
if can_pay: c.balance -= p.amount
save c
if not can_pay: emit PayoutFailed(p.collection_id, pid); return Failed
token(group.token).transfer(this contract -> p.payee, p.amount)
emit PayoutExecuted(p.collection_id, pid, p.approved_by, p.payee, p.amount)
return Executed
```

`Failed` is returned, not raised, because an error would undo the record.

### cancel_payout(pid)

Only the officer who asked can cancel. Otherwise one officer could block every
payout forever.

```
p = Payout(pid) or fail PayoutNotFound
p.requested_by.require_auth()
if p.status not in (Pending, Approved): fail PayoutNotPending
p.status = Cancelled; save p
if c.approved_payout == pid: c.approved_payout = none; save c
emit PayoutCancelled(p.collection_id, pid)
```

## Replacing an officer

Two officers can replace a third who lost a key or turned hostile.

```
propose_officer_change(officer, gid, old, new):
    group = Group(gid); require_officer(group, officer)
    if old not in group.officers or new in group.officers: fail BadOfficerList
    if officer == old: fail ApproverNotAllowed
    save OfficerChange(gid, officer) = {old, new, expires_at: now + REQUEST_TTL}
    emit OfficerChangeProposed(gid, officer, old, new)

approve_officer_change(officer, gid, proposer, old, new):
    group = Group(gid); require_officer(group, officer)
    ch = OfficerChange(gid, proposer) or fail ProposalNotFound
    if ch.old != old or ch.new != new: fail ProposalNotFound   # approve what you saw
    if now > ch.expires_at: fail RequestExpired
    if officer == proposer or officer == ch.old: fail ApproverNotAllowed
    if proposer not in group.officers: fail NotOfficer
    if ch.old not in group.officers or ch.new in group.officers: fail BadOfficerList
    replace ch.old with ch.new in group.officers; save group
    delete OfficerChange(gid, proposer)
    emit OfficerChanged(gid, ch.old, ch.new)
```

Each officer has their own proposal slot, so nobody can overwrite another's.

## Read functions

```
get_group(gid), get_collection(cid) (with status), get_payout(pid)
get_officer_change(gid, proposer)
get_min_notice() -> seconds
is_member(gid, address) -> bool
get_members(gid, start, limit <= MAX_PAGE) -> [address]
get_payments(cid, start, limit <= MAX_PAGE) -> [(address, paid_at or none, refunded,
                                                   chipped_back or none)]
```

An expired payout keeps the status `Approved`, so compare `expires_at` with the time.

## Invariants (test these)

1. For each token, the sum of collection balances is at most the contract's
   token balance.
2. A collection's balance equals payments minus refunds, chip backs and executed
   payouts, and is never negative.
3. A member pays a collection at most once, gets money back from it at most once, and
   never gets back more than they paid.
4. A collection is never both spendable and refundable. Chip back works only in a
   funded or closed one.
5. Money leaves only as a refund or chip back to the payer, or as a payout approved by
   two different officers after its wait.

## Required tests

- Funded path: create, add, open, pay to target, request, approve, wait, execute
- Theft path: two officers request everything, one member chips back, the payout fails
- Chip back: shares, rounding, last one out, leaving twice, no live payout
- Execute just before, at and after the end of the wait, and after expiry
- Closing: one chip back below the target stops every payout and refunds the others;
  more payers than needed, money partly spent, rounding, leaving at the same time
- Failed path: open, pay below target, pass the deadline, refund each payer
- Before the deadline and below target: both payout and refund fail
- Exactly at the deadline, and a payment that reaches the target exactly
- Requester cannot approve; payee cannot approve; only the requester can cancel
- Officer replacement: two officers succeed, one alone fails, the removed
  officer loses every right
- Two pending payouts that together exceed the balance: only one goes through
- One collection's money can never be spent through another
- Every write except `refund` and `execute_payout` fails without the right signature
- Each error above is returned by the function that raises it

## Web: sending a transaction

```
tx = contract client.<function>(args)          # simulates
if simulation failed: show the contract error in plain words; stop
sign with the user's passkey wallet            # Smart Account Kit
send the signed call to the backend relay, which sponsors the fee
if result unknown: keep checking the same hash; do not build a new one yet
show the hash and result; re-read state from the contract
```

## Backend: relay

```
POST /relay {call, signed authorisations}
    allow only: functions of the ChipBack contract, and token transfer
                from the caller's own wallet
    rate limit by address and IP
    submit through OpenZeppelin Relayer (Channels), which pays the fee
    return the transaction hash
```

The signature covers the call and its arguments, so the relay can delay or
refuse a transaction but cannot change it.

## Backend: indexer, alerts and keeper

```
indexer, every 5 seconds:
    page = rpc.getEvents(contract_id, from saved cursor)
    in one database transaction: insert new events, apply them, save cursor
    if the cursor is older than RPC retention: raise an alert, history has a gap

alerts, sent once each to every payer who has not left:
    on PayoutApproved: amount, payee, note and when the money can leave
    when a quarter of the wait is left: a reminder
    on PayoutExecuted, PayoutFailed or PayoutCancelled: the result
    on CollectionClosed: that everyone is getting their share back

keeper, every minute:
    for each collection that is Failed or Closed and has payers still in:
        for each such payer: send refund(cid, payer)
        # AlreadyRefunded and AlreadyLeft are fine: they have their money
```
