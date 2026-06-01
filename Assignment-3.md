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
engine — the abstract state, the loop/recursion fixpoint, the branch reasoning,
and the external-API models. The last two are the bug checkers that build on top
of that engine. They are easiest to build and debug in this order, because each
area makes the next one testable.

| # | Capability area | What you build |
|-|-|-|
| 1 | SVF statement transfer functions | The abstract-state layer: how individual statements update the per-variable interval / address-set state. |
| 2 | Branch refinement | Narrow the state along branch edges and prune branches that cannot be taken. |
| 3 | Cycle + recursion fixpoint | Make loops **and** recursion terminate with useful bounds. |
| 4 | External-API value summaries | Model the effect of library calls whose bodies the analysis cannot see. |
| 5 | Buffer-overflow checker | Decide whether a memory access can go out of bounds, and report it. |
| 6 | Null-pointer-dereference checker | Decide whether a dereferenced pointer may be null, and report it. |

Each area maps to a small number of methods of class `AbstractExecution` that you
must complete:

| # | Methods to implement |
|-|-|
| 1 | `updateStateOnCopy`, `updateStateOnBinary`, `updateStateOnStore`, `updateStateOnLoad`, `updateStateOnGep`, `updateStateOnPhi` |
| 2 | `isCmpBranchFeasible`, `isSwitchBranchFeasible` |
| 3 | `handleICFGCycle` |
| 4 | `getStrlen`, `updateStateOnExtCall` |
| 5 | `canSafelyAccessMemory`, `bufOverflowDetection` |
| 6 | `canSafelyDerefPtr`, `nullptrDerefDetection` |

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
