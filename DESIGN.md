# Designing Splitwise — LLD Walkthrough

## Understanding the Problem

### 💸 What is Splitwise?

Splitwise is a shared-expense tracker. A group of friends (or roommates, or a trip party) log expenses as they're paid — one person fronts the bill, everyone else's share is recorded as a debt to that person. Over time, the system keeps a running ledger of "who owes whom how much," so the group can look at a balance sheet instead of manually reconciling receipts.

### Requirements

You walk into the interview and get greeted with this prompt:

> "Design a expense-sharing system like Splitwise where a group of users can log shared expenses, split the cost different ways, and see who owes whom."

That's a start, but not enough detail to begin coding. Before touching a whiteboard, spend 3-5 minutes asking questions to nail down exactly what you're building.

### Clarifying Questions

Structure your questions the same way every time: what are the core operations, what can go wrong, what's the scope boundary, and what might we need to extend later?

**You:** "What are the actors here — just individual users, or do we also need the concept of a group?"

**Interviewer:** "Both. A user can add expenses directly with one other friend, or inside a group with multiple members."

Good, so `Group` is a real container of users and their shared expenses, not just a tag.

**You:** "How many ways can an expense be split? Equal share for everyone, or something more flexible?"

**Interviewer:** "Three ways to start: equal split, exact/unequal amounts specified per person, and percentage-based. All three must add up exactly to the total expense — reject the request otherwise."

That tells us validation is strict and split-type-specific — a strong signal for the Strategy pattern.

**You:** "When an expense is added, who is 'owed' what? Does the payer always get money back, or could the payer also be one of the people splitting the bill?"

**Interviewer:** "The payer can absolutely be one of the split participants — e.g., they front $900 for a $900 dinner split three ways including themselves. Their own share isn't a debt, but the shares of everyone else are."

Important — this means our balance update logic needs to special-case "payer is also a split participant" versus "payer is not in the split at all."

**You:** "Is settling a debt (someone paying back what they owe) in scope, or are we only tracking who-owes-whom, and payments/settlement happen outside the system?"

**Interviewer:** "For the base version, let's just get accurate balance tracking working — add an expense, and see updated balances per user. Settle-up is a nice extension to talk about, but not required to implement."

Good, that scopes out an entire feature (recording a payment and zeroing/reducing a balance) that we can revisit in extensibility.

**You:** "How do we store balances? Do we need a fast way to answer 'what's my total balance across everyone' as well as 'what specifically do I owe this one friend'?"

**Interviewer:** "Both. A user should be able to see their overall summary (total they owe, total owed to them) and a per-friend breakdown."

That tells us we need both an aggregate view and a keyed lookup per counterparty — not just a single number.

**You:** "What happens if a split request doesn't add up — say, percentages that sum to 90% instead of 100%, or exact amounts that don't sum to the total?"

**Interviewer:** "Reject the expense outright with a clear error. No partial application, no auto-correction."

**You:** "Do we need to worry about multiple concurrent expense submissions, multi-currency, or notifying users when a new expense is added?"

**Interviewer:** "Good things to flag, but out of scope for the core design. Let's focus on entities, the split strategies, and balance tracking."

### Final Requirements

After that back-and-forth, you'd summarize this on the whiteboard:

```
Requirements:
1. Users can be added to a Group; a Group holds its members and its expenses.
2. A user (the payer) adds an Expense to a Group (or between two users) by specifying:
   - total amount, description, and how it's split among participants
3. Three split types are supported:
   - EQUAL:      every participant owes an identical share
   - UNEQUAL:    each participant is assigned an exact amount; amounts must sum to the total
   - PERCENTAGE: each participant is assigned a percentage; percentages must sum to 100%
   - Invalid splits are rejected immediately with a clear error, before the expense is recorded
4. When an expense is recorded, balances update for every participant:
   - If the payer is also a participant, their own share is just "your expense," not a debt
   - Every other participant now owes the payer their split amount
5. Every user has a balance sheet that supports:
   - Aggregate totals: total paid, total "your expense," total you owe, total you'll get back
   - A per-counterparty breakdown: how much you owe / are owed, keyed by the other user

Out of scope (for the base design, revisited under Extensibility):
- Settling up (recording an actual payment that reduces/zeroes a balance)
- Minimizing the number of settle-up transactions within a group (debt simplification)
- Concurrent expense submissions / locking
- Multi-currency expenses
- Notifications when an expense is added
- Authentication/authorization
- Payment gateway integration (UPI/PayPal)
```

