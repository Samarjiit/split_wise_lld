# Splitwise LLD

A Low-Level Design (LLD) implementation of Splitwise in Java, demonstrating object-oriented design principles and design patterns commonly asked about in system design interviews.

## Project Structure

```
src/main/java/org/example/
├── Main.java
├── Splitwise.java
├── User/
│   ├── User.java
│   └── UserController.java
├── Group/
│   └── Group.java
├── Expense/
│   ├── Expense.java
│   └── ExpenseSplitType.java
├── Split/
│   ├── Split.java
│   ├── ExpenseSplitStrategy.java
│   └── SplitStrategies/
│       ├── EqualExpenseSplit.java
│       ├── UnequalExpenseSplit.java
│       └── PercentageExpenseSplit.java
├── Balance/
│   ├── Balance.java
│   └── UserExpenseBalanceSheet.java
└── Controllers/
    ├── BalanceSheetController.java
    ├── ExpenseController.java
    └── GroupController.java
```

## Design Highlights

- **Strategy Pattern** — `ExpenseSplitStrategy` is implemented by `EqualExpenseSplit`, `UnequalExpenseSplit`, and `PercentageExpenseSplit`, so new split types can be added without modifying existing expense logic (Open-Closed Principle).
- **Controller Layer** — `ExpenseController`, `GroupController`, `BalanceSheetController`, and `UserController` separate orchestration from domain models (Single Responsibility Principle).
- **Balance Sheet** — `UserExpenseBalanceSheet` maintains a per-user map (`userVsBalance`) along with aggregate totals (`totalYourExpense`, `totalYouOwe`, `totalYouGetBack`, `totalPayment`) so balances can be looked up in O(1) per counterparty.

## Building & Running

```bash
mvn clean install
mvn exec:java -Dexec.mainClass="org.example.Main"
```

---

## Splitwise LLD - Interview-Level Questions

*~@codewithmrunmai*

### 1️⃣ Basic LLD Questions

#### ✅ Q1. What are the core functionalities of Splitwise?
- Add/remove users and create groups.
- Add an expense (paid by one or more users, split among a set of users).
- Support multiple split types: equal, exact/unequal, percentage, shares.
- Maintain running balances between every pair of users ("who owes whom how much").
- Settle up (record a payment between two users that reduces/zeroes their balance).
- Show a user's overall balance sheet (total owed, total to receive, per-friend breakdown).
- Notify users when an expense is added or a balance changes.

#### ✅ Q2. What are the main entities (classes) required for designing Splitwise?
- **User** – id, name, email, phone.
- **Group** – id, name, list of members, list of expenses.
- **Expense** – id, description, amount, paid-by user(s), split type, list of `Split`.
- **Split** (abstract/base) – user + amount owed for that expense; subclassed or parameterized per split type (`EqualSplit`, `ExactSplit`/`UnequalSplit`, `PercentSplit`).
- **ExpenseSplitStrategy** – interface implemented by each split algorithm (validates/computes split amounts).
- **Balance / BalanceSheet** – per-user ledger (map of counterparty → amount owed/owing) and aggregate totals.
- **ExpenseManager / Splitwise (facade)** – coordinates expense creation, split calculation, and balance updates.
- **Controllers** (`UserController`, `GroupController`, `ExpenseController`, `BalanceSheetController`) – expose operations to the outside world (API/UI layer).
- **Transaction/Payment** – records a settle-up between two users.

#### ✅ Q3. How would you handle different types of expense splitting?
Handled via the **Strategy Pattern** (`ExpenseSplitStrategy` in this repo):
- **Equal split** (`EqualExpenseSplit`) – divide total amount evenly among participants; distribute any rounding remainder (e.g., cents) to the first N users so the sum matches exactly.
- **Percentage-based split** (`PercentageExpenseSplit`) – each `Split` carries a percentage; validate that percentages sum to 100, then compute `amount = total * percentage / 100`.
- **Exact/Unequal amount split** (`UnequalExpenseSplit`) – each `Split` carries an explicit amount; validate that the sum of all split amounts equals the total expense amount.

Each strategy implements `validateSplitRequest(List<Split>, double totalAmount)` so validation and computation logic stay isolated per split type, and new types (e.g., share-based) can be added without touching `Expense` or `ExpenseManager`.

