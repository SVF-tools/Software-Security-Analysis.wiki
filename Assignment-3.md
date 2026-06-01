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
    |-- ae
    |   |-- test1.c
    |   |-- test1.ll
    |   |-- test2.c
    |   |-- test2.ll
    |   |-- test3.c
    |   |-- test3.ll
    |   |-- test4.c
    |   `-- test4.ll
    `-- buf
        |-- test1.c
        |-- test1.ll
        |-- test2.c
        |-- test2.ll
        |-- test3.c
        |-- test3.ll
        |-- test4.c
        |-- test4.ll
        |-- test5.c
        `-- test5.ll
```
## 1. Get the latest code template
#### * Before coding, please type `cd $HOME/Software-Security-Analysis` and `git pull` in your terminal to make sure you always have the latest version of the code template before each assignment.

Make sure your IDE/debug configuration runs the `ass3` target before coding. See [Configure IDE](Configure-IDE) for setup details.

[[https://github.com/SVF-tools/Software-Security-Analysis/blob/slides/images/Update.png|width=600px]]

## 2. Assignment 3 task

In this assignment you implement an **abstract executor** that analyses a program
over the interval + address-set abstract domain and finds two classes of
memory-safety bugs: **buffer overflows** and **null-pointer dereferences**.  All
the code you write lives in **`Assignment_3.cpp`** / **`Assignment_3.py`**; the
driver, weak-topological-order (WTO) construction, checkpoint-stub handling,
reporting, and JSON output are already provided in `Assignment_3_Helper.*`.

The work is grouped into six capability areas.  The first four are the
*analysis-engine* upgrades — they build the abstract state, the loop/recursion
fixpoint, the branch reasoning, and the external-API models that everything else
depends on.  The last two are the *bug checkers* that consume that engine.  Build
and debug them in this order — each step makes the next testable — and use the
**Dry run** cases to check your work on that area in isolation:

|#|Capability area|What you build|Dry run|
|-|-|-|-|
|1|SVF statement transfer functions|The abstract-state layer (copy/cast, binary, store, load, gep, phi).| |
|2|Branch refinement|Narrow the state along comparison/switch edges; prune infeasible branches.| |
|3|Cycle + recursion fixpoint|Widening/narrowing so loops **and** recursion terminate with useful bounds.| |
|4|External-API value summaries|Models for the memory/string library calls (`memcpy`, `strcpy`, …).| |
|5|Buffer-overflow checker|Report out-of-bounds accesses at the real access site.| |
|6|Null-pointer-dereference checker|Report dereferences of possibly-null pointers at the real site.| |

Each area maps to the following methods of class `AbstractExecution`:

|#|Method|Description|
|-|-|-|
|1|`updateStateOnCopy`|Transfer function for `CopyStmt` (assignment + casts).|
|1|`updateStateOnBinary`|Transfer function for `BinaryOPStmt` over intervals.|
|1|`updateStateOnStore`|Transfer function for `StoreStmt` (write through a pointer).|
|1|`updateStateOnLoad`|Transfer function for `LoadStmt` (read through a pointer).|
|1|`updateStateOnGep`|Transfer function for `GepStmt` (pointer + offset).|
|1|`updateStateOnPhi`|Transfer function for `PhiStmt` (join feasible predecessors).|
|2|`isCmpBranchFeasible`|Refine the state along a comparison-controlled branch edge.|
|2|`isSwitchBranchFeasible`|Refine the state along a `switch` case edge.|
|3|`handleICFGCycle`|Widening/narrowing fixpoint for loops **and** recursion.|
|4|`getStrlen`|Abstract `strlen` over the heap (shared helper).|
|4|`updateStateOnExtCall`|Value summaries for the memory/string external APIs.|
|5|`canSafelyAccessMemory`|Decide whether a sized access stays in bounds.|
|5|`bufOverflowDetection`|Report buffer overflows at the real access site.|
|6|`canSafelyDerefPtr`|Decide whether a pointer may be null/invalid at a deref.|
|6|`nullptrDerefDetection`|Report null-pointer dereferences at the real access site.|

Implement the methods of class `AbstractExecution` in
[`Assignment_3.cpp`](https://github.com/SVF-tools/Software-Security-Analysis/blob/main/Assignment-3/CPP/Assignment_3.cpp)
or
[`Assignment_3.py`](https://github.com/SVF-tools/Software-Security-Analysis/blob/main/Assignment-3/Python/Assignment_3.py).
The autograder scores **end-to-end behaviour on the case suite** (true positives,
false positives, time, and coverage per case) rather than awarding isolated
points per method, so the analysis and the checkers must work *together*.

### 2.0 Abstract-state API quick reference

Assignment-3 uses the current SVF abstract-interpretation API:

- `getAbsStateFromTrace(node)` returns the per-node `AbstractState`.
- An `AbstractState` `as` maps each variable to an abstract value that is either
  an `IntervalValue` (numbers) or an `AddressValue` (a set of memory addresses);
  `as[var]` reads/writes it.
- C++ uses `svfStateMgr->...` for sparse-aware GEP/load/store helpers.
- Python uses `self.svf_state_mgr...` for the same helpers.

| Task | C++ API | Python API |
|-|-|-|
|Store through a pointer|`svfStateMgr->storeValue(SVFUtil::cast<ValVar>(store->getLHSVar()), as[rhs], node)`|`self.svf_state_mgr.storeValue(store.getLHSVar(), abstract_state[rhs], node)`|
|Load through a pointer|`svfStateMgr->loadValue(SVFUtil::cast<ValVar>(load->getRHSVar()), node)`|`self.svf_state_mgr.loadValue(load.getRHSVar(), node)`|
|Compute GEP element index|`svfStateMgr->getGepElementIndex(gep)`|`self.svf_state_mgr.getGepElementIndex(gep)`|
|Compute GEP byte offset|`svfStateMgr->getGepByteOffset(gep)`|`self.svf_state_mgr.getGepByteOffset(gep)`|
|Compute GEP object addresses|`svfStateMgr->getGepObjAddrs(SVFUtil::cast<ValVar>(gep->getRHSVar()), offset)`|`self.svf_state_mgr.getGepObjAddrs(gep.getRHSVar(), offset)`|
|Base-object byte size|`svfir->getBaseObject(objId)->getByteSizeOfObj()`|`self.svfir.getBaseObject(obj_id).getByteSizeOfObj()`|
|Copy bytes for assignment external APIs|`utils->handleMemcpy(dst, src, len, start_idx, extCallNode)`|`self.buf_overflow_helper.handleMemcpy(abstract_state, dst, src, len, start_idx)`|

### 2.1 SVF statement transfer functions

These six functions form the core abstract-state layer; implement them before
the branch, loop, or bug logic is expected to work.  Each takes one statement and
updates the `AbstractState` returned by `getAbsStateFromTrace`.

- **`updateStateOnCopy`** — `lhs = rhs`, possibly with a cast.  A plain copy
  preserves the abstract value; casts reshape it.  Handle the integer/pointer
  casts `ZEXT`, `SEXT`, `TRUNC`, `BITCAST`, `INTTOPTR`, and `PTRTOINT`
  deliberately (e.g. zero-extending a byte must keep an *unsigned* value, and
  `INTTOPTR` of `0` must become the null address).  See `CopyStmt::getCopyKind()`.
- **`updateStateOnBinary`** — `lhs = op0 <binop> op1` over the interval domain.
  Find the opcodes in `class BinaryOPStmt::OpCode` (in
  `SVF/svf/include/SVFIR/SVFStatements.h`); cover arithmetic, division,
  remainder, bitwise, and shift operators.  You may assume signed, integer-
  overflow-free arithmetic.
- **`updateStateOnStore`** — `*lhs = rhs`.  Write the RHS abstract value (which
  may be an interval *or* an address) through **every feasible address** of the
  LHS pointer, via `svfStateMgr->storeValue`.
- **`updateStateOnLoad`** — `lhs = *rhs`.  **Join** the values held at every
  feasible address of the RHS pointer, via `svfStateMgr->loadValue`.
- **`updateStateOnGep`** — `lhs = gep rhs, offset`.  Derive the offset addresses
  from the base pointer using `getGepElementIndex` and `getGepObjAddrs`.
- **`updateStateOnPhi`** — `lhs = phi(op_i)`.  Join only the values arriving along
  **feasible** incoming edges (reuse `isBranchFeasible` for conditional intra
  edges, so an infeasible branch does not pollute the merge).

### 2.2 Branch refinement

`mergeStatesFromPredecessors()` (provided in `Assignment_3_Helper.*`) calls
`isBranchFeasible()` for every conditional intra-procedural edge, which dispatches
to the two functions you implement here.  For each taken edge you must
**(a)** decide whether the branch is feasible given the abstract state, and
**(b)** *refine* the state along that edge so the successor sees the narrower
value.  Returning `true` without refinement is sound but imprecise — it will
fail `safe-overflow` / `safe-nullptr` cases and weaken assertions.

- **`isCmpBranchFeasible`** — a comparison-controlled branch.  Refine the compared
  variable by meeting it with the half-line implied by the predicate and the
  taken successor.  Handle: *variable-vs-constant*; *constant-vs-variable* (swap
  the operands and reverse the predicate); the **false edge** (reverse the
  predicate); refining the **memory cell behind a loaded value**, so a later load
  sees the bound; and **pointer-vs-null** narrowing (`p == 0` makes `p` null on
  one arm and non-null on the other — this is what makes the null checker
  precise).  Return `false` when the comparison result is incompatible with the
  taken successor.
- **`isSwitchBranchFeasible`** — a `switch` edge.  Meet the switch condition with
  the selected case value (and the cell it was loaded from), and return `false`
  when that case value is unreachable from the condition's interval.

> Branch refinement sets the **precision ceiling of both checkers at once**.
> Under-refining produces false positives on the `safe-*` cases; over-pruning a
> feasible edge silently drops a real bug on the `bug-*` cases.  Only treat an
> edge as infeasible when the refined interval is genuinely empty.

### 2.3 Cycle and recursion fixpoint

`handleICFGCycle` drives a **WTO cycle** to a fixpoint using widening and
narrowing.  A WTO (weak topological order) cycle is a strongly-connected region
of the ICFG with a single **head**; it covers two kinds of program structure that
look different in the source but are identical to the analysis:

1. **Loops** — the loop head and its body, joined by the loop back-edge.
2. **Recursion** — a recursive function whose entry is reached again through its
   own call/return back-edge.  The driver builds an **interprocedural** WTO, so
   that back-edge is part of the cycle and the recursive function entry becomes a
   cycle head, exactly like a loop head.

Because both reduce to "a cycle head plus body components," **one routine handles
both — you do not write separate code for recursion.**  The shared algorithm:

- Iterate the cycle head and its body components (`cycle->getWTOComponents()`,
  `handleICFGNode(node)`) until the cycle-head state stops changing.
- After a few precise iterations (`Options::WidenDelay()`) **widen** the
  cycle-head state to force termination, then switch to **narrowing** to recover
  useful bounds.
- Add a hard iteration cap so a buggy implementation fails predictably instead of
  hanging.

The widening/narrowing is what makes both terminate with usable bounds:

- A **loop** such as `for (i = 0; i < 10000; ++i)` would otherwise need 10000
  iterations to reach a fixpoint; widening jumps `i` to `[0, +inf]`, then the
  loop guard narrows it back to `[0, 10000]`.
- A **recursion** such as `int sum(int n){ return n <= 0 ? 0 : n + sum(n-1); }`
  re-enters `sum` along the back-edge with a changing argument interval each time;
  widening over those re-entries reaches a fixpoint for the argument and return
  intervals instead of unrolling the call depth.  The non-recursive **base case**
  (`n <= 0`) is the branch that lets the cycle stabilise — getting §2.2 right is
  what stops the recursive arm from being explored forever.

> Both behave the same way to the analysis, but think about them separately when
> debugging: a loop that never terminates usually means widening is not applied,
> while a recursion that never terminates usually means the base-case branch was
> not refined to be feasible (so the recursive call edge is always taken).

### 2.4 External-API value summaries

`handleCallSite()` routes **every** external call through `updateStateOnExtCall`.
The bodies of library functions are invisible to the analysis, so you provide a
**summary**: a model of the call's effect on the abstract state.  Implement it as
a single flat dispatcher on the callee name; defer anything you do not model to
`utils->handleExtAPI(call)`.

Implement **`getStrlen`** first — it is shared (the buffer-overflow checker uses
it too): find the backing object for the string pointer, scan from its base for
the first `'\0'`, and return the length (or a conservative
`[0, MaxFieldLimit]` when there is no terminator).

Then model these families in **`updateStateOnExtCall`**:

| Callee | Summary |
|-|-|
|`mem_insert` / `str_insert`|Overflow-check the destination, then copy bytes if safe.|
|`memcpy` / `memmove`|Copy `arg2` bytes from `arg1` into `arg0`.|
|`memset`|Fill `arg0` with `arg1` for `arg2` bytes.|
|`strcpy` / `strncpy`|Copy `strlen(src)` (or `arg2`) bytes into `arg0`.|
|`strcat` / `strncat`|Append after `strlen(dst)`.|
|`strlen` / `wcslen`|Set the return value to `getStrlen(arg0)`.|
|*default*|`utils->handleExtAPI(extCallNode)`.|

A summary has two jobs: **propagate values** (so a later read of the destination
sees the copied data) and **expose the access length/pointer** so the bug
checkers in §2.5–§2.6 can judge it.  The primitives you need are on
`svfStateMgr`: `getAbsValue`, `getGepObjAddrs(ptr, IntervalValue(index))`, and
per-address `as.load(addr)` / `as.store(addr, val)`.  For copy-like APIs you may
use [`handleMemcpy`](AE-CPP-APIs#absextapihandlememcpydst-src-len-start_idx-extcallnode)
(C++) / [`AbstractExecutionHelper.handleMemcpy`](AE-Python-APIs#abstractexecutionhelperhandlememcpyabstractstate-abstractstate-dst-svfvar-src-svfvar-len-intervalvalue-start_idx-int)
(Python) to copy from `src` to `dst` once you have confirmed the write is in
bounds.

### 2.5 Buffer-overflow detection

This checker reports an out-of-bounds memory access. It is built from a shared
helper plus the per-node checker; the checker must **find the bug at the real
access site**, not rely on a checkpoint stub.

- **`canSafelyAccessMemory(value, len, node)`** — return `false` iff an access of
  `len` bytes starting at `value` can exceed its base object.  For each address
  of `value`, look up the base-object byte size
  (`svfir->getBaseObject(objId)->getByteSizeOfObj()`), add any `GepObjVar`
  offset-from-base, and compare against the size.  An access is out of bounds
  when `offset + len - 1 >= object_size` (past the end) or `offset < 0` (before
  the start).  Skip null / black-hole addresses and non-constant-size objects
  conservatively.
- **`bufOverflowDetection(node)`** — inspect the node's own statements and report
  on a detected overflow with `reportBufOverflow(node)`:
  - **`GepStmt`** — record the GEP object's offset-from-base
    (`updateGepObjOffsetFromBase` + `getGepByteOffset`); report when the access
    offset is negative or reaches the object size.  A bug can appear at a single
    GEP (`int arr[5]; arr[10] = 1;`) **or only after several GEPs**
    (`int arr[5]; int* p = arr + 3; p[4] = 1;`), so every GEP must be checked
    against its base object's remaining length.
  - **`StoreStmt`** — the access width is `sizeof(stored value)`; reuse
    `canSafelyAccessMemory` on the destination pointer (a wide store can cross
    the end even when the base pointer is in bounds).
  - **external-API call node** (`memcpy`/`memset`/`strcpy`/`strcat`/…) — compute
    the written length and check `dst_start + len - 1` with
    `canSafelyAccessMemory`.

> The `SAFE_BUFACCESS` / `UNSAFE_BUFACCESS` checkpoint stubs are handled for you
> in `Assignment_3_Helper.*` and also call `canSafelyAccessMemory`, so getting
> that helper right covers both the implicit detection and the stub checks.

### 2.6 Null-pointer-dereference detection

This checker reports a read or write through a pointer that may be null. As with
buffer overflow, it pairs a shared helper with a per-node checker that finds the
deref at the real site.

- **`canSafelyDerefPtr(value, node)`** — return `false` iff `value` may be a null
  (or freed/invalid) pointer about to be dereferenced.  Inspect the address set
  of `value` and report unsafe when it contains the null address
  (`AbstractState::isNullMem`) or freed memory.  For this to work, "null" must be
  tracked as a real abstract value: a literal null and `inttoptr 0` become the
  null address, and that value must survive copies, stores, loads, `phi`, and
  `select` (so a pointer loaded back from memory still knows it might be null) —
  which is exactly what §2.1 and §2.2 provide.
- **`nullptrDerefDetection(node)`** — inspect the node's statements and call
  `reportNullDeref(node)` on an unsafe dereference:
  - **`LoadStmt`** — check the loaded-from pointer (`rhs`).
  - **`StoreStmt`** — check the stored-to pointer (`lhs`).
  - **`GepStmt`** — check the base pointer (`rhs`) for field access through null.
  - **external-API call node** — check the pointer arguments the summary
    dereferences (e.g. `memcpy`/`strcpy` args 0 and 1, `memset` arg 0).

> The `SAFE_PTRDEREF` / `UNSAFE_PTRDEREF` checkpoint stubs are handled in
> `Assignment_3_Helper.*` and reuse `canSafelyDerefPtr`, so a correct helper
> covers both the implicit detection and the stub checks.

### Run Tests
- For C++ implementation, please refer to [`this section`](Assignment-3-CPP#running-tests)
- For Python implementation, please refer to [`this section`](Assignment-3-Python#running-tests)

### Upload Your Solution
- For C++ implementation, please refer to [`this section`](Assignment-3-CPP#submitting-your-work)
- For Python implementation, please refer to [`this section`](Assignment-3-Python#submitting-your-work)

## 3. Configuration and Debugging

- For C++ implementation, please refer to [`this section`](Assignment-3-CPP#3-configuration--debugging)
- For Python implementation, please refer to [`this section`](Assignment-3-Python#3-configuration-and-debugging)
