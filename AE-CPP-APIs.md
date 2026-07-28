# Essential API Documentation for Labs and Assignments


## Lab-Exercise-3


| API                                       | Introduction                                                                                          |
|-------------------------------------------|------------------------------------------------------------------------------------------------------|
| `getNodeID("variable")`                   | Retrieves the node ID of the specified variable.                                                      |
| `IntervalValue(lower, upper)`             | Creates an interval value.                                                                            |
| `AbstractValue::getInterval()`                  | Retrieves the interval value of the abstract state.                                                   |
| `AbstractValue::join_with(value)`         | Merges the current value with another value.                                                          |
| `getMemObjAddress("variable")`            | Retrieves the memory object address of the specified variable.                                        |
| `AddressValue(getMemObjAddress("variable"))` | Creates an address value initialized to the memory object address of the specified variable.        |
| `AEState::widening(state)`                | Performs widening on the given state.                                                                 |
| `AEState::narrowing(state)`               | Performs narrowing on the given state.                                                                |
| `AEState::joinWith(state)`                | Merges the current state with another state.                                                          |
| `AbstractValue::meet_with(value)`         | Performs an intersection operation between the current value and another value.                       |
| `getGepObjAddress("variable", offset)`    | Retrieves the GEP (GetElementPtr) object address of the specified variable with the given offset.     |
| `AEState::loadValue(varId)`               | Loads the abstract value from the variable ID's address.                                              |
| `AEState::storeValue(varId, val)`         | Stores the abstract value at the variable ID's address.                                               |
| `AEState::printAbstractState()` | Prints the abstract trace for debugging purposes.                               |

-----

#### `AEState::widening(state)`
- Perform widening on the current state with another state.

    For example,

    ```cpp
    void exampleWidening() {
        AEState as1, as2;
        NodeID a = getNodeID("a");
        as1[a] = IntervalValue(1, 5); // as1: a in [1, 5]
        as2[a] = IntervalValue(3, 10); // as2: a in [3, 10]
        AEState widenedState = as1.widening(as2); // widenedState: a in [1, +inf]
    }

    ```

    **Input:** `state` (an AEState)

    **Output:** Widened state (an AEState)

-----

#### `AEState::loadValue(varId)` and `AEState::storeValue(varId, val)`
- Load and store values associated with a variable ID.

    For example,

    ```cpp
    void exampleLoadValue() {
        AEState as;
        NodeID a = getNodeID("a");
        NodeID p = getNodeID("p");
        NodeID malloc = getNodeID("malloc");
        as[p] = AddressValue(getMemObjAddress("malloc"));
        as.storeValue(p, IntervalValue(42, 42)); // Store 42 at address p

        AbstractValue loadedValue = as.loadValue(p);

        std::cout << loadedValue.toString() << std::endl;
    }

    ```

    **Input:** `varId` (a NodeID), `val` (an AbstractValue)

    **Output:** Loaded value (an AbstractValue, can be Interval Value or Address Value)

-----

#### `AEState::printAbstractState()`
- Print the abstract trace for debugging purposes.

    For example,

    ```cpp

    void examplePrintAbstractState() {
        AEState as;
        NodeID a = getNodeID("a");
        NodeID b = getNodeID("b");

        as[a] = IntervalValue(1, 5); // a in [1, 5]
        as[b] = IntervalValue(3, 7); // b in [3, 7]

        as.printAbstractState(); // Print the abstract trace for debugging
    }

    ```

    **Input:** None

    **Output:** None (prints the abstract trace)

```
-----------Var and Value-----------
Var2(b)             :  Value: [3, 7]
Var1(a)             :  Value: [1, 5]
-----------------------------------------
```

-----

## Assignment-3

This section matches the current Assignment-3 skeleton. The authoritative
interfaces are in `Assignment-3/CPP/AEState.h`, `Assignment_3.h`,
`AEHelper.cpp`, and `AEReporter.h`.

### State ownership

Assignment 3 owns its abstract trace. It does not inherit from or delegate
state storage to SVF's `AbstractInterpretation`.

```cpp
Map<const ICFGNode*, AEState> preAbsTrace;
Map<const ICFGNode*, AEState> postAbsTrace;

AEState& getAEState(const ICFGNode* node);
```

