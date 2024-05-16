# APIs for Lab-Exercise-3 and Assignment-3.

## AbstractExecutionMgr

### `NodeID getNodeID(std::string name)`

This function is used in Lab3 to declare a variable. For instance, for `int a`, you can declare a variable using `NodeID a_id = getNodeID("a")`.
- **Returns:** A `NodeID` (Integer), which will be the ID of the variable `a` in `AbstractState`.

### `unsigned int getMemObjAddress(std::string name)`

This function retrieves the address of a variable. Under the framework of abstract interpretation, memory addresses are virtual. Our computation method is `0x7F000000 + NodeID`. For example, if `getNodeID("a")` returns 1, then `getMemObjAddress("a")` would return `0x7F000001`.

## IntervalValue

### `IntervalValue(int lb, int ub)`

This function creates an `IntervalValue`, which is a type of `AbstractValue` (another type is `AddressValue`). Here, `lb` is the lower bound and `ub` is the upper bound. These typically represent the range of an integer type value.

### `SVFIR::getBaseObjVar(NodeID)`
Return the base object (e.g., entire array) given one of its elements. This is useful when trying to get the size of an allocated array when handling a GepStmt.

## AddressValue

### `AddressValue()`
### `AddressValue(NodeID addr)`
### `AddressValue(Set<NodeID> addrs)`

These functions create an `AddressValue`, another type of `AbstractValue`. They store the address of objects pointed to by pointer variables. For example, if `int *a = &p` and `p`'s `NodeID` is 1 while `a`'s `NodeID` is 2, then on `AbstractTrace`, `a` corresponds to an `AddressValue` whose address is `0x7F000000 + 1`.

## AbstractValue

### `void join_with(AbstractValue& val)`
### `void IntervalValue::join_with(IntervalValue& val)`
### `void AddressValue::join_with(AddressValue& val)`

This function merges two values into a larger value. For example, if `a` is [1,3] and `b` is [2,4], then `a.join_with(b)` will incorporate the value of `b` into `a`, resulting in `a` being [1,4].
For addresses, two sets of addresses will be merged.

## AbstractState

### `void join_with(AbstractState& as)`

This function merges two `AbstractStates` together. Each `AbstractValue` tries to merge with another `AbstractValue` with the same ID.


### `AbstractValue &load(u32_t addr)`

This function takes an address (a value greater than `0x7F000000`) and returns the `AbstractValue` associated with that address. The returned value might be an `IntervalValue`, for example:
In the code `int* a = malloc(); *a = 5; int p = *a;`, at the `int p = *a;` line, there will be a `load` instruction. The result of this `load` is an `IntervalValue` representing the interval `[5,5]`. The result could also be an `AddressValue`, if it involves dereferencing a multi-level pointer.

### `void store(u32_t addr, AbstractValue val)`

This function takes an address (a value greater than `0x7F000000`) and an `AbstractValue` and stores the value at the specified address in `AbstractState`. The value might be an `IntervalValue`, for example, in `int* a = malloc(int); *a = 5;`, at the `*a = 5;` line, there is a `store` instruction where the `IntervalValue` `[5,5]` is stored at the address associated with `a` in `AbstractState`. It could also be an `AddressValue`, in which case `addr` would be a pointer to a pointer.


# APIs may be used in Assignment-3

## SVF::AbstractState

### `unsigned int getByteOffset(const GepStmt* gep)`

Reads a `GepStmt` and outputs the byte offset specified by this GepStmt. For example, `int arr[10]; arr[5] = 1;` will have a GepStmt related to `arr[5]`, and `getByteOffset` would return `4 * 5 = 20`.

### `AbstractState getAbsState(const ICFGNode* node)`

To understand this function, one must first be familiar with ICFG. It retrieves the `AbstractState` that was last analyzed at this `ICFGNode`.

### `NodeID getInternalID(addr)`

Reads an address, such as `0x7F000001`, strips the prefix `0x7F000000`, and returns the NodeID part.

## SVF::SVFIR

### `NodeID getGepObjAddress(AbstractState& as, u32_t pointer, APOffset offset)

Takes an AbstractState `as`, a `NodeID` and an offset. For instance, for `int arr[10]; arr[5] = 1`, where `id` is the NodeID corresponding to the `arr` array and `ap` is the index `5`, it returns a NodeID representing the address of `arr[5]`.
e.g. if the NodeId of `arr[5]` is 8, the address is 0x7F000008.

## AbstractInterpretation

### `size_t getAllocaInstByteSize(const AddrStmt* stmt)`

Reads an `AddrStmt` and outputs the byte size associated with it. For example, for `int arr[10]`, which corresponds to an `AddrStmt`, it returns `10 * 4 = 40 Bytes`.


### `bool propagateStateIfFeasible(const ICFGNode* curNode)`

This function is typically used when visiting a new ICFGNode and needs to merge the `AbstractState` from preceding ICFGNodes. If it returns `True`, it indicates that the preceding `AbstractState` is valid. If `False`, it suggests that the preceding node cannot provide valid information, often due to the node not being analyzed or because the path from the preceding node to the current node includes an unsolvable branch decision (e.g., `if(true) {} else { // ICFG Node here is infeasible since the condition is always true}`).

### `bool isFixPointAfterWidening(const ICFGNode* cycle_head, AbstractState& pre_as)`

Given the cycle head node of a loop (usually the node entering the loop) and the last `AbstractState pre_as` that was run at this location, this function performs a widening operation with `pre_as` and the current `AbstractState` recorded in `AbstractTrace`. If the `AbstractState` continues to increase after widening (not reaching a fixpoint), it returns `false`; otherwise, it is considered to have reached a fixpoint and returns `true`. The widened `AbstractState` is saved in `_postAbsTrace[cycle_head]`, meaning `getAbsState(cycle_head)` retrieves the widened `AbstractState`.