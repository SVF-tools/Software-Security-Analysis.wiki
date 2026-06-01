## Assignment-3 folder layout
```
../Assignment-3/
|-- CPP
|   |-- Assignment_3_Helper.cpp
|   |-- Assignment_3_Helper.h
|   |-- Assignment_3.cpp
|   |-- Assignment_3.h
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
driver, weak-topological-order (WTO) construction, reporting, and output
formatting are already provided in `Assignment_3_Helper.*`.

The work is grouped into six capability areas. The first four build the analysis
**engine** — the abstract state, the branch reasoning, the loop/recursion
fixpoint, and the external-API models. The last two are the **bug checkers** that
sit on top of that engine. They are easiest to build and debug in this order,
because each area makes the next one observable: until the engine tracks values
with some precision, the checkers have nothing reliable to reason about.

The sections below describe **what each area is responsible for** — not how to
implement it. The contract of each method, and the APIs you may call, are
documented in the header comments above the method in `Assignment_3.cpp` /
`Assignment_3.py` and in the [abstract-execution API reference](AE-APIs).

### 2.1 SVF statement transfer functions

*Methods: `updateStateOnCopy`, `updateStateOnBinary`, `updateStateOnStore`,
`updateStateOnLoad`, `updateStateOnGep`, `updateStateOnPhi`.*

This is the foundation: the rules that say how a **single** program statement
changes the abstract state. The abstract state maps every variable to an
abstract value — an interval for a number, or a set of memory addresses for a
pointer. Each statement kind (assignment and casts, arithmetic, writing through a
pointer, reading through a pointer, pointer arithmetic, and merging values from
different predecessors) needs a transfer function that updates that state
soundly. Everything else in the assignment reads the state these functions
produce, so imprecision here propagates everywhere.

### 2.2 Branch refinement

*Methods: `isCmpBranchFeasible`, `isSwitchBranchFeasible`.*

A conditional carries information about each of its outgoing edges: on the taken
edge of a comparison you know more about the compared value than you did before.
This area is responsible for **using that information** — narrowing the state
that flows into each successor, and recognising when an edge's condition can
never hold so that branch is not explored. This is what keeps the analysis
*precise*: too little refinement makes the checkers cry wolf on safe code; too
aggressive pruning makes them miss real bugs. It is also what lets recursion
terminate (see §2.3).

### 2.3 Cycle and recursion fixpoint

*Method: `handleICFGCycle`.*

A loop body, or a recursive function reached again through its own call/return
edge, forms a **cycle** in the control-flow graph. Re-analysing a cycle naively
may never settle — a counter that keeps growing, a recursion that keeps
re-entering. This area is responsible for driving such a cycle to a **fixpoint**
that terminates while still yielding useful bounds. The driver already builds the
cycles (including across recursive calls) and hands them to you; loops and
recursion look the same at this level, so **one routine handles both** — you do
not write separate recursion code.

### 2.4 External-API value summaries

*Methods: `getStrlen`, `updateStateOnExtCall`.*

Real programs call library functions — the memory and string family
(`memcpy`, `memset`, `strcpy`, `strlen`, and friends) — whose bodies the analysis
never sees. For each such call this area provides a **summary**: a model of the
call's effect on the abstract state. A summary has two jobs — propagate values
(so a later read of the destination sees what was written) and expose the access
length and pointers, so the bug checkers in §2.5–§2.6 can judge whether the call
is safe. Calls you do not model are deferred to a provided fallback.

### 2.5 Buffer-overflow checker

*Methods: `canSafelyAccessMemory`, `bufOverflowDetection`.*

The first bug checker. Its job is to decide, from the abstract state, whether a
memory access can reach **outside the bounds of the object it belongs to** —
past the end of an array, or before its start — and to report it at the real
access site. This builds directly on the engine: it needs the object a pointer
refers to, how far into that object the access lands, and how many bytes it
touches — all of which the transfer functions, branch refinement, and API
summaries above are responsible for producing.

### 2.6 Null-pointer-dereference checker

*Methods: `canSafelyDerefPtr`, `nullptrDerefDetection`.*

The second bug checker. Its job is to decide whether a pointer that is about to
be read or written **may be null** (or otherwise invalid), and to report it at
the real dereference site. For this to work, "null" has to be tracked as a real
abstract value that survives as it flows through the program — which is exactly
what the engine in §2.1–§2.2 is responsible for. Like the overflow checker, it
must fire on genuinely unsafe dereferences without flagging pointers that have
been established as safe.

The header comments above each method in `Assignment_3.cpp` / `Assignment_3.py`
describe its contract. Read the surrounding `Assignment_3_Helper.*` code to see
the APIs available to you, and consult the
[abstract-execution API reference](AE-APIs) for the abstract-state, GEP, load and
store helpers.

Implement the methods of class `AbstractExecution` in
[`Assignment_3.cpp`](https://github.com/SVF-tools/Software-Security-Analysis/blob/main/Assignment-3/CPP/Assignment_3.cpp)
or
[`Assignment_3.py`](https://github.com/SVF-tools/Software-Security-Analysis/blob/main/Assignment-3/Python/Assignment_3.py).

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