- Each map value is an `AEState`, not a raw `AbstractState`.
- `getAEState(node)` returns the post-state and creates a default entry when
  necessary.
- `postAbsTrace` is a protected data member. It is indexed as
  `postAbsTrace[node]`; it is not called as `postAbsTrace()`.
- There is no `getAbsStateFromTrace()` API in Assignment 3.
- `AEState` contains one `AbstractState`. Use `raw()` only when an SVF domain
  operation specifically requires the underlying type.

`AEState` and `AbstractState` both have value semantics in C++. Copying either
one creates an independent state:

```cpp
AEState& current = getAEState(node);
AEState snapshot = current;
AbstractState rawSnapshot = current.raw();
```

### Feature-to-API map

| Feature | Main APIs |
|---|---|
| 1. Statement transfer | `SVFUtil::isa/dyn_cast/cast`, statement operand queries, `getAEState`, `AEState::operator[]`, value and memory helpers |
| 2. Predecessor merge and branch refinement | `ICFGNode::getInEdges`, `ICFGEdge::getSrcNode`, `IntraCFGEdge::getCondition`, `getSuccessorCondValue`, `joinWith`, interval `meet_with` |
| 3. Cycle and recursion fixpoint | `ICFGWTO`, `ICFGWTOComp`, `ICFGSingletonWTO`, `ICFGCycleWTO`, `Options::WidenDelay`, `widening`, `narrowing`, `ander->inSameCallGraphSCC` |
| 4. External-API summaries | `CallICFGNode` queries, `SVFUtil::isExtCall`, `loadValue`, `storeValue`, GEP helpers |
| 5. Buffer-overflow checker | `SVFIR::getBaseObject/getGNode`, `BaseObjVar` size metadata, `getGepByteOffset`, `reportBufOverflow` |
| 6. Null-dereference checker | null and black-hole address predicates, `AEState::isFreedMem`, pointer operands, `reportNullDeref` |

### `AEState` quick reference

#### Construction and raw-state access

| API | Meaning |
|---|---|
| `AEState()` | Construct an empty Assignment-3 state. |
| `AEState(const AbstractState& state)` | Copy a raw state into an `AEState`. |
| `AbstractState& raw()` / `const AbstractState& raw() const` | Access the contained raw state. |
| `operator AbstractState&()` | Pass an `AEState` to an API expecting an `AbstractState`. |
| `AEState& operator=(const AbstractState&)` | Copy a raw lattice result back into an `AEState`. |

#### Variables, objects, and memory

| API | Meaning |
|---|---|
| `state[varId]` | Read or update the `AbstractValue` associated with a `NodeID`. |
| `getAbsValue(var)` / `updateAbsValue(var, value)` | Read or update a `ValVar`, `ObjVar`, or general `SVFVar`. |
| `loadValue(pointer)` / `storeValue(pointer, value)` | Load or store through an abstract pointer (`ValVar*` or `NodeID`). |
| `load(addr)` / `store(addr, value)` | Access one virtual memory address directly. |
| `initObjVar(obj)` | Initialise an object variable in the state. |
| `getIDFromAddr(addr)` | Convert a virtual address to its PAG node ID. |
| `inVarToValTable(id)` / `inVarToAddrsTable(id)` | Test whether a variable has an interval/value or address entry. |
| `inAddrToValTable(id)` / `inAddrToAddrsTable(id)` | Test whether a memory location has a value or address entry. |
| `isFreedMem(addr)` | Test whether an abstract address denotes freed memory. |
| `getLocToVal()` | Read the location-to-abstract-value table. |

#### GEP and allocation helpers

| API | Meaning |
|---|---|
| `getGepElementIndex(gep)` | Compute the flattened element-index interval for a GEP. |
| `getGepByteOffset(gep)` | Compute the byte-offset interval for a GEP. |
| `getGepObjAddrs(pointer, offset)` | Materialise abstract GEP object addresses from a base pointer and element offset. |
| `getAllocaInstByteSize(addr)` | Compute the byte size represented by an `AddrStmt` allocation. |
| `getPointeeElement(object)` | Return the pointee element type for an object, when available. |

The `getElementIndex()` and `getByteOffset()` methods are aliases for
`getGepElementIndex()` and `getGepByteOffset()`.

#### Lattice and debugging operations

