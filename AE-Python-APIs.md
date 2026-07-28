# Essential API Documentation for Labs and Assignments (Python Version)

## Lab-Exercise-3

Lab-Exercise-3 uses its dense `AbstractState` value object directly.
Assignment-3 instead stores an Assignment-owned `AEState` wrapper at each
ICFG node (see below).

| API                                       | Introduction                                                                                          |
|-------------------------------------------|------------------------------------------------------------------------------------------------------|
| `getNodeID(variable: str) -> int`         | Retrieves the node ID of the specified variable (helper defined in the lab's `AEMgr`).                |
| `IntervalValue(lower: int, upper: int)`   | Creates an interval value.                                                                            |
| `AbstractValue.getInterval() -> IntervalValue` | Retrieves the interval value of the abstract value.                                              |
| `AbstractValue.join_with(value: AbstractValue)` | Merges the current value with another value.                                                          |
| `getMemObjAddress(variable: str) -> AddressValue` | Retrieves the memory object address of the specified variable (helper).                          |
| `AddressValue(getMemObjAddress(variable: str))` | Creates an address value initialized to the memory object address of the specified variable.        |
| `AbstractState.widening(other: AbstractState) -> AbstractState` | Returns a new `AbstractState` that is the widening of `self` with `other`.            |
| `AbstractState.narrowing(other: AbstractState) -> AbstractState` | Returns a new `AbstractState` that is the narrowing of `self` with `other`.         |
| `AbstractState.joinWith(other: AbstractState)` | Joins (in place) the current state with another state.                                            |
| `AbstractValue.meet_with(value: AbstractValue)` | Performs an intersection operation between the current value and another value.                       |
| `getGepObjAddress(variable: str, offset: int) -> AddressValue` | Retrieves the GEP (GetElementPtr) object address of the specified variable with the given offset (helper).  |
| `AbstractState.store(addr: int, val: AbstractValue)` | Store an `AbstractValue` at virtual address `addr`. (Lab-Exercise-3's `AEState.storeValue(varId, val)` is a thin wrapper around this.) |
| `AbstractState.load(addr: int) -> AbstractValue` | Load the `AbstractValue` at virtual address `addr`. (Lab-Exercise-3's `AEState.loadValue(varId)` is a thin wrapper.) |
| `AbstractState.printAbstractState()` | Prints the abstract state for debugging purposes.                               |

## Assignment-3

This section matches the current Assignment-3 skeleton. The authoritative
interfaces are in `Assignment-3/Python/AEState.py`, `AEHelper.py`,
`AEReporter.py`, and `Assignment_3.py`.

### State ownership

Assignment 3 owns both traces:

```python
self.pre_abs_trace = {}   # ICFGNode -> AEState
self.post_abs_trace = {}  # ICFGNode -> AEState
```

`AbstractExecution` does not keep a `pysvf.AbstractInterpretation` instance,
and there is no `self.ai` or `getAbsStateFromTrace()` API.

```python
state = self.getAEState(node)  # returns an AEState from post_abs_trace
```

- `getAEState(node)` creates an empty post-state if the node has no entry.
- Index the maps directly as `self.post_abs_trace[node]`; they are data
  attributes, not functions.
- `AEState` contains one `pysvf.AbstractState` and exposes it as `state.raw`.
- `AEState(raw)` wraps the supplied object without cloning it.
- Delegated `state.clone()` returns a raw `pysvf.AbstractState`, not an
  `AEState`.

Create an independent trace snapshot explicitly:

```python
state = self.getAEState(node)
snapshot = AEState(state.raw.clone())
self.post_abs_trace[other_node] = snapshot
```

The pre-implemented `Assignment3._storePostState(node, state)` performs the
same clone-and-wrap operation.

### Feature-to-API map

| Feature | Main APIs |
|---|---|
| 1. Statement transfer | `isinstance`, statement operand queries, `getAEState`, `AEState` indexing, value and memory helpers |
| 2. Predecessor merge and branch refinement | `getInEdges`, `getSrcNode`, `getCondition`, `getSuccessorCondValue`, `joinWith`, interval `meet_with` |
| 3. Cycle and recursion fixpoint | `ICFGWTO`, `ICFGWTONode`, `ICFGWTOCycle`, `widening`, `narrowing`, `inSameCallGraphSCC` |
| 4. External-API summaries | `CallICFGNode` queries, `pysvf.isExtCall`, `loadValue`, `storeValue`, `AEReporter` helpers |
| 5. Buffer-overflow checker | `SVFIR.getBaseObject/getGNode`, base-object size metadata, `getGepByteOffset`, `reportBufOverflow` |
| 6. Null-dereference checker | null and black-hole address predicates, `isFreedMem`, pointer operands, `reportNullDeref` |

### `AEState` quick reference

#### Construction, delegation, and copying

| API | Meaning |
|---|---|
| `AEState()` | Construct a wrapper containing a new empty `pysvf.AbstractState`. |
| `AEState(raw_state)` | Wrap the supplied raw state; this does not clone it. |
| `state.raw` | Access the contained `pysvf.AbstractState`. |
| `unwrap_state(state)` | Return `state.raw` for an `AEState`, or return an already-raw state unchanged. |
| `state.someRawMethod(...)` | `AEState.__getattr__` delegates unknown attributes to the raw state. |
| `state.clone()` | Delegated raw-state clone; the result is a `pysvf.AbstractState`. |
| `state == other` / `state.equals(other)` | Compare with either an `AEState` or raw state. |

#### Variables, objects, and memory

| API | Meaning |
|---|---|
| `state[var_id]` / `state[var_id] = value` | Read or update a variable's `pysvf.AbstractValue`. |
| `state.getAbsValue(var)` | Read a `pysvf.SVFVar`; absent non-object variables are initialised to top. |
| `state.updateAbsValue(var, value)` | Update a `ValVar`, `ObjVar`, or general `SVFVar`. |
| `state.loadValue(pointer)` | Load through a `pysvf.SVFVar` or integer node ID. |
| `state.storeValue(pointer, value)` | Store through a `pysvf.SVFVar` or integer node ID. |
| `state.load(addr)` / `state.store(addr, value)` | Access one virtual memory address through delegated raw-state APIs. |
| `state.initObjVar(obj)` | Initialise an object variable through the delegated raw-state API. |
| `state.getIDFromAddr(addr)` | Convert a virtual address to its PAG node ID. |
| `state.inVarToValTable(id)` / `state.inVarToAddrsTable(id)` | Test variable-table membership. |
| `state.inAddrToValTable(id)` / `state.inAddrToAddrsTable(id)` | Test memory-table membership. |
| `state.isFreedMem(addr)` | Test whether an address denotes freed memory. |
| `state.clear()` | Clear the delegated raw state. |

#### GEP and allocation helpers

| API | Meaning |
|---|---|
| `state.getGepElementIndex(gep)` | Compute the flattened element-index interval for a GEP. |
| `state.getGepByteOffset(gep)` | Compute the byte-offset interval for a GEP. |
| `state.getGepObjAddrs(pointer, offset)` | Materialise GEP object addresses from a base pointer and element offset. |
| `state.getAllocaInstByteSize(addr)` | Compute the byte size represented by an `AddrStmt` allocation. |
| `state.getPointeeElement(pointer_id)` | Return the pointee element type when available. |

`getElementIndex()` and `getByteOffset()` are aliases for
`getGepElementIndex()` and `getGepByteOffset()`.

#### Lattice operations

| API | Behaviour |
|---|---|
| `state.joinWith(other)` | Join an `AEState` or raw state into `state` in place. |
| `state.widening(other)` | Return a new raw `pysvf.AbstractState`. |
| `state.narrowing(other)` | Return a new raw `pysvf.AbstractState`. |
| `state.equals(other)` | Compare with an `AEState` or raw state. |

Wrap widening and narrowing results before storing them in a trace:

```python
raw_next = self.getAEState(head).widening(candidate)
self.post_abs_trace[head] = AEState(raw_next)
```

If `raw_next` may be mutated elsewhere, use `AEState(raw_next.clone())`
instead.

### Statement and ICFG queries

Use `isinstance(obj, pysvf.TypeName)` to test statement and node subtypes.

| Statement | APIs used by Assignment 3 |
|---|---|
| `pysvf.AddrStmt` | `getICFGNode()`, `getLHSVarID()`, `getRHSVar()`, `getArrSize()` |
| `pysvf.CopyStmt` | `getICFGNode()`, `getLHSVarID()`, `getRHSVarID()`, `getCopyKind()`, `isValueCopy()`, `isZext()`, `isSext()`, `isInt2Ptr()`, `isPtr2Int()`, `isBitcast()` |
| `pysvf.BinaryOPStmt` | `getResId()`, `getOpVar(index)`, `getOpcode()` |
| `pysvf.CmpStmt` | `getResId()`, `getOpVarId(index)`, `getOpVar(index)`, `getPredicate()` |
| `pysvf.LoadStmt` | `getICFGNode()`, `getLHSVarID()`, `getRHSVarID()`, `getRHSVar()` |
| `pysvf.StoreStmt` | `getICFGNode()`, `getLHSVarID()`, `getLHSVar()`, `getRHSVarID()`, `getRHSVar()` |
| `pysvf.GepStmt` | `getICFGNode()`, `getLHSVarID()`, `getRHSVarID()`, `getRHSVar()`, constant/dynamic offset queries |
| `pysvf.PhiStmt` | `getResId()`, `getOpVarNum()`, `getOpVar(index)`, `getOpICFGNode(index)` |
| `pysvf.CallPE` | `getResId()`, `getOpVarNum()`, `getOpVarId(index)`, `getOpCallICFGNode(index)` |
| `pysvf.RetPE` | `getLHSVarID()`, `getRHSVarID()` |
| `pysvf.SelectStmt` | `getResId()`, `getCondition()`, `getTrueValue()`, `getFalseValue()` |

The Python binding's capitalisation differs from C++ for several
multi-operand methods: use `getResId()` and `getOpVarId()`, not the C++
`getResID()` and `getOpVarID()`.

For control flow and branch refinement:

| API | Meaning |
|---|---|
| `node.getInEdges()` | Enumerate predecessor edges. |
| `edge.getSrcNode()` | Obtain the predecessor node. |
| `edge.getCondition()` | Obtain an intra-edge branch condition, if any. |
| `edge.getSuccessorCondValue()` | Obtain the edge's branch/switch value. |
| `condition.getInEdges()` | Find statements defining a condition variable. |
| `self.icfg.getICFGEdge(src, dst, kind)` | Query a specific edge when checking path feasibility. |

Do not alias a predecessor trace entry when it will be refined:

```python
predecessor = self.post_abs_trace[pred]
candidate = AEState(predecessor.raw.clone())
candidate.joinWith(other)
```

### Abstract domains

| Type | Common APIs |
|---|---|
| `pysvf.AbstractValue` | constructors, `getInterval()`, `getAddrs()`, `isInterval()`, `isAddr()`, `join_with()`, `equals()`, `clone()` |
| `pysvf.IntervalValue` | constructors, `top()`, `lb()`, `ub()`, `isBottom()`, `is_numeral()`, `is_zero()`, `getIntNumeral()`, arithmetic, `meet_with()` |
| `pysvf.AddressValue` | constructors, `insert()`, `hasIntersect()` |
| `pysvf.AbstractState` | `clone()`, `joinWith()`, `widening()`, `narrowing()`, equality, `load()`, `store()`, `clear()` |

Address handling uses `pysvf.NullMemAddr`,
`pysvf.AbstractState.isNullMem(addr)`,
`pysvf.AbstractState.isBlackHoleObjAddr(addr)`, and
`var.isConstNullPtrValVar()`. `AEState` also exposes the static address
predicates.

### WTO, calls, and summaries

| Area | APIs |
|---|---|
| WTO traversal | `self.func_to_wto[fun.getId()]`, `wto.components`, `ICFGWTONode.node/getICFGNode()`, `ICFGWTOCycle.head`, `ICFGWTOCycle.components` |
| Fixpoint control | `self.widen_delay`, `AEState.widening()`, `AEState.narrowing()`, state equality |
| Recursion | `call.getCaller()`, `self.inSameCallGraphSCC(caller, callee)` |
| Call dispatch | `getCalledFunction()`, `getCaller()`, `getArgument(index)`, `arg_size()`, `getRetICFGNode()`, `getActualRet()`, `pysvf.isExtCall(fun)` |
| Harness dispatch | `handleStubFunction(call)`, `handleCheckpointStubs(call)`, `updateStateOnCall(call_pe)` |

The solution's private helper names are examples of decomposition, not
required APIs. Students may organise the six features differently.

For external memory and string summaries, `self.buf_overflow_helper` is an
`AEReporter`:

| API | Meaning |
|---|---|
| `handleMemcpy(state, dst, src, length, start_idx)` | Copy modelled cells. `start_idx` is a destination element index; the byte length is scaled by destination element size. |
| `getStrlen(state, value)` | Return a length interval; if no positive length is derived (including unresolved or zero-length data), it falls back to `[0, max_field_limit]`. |
| `getGepObjAddrs(state, var_id, offset)` | Compute GEP addresses for an integer variable ID. |

### Checker metadata and reports

| API | Use |
|---|---|
| `self.svfir.getBaseObject(id)` | Resolve a PAG object to its base object. |
| `self.svfir.getGNode(id)` | Resolve a PAG node ID. |
| `base.isConstantByteSize()` | Test whether object byte size is known. |
| `base.getByteSizeOfObj()` | Read a known object byte size. |
| `base.isBlackHoleObj()` | Test for an unknown/black-hole object. |
| `state.getGepByteOffset(gep)` | Compute the current GEP's byte-offset interval. |
| `state.isFreedMem(addr)` | Test for use-after-free while checking dereferences. |
| `self.reportBufOverflow(node)` | Record a buffer-overflow finding. |
| `self.reportNullDeref(node)` | Record a null-dereference finding. |

`GepObjVar.getConstantFieldIdx()` is a field index, not a general accumulated
byte offset. Use `state.getGepByteOffset(gep)` and maintain any required
offset across GEP chains explicitly.

### Minimal transfer patterns

```python
state = self.getAEState(stmt.getICFGNode())

if state.inVarToValTable(rhs_id):
    state[lhs_id] = state[rhs_id]
```

```python
state[load.getLHSVarID()] = state.loadValue(load.getRHSVar())

value = state[store.getRHSVarID()]
state.storeValue(store.getLHSVar(), value)
```

```python
offset = state.getGepElementIndex(gep)
addresses = state.getGepObjAddrs(gep.getRHSVar(), offset)
state[gep.getLHSVarID()] = addresses
```

These examples show API ownership and call shapes only; the transfer,
feasibility, fixpoint, summary, and checker policies remain part of the
assignment.
