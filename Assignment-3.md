## Assignment-3 folder layout
```
../Assignment-3/
|-- CPP
|   |-- Assignment_3.cpp     # <-- the ONLY file you implement
|   |-- Assignment_3.h       # umbrella header (pulls in the harness below)
|   |-- Semantics.h          # the interface you implement (+ makeSemantics)
|   |-- Env.h                # abstract environment: registers + memory cells (provided)
|   |-- StateTable.h/.cpp    # per-node state store: read/write/load/store (provided)
|   |-- MemLayout.h/.cpp     # GEP / alloca memory layout (provided)
|   |-- FindingLog.h/.cpp    # findings + JSON report (provided)
|   |-- Interpreter.h/.cpp   # the driver / fixpoint engine (provided)
|   |-- CMakeLists.txt
|   `-- test-ae.cpp
|-- Python
|   |-- Assignment_3_Helper.py
|   |-- Assignment_3.py
|   |-- CMakeLists.txt
|   `-- test-ae.py
`-- Tests
    |-- stmt.c          stmt.ll
    |-- buf_overflow.c  buf_overflow.ll
    `-- null_deref.c    null_deref.ll
```

## 1. Get the latest code template
#### * Before coding, please type `cd $HOME/Software-Security-Analysis` and `git pull` in your terminal to make sure you always have the latest version of the code template before each assignment.

Make sure your IDE/debug configuration runs the `ass3` target before coding. See [Configure IDE](Configure-IDE) for setup details.

[[https://github.com/SVF-tools/Software-Security-Analysis/blob/slides/images/Update.png|width=600px]]

## 2. Assignment 3 task

In this assignment you implement an **abstract executor** that analyses a program
over the interval + address-set abstract domain and finds two classes of
memory-safety bugs: **buffer overflows** and **null-pointer dereferences**. All
the code you write lives in **`Assignment_3.cpp`** / **`Assignment_3.py`**; the
driver, weak-topological-order (WTO) construction, abstract environment,
reporting, and output formatting are already provided by the harness (in C++:
`Interpreter.*`, `Env.h`, `StateTable.*`, `MemLayout.*`, `FindingLog.*`; in
Python: `Assignment_3_Helper.py`).

The work falls into **three groups**. The first is the general analysis
**engine** — the abstract state, the reasoning, and the library-call models that
everything else relies on. The other two are the **bug checkers** that sit on top
of it. Build them in that order: until the engine tracks values with some
precision, the checkers have nothing reliable to reason about.

The subsections below describe **what each part is responsible for** — not how to
implement it. The contract of each method, and the APIs you may call, are
documented in the header comments above the method in `Assignment_3.cpp` /
`Assignment_3.py` and in the [abstract-execution API reference](AE-APIs).

### 2.1 General analysis engine

This is the core of the abstract executor: it walks the program over the
interval + address-set domain and keeps, for every variable, an abstract value
(an interval for a number, a set of memory addresses for a pointer). It has four
responsibilities, each a small set of methods to complete:

- **Statement transfer functions** — the rules for how a *single* statement
  updates the abstract state: assignment and casts, arithmetic, writing and
  reading through a pointer, pointer arithmetic, and merging values that arrive
  from different predecessors. Everything downstream reads the state these
  produce, so imprecision here propagates everywhere.
- **Branch refinement** — a condition tells you something about each of its
  outgoing edges; this uses that to narrow the state flowing into each successor
  and to drop edges whose condition can never hold. It sets the precision ceiling
  of both checkers: too little refinement raises false alarms on safe code, too
  aggressive pruning hides real bugs.
- **Cycle and recursion fixpoint** — a loop body, or a recursive function
  re-entered through its own call/return edge, forms a cycle; this drives such a
  cycle to a fixpoint that *terminates* while still yielding useful bounds. The
  driver builds the cycles for you, and loops and recursion are handled by the
  same routine — you do not write separate recursion code.
- **External-API value summaries** — library calls (the `memcpy` / `strcpy` /
  `memset` / `strlen` family) have no body the analysis can see, so each needs a
  *summary* of its effect: propagate the values it writes, and expose the
  pointers and length it touches so the checkers below can judge it. Calls you
  do not model are handled conservatively.

### 2.2 Buffer-overflow checker

The first bug checker. Its job is to decide, from the abstract state, whether a
memory access can reach **outside the bounds of the object it belongs to** —
past the end of an array, or before its start — and to report it at the real
access site. This builds directly on the engine: it needs the object a pointer
refers to, how far into that object the access lands, and how many bytes it
touches — all of which §2.1 is responsible for producing.

### 2.3 Null-pointer-dereference checker

The second bug checker. Its job is to decide whether a pointer that is about to
be read or written **may be null** (or otherwise invalid), and to report it at
the real dereference site. For this to work, "null" has to be tracked as a real
abstract value that survives as it flows through the program — which is exactly
what the engine in §2.1 is responsible for. Like the overflow checker, it must
fire on genuinely unsafe dereferences without flagging pointers that have been
established as safe.

The header comments above each method describe its contract, and the
[abstract-execution API reference](AE-APIs) lists the available helpers.

- **C++:** implement the `Semantics` interface declared in `Semantics.h` — its
  methods plus the `makeSemantics` factory — in
  [`Assignment_3.cpp`](https://github.com/SVF-tools/Software-Security-Analysis/blob/main/Assignment-3/CPP/Assignment_3.cpp).
  Reach program state only through the machine services the driver gives you
  (`m.env(node)`, `m.states()`, `m.layout()`, `m.log()`, `m.step(node)`); the
  harness headers (`Env.h`, `StateTable.h`, `MemLayout.h`, `FindingLog.h`,
  `Interpreter.h`) document their exact API.
- **Python:** implement the methods of class `AbstractExecution` in
  [`Assignment_3.py`](https://github.com/SVF-tools/Software-Security-Analysis/blob/main/Assignment-3/Python/Assignment_3.py);
  the driver and helpers live in `Assignment_3_Helper.py`.

## 3. How your work is assessed

The autograder scores **end-to-end behaviour** of your analyzer on a suite of
test programs, not isolated points per method — so the analysis engine and the
checkers have to work *together*.

The suite ranges from small, single-purpose programs up to larger, real-world C
code. Broadly, it exercises:

- whether your abstract state stays **precise** enough to prove the intended
  property on programs that are safe, and
- whether your checkers actually **catch** the intended bug on programs that are
  unsafe, **without** flooding safe code with false alarms.

A good submission is judged on the balance of true positives, false positives,
running time, and how much of each program it manages to analyse. A few sample
programs (`stmt`, `buf_overflow`, `null_deref` under `Tests/`) are provided so
you can do a quick local sanity check while you develop; the programs used for
marking are not shipped with the template and are deliberately more varied.

### Run Tests
- For C++ implementation, please refer to [`this section`](Assignment-3-CPP#running-tests)
- For Python implementation, please refer to [`this section`](Assignment-3-Python#running-tests)

### Upload Your Solution
- For C++ implementation, please refer to [`this section`](Assignment-3-CPP#submitting-your-work)
- For Python implementation, please refer to [`this section`](Assignment-3-Python#submitting-your-work)

## 4. Configuration and Debugging

- For C++ implementation, please refer to [`this section`](Assignment-3-CPP#3-configuration--debugging)
- For Python implementation, please refer to [`this section`](Assignment-3-Python#3-configuration-and-debugging)