| API | Behaviour |
|---|---|
| `joinWith(other)` | Join `other` into this state in place. |
| `widening(other)` | Return a new raw `AbstractState`. |
| `narrowing(other)` | Return a new raw `AbstractState`. |
| `equals(other)` / `operator==` | Compare states. |
| `printAbstractState()` | Print this state for debugging. |

Widening and narrowing deliberately return raw `AbstractState` values. Assign
the result back to an `AEState` when updating a trace entry:

```cpp
AEState& headState = getAEState(head);
AbstractState next = headState.widening(candidate);
headState = next;
```

### `AbstractExecution` state facade

These pre-implemented member functions select the appropriate `AEState` for
an ICFG node:

| API | Meaning |
|---|---|
| `getAbsValue(var, node)` | Read a `ValVar`, `ObjVar`, or `SVFVar` from `node`'s post-state. |
| `updateAbsValue(var, value, node)` | Update a variable in `node`'s post-state. |
| `loadValue(pointer, node)` | Load through a `ValVar*` in `node`'s post-state. |
| `storeValue(pointer, value, node)` | Store through a `ValVar*` in `node`'s post-state. |
| `getGepObjAddrs(pointer, offset)` | Compute addresses using the pointer's ICFG node. |
| `getGepElementIndex(gep)` / `getGepByteOffset(gep)` | Compute GEP element and byte offsets using the statement's ICFG node. |
| `getAllocaInstByteSize(addr)` | Compute allocation size using the statement's ICFG node. |

You may instead obtain an `AEState&` once and call its methods directly:

```cpp
AEState& state = getAEState(stmt->getICFGNode());
AbstractValue value = state.loadValue(pointer);
state.storeValue(pointer, value);
```

### Statement and ICFG queries

Use `SVFUtil::isa<T>`, `SVFUtil::dyn_cast<T>`, and `SVFUtil::cast<T>` to test
and cast SVF objects.

| Statement | APIs used by Assignment 3 |
|---|---|
| `AddrStmt` | `getICFGNode`, `getLHSVarID`, `getRHSVar`, `getArrSize` |
| `CopyStmt` | `getICFGNode`, `getLHSVarID`, `getRHSVarID`, `getCopyKind`, `isValueCopy`, `isZext`, `isSext`, `isInt2Ptr`, `isPtr2Int`, `isBitcast` |
| `BinaryOPStmt` | `getResID`, `getOpVarID(index)`, `getOpcode` |
| `CmpStmt` | `getResID`, `getOpVarID(index)`, `getOpVar(index)`, `getPredicate` |
| `LoadStmt` | `getICFGNode`, `getLHSVarID`, `getRHSVarID`, `getRHSVar` |
| `StoreStmt` | `getICFGNode`, `getLHSVarID`, `getLHSVar`, `getRHSVarID` |
| `GepStmt` | `getICFGNode`, `getLHSVarID`, `getRHSVarID`, `getRHSVar`, `isConstantOffset`, constant/dynamic offset queries |
| `PhiStmt` | `getResID`, `getOpVarNum`, `getOpVarID(index)`, `getOpICFGNode(index)` |
| `CallPE` | `getResID`, `getOpVarNum`, `getOpVarID(index)`, `getOpCallICFGNode(index)` |
| `RetPE` | `getLHSVarID`, `getRHSVarID` |
| `SelectStmt` | `getResID`, `getCondition`, `getTrueValue`, `getFalseValue` |

`PhiStmt`, `CallPE`, and `SelectStmt` are multi-operand statements. Do not
assume that they use the two-operand `AssignStmt` interface.

For control flow and branch refinement:

| API | Meaning |
|---|---|
| `node->getInEdges()` | Enumerate predecessor edges. |
| `edge->getSrcNode()` | Obtain the predecessor node. |
| `IntraCFGEdge::getCondition()` | Obtain the branch condition, if any. |
| `IntraCFGEdge::getSuccessorCondValue()` | Obtain the edge's branch/switch value. |
| `condition->getInEdges()` | Find statements defining a condition variable. |
| `icfg->getICFGEdge(src, dst, kind)` | Query a specific ICFG edge when checking path feasibility. |

When reading a predecessor state, check whether the entry exists before
indexing the map if a missing entry should not create a new state:

