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

## 2. Assignment tasks

Implement an abstract executor over interval and address-set domains.
The executor must analyse interprocedural control flow, model relevant
external APIs, handle branches, loops and recursions, verify assertions, detect buffer overflows and null-pointer dereferences.

- **C++:** implement and submit `Assignment_3.h` and `Assignment_3.cpp`.
- **Python:** implement and submit `Assignment_3.py`.
- You may add your own helper functions inside the submitted file(s).
- Treat `AEState`, `AEHelper`, `AEReporter`, the test drivers, and CMake files
  as supplied infrastructure.

**Features 1–4** form the general analysis engine, while **Features 5–6** are bug checkers built on top. These are only suggested requirements; **additional features may be needed for precise detection**. You are strongly encouraged to **create your own tests** and explore **other necessary features** to capture true positives and reduce false positives in real-world programs.


The supplied `analyse()` method starts the analysis. You **must** complete these five driver entry points (feel free to **add your own methods/helpers** in the `AbstractExecution` class):

| Entry point | Implementation |
|---|---|
| `handleGlobalNode` | Initialise and execute the global ICFG node. |
| `handleFunction` | Walk a function's interprocedural WTO components. |
| `handleICFGNode` | Build the incoming state, execute statements/calls/checkers, and report whether the post-state changed. |
| `handleICFGCycle` | Drive a loop or recursive SCC to a terminating fixpoint. |
| `handleCallSite` | Dispatch stubs, external calls, and ordinary callees. |

A typical design has `handleFunction` dispatch WTO components,
`handleICFGNode` run Features 1, 2, 5, and 6, and `handleCallSite` run Feature 4.
Other decompositions are valid if every reachable node and checkpoint is
handled.

### 2.1 Feature 1: Statement transfer functions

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

**AE APIs**

- [C++ APIs for Feature 1](AE-CPP-APIs#feature-1-statement-transfer-functions)
- [Python APIs for Feature 1](AE-Python-APIs#feature-1-statement-transfer-functions)

### 2.2 Feature 2: Branch feasibility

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

**AE APIs**

- [C++ APIs for Feature 2](AE-CPP-APIs#feature-2-branch-feasibility)
- [Python APIs for Feature 2](AE-Python-APIs#feature-2-branch-feasibility)

### 2.3 Feature 3: Loop and recursion fixpoint

**What to implement**

- Walk singleton and cycle components in the WTO built by the harness.
- Iterate a cycle until its head state stabilises.
- Use precise iterations first, widening to guarantee termination, then
  narrowing to recover useful bounds.
- Use the same cycle mechanism for loops and recursive call-graph SCCs.
- Return or compare node-state changes so fixpoint iteration can stop.

Implement the traversal in `handleFunction` and the fixpoint in
`handleICFGCycle`.

**AE APIs**

- [C++ APIs for Feature 3](AE-CPP-APIs#feature-3-loop-and-recursion-fixpoint)
- [Python APIs for Feature 3](AE-Python-APIs#feature-3-loop-and-recursion-fixpoint)

### 2.4 Feature 4: External-API value summaries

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

**AE APIs**

- [C++ APIs for Feature 4](AE-CPP-APIs#feature-4-external-api-value-summaries)
- [Python APIs for Feature 4](AE-Python-APIs#feature-4-external-api-value-summaries)

### 2.5 Feature 5: Buffer-overflow checker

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

**AE APIs**

- [C++ APIs for Feature 5](AE-CPP-APIs#feature-5-buffer-overflow-checker)
- [Python APIs for Feature 5](AE-Python-APIs#feature-5-buffer-overflow-checker)

### 2.6 Feature 6: Null-pointer-dereference checker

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

**AE APIs**

- [C++ APIs for Feature 6](AE-CPP-APIs#feature-6-null-pointer-dereference-checker)
- [Python APIs for Feature 6](AE-Python-APIs#feature-6-null-pointer-dereference-checker)

## 3. How your work is assessed

Assignment 3 is worth 30 points. Public examples are provided for
development, but they are not the complete marking suite. Additional hidden
cases are used; their count, distribution, and per-case weights are not
published.

| Level | Points | What is assessed |
|---|---:|---|
| Level 1 | 10 | Individual abstract-execution features, including the six tasks above. |
| Level 2 | 10 | End-to-end analysis of active real-program fixtures: target reporting, report precision, and successful completion. |
| Level 3 | 10 | Large-program execution, target detection, and report precision. |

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

## 4. Run and submit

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

## 5. Configuration and debugging

- C++: [configuration and debugging](Assignment-3-CPP#3-configuration--debugging)
- Python: [configuration and debugging](Assignment-3-Python#3-configuration-and-debugging)