#### ✅ Q4. How will you store user balances efficiently?
- Store balances as a **sparse adjacency map**: `Map<UserId, Map<UserId, Balance>>` (or, per-user, `UserExpenseBalanceSheet.userVsBalance: Map<String, Balance>`) — only store an entry when a non-zero balance exists between two users, not an O(n²) matrix.
- Use a **signed convention** (e.g., positive = "they owe me", negative = "I owe them") on a single `Balance` object per pair instead of two separate rows, to avoid double-bookkeeping and drift.
- Maintain **precomputed aggregates** (`totalYouOwe`, `totalYouGetBack`, `totalYourExpense`) on the balance sheet so a user's summary is an O(1) read instead of scanning every pairwise balance.
- For scale: back the per-user balance map with a fast key-value store (Redis) for read-heavy "get my balances" queries, with the source of truth in a relational DB (updated transactionally when an expense is added).
- Index balances by `(userId)` and `(userId, groupId)` to support both "overall" and "per-group" balance queries efficiently.

#### ✅ Q5. What would your class diagram (UML) look like for Splitwise?
```
User ───< Group >─── User
              │
              ▼
          Expense ──has── List<Split>
              │                │
              ▼                ▼
     ExpenseSplitType   ExpenseSplitStrategy (interface)
                              ▲   ▲   ▲
                 EqualExpenseSplit │ PercentageExpenseSplit
                                   UnequalExpenseSplit

Splitwise (facade)
  ├── UserController
  ├── GroupController
  ├── ExpenseController ──uses── ExpenseSplitStrategy
  └── BalanceSheetController ──reads/writes── UserExpenseBalanceSheet
                                                    └── Map<UserId, Balance>
```
- `Expense` "has-a" `List<Split>`, and the split amounts are computed by whichever `ExpenseSplitStrategy` matches the expense's `ExpenseSplitType`.
- `BalanceSheetController` updates every affected user's `UserExpenseBalanceSheet` whenever an expense is added, edited, or settled.

### 2️⃣ Object-Oriented Design (OOD) Questions

#### ✅ Q6. How will you apply SOLID principles in designing Splitwise?
- **SRP** – `ExpenseManager`/`ExpenseController` only orchestrates expense creation; `BalanceSheetController` only manages balances; `Expense` is a pure data/behavior holder for one expense. Each class has one reason to change.
- **OCP** – Split types are added by implementing a new `ExpenseSplitStrategy` (e.g., `ShareExpenseSplit`), without modifying `Expense`, `ExpenseController`, or existing strategies.
- **LSP** – Any `ExpenseSplitStrategy` implementation can replace another wherever the interface type is used, since all honor the same `validateSplitRequest` contract.
- **ISP** – Controllers expose narrow, role-specific interfaces (user ops, group ops, expense ops, balance ops) rather than one giant "SplitwiseService" interface.
- **DIP** – `ExpenseController` depends on the `ExpenseSplitStrategy` abstraction (injected/looked-up by `ExpenseSplitType`), not on concrete split classes.

#### ✅ Q7. How would you implement different types of Splits using the Strategy Design Pattern?
- Define `ExpenseSplitStrategy` as the interface (already in the repo) with `validateSplitRequest(List<Split> splits, double totalAmount)`.
- Each concrete strategy (`EqualExpenseSplit`, `UnequalExpenseSplit`, `PercentageExpenseSplit`) implements the validation/normalization rule for its split type.
- `Expense` stores an `ExpenseSplitType` enum; a factory/map (`Map<ExpenseSplitType, ExpenseSplitStrategy>`) resolves the correct strategy at runtime.
- `ExpenseController`, when creating an expense, does: `strategy = factory.get(expense.getSplitType()); strategy.validateSplitRequest(splits, amount);` — it never needs an `if/else` chain over split types, satisfying OCP.

#### ✅ Q8. How would you design an ExpenseManager class?
Responsibilities:
- **Create** – `addExpense(groupId, paidBy, amount, splitType, splits)`: validates via the appropriate `ExpenseSplitStrategy`, persists the `Expense`, and updates the `UserExpenseBalanceSheet` for every participant.
- **Read** – `getExpense(expenseId)`, `getExpensesForGroup(groupId)`, `getExpensesForUser(userId)`.
- **Update** – `editExpense(expenseId, ...)`: reverse the old balance deltas, re-validate the new split, then apply new balance deltas (treat edits as "undo + redo" to keep balances consistent).
- **Delete** – `deleteExpense(expenseId)`: reverse its balance deltas and remove/soft-delete the record.
- **Fetch balances** – delegates to `BalanceSheetController.getBalances(userId)` / `getBalanceBetween(userA, userB)`, returning the per-friend and aggregate view (`totalYouOwe`, `totalYouGetBack`).
- Internally uses the Strategy pattern for split computation and keeps balance-sheet mutation in one place so every code path (add/edit/delete/settle) updates balances consistently.