```cpp
if (postAbsTrace.count(pred) != 0) {
    AEState predecessor = postAbsTrace.at(pred);
    // Merge or refine the independent copy.
}
```

### Abstract domains

| Type | Common APIs |
|---|---|
| `AbstractValue` | constructors, `getInterval`, `getAddrs`, `isInterval`, `isAddr`, `join_with`, `equals` |
| `IntervalValue` | constructors, `top`, `lb`, `ub`, `isBottom`, `is_numeral`, `is_zero`, `getIntNumeral`, arithmetic operators, `meet_with` |
| `AddressValue` | constructors, `insert`, `hasIntersect` |
| `AbstractState` | `joinWith`, `widening`, `narrowing`, `equals`, `operator==`, `load`, `store`, `clear` |

Important address constants and predicates include `IRGraph::NullPtr`,
`NullMemAddr`, `AbstractState::isNullMem(addr)`,
`AbstractState::isBlackHoleObjAddr(addr)`,
`AbstractState::isVirtualMemAddress(addr)`, and
`AbstractState::getVirtualMemAddress(id)`.

### WTO, calls, and summaries

| Area | APIs |
|---|---|
| WTO traversal | `funcToWTO`, `ICFGWTO::getWTOComponents`, `ICFGSingletonWTO::getICFGNode`, `ICFGCycleWTO::head`, `ICFGCycleWTO::getWTOComponents` |
| Fixpoint control | `Options::WidenDelay`, `AEState::widening`, `AEState::narrowing`, state equality |
| Recursion | `CallICFGNode::getCaller`, `ander->inSameCallGraphSCC(caller, callee)` |
| Call dispatch | `getCalledFunction`, `getCaller`, `getArgument(index)`, `arg_size`, `getRetICFGNode`, `RetICFGNode::getActualRet`, `SVFUtil::isExtCall` |
| Harness dispatch | `handleStubFunctions`, `handleCheckpointStubs`, `updateStateOnCall` |

`isExternalCallForAssignment()` is supplied by the harness, but ordinary
external-call routing can be tested with `SVFUtil::isExtCall(function)`.

The helper names added privately by a complete solution are implementation
choices, not required APIs. Students may decompose the six features
differently.

### Checker metadata and reports

| API | Use |
|---|---|
| `svfir->getBaseObject(id)` | Resolve a PAG object to its base object. |
| `svfir->getGNode(id)` | Resolve a PAG node ID. |
| `BaseObjVar::isConstantByteSize()` | Test whether an object's byte size is known. |
| `BaseObjVar::getByteSizeOfObj()` | Read the known object byte size. |
| `BaseObjVar::isBlackHoleObj()` | Test for an unknown/black-hole object. |
| `getGepByteOffset(gep)` | Compute the current GEP's byte-offset interval. |
| `AEState::isFreedMem(addr)` | Test for use-after-free while checking dereferences. |
| `reportBufOverflow(node)` | Record a buffer-overflow finding. |
| `reportNullDeref(node)` | Record a null-dereference finding. |

`GepObjVar::getConstantFieldIdx()` is a field index, not a general accumulated
byte offset. Use `getGepByteOffset()` and maintain any required offset across
GEP chains explicitly.

### Minimal transfer patterns

```cpp
const ICFGNode* node = stmt->getICFGNode();
AEState& state = getAEState(node);

if (state.inVarToValTable(rhsId))
    state[lhsId] = state[rhsId];
```

```cpp
const ValVar* loadPointer = SVFUtil::cast<ValVar>(load->getRHSVar());
AbstractValue loaded = state.loadValue(loadPointer);
state[load->getLHSVarID()] = loaded;

AbstractValue stored = state[store->getRHSVarID()];
const ValVar* storePointer = SVFUtil::cast<ValVar>(store->getLHSVar());
state.storeValue(storePointer, stored);
```

```cpp
IntervalValue offset = state.getGepElementIndex(gep);
const ValVar* base = SVFUtil::cast<ValVar>(gep->getRHSVar());
AddressValue addresses = state.getGepObjAddrs(base, offset);
state[gep->getLHSVarID()] = addresses;
```

These examples show API ownership and call shapes only; the transfer,
feasibility, fixpoint, summary, and checker policies remain part of the
assignment.