Notice we called out several tradeoffs explicitly — settle-up, debt simplification, concurrency. In an interview, it's smart to name features you considered and chose not to build. It shows forward thinking without over-engineering. We'll circle back to these in extensibility.

---

## Core Entities and Relationships

With clear requirements in hand, the next step is figuring out what objects make up the system. Look for nouns in the requirements, but not every noun deserves to be its own class — some are just fields on other classes.

**User** — A real actor in the system. Has an identity (`userId`, `userName`) and owns a balance sheet. Clear entity.

**Group** — A real container. Holds a list of members and the list of expenses created within it. Clear entity.

**Expense** — The record of one shared bill: amount, description, who paid, how it's split. Clear entity — it's the thing the whole system revolves around.

**Split** — At first glance you might fold this into `Expense` as a `Map<User, double>`. But a `Split` isn't just a number — it's "this user owes this amount for this expense," and different split strategies (equal/unequal/percentage) all need to validate and produce a `List<Split>` in a consistent shape. Making it a first-class entity lets every split type produce and validate the same structure. Worth modeling on its own.

**ExpenseSplitStrategy** — This is behavior, not data — "given a total amount and a list of splits, is this a valid split?" That's exactly what the **Strategy pattern** is for. One interface, one implementation per split type (`EqualExpenseSplit`, `UnequalExpenseSplit`, `PercentageExpenseSplit`).

**Balance** — You might think "just store a single signed number per counterparty — positive if they owe you, negative if you owe them." That's a valid design (and worth mentioning as an alternative), but it conflates two different questions a user asks: "how much do I owe this person" and "how much does this person owe me." Keeping both `amountOwe` and `amountGetBack` on `Balance` avoids sign-convention bugs and matches how the product actually displays this ("Bob owes you $12" vs. netted "$12" with no context). We'll discuss the tradeoff more in Class Design.

**UserExpenseBalanceSheet** — A `User`'s aggregate view (`totalPayment`, `totalYourExpense`, `totalYouOwe`, `totalYouGetBack`) plus the per-counterparty map of `Balance`. This is what gets rendered when a user looks at "my balances."

**Controllers (`ExpenseController`, `GroupController`, `BalanceSheetController`, `UserController`)** — Thin orchestrators. `Expense`, `Split`, and `Balance` are pure data/behavior holders; the controllers are where the *workflow* lives (validate a split, then update every affected balance sheet). This keeps each entity focused on its own state (Single Responsibility) while the controller ties them together (Information Expert for the *coordination*, not the *data*).

**Splitwise (facade)** — A single entry point (implemented as a Singleton in this repo) that owns one instance of each controller, so callers don't need to wire up the object graph themselves.

Final entity set:

| Entity | Responsibility |
|---|---|
| `User` | Identity + owns a `UserExpenseBalanceSheet` |
| `Group` | Owns members and the expenses created within the group |
| `Expense` | Immutable record of one shared bill: amount, payer, split type, list of `Split` |
| `Split` | One participant's owed amount for one expense |
| `ExpenseSplitStrategy` | Validates a `List<Split>` against a total amount, per split type |
| `Balance` | One user's owe/get-back amounts with a single counterparty |
| `UserExpenseBalanceSheet` | A user's aggregate totals + map of counterparty → `Balance` |
| `ExpenseController` | Orchestrates: pick strategy → validate → create `Expense` → trigger balance update |
| `BalanceSheetController` | Orchestrates: given a new expense, update every affected user's balance sheet |
| `GroupController` / `UserController` | CRUD-style lookup/creation for groups and users |
| `Splitwise` | Singleton facade wiring the controllers together |