#### ✅ Q10. How will you handle concurrent updates when multiple users add expenses at the same time?
- **Row/entity-level locking** — use optimistic locking (a `version` column on `Expense`/`Balance` rows) so concurrent writers detect conflicts via version mismatch and retry, rather than blocking.
- **Atomic balance updates** — update the pairwise `Balance` via a single atomic operation (DB transaction with `SELECT ... FOR UPDATE`, or an atomic increment in Redis) instead of read-modify-write in application code, to avoid lost updates.
- **Idempotency keys** — client-generated request IDs on "add expense" calls so retries from flaky networks don't double-apply an expense.
- **Serialize per balance-pair** — since only the (userA, userB) balance row is contended, lock scope can be narrow (per-pair), allowing high concurrency across unrelated user pairs.
- **Queue-based updates** — for very high write volume, push expense-added events to a queue and have a single consumer per user-pair (or partitioned by hash of the pair) apply balance deltas sequentially, avoiding distributed locks entirely.

### 4️⃣ Performance & Scalability Questions

#### ✅ Q15. How would you design Splitwise to handle millions of users?
- **Caching** – cache each user's balance summary and per-group balances in Redis with a short TTL / write-through invalidation on expense changes, since balance reads vastly outnumber writes.
- **Async updates** – publish an "ExpenseAdded" event to a message queue (Kafka/SQS); consumers update balances, send notifications, and update caches asynchronously instead of doing all of this synchronously in the request path.
- **Horizontal scaling** – stateless API/controller layer behind a load balancer; scale out `ExpenseController`/`BalanceSheetController` instances independently.
- **Database sharding** – shard users/groups/expenses by `userId` or `groupId` hash so no single node holds all data.
- **Read replicas** – route balance-read traffic to replicas, keep writes on the primary.
- **Pagination & lazy loading** – expense history and group listings paginated rather than fetched in full.

#### ✅ Q16. How will you ensure high availability and consistency of user balances?
- **Strong consistency for balance mutations** – the actual add/settle transaction that changes a `Balance` row should be strongly consistent (single-writer per pair, ACID transaction) since money-like correctness matters more than latency here.
- **Eventual consistency for read views** – cached balance summaries, notifications, and dashboards can be eventually consistent; a brief staleness in a "total owed" widget is acceptable.
- **Distributed database considerations** – if sharded, keep both sides of a balance (`userA→userB` and `userB→userA`, or a single symmetric row) on the same shard/partition to avoid distributed transactions; use a consistent hash of the sorted `(userA, userB)` pair as the shard key.
- **Replication** – synchronous replication (or quorum writes) for the primary ledger to survive node failure without losing a committed balance change; async replication acceptable for read replicas.
- **Reconciliation jobs** – periodic background job that recomputes balances from the immutable expense/payment log and compares against the live balance table, to catch and self-heal drift.

#### ✅ Q17. How would you scale the system if there is a sudden traffic spike (e.g., during festivals when people settle expenses)?
- **Load balancing** – auto-scaling API tier behind a load balancer (round-robin/least-connections) to absorb burst read/write traffic.
- **Database sharding** – partition data by `userId`/`groupId` so a spike doesn't overload one DB instance; combine with read replicas for the read-heavy balance queries.
- **Queue-based buffering** – accept "settle up" and "add expense" requests into a durable queue and process asynchronously if the spike exceeds DB write capacity, returning an optimistic "processing" response to the client.
- **Caching hot data** – aggressively cache frequently viewed group balances and friend summaries during the spike window.
- **Rate limiting / backpressure** – protect the DB with per-user/per-IP rate limits and graceful degradation (e.g., defer notification sending) rather than failing the core settle-up transaction.

#### ✅ Q18. How would you optimize the "Settle Up" feature to minimize transactions between users?
- Model each group's debts as a **graph** where an edge `A → B` with weight `w` means "A owes B, w".
- Run a **debt-simplification / minimum cash flow algorithm**:
  1. Compute each user's **net balance** (total owed minus total owing) across the group.
  2. Split users into creditors (net positive) and debtors (net negative).
  3. Greedily match the max creditor with the max debtor, settle the smaller of the two amounts, and repeat until all net balances are zero.
- This reduces what could be O(n²) pairwise debts down to at most **n−1 transactions** for n users, minimizing the number of actual payments needed to settle a group.
- Implementation-wise: a max-heap (or two heaps) keyed by net balance magnitude gives an O(n log n) greedy settlement.

