#  Expense Tracker — DecodeLabs Project 2

**Industrial Training | Batch 2026 | Powered by DecodeLabs**


## About Me

| Field | Details |
|---|---|
| **Name** | Rabeesh R |
| **Training Provider** | DecodeLabs |


## Project Overview

This is **Project 2** of my DecodeLabs industrial training — an **Expense Tracker** built using core Python.

The goal was not just to add numbers, but to understand **Data Accumulation** — how real backend systems store, update, and process numerical data in real-time using the **IPO model** (Input → Process → Output).


##  Concepts Practiced

| Concept | What I Used |
|---|---|
| **Accumulator Pattern** | `total += expense` — state persists across loop iterations |
| **Type Conversion (Gatekeeper)** | `float(input())` — converts raw string input to a number |
| **Defensive Coding** | `try / except ValueError` — handles invalid inputs gracefully |
| **Sentinel Value (Kill Switch)** | `'quit'` — breaks the loop cleanly and triggers final output |
| **State Management** | `total = 0` initialized **outside** the loop to preserve memory |
| **Negative Input Validation** | Extra guard to reject negative expense values |


##  How to Run

Make sure Python 3 is installed, then run:

```bash
python expense_tracker.py
```


##  Sample Output

```
=============================================
         EXPENSE TRACKER  
       DecodeLabs  |  Batch 2026
=============================================
  Add your expenses one by one.
  Type  'quit'  when you are done.
---------------------------------------------

  Enter expense amount : 100
    ₹100.00 added  |  Running Total : ₹100.00

  Enter expense amount : 50
    ₹50.00 added  |  Running Total : ₹150.00

  Enter expense amount : twenty
    Invalid input. Please enter a number (e.g. 100, 50.5).

  Enter expense amount : 20
    ₹20.00 added  |  Running Total : ₹170.00

  Enter expense amount : quit

=============================================
    TOTAL SPENT  :  ₹170.00
=============================================
  Session ended. See you next time! 👋
=============================================
```


##  Quality Checklist (DecodeLabs Audit Standard)

- [x] **Stability** — handles 5+ transactions without breaking
- [x] **State** — `total` initialized outside the loop (no amnesia bug)
- [x] **Defense** — catches `ValueError` on invalid input
- [x] **Control** — kill switch (`quit`) prints final total and exits cleanly


##  File Structure

```
project-2-expense-tracker/
│
├── expense_tracker.py   # Main Python script
└── README.md            # Project documentation
```
