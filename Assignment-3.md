## Assignment-3 folder layout

```text
Assignment-3/
|-- CPP/
|   |-- AEHelper.cpp
|   |-- AEReporter.cpp
|   |-- AEReporter.h
|   |-- AEState.cpp
|   |-- AEState.h
|   |-- Assignment_3.cpp
|   |-- Assignment_3.h
|   |-- CMakeLists.txt
|   `-- test-ae.cpp
|-- Python/
|   |-- AEHelper.py
|   |-- AEReporter.py
|   |-- AEState.py
|   |-- Assignment_3.py
|   |-- CMakeLists.txt
|   `-- test-ae.py
`-- Tests/
    |-- GRADING.md
    |-- README.md
    |-- buf_overflow.c
    |-- buf_overflow.ll
    |-- null_deref.c
    |-- null_deref.ll
    |-- stmt.c
    |-- stmt.ll
    |-- level-1/
    `-- level-2/
```

## 1. Get the latest code template

Before coding, update your local repository:

```bash
cd "$HOME/Software-Security-Analysis"
git pull
```

Make sure your IDE/debug configuration runs the `ass3` target. See
[Configure IDE](Configure-IDE) for setup details.

[[https://github.com/SVF-tools/Software-Security-Analysis/blob/slides/images/Update.png|width=600px]]

## 2. Assignment overview

Implement an abstract executor over SVF's interval and address-set domains.
The executor must analyse interprocedural control flow, model relevant
external APIs, and detect buffer overflows and null-pointer dereferences.

- **C++:** implement and submit `Assignment_3.h` and `Assignment_3.cpp`.
- **Python:** implement and submit `Assignment_3.py`.
- You may add your own helper functions inside the submitted file(s).
- Treat `AEState`, `AEHelper`, `AEReporter`, the test drivers, and CMake files
  as supplied infrastructure.

### 2.1 General analysis engine

The engine computes an `AEState` before and after each reachable ICFG node.
It covers statement transfer, branch feasibility, loop/recursion fixpoints,
and external-API value summaries.

### 2.2 Buffer-overflow checker

Use the computed state to decide whether a memory access may fall outside its
base object's byte bounds, and report the real access site.

### 2.3 Null-pointer-dereference checker

Track null and invalid addresses as abstract values, detect unsafe
dereferences, and avoid reporting pointers established as safe.

## 3. Implementation model

### 3.1 Assignment-owned state

Assignment 3 owns its traces; it does not reuse SVF's
`AbstractInterpretation` trace.

- C++: `Map<const ICFGNode*, AEState> preAbsTrace` and `postAbsTrace`.
- Python: `self.pre_abs_trace` and `self.post_abs_trace`, with `AEState`
  values.
- Use `getAEState(node)` to obtain a node's post-state.
- Python snapshots must be cloned and wrapped explicitly:
  `AEState(state.raw.clone())`.

See [C++ state ownership](AE-CPP-APIs#state-ownership) and
[Python state ownership](AE-Python-APIs#state-ownership).

### 3.2 Driver entry points

The supplied `analyse()` method starts the analysis. You must complete these
five driver entry points:

| Entry point | Responsibility |
|---|---|
| `handleGlobalNode` | Initialise and execute the global ICFG node. |
| `handleFunction` | Walk a function's interprocedural WTO components. |
| `handleICFGNode` | Build the incoming state, execute statements/calls/checkers, and report whether the post-state changed. |
| `handleICFGCycle` | Drive a loop or recursive SCC to a terminating fixpoint. |
| `handleCallSite` | Dispatch stubs, external calls, and ordinary callees. |

A typical design has `handleFunction` dispatch WTO components,
`handleICFGNode` run Tasks 1, 2, 5, and 6, and `handleCallSite` run Task 4.
Other decompositions are valid if every reachable node and checkpoint is
handled.

### 3.3 Task hooks

The starter provides no-op hooks for the task-specific work. You may override
these hooks or add equivalent helper functions with your own names:

| Task | Starter hook |
|---|---|
| Statement transfer | `updateAbsState` |
| Branch feasibility | `mergeStatesFromPredecessors` |
| External summaries | `updateStateOnExtCall` |
| Buffer-overflow checking | `bufOverflowDetection` |
| Null-dereference checking | `nullptrDerefDetection` |

Defining a hook is not enough: call it from the appropriate driver entry
point.

## 4. Implementation tasks

### 4.1 Task 1: Statement transfer functions

**What to implement**

- Initialise global and allocated objects.
- Dispatch each `SVFStmt` subtype and update the current node's `AEState`.
- Model address, copy/cast, binary, comparison, load, store, GEP, phi,
  call-parameter, return-parameter, and select statements.
- Preserve null addresses and distinguish intervals from address sets.
- Join values for phi-like statements only from relevant incoming sites.

`handleGlobalNode` should replay global statements. `handleICFGNode` should
run the statement dispatcher for each statement on the node. The supplied
hook is `updateAbsState`.

**Starter and helper functions**

- Both languages: `getAEState` obtains the Assignment-owned post-state.
- C++: the `AbstractExecution` facade supplies `getAbsValue`,
  `updateAbsValue`, `loadValue`, `storeValue`, `getGepObjAddrs`,
  `getGepElementIndex`, `getGepByteOffset`, and
  `getAllocaInstByteSize`.
- Python: call the equivalent operations on an `AEState`, for example
  `state.loadValue(pointer)` and `state.getGepElementIndex(gep)`.
- C++: `updateStateOnCall(const CallPE*)` is supplied for phi-like actual-to-
  formal parameter propagation.
- Python: inherited starting helpers include `initObjVar`,
  `updateStateOnAddr`, `updateStateOnCmp`, `updateStateOnCall`,
  `updateStateOnRet`, and `updateStateOnSelect`. You may reuse or override
  them in `Assignment3`; you remain responsible for complete dispatch and
  transfer behaviour.

**AE APIs**

- C++: `AEState::operator[]`, variable/memory helpers, statement operand
  queries, `AbstractValue`, `IntervalValue`, and `AddressValue`.
  See [C++ AEState](AE-CPP-APIs#aestate-quick-reference),
  [C++ statements](AE-CPP-APIs#statement-and-icfg-queries), and
  [C++ domains](AE-CPP-APIs#abstract-domains).
- Python: `AEState` indexing, `loadValue`, `storeValue`, GEP helpers, exact
  PySVF method capitalisation, and the PySVF abstract domains.
  See [Python AEState](AE-Python-APIs#aestate-quick-reference),
  [Python statements](AE-Python-APIs#statement-and-icfg-queries), and
  [Python domains](AE-Python-APIs#abstract-domains).

### 4.2 Task 2: Branch feasibility

**What to implement**

- Merge post-states from feasible predecessor edges.
- For a conditional edge, apply the edge's true/false or switch constraint to
  an independent copy of the predecessor state.
- Exclude an edge when its condition cannot hold.
- Preserve the function-entry pre-state when no ordinary predecessor state is
  available.
- Ensure phi operands are taken only from feasible incoming paths.

The supplied hook is `mergeStatesFromPredecessors`. C++ receives an output
`AbstractState&`; Python returns a feasibility flag and the merged raw state.
Call it before executing the current node.

**Starter and helper functions**

- `node.getInEdges()` / `node->getInEdges()` and
  `edge.getSrcNode()` / `edge->getSrcNode()`.
- `IntraCFGEdge` condition and successor-value queries.
- C++ may define a task-local `isBranchFeasible` helper.
- Python inherits `isBranchFeasible`; override it in `Assignment3` if your
  feasibility logic needs more precision.
- `postAbsTrace` / `post_abs_trace` for predecessor post-states and
  `preAbsTrace` / `pre_abs_trace` for function-entry input.

**AE APIs**

- C++: edge queries, comparison predicates, state copies, `joinWith`, and
  interval `meet_with`. See
  [C++ control-flow APIs](AE-CPP-APIs#statement-and-icfg-queries) and
  [C++ domains](AE-CPP-APIs#abstract-domains).
- Python: the equivalent edge queries, cloned raw states, `joinWith`, and
  interval `meet_with`. See
  [Python control-flow APIs](AE-Python-APIs#statement-and-icfg-queries) and
  [Python domains](AE-Python-APIs#abstract-domains).

### 4.3 Task 3: Cycle and recursion fixpoint

**What to implement**

- Walk singleton and cycle components in the WTO built by the harness.
- Iterate a cycle until its head state stabilises.
- Use precise iterations first, widening to guarantee termination, then
  narrowing to recover useful bounds.
- Use the same cycle mechanism for loops and recursive call-graph SCCs.
- Return or compare node-state changes so fixpoint iteration can stop.

Implement the traversal in `handleFunction` and the fixpoint in
`handleICFGCycle`.

**Starter and helper functions**

- C++: `initWTO`, `funcToWTO`, `ICFGSingletonWTO`, `ICFGCycleWTO`,
  `Options::WidenDelay()`, and `ander->inSameCallGraphSCC`.
- Python: `initWto`, `func_to_wto`, `ICFGWTONode`, `ICFGWTOCycle`,
  `self.widen_delay`, and `inSameCallGraphSCC`.
- `getAEState` and the pre/post traces hold cycle snapshots and results.

**AE APIs**

- C++: `AEState::widening`, `narrowing`, equality, raw-state copies, and WTO
  component queries. See
  [C++ state operations](AE-CPP-APIs#aestate-quick-reference) and
  [C++ WTO APIs](AE-CPP-APIs#wto-calls-and-summaries).
- Python: remember that `AEState.widening()` and `narrowing()` return raw
  `pysvf.AbstractState` values; wrap them before storing in a trace. See
  [Python state operations](AE-Python-APIs#aestate-quick-reference) and
  [Python WTO APIs](AE-Python-APIs#wto-calls-and-summaries).

### 4.4 Task 4: External-API value summaries

**What to implement**

- Complete `handleCallSite` dispatch for assertion/checkpoint stubs,
  nondeterministic `nd`/`rand`, external APIs, ordinary callees, and recursive
  call sites.
- Model value and memory effects for `memcpy`, `memmove`, `memset`, `strcpy`,
  `strncpy`, `strcat`, `strncat`, `strlen`, `wcslen`, `mem_insert`, and
  `str_insert`.
- Propagate call state to the appropriate return node without aliasing mutable
  Python trace entries.
- Run the relevant checkers for external memory/string operations.
- Handle unknown external effects conservatively.

The supplied task hook is `updateStateOnExtCall`; call it from
`handleCallSite`.

**Starter and helper functions**

- C++: `handleStubFunctions`, `handleCheckpointStubs`,
  `isExternalCallForAssignment`, `SVFUtil::isExtCall`,
  `updateStateOnCall`, and `inSameCallGraphSCC`.
- Python: `handleStubFunction`, `handleCheckpointStubs`,
  `isExternalCallForAssignment`, `pysvf.isExtCall`,
  `updateStateOnCall`, `inSameCallGraphSCC`, and `_storePostState`.
- Python `AEReporter` also provides `handleMemcpy`, `getStrlen`, and
  `getGepObjAddrs` for memory/string summaries.

**AE APIs**

- C++: call-node queries, state load/store, GEP addresses, intervals, and WTO
  recursion checks. See
  [C++ calls and summaries](AE-CPP-APIs#wto-calls-and-summaries) and
  [C++ state facade](AE-CPP-APIs#abstractexecution-state-facade).
- Python: call-node queries, clone-and-wrap rules, state load/store, GEP
  addresses, and reporter helpers. See
  [Python calls and summaries](AE-Python-APIs#wto-calls-and-summaries) and
  [Python state ownership](AE-Python-APIs#state-ownership).

### 4.5 Task 5: Buffer-overflow checker

**What to implement**

- Identify the pointer, access length, base object, and accumulated byte
  offset for each relevant memory access.
- Check both lower and upper bounds when they are known.
- Cover direct load/store/GEP accesses and external memory/string operations.
- Treat unknown or black-hole objects conservatively instead of inventing a
  precise size.
- Report each real unsafe access with `reportBufOverflow(node)` and avoid
  duplicate false alarms on safe accesses.

The supplied task hook is `bufOverflowDetection`. Invoke it for ordinary ICFG
nodes and from the external-call path where appropriate.

**Starter and helper functions**

- `getGepByteOffset`, `getGepElementIndex`, `getGepObjAddrs`, and
  `getAllocaInstByteSize`.
- `svfir->getBaseObject/getGNode` in C++, or
  `self.svfir.getBaseObject/getGNode` in Python.
- `BaseObjVar` size and black-hole metadata.
- `reportBufOverflow`.

**AE APIs**

- C++: GEP byte offsets, base-object metadata, address-to-object conversion,
  and reporting. See
  [C++ checker APIs](AE-CPP-APIs#checker-metadata-and-reports).
- Python: the equivalent `AEState`, `SVFIR`, `BaseObjVar`, and reporting
  methods. See
  [Python checker APIs](AE-Python-APIs#checker-metadata-and-reports).

### 4.6 Task 6: Null-pointer-dereference checker

**What to implement**

- Inspect pointers dereferenced by load, store, GEP, and relevant external
  operations.
- Preserve and recognise explicit null values.
- Treat null and freed addresses as unsafe; handle black-hole/unknown
  addresses conservatively.
- Report the actual unsafe dereference with `reportNullDeref(node)`.
- Avoid reports when branch feasibility has established that the pointer is
  non-null.

The supplied task hook is `nullptrDerefDetection`. Invoke it for ordinary
nodes and from the external-call path where appropriate.

**Starter and helper functions**

- `IRGraph::NullPtr` and `NullMemAddr` in C++; `pysvf.NullMemAddr` and
  `var.isConstNullPtrValVar()` in Python.
- `AbstractState::isNullMem`, `isBlackHoleObjAddr`, and
  `AEState::isFreedMem`.
- Statement pointer operands and `reportNullDeref`.

**AE APIs**

- C++: address predicates, `AbstractValue::getAddrs`, freed-memory checks, and
  reporting. See
  [C++ domains](AE-CPP-APIs#abstract-domains) and
  [C++ checker APIs](AE-CPP-APIs#checker-metadata-and-reports).
- Python: null/address predicates, `getAddrs()`, `isFreedMem()`, and
  reporting. See
  [Python domains](AE-Python-APIs#abstract-domains) and
  [Python checker APIs](AE-Python-APIs#checker-metadata-and-reports).

## 5. Marking levels

Assignment 3 is worth 100 points. Public examples are provided for
development, but they are not the complete marking suite. Additional hidden
cases are used; their count, distribution, and per-case weights are not
published.

| Level | Points | What is assessed |
|---|---:|---|
| Level 1 | 30 | Individual abstract-execution features, including the six tasks above. |
| Level 2 | 40 | End-to-end analysis of active real-program fixtures: target reporting, report precision, and successful completion. |
| Level 3 | 30 | Large-program execution, target detection, and report precision. |

- **Level 1:** small feature-focused public examples are under
  `Tests/level-1/`; marking also uses hidden examples.
- **Level 2:** one active `curl` fixture is public under `Tests/level-2/`.
  Marking includes additional fixtures and imposes a timeout.
- **Level 3:** no public fixture is provided. Marking uses larger programs and
  also imposes a timeout.

Every ground-truth call site (`svf_assert`, `svf_assert_eq`, and the
`SAFE_*`/`UNSAFE_*` checkpoints) must be reached. The supplied
`ensureAllAssertsValidated` check fails an analysis that skips one.

For the public case commands and expected results, see
`Assignment-3/Tests/README.md` and `Assignment-3/Tests/GRADING.md` in the
student repository.

## 6. Run and submit

### Run tests

- C++: [running tests](Assignment-3-CPP#running-tests)
- Python: [running tests](Assignment-3-Python#running-tests)

### Upload your solution

Submit from the directory containing your implementation. File names are
exact and case-sensitive.

| Language | Command |
|---|---|
| C++ | `give cs6131 ass3 Assignment_3.cpp Assignment_3.h` |
| Python | `give cs6131 ass3 Assignment_3.py` |

A successful submission reports `Your submission is ACCEPTED.` For C++, both
files are required. You may resubmit before the deadline; only the latest
accepted submission is marked. See
[[Uploading submissions using give]] for details.

Language-specific submission notes:

- C++: [submitting your work](Assignment-3-CPP#upload)
- Python: [submitting your work](Assignment-3-Python#upload)

## 7. Configuration and debugging

- C++: [configuration and debugging](Assignment-3-CPP#3-configuration--debugging)
- Python: [configuration and debugging](Assignment-3-Python#3-configuration-and-debugging)