#### ✅ Q19. How would you handle a scenario where two users settle their balances simultaneously from different devices?
- **Avoiding race conditions** – wrap the settle-up operation in a DB transaction using `SELECT ... FOR UPDATE` on the specific `(userA, userB)` balance row, so the second concurrent request blocks until the first commits, then reads the updated balance.
- **Optimistic concurrency** – alternatively, use a `version`/`updated_at` check-and-set on the balance row; the second writer's compare-and-swap fails, and the client retries with the fresh balance.
- **Distributed locks** – if balance state lives in a distributed cache/service rather than a single DB, acquire a distributed lock (e.g., Redis `SETNX`/Redlock) keyed by the sorted pair `min(userA,userB)_max(userA,userB)` before mutating, release after commit.
- **Idempotent settle requests** – attach a client-generated idempotency key to each settle-up call so a retried request (e.g., due to a timeout) doesn't double-settle.
- **User feedback** – if a settle-up fails due to a conflicting concurrent settlement, surface a clear "balance changed, please review" message rather than silently applying a stale amount.

#### ✅ Q20. If you had to implement a feature that suggests the best way to settle debts in a group, how would you do it?
- **Graph-based optimization (Minimum Cash Flow Algorithm)**:
  1. Build a graph of net balances per user in the group (sum of all pairwise debts).
  2. Recursively find the user with the maximum credit and the user with the maximum debit.
  3. Settle `min(maxCredit, maxDebit)` between them, record it as a suggested transaction, and reduce both balances accordingly (one of them becomes zero).
  4. Remove the zeroed user from consideration and recurse until all balances are zero.
- This is a greedy algorithm that provably minimizes the number of transactions to at most `n-1` (a known NP-hard problem in the general "minimum number of transactions with fixed pairs" formulation, but the greedy net-balance approach is the standard practical solution used by Splitwise-like systems).
- Present the result as a list of suggested `(payer, payee, amount)` transactions that the user can accept, which then get recorded as actual settle-up payments.

### Bonus: System Design Discussion

#### ✅ Q21. How would you implement notifications when a new expense is added?
- Publish an `ExpenseAddedEvent` (expense id, group id, payer, participants) to a **message queue/event bus** immediately after the expense transaction commits.
- A separate **notification service** consumes the event and fans out push/email/SMS notifications per participant, decoupling notification latency/failures from the core expense-write path.
- Support user notification preferences (push vs. email vs. in-app only) and batching (e.g., digest for muted groups) at the consumer level.
- Use retries with dead-letter queues for failed notification deliveries so a transient push-provider outage doesn't lose notifications.

#### ✅ Q22. How will you handle user authentication and authorization?
- **Authentication** – standard email/password (hashed with bcrypt/argon2) or OAuth/social login (Google/Apple), issuing a signed JWT or session token for subsequent requests.
- **Authorization** – role/relationship-based checks: a user can only view/edit an expense if they are a participant or a member of the group it belongs to; group admins may get extra rights (e.g., removing members).
- Enforce authorization at the controller layer (e.g., `ExpenseController`, `GroupController`) before any read/write, not just at the UI.
- Use refresh tokens for session longevity and revoke on logout/password change; rate-limit auth endpoints to mitigate brute force.

#### ✅ Q23. How will you allow users to pay via UPI/PayPal directly from the app?
- Integrate a **Payment Gateway abstraction** (`PaymentGateway` interface) with concrete implementations per provider (`UpiPaymentGateway`, `PayPalPaymentGateway`) — another Strategy-pattern application, so adding a new payment provider doesn't touch settle-up logic.
- Flow: user initiates settle-up → app calls the gateway to create a payment intent/order → user completes payment on the provider's UI/SDK → provider sends a **webhook** confirming success/failure → app marks the settle-up as complete and updates balances only after webhook confirmation (never trust the client-side "success" alone).
- Store payment provider transaction IDs against the internal `Payment`/settle-up record for reconciliation and disputes.
- Handle failure/timeout gracefully: keep the balance unchanged until a confirmed webhook or a verified status poll, and make the update idempotent by transaction ID.

#### ✅ Q24. How would you extend this system to handle multi-currency transactions?
- Store an explicit **currency code** on every `Expense` and `Split` (e.g., ISO 4217: USD, INR, EUR) instead of assuming a single currency.
- Keep **balances per currency pair** — a user's balance sheet becomes `Map<(counterparty, currency), Balance>` rather than a single number, since owing "$10" and "₹10" cannot be netted directly.
- For a consolidated view, convert to a common display currency using a **currency conversion service** with periodically refreshed exchange rates, but keep the ledger itself denominated in the original currencies (never silently convert the source of truth) to avoid rounding drift and rate-fluctuation disputes.
- Settle-up across currencies then requires either: (a) settling each currency independently, or (b) an explicit FX conversion step agreed by both users at settlement time, recorded with the rate used.