You might not nail this on the first pass. That's fine — start with what's obvious (`User`, `Expense`), then refine as class design surfaces awkward spots (that's exactly how `Split` and `ExpenseSplitStrategy` earn their place instead of being a plain map).

---

## Class Design

We'll design outward-in: start with the orchestration layer since that's the public entry point, then the domain entities it coordinates.

### ExpenseController

The `ExpenseController` is where "add an expense" actually happens. Everything about split-type dispatch and validation flows through here.

| Requirement | What `ExpenseController` must do |
|---|---|
| "Three split types are supported ... invalid splits are rejected immediately" | Resolve the right `ExpenseSplitStrategy` for the given `ExpenseSplitType` and call `validateSplitRequest` before doing anything else |
| "When an expense is recorded, balances update for every participant" | After building the `Expense`, hand off to `BalanceSheetController` to apply the balance deltas |

```
class ExpenseController:
    - balanceSheetController: BalanceSheetController

    + createExpense(expenseId, description, expenseAmount, splitDetails, splitType, paidByUser) -> Expense
```

Why does `ExpenseController` own a `BalanceSheetController` rather than the caller wiring both together separately? Because "create an expense" and "update balances for that expense" must happen atomically as one workflow step — if a caller could do one without the other, we'd risk expenses with no corresponding balance update. Bundling the call keeps the invariant enforced in one place.

Why pick the strategy with a `switch`/factory-map instead of `if/else` chains? Because adding a fourth split type (e.g., `SHARES`) should mean adding one new class and one new `case`, not touching validation logic anywhere else — that's the Open-Closed Principle in action.

### ExpenseSplitStrategy (+ EqualExpenseSplit / UnequalExpenseSplit / PercentageExpenseSplit)

One interface, one method — this is intentionally the smallest possible Strategy interface.

```
interface ExpenseSplitStrategy:
    + validateSplitRequest(splitList: List<Split>, totalAmount: double) -> void  // throws if invalid
```

| Split type | Validation rule |
|---|---|
| `EqualExpenseSplit` | Every `Split.amountOwe` equals `totalAmount / splitList.size()` |
| `UnequalExpenseSplit` | Sum of every `Split.amountOwe` equals `totalAmount` |
| `PercentageExpenseSplit` | Sum of every `Split.amountOwe` (interpreted as a percentage) equals 100 |

Each strategy only validates — it doesn't compute anything on the caller's behalf. That's a deliberate simplicity tradeoff: the caller (or UI layer) is responsible for pre-computing each `Split`'s amount (e.g., dividing evenly, or converting percentages to dollar amounts) before calling `createExpense`. The strategy's job is purely to reject a malformed request. An alternative design would have the strategy *compute* the splits from just a total + participant list (e.g., `EqualExpenseSplit` fills in `total/n` itself) — worth mentioning as an extension if the interviewer wants richer strategy behavior.

### Expense

`Expense` is an immutable record — once created, none of its fields change. (Editing/deleting an expense is a natural extension, discussed later.)

| Requirement | What `Expense` must track |
|---|---|
| "add an Expense ... by specifying total amount, description, and split" | `expenseId`, `description`, `expenseAmount`, `splitType`, `splitDetails` |
| "who paid" | `paidByUser` |

```
class Expense:
    - expenseId: string
    - description: string
    - expenseAmount: double
    - paidByUser: User
    - splitType: ExpenseSplitType
    - splitDetails: List<Split>

    + Expense(expenseId, expenseAmount, description, paidByUser, splitType, splitDetails)
```

No setters — everything is assigned once in the constructor. If we needed edits, we'd add an explicit `ExpenseController.editExpense(...)` that reverses the old balance deltas and re-applies new ones, rather than mutating `Expense` in place (see Extensibility).

### Split

```
class Split:
    - user: User
    - amountOwe: double

    + Split(user, amountOwe)
    + getUser() -> User
    + getAmountOwe() -> double
```

Deliberately minimal — just "this user, this amount." All the interesting logic (what the amount *means*, how it's validated) lives in the strategy, not here. This keeps `Split` reusable across all three split types without any type-specific fields.

### Balance / UserExpenseBalanceSheet

This is the part of the design most worth debating out loud, so let's walk the two options.

**Option A — single signed number per counterparty.** `Map<UserId, Double>` where positive means "they owe you," negative means "you owe them." Minimal storage, but every caller has to remember the sign convention, and it's easy to introduce a bug where a `+` should've been a `-`.

**Option B — two numbers per counterparty (`amountOwe` + `amountGetBack`), chosen here.** Slightly more storage per pair, but each field name says exactly what it means, and the UI can render "You owe Bob $12" and "Charlie owes you $8" without any sign math. This also matches how netting normally gets discussed as a *later*, explicit step (see Extensibility) rather than something baked into storage from day one.

| Requirement | What the balance sheet must track |
|---|---|
| "overall summary (total owed, total owed to them)" | `totalPayment`, `totalYourExpense`, `totalYouOwe`, `totalYouGetBack` on `UserExpenseBalanceSheet` |
| "per-friend breakdown" | `userVsBalance: Map<userId, Balance>` |

```
class Balance:
    - amountOwe: double
    - amountGetBack: double

    + getAmountOwe() / setAmountOwe(v)
    + getAmountGetBack() / setAmountGetBack(v)

class UserExpenseBalanceSheet:
    - userVsBalance: Map<string, Balance>
    - totalYourExpense: double
    - totalPayment: double
    - totalYouOwe: double
    - totalYouGetBack: double
```

Why is `userVsBalance` keyed by user ID and owned per-user (one `UserExpenseBalanceSheet` per `User`), rather than one big `Map<(userA, userB), Balance>` living centrally? Because every read we've scoped ("show me my balance sheet") is scoped to a single user — keeping the map on the user avoids a global lock/contention point and makes "get my balances" an O(1) field access instead of a filter over a global map. The tradeoff: updating a pair of balances now means touching two different objects (`payer`'s sheet and each ower's sheet) instead of one row — `BalanceSheetController` exists specifically to keep that dual update consistent.

### BalanceSheetController

This is where the "if the payer is also a participant" rule from the requirements gets enforced.

| Requirement | What `BalanceSheetController` must do |
|---|---|
| "payer can be one of the split participants ... their own share isn't a debt" | Special-case `personWhoOwes.getUserId() == payer.getUserId()` |
| "every other participant now owes the payer" | For every other split, update both the payer's and the ower's sheets together |
| "show a user's balance sheet" | Render aggregate totals + per-counterparty breakdown |

```
class BalanceSheetController:
    + updateUserExpenseBalanceSheet(payer: User, splits: List<Split>, totalExpense: double) -> void
    + showBalanceSheetOfUser(user: User) -> void
```

### Group

```
class Group:
    - groupId: string
    - groupName: string
    - groupMembers: List<User>
    - expenseList: List<Expense>
    - expenseController: ExpenseController

    + addMember(member: User) -> void
    + createExpense(expenseId, description, expenseAmount, splitDetails, splitType, paidByUser) -> Expense
    + getExpenses() -> List<Expense>
    + getGroupMembers() -> List<User>
```

`Group.createExpense` is a thin pass-through to `ExpenseController.createExpense`, plus tracking the expense in the group's own list. This lets us later ask "what are all the expenses in this group" without scanning every expense ever created.

### User / GroupController / UserController / Splitwise

```
class User:
    - userId: string
    - userName: string
    - userExpenseBalanceSheet: UserExpenseBalanceSheet

    + User(id, userName)
    + getUserId() / getUserName() / getUserExpenseBalanceSheet()

class UserController:
    - userList: List<User>
    + addUser(user) -> void
    + getUser(userID) -> User
    + getAllUsers() -> List<User>

class GroupController:
    - groupList: List<Group>
    + createNewGroup(groupId, groupName, createdByUser) -> Group
    + getGroup(groupId) -> Group
    + getAllGroups() -> List<Group>

class Splitwise:  // Singleton facade
    - userController: UserController
    - groupController: GroupController
    - balanceSheetController: BalanceSheetController

    + getInstance() -> Splitwise
```

`Splitwise` is a double-checked-locking Singleton — one instance for the whole process, lazily created, safe under concurrent first-access. It exists purely so calling code has one place to grab all three controllers from, instead of constructing and threading them through by hand.

### Final Class Design

```
enum ExpenseSplitType:
    EQUAL
    UNEQUAL
    PERCENTAGE

class Split:
    - user: User
    - amountOwe: double
    + getUser() -> User
    + getAmountOwe() -> double

interface ExpenseSplitStrategy:
    + validateSplitRequest(splitList: List<Split>, totalAmount: double) -> void

class EqualExpenseSplit implements ExpenseSplitStrategy
class UnequalExpenseSplit implements ExpenseSplitStrategy
class PercentageExpenseSplit implements ExpenseSplitStrategy

class Expense:
    - expenseId, description: string
    - expenseAmount: double
    - paidByUser: User
    - splitType: ExpenseSplitType
    - splitDetails: List<Split>

class Balance:
    - amountOwe: double
    - amountGetBack: double

class UserExpenseBalanceSheet:
    - userVsBalance: Map<string, Balance>
    - totalYourExpense, totalPayment, totalYouOwe, totalYouGetBack: double

class User:
    - userId, userName: string
    - userExpenseBalanceSheet: UserExpenseBalanceSheet

class Group:
    - groupId, groupName: string
    - groupMembers: List<User>
    - expenseList: List<Expense>
    - expenseController: ExpenseController
    + addMember(member) -> void
    + createExpense(...) -> Expense

class ExpenseController:
    - balanceSheetController: BalanceSheetController
    + createExpense(...) -> Expense

class BalanceSheetController:
    + updateUserExpenseBalanceSheet(payer, splits, totalExpense) -> void
    + showBalanceSheetOfUser(user) -> void

class UserController:
    - userList: List<User>
    + addUser(user) / getUser(id) / getAllUsers()

class GroupController:
    - groupList: List<Group>
    + createNewGroup(id, name, createdBy) / getGroup(id) / getAllGroups()

class Splitwise:  // Singleton facade
    + getInstance() -> Splitwise
```

The design follows two principles throughout: **Single Responsibility** (each controller owns exactly one workflow — creating expenses, updating balances, managing users, managing groups) and **Open-Closed** (new split types plug into `ExpenseSplitStrategy` without touching `ExpenseController`, `Expense`, or any existing strategy).

---

## Implementation

We'll walk the two most interesting methods: `ExpenseController.createExpense` (ties together strategy dispatch and balance updates) and `BalanceSheetController.updateUserExpenseBalanceSheet` (the actual ledger math, including the "payer is also a participant" special case).

### ExpenseController.createExpense

Core logic:
1. Resolve the `ExpenseSplitStrategy` for the given `splitType`
2. Validate the splits against the total amount — reject immediately on failure
3. Build the `Expense`
4. Update every affected user's balance sheet

```
createExpense(expenseId, description, expenseAmount, splitDetails, splitType, paidByUser)
    strategy = switch splitType:
        EQUAL      -> new EqualExpenseSplit()
        UNEQUAL    -> new UnequalExpenseSplit()
        PERCENTAGE -> new PercentageExpenseSplit()
        default    -> throw Error("Invalid split type")

    strategy.validateSplitRequest(splitDetails, expenseAmount)   // throws if invalid

    expense = new Expense(expenseId, expenseAmount, description, paidByUser, splitType, splitDetails)

    balanceSheetController.updateUserExpenseBalanceSheet(paidByUser, splitDetails, expenseAmount)

    return expense
```

Notice validation happens *before* the `Expense` object is even constructed — an invalid split never becomes a half-created record. This is the "reject outright, no partial application" requirement enforced structurally, not just by convention.

### BalanceSheetController.updateUserExpenseBalanceSheet

Core logic:
1. Add the full amount to the payer's `totalPayment`
2. For each split:
   - If the split belongs to the payer themself → it's just their own share of the expense (`totalYourExpense`), not a debt
   - Otherwise → the payer is now owed this amount (update payer's `totalYouGetBack` + their `Balance` entry for this ower), and the ower now owes it (update ower's `totalYouOwe`, `totalYourExpense` + their `Balance` entry for the payer)

Edge cases:
- The payer is one of the split participants (self-share, no debt created)
- The payer is *not* one of the split participants (100% of their share is "get back")
- A repeat expense between the same two users (the existing `Balance` entry must accumulate, not overwrite)

```
updateUserExpenseBalanceSheet(payer, splits, totalExpense)
    payerSheet = payer.getUserExpenseBalanceSheet()
    payerSheet.totalPayment += totalExpense

    for split in splits:
        ower = split.getUser()
        amountToPay = split.getAmountOwe()

        if payer.getUserId() == ower.getUserId()
            // Payer's own share of the expense — not a debt
            payerSheet.totalYourExpense += amountToPay
        else
            owerSheet = ower.getUserExpenseBalanceSheet()

            // Payer is now owed this amount by `ower`
            payerSheet.totalYouGetBack += amountToPay
            payerBalance = payerSheet.userVsBalance.computeIfAbsent(ower.getUserId(), () -> new Balance())
            payerBalance.amountGetBack += amountToPay

            // `ower` now owes the payer
            owerSheet.totalYouOwe += amountToPay
            owerSheet.totalYourExpense += amountToPay
            owerBalance = owerSheet.userVsBalance.computeIfAbsent(payer.getUserId(), () -> new Balance())
            owerBalance.amountOwe += amountToPay
```

Using `computeIfAbsent` (rather than checking `containsKey` then inserting) is what makes repeat expenses between the same pair accumulate correctly — the second expense between Alice and Bob finds the existing `Balance` object and adds to it instead of clobbering it.

### showBalanceSheetOfUser

```
showBalanceSheetOfUser(user)
    sheet = user.getUserExpenseBalanceSheet()
    print sheet.totalYourExpense, sheet.totalYouGetBack, sheet.totalYouOwe, sheet.totalPayment
    for (counterpartyId, balance) in sheet.userVsBalance:
        print counterpartyId, balance.amountGetBack, balance.amountOwe
```

Purely a read/render — no business logic. All the actual bookkeeping already happened in `updateUserExpenseBalanceSheet`, which is what keeps this method trivial.

---

## Verification

Let's trace through the exact scenario this repo's `Splitwise.runSplitwiseDemo()` runs, to confirm the balance math lands where we expect.

Setup: Group `G1001` with members Alice, Bob, Charlie.

**Expense 1 — "Breakfast", $900, EQUAL split among Alice/Bob/Charlie ($300 each), paid by Alice:**

```
updateUserExpenseBalanceSheet(Alice, [Split(Alice,300), Split(Bob,300), Split(Charlie,300)], 900)

Alice.totalPayment += 900              → 900
split Alice/300: payer == ower         → Alice.totalYourExpense += 300   → 300
split Bob/300:   payer != ower         → Alice.totalYouGetBack += 300    → 300
                                          Alice.balance[Bob].amountGetBack = 300
                                          Bob.totalYouOwe += 300          → 300
                                          Bob.totalYourExpense += 300     → 300
                                          Bob.balance[Alice].amountOwe = 300
split Charlie/300: payer != ower       → Alice.totalYouGetBack += 300    → 600
                                          Alice.balance[Charlie].amountGetBack = 300
                                          Charlie.totalYouOwe += 300      → 300
                                          Charlie.totalYourExpense += 300 → 300
                                          Charlie.balance[Alice].amountOwe = 300
```

State after Expense 1: Alice is owed $300 each by Bob and Charlie; her own $300 share is just "your expense," not a debt.

**Expense 2 — "Lunch", $500, UNEQUAL split (Alice $400, Bob $100), paid by Bob:**

```
updateUserExpenseBalanceSheet(Bob, [Split(Alice,400), Split(Bob,100)], 500)

Bob.totalPayment += 500                → 500
split Alice/400: payer != ower         → Bob.totalYouGetBack += 400      → 400
                                          Bob.balance[Alice].amountGetBack = 400   (new entry)
                                          Alice.totalYouOwe += 400        → 400
                                          Alice.totalYourExpense += 400   → 700  (300 + 400)
                                          Alice.balance[Bob].amountOwe = 400      (added to existing entry)
split Bob/100: payer == ower           → Bob.totalYourExpense += 100     → 100
```

Final balances:

| User | totalPayment | totalYourExpense | totalYouGetBack | totalYouOwe | Per-counterparty |
|---|---|---|---|---|---|
| Alice | 900 | 700 | 600 | 400 | Bob: getBack 300, owe 400 · Charlie: getBack 300 |
| Bob | 500 | 400 | 400 | 300 | Alice: owe 300, getBack 400 |
| Charlie | 0 | 300 | 0 | 300 | Alice: owe 300 |

Two things worth double-checking here: (1) Alice's entry for Bob correctly carries *both* directions (`getBack 300` from Expense 1, `owe 400` from Expense 2) because we used `computeIfAbsent` rather than overwriting; (2) Bob's own $100 share in Expense 2 never touched anyone's `Balance` map, confirming the "payer is also a participant → no debt" rule works as intended.

You can reproduce this exact trace by running the demo:

```bash
mvn clean install
mvn exec:java -Dexec.mainClass="org.example.Main"
```

---

## Complete Code Implementation

The full working Java implementation already lives in this repo. Key files, for reference:

- [`Split.java`](src/main/java/org/example/Split/Split.java) — the `Split` entity
- [`ExpenseSplitStrategy.java`](src/main/java/org/example/Split/ExpenseSplitStrategy.java) — the Strategy interface
- [`SplitStrategies/EqualExpenseSplit.java`](src/main/java/org/example/Split/SplitStrategies/EqualExpenseSplit.java), [`UnequalExpenseSplit.java`](src/main/java/org/example/Split/SplitStrategies/UnequalExpenseSplit.java), [`PercentageExpenseSplit.java`](src/main/java/org/example/Split/SplitStrategies/PercentageExpenseSplit.java) — the concrete strategies
- [`Expense.java`](src/main/java/org/example/Expense/Expense.java), [`ExpenseSplitType.java`](src/main/java/org/example/Expense/ExpenseSplitType.java)
- [`Balance.java`](src/main/java/org/example/Balance/Balance.java), [`UserExpenseBalanceSheet.java`](src/main/java/org/example/Balance/UserExpenseBalanceSheet.java)
- [`User.java`](src/main/java/org/example/User/User.java), [`UserController.java`](src/main/java/org/example/User/UserController.java)
- [`Group.java`](src/main/java/org/example/Group/Group.java)
- [`Controllers/ExpenseController.java`](src/main/java/org/example/Controllers/ExpenseController.java), [`Controllers/BalanceSheetController.java`](src/main/java/org/example/Controllers/BalanceSheetController.java), [`Controllers/GroupController.java`](src/main/java/org/example/Controllers/GroupController.java)
- [`Splitwise.java`](src/main/java/org/example/Splitwise.java) — the Singleton facade + runnable demo
- [`Main.java`](src/main/java/org/example/Main.java) — entry point

---

## Extensibility

If time allows, interviewers add twists to test whether the design evolves cleanly. You typically won't fully implement these — explaining how the classes adapt is enough. Depth here tends to scale with the candidate's target level.

### 1. "How would you implement Settle Up?"

Right now there's no way to record "Bob paid Alice back $300" — balances only ever grow.

"I'd add a `Payment`/`Transaction` entity (`payer`, `payee`, `amount`, `timestamp`) and a `settleUp(fromUser, toUser, amount)` method, likely on a new `PaymentController`. It would look up `fromUser`'s `Balance` entry for `toUser`, decrement `amountOwe` by the settled amount (and decrement `toUser`'s `amountGetBack` for `fromUser` symmetrically), and record the `Payment` for history/audit. The tricky part is keeping both sides of the pair consistent — same reasoning as `updateUserExpenseBalanceSheet` already does for expenses, just subtracting instead of adding."

```
settleUp(fromUser, toUser, amount)
    fromSheet = fromUser.getUserExpenseBalanceSheet()
    toSheet   = toUser.getUserExpenseBalanceSheet()

    fromBalance = fromSheet.userVsBalance.get(toUser.getUserId())
    toBalance   = toSheet.userVsBalance.get(fromUser.getUserId())

    fromBalance.amountOwe -= amount
    fromSheet.totalYouOwe -= amount
    toBalance.amountGetBack -= amount
    toSheet.totalYouGetBack -= amount

    record Payment(fromUser, toUser, amount, now())
```

### 2. "How would you minimize the number of settle-up transactions in a group?"

With many members, pairwise debts can require far more transactions than necessary (A owes B, B owes C, C owes A — all could cancel out).

"I'd compute each member's **net balance** (total owed to them minus total they owe) across the group, then greedily match the largest creditor with the largest debtor, settling `min(credit, debt)` between them and repeating until every net balance is zero. This is the classic minimum cash flow / debt-simplification approach, and it caps the number of transactions at `n-1` for `n` members instead of the up-to-`n²` pairwise debts we'd have otherwise. I'd implement it with two max-heaps (creditors, debtors) for an `O(n log n)` greedy pass, and expose it as `GroupController.suggestSettlement(groupId) -> List<(payer, payee, amount)>` that the UI presents before the user confirms real payments."

### 3. "How would you handle two expenses being added to the same group at the same time from different devices?"

Right now `updateUserExpenseBalanceSheet` does a plain read-modify-write on `Balance` fields — a race between two concurrent expense submissions touching the same pair of users could lose an update.

"I'd scope locking to the specific `(userA, userB)` balance pair rather than locking the whole balance sheet or the whole system — e.g., a DB transaction with `SELECT ... FOR UPDATE` on that row, or a distributed lock keyed by `min(idA,idB)_max(idA,idB)` if balances live in a distributed store. That keeps unrelated user pairs fully concurrent while serializing only the writes that could actually conflict. I'd also make `createExpense` idempotent via a client-supplied request ID, so a retried request from a flaky connection doesn't double-apply the same expense."

### 4. "How would you support multi-currency expenses?"

Right now `Expense.expenseAmount` and every `Balance` field are bare `double`s, implicitly assuming one shared currency.

"I'd add a `currency` field (ISO 4217 code) to `Expense` and to `Split`, and change `Balance`/`UserExpenseBalanceSheet` to key on `(counterpartyId, currency)` rather than just `counterpartyId` — owing '$10' and owing '₹10' can't be netted directly, so the ledger has to keep them separate. For a single consolidated 'total you owe' figure, I'd convert to a display currency using a currency-conversion service at read time, but never collapse the underlying ledger into a converted number, since exchange-rate drift would make the stored balances wrong retroactively."

Each of these keeps the core class design untouched — `ExpenseSplitStrategy`'s Strategy pattern, the payer/ower special-casing in `BalanceSheetController`, and the per-user `UserExpenseBalanceSheet` all extend cleanly rather than requiring a rewrite.
