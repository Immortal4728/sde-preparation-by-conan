# Pattern 4: Games & Graph Ledgers (Splitwise, Tic-Tac-Toe, Snake & Ladder, Chess)

> Master turn-based game engines, $O(1)$ win checks, and **Splitwise's expense-graph simplification**.

---

## Core Technical Intuition

### Deep-Dive 1: Design Splitwise (Expense Sharing)
- **Core Entities:** `User`, `Group`, `Expense(paidBy, totalAmount, List<Split>, SplitType)`, `Split` (`EqualSplit`, `ExactSplit`, `PercentSplit`), `BalanceSheet` (`Map<User, Map<User, Double>>`).
- **Key Patterns:**
  - **Strategy + Factory:** `SplitValidator` (`Equal`, `Exact` sum == total, `Percent` sum == 100%).
- **Simplify Debt Algorithm (Classic Interview Follow-Up!):**
  1. Compute **Net Balance** per user (`totalPaid - totalOwed`). Drop `0` balances.
  2. Put positive creditors in a **Max-Heap** and negative debtors in a **Min-Heap** (or recursive backtracking to find exact minimum transaction count).
  3. Match largest debtor with largest creditor: `settle = min(credit, -debit)`!

### Deep-Dive 2: Design Tic-Tac-Toe ($O(1)$ Win Detection!)
- **Core Entities:** `Game`, `Board(size)`, `Player`, `Piece` (`X`, `O` or extensible enum).
- **The Algorithmic Catch:** Don't scan the entire $N \times N$ board after every move! Maintain `int[] rows`, `int[] cols`, `int diag`, `int antiDiag`. Player 1 adds `+1`, Player 2 adds `-1`. The instant `Math.abs(count) == N` $\rightarrow$ **Winner in $O(1)$ time!**

### Deep-Dive 3: Design Snake & Ladder / Chess / Ride-Sharing & Food Delivery
- **Snake & Ladder:** `Board(cells)`, `Jump` (unifies Snake & Ladder: `start -> end`! Snake has `start > end`, Ladder has `start < end`), `Dice(count)`, `Queue<Player>` for turns!
- **Chess:** `Board(8x8)`, `Spot`, `Piece` (`King`, `Queen`, `Rook`, `Bishop`, `Knight`, `Pawn` each overriding `canMove(board, start, end)`), `Move` history for undo/replay.
- **Uber/Ola & Swiggy/Zomato:** Core entities (`Driver`/`Rider`/`Trip` or `Restaurant`/`MenuItem`/`Order`/`DeliveryPartner`) + **Strategy** (`DriverMatchingStrategy` by nearest geo-distance, `PricingStrategy` with surge) + **State** (`OrderState`: `PLACED -> PREPARING -> PICKED_UP -> DELIVERED`) + **Observer** (live tracking updates!).
- **Online Coding Judge / Stack Overflow:** Entities + **Factory/Strategy** (Language execution sandbox / Search & Voting service).

---

## 🎯 Question Progression

1. **Must Master:** Design **Splitwise** (classes + Exact/Equal/Percent validation + Debt Simplification algorithm).
2. **Must Master:** Code **Tic-Tac-Toe** with $O(1)$ win detection and **Snake & Ladder** unifying Snakes and Ladders via a single `Jump` class.
3. **Core:** Sketch the classes and patterns (**Strategy + State + Observer**) for **Uber/Ola** or **Swiggy/Zomato** in 10 minutes.

---

## 🏆 Mastery Criteria

- [ ] Explain Splitwise Debt Simplification and Strategy-based split validation.
- [ ] Write $O(1)$ Tic-Tac-Toe win check and clean turn-based game loops.

---

## ➡️ Next Step

Move into **Part B (High-Level Design)** starting with **[Section 06: Scale Estimation & Networking](../06-Scale-Estimation-and-Networking/README.md)**!

