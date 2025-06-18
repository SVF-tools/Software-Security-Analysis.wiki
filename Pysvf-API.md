# pysvf API Documentation

## Global Variables

- `BIN_DIR: str`
- `CURRENT_DIR: str`
- `SVF_DIR: str`
- `LLVM_DIR: str`
- `EXTAPI_BC_PATH: str`
- `Z3_DIR: str`

## Functions

### `run_tool`

```python
def run_tool(tool_name: str, args: List[str]) -> None
```

- **Description**: Executes a specified tool with given arguments.

## Classes

### `ICFGNode`

| Method | Description |
|--------|-------------|
| `toString()` | Get the string representation of the ICFG node. |
| `getId()` | Get the ID of the ICFG node. |
| `getFun()` | Get the function that the ICFG node belongs to. |
| `getBB()` | Get the basic block that the ICFG node belongs to. |
| `getSvfStmts()` | Get the SVF statements associated with the ICFG node. |
| `asFunEntry()` | Downcast to `FunEntryICFGNode`. |
| `asFunExit()` | Downcast to `FunExitICFGNode`. |
| `asCall()` | Downcast to `CallICFGNode`. |
| `asRet()` | Downcast to `RetICFGNode`. |
| `isFunEntry()` | Check if the ICFG node is a function entry node. |
| `isFunExit()` | Check if the ICFG node is a function exit node. |
| `isCall()` | Check if the ICFG node is a function call node. |
| `isRet()` | Check if the ICFG node is a function return node. |
| `getOutEdges()` | Get the out edges of the ICFG node. |
| `getInEdges()` | Get the in edges of the ICFG node. |

### `CallICFGNode`

| Method | Description |
|--------|-------------|
| `getCaller()` | Get the caller function. |
| `getCalledFunction()` | Get the called function. |
| `getActualParms()` | Get the actual parameters of the call. |
| `getArgument(idx)` | Get the argument of the call at the given index. |
| `addActualParms(parm)` | Add an actual parameter to the call. |
| `isVarArg()` | Check if the call is a vararg call. |
| `isVirtualCall()` | Check if the call is a virtual call. |
| `getRetICFGNode()` | Get the return node associated with this call. |

### `RetICFGNode`

| Method | Description |
|--------|-------------|
| `getActualRet()` | Get the actual return value. |
| `addActualRet(ret)` | Add an actual return value. |
| `getCallICFGNode()` | Get the call node associated with this return. |

### `ICFGEdge`

| Method | Description |
|--------|-------------|
| `toString()` | Get the string representation of the ICFG edge. |
| `isCfgEdge()` | Check if the edge is a CFG edge. |
| `isCallCfgEdge()` | Check if the edge is a call CFG edge. |
| `isRetCfgEdge()` | Check if the edge is a return CFG edge. |
| `isIntraCfgEdge()` | Check if the edge is an intra CFG edge. |
| `getSrcNode()` | Get the source node of the edge. |
| `getDstNode()` | Get the destination node of the edge. |
| `asIntraCfgEdge()` | Downcast to `IntraCFGEdge`. |
| `asCallCfgEdge()` | Downcast to `CallCFGEdge`. |
| `asRetCfgEdge()` | Downcast to `RetCFGEdge`. |

### `IntraCFGEdge`

| Method | Description |
|--------|-------------|
| `getCondition()` | Returns the branch condition variable of the edge. |
| `getSuccessorCondValue()` | Returns the actual condition value when the branch is executed. |

### `CallCFGEdge`

| Method | Description |
|--------|-------------|
| `getCallPEs()` | Get the call parameter expressions. |

### `RetCFGEdge`

| Method | Description |
|--------|-------------|
| `getRetPE()` | Get the return parameter expression. |

### `SVFVar`

| Method | Description |
|--------|-------------|
| `getName()` | Get the name of the SVF variable. |
| `getId()` | Get the ID of the SVF variable. |
| `isPointer()` | Check if the SVF variable is a pointer. |
| `isConstDataOrAggDataButNotNullPtr()` | Check if the SVF variable is const data or agg data but not a null pointer. |
| `isIsolatedNode()` | Check if the SVF variable is an isolated node. |
| `getValueName()` | Get the value name of the SVF variable. |
| `getFunction()` | Get the function that the SVF variable belongs to. |
| `ptrInUncalledFunction()` | Check if the pointer is in an uncalled function. |
| `isConstDataOrAggData()` | Check if the SVF variable is const data or agg data. |
| `toString()` | Get the string representation of the SVF variable. |

### `SVFStmt`

| Method | Description |
|--------|-------------|
| `toString()` | Get the string representation of the SVF statement. |
| `getEdgeId()` | Get the ID of the SVF statement. |
| `getIcfgNode()` | Get the ICFG node that the SVF statement belongs to. |
| `getValue()` | Get the value of the SVF statement. |
| `getBB()` | Get the basic block that the SVF statement belongs to. |
| `isAddrStmt()` | Check if the SVF statement is an address statement. |
| `isCopyStmt()` | Check if the SVF statement is a copy statement. |
| `isStoreStmt()` | Check if the SVF statement is a store statement. |
| `isLoadStmt()` | Check if the SVF statement is a load statement. |
| `isCallPE()` | Check if the SVF statement is a call PE. |
| `isRetPE()` | Check if the SVF statement is a return PE. |
| `isGepStmt()` | Check if the SVF statement is a GEP statement. |
| `isPhiStmt()` | Check if the SVF statement is a phi statement. |
| `isSelectStmt()` | Check if the SVF statement is a select statement. |
| `isCmpStmt()` | Check if the SVF statement is a compare statement. |
| `isBinaryOpStmt()` | Check if the SVF statement is a binary operation statement. |
| `isUnaryOpStmt()` | Check if the SVF statement is a unary operation statement. |
| `isBranchStmt()` | Check if the SVF statement is a branch statement. |
| `asAddrStmt()` | Downcast the SVF statement to an address statement. |
| `asCopyStmt()` | Downcast the SVF statement to a copy statement. |
| `asStoreStmt()` | Downcast the SVF statement to a store statement. |
| `asLoadStmt()` | Downcast the SVF statement to a load statement. |
| `asCallPE()` | Downcast the SVF statement to a call PE. |
| `asRetPE()` | Downcast the SVF statement to a return PE. |
| `asGepStmt()` | Downcast the SVF statement to a GEP statement. |
| `asPhiStmt()` | Downcast the SVF statement to a phi statement. |
| `asSelectStmt()` | Downcast the SVF statement to a select statement. |
| `asCmpStmt()` | Downcast the SVF statement to a compare statement. |
| `asBinaryOpStmt()` | Downcast the SVF statement to a binary operation statement. |
| `asUnaryOpStmt()` | Downcast the SVF statement to a unary operation statement. |
| `asBranchStmt()` | Downcast the SVF statement to a branch statement. |
| `asBinaryOpStmt()` | Downcast the SVF statement to a binary operation statement. |
| `asPhiStmt()` | Downcast the SVF statement to a phi statement. |

## Additional Classes and Methods

### `CallGraphNode`

| Method | Description |
|--------|-------------|
| `getFunction()` | Get the function of the call graph node. |
| `getId()` | Get the ID of the call graph node. |
| `getName()` | Get the name of the function. |
| `getInEdges()` | Get incoming edges of this node. |
| `getOutEdges()` | Get outgoing edges of this node. |
| `isReachableFromProgEntry()` | Check if this function is reachable from program entry. |
| `toString()` | Get string representation of this node. |

### `CallGraphEdge`

| Method | Description |
|--------|-------------|
| `getSrcNode()` | Get the source node of the call graph edge. |
| `getDstNode()` | Get the destination node of the call graph edge. |
| `getCallSite()` | Get the call site of the call graph edge. |
| `getCallSiteId()` | Get the call site ID. |
| `getSrcId()` | Get source node ID. |
| `getDstId()` | Get destination node ID. |
| `getDirectCalls()` | Get direct call ICFG nodes. |
| `getIndirectCalls()` | Get indirect call ICFG nodes. |
| `isDirectCallEdge()` | Check if this is a direct call edge. |
| `isIndirectCallEdge()` | Check if this is an indirect call edge. |
| `toString()` | Get string representation. |

### `CallGraph`

| Method | Description |
|--------|-------------|
| `getGNode(id: int)` | Get the call graph node by ID. |
| `dump()` | Dump the call graph to console. |
| `view()` | View the call graph (opens visualization). |
| `getCallGraphNode(fun: "SVFFunction")` | Get the call graph node for the given function. |
| `getCallGraphNodeById(id: int)` | Get the call graph node by ID. |
| `getCallGraphNodeByName(name: str)` | Get the call graph node by function name. |
| `getNodes()` | Get all nodes in this call graph. |
| `isReachableBetweenFunctions(src: "SVFFunction", dst: "SVFFunction")` | Check if there's a path between two functions. |

### `SVFIR`

| Method | Description |
|--------|-------------|
| `getIcfg()` | Get the ICFG of the SVFIR. |
| `getCallSites()` | Get the call sites of the SVFIR. |
| `getPagNodeNum()` | Get the number of PAG nodes. |
| `getCallGraph()` | Get the call graph of the SVFIR. |
| `getBaseObject(id: int)` | Get the base object with the given ID. |
| `getGnode(id: int)` | Get the SVFVar with the given ID. |
| `getGepObjVar(id: int, offset: int)` | Get the GEP object variable ID. |
| `getNumOfFlattenElements(T: SVFType)` | Get the number of flattened elements. |
| `getFlattenedElemIdx(T: SVFType, origId: int)` | Get the flattened element index. |
| `getFunObjVar(fun_name: str)` | Get the function object variable with the given name. |
| `getFunRet(fun: FunObjVar)` | Get the function return value. |


### `ICFGWTOCycle`

| Method | Description |
|--------|-------------|
| `head` | The head node of the cycle. |
| `components` | The components of the cycle. |

### `AbstractState`

| Method | Description |
|--------|-------------|
| `isAddr(var_id: int)` | Checks if a variable is an address. |
| `getElementIndex(gep: pysvf.GepStmt)` | Gets the element index for a GEP statement. |
| `getGepObjAddrs(rhs: int, offset: IntervalValue)` | Gets the GEP object addresses. |
| `storeValue(lhs: int, val: AbstractValue)` | Stores a value in the abstract state. |
| `loadValue(rhs: int)` | Loads a value from the abstract state. |
| `widening(current_as: AbstractState)` | Performs widening on the abstract state. |
| `narrowing(current_as: AbstractState)` | Performs narrowing on the abstract state. |

### `AbstractValue`

| Method                            | Description |
|-----------------------------------|-------------|
| `joinWith(other: AbstractValue)` | Joins the current value with another abstract value. |
| `meetWith(other: AbstractValue)` | meets the current value with another abstract value. |
|`narrowWith(other: AbstractValue)` | Narrows the current value with another abstract value. |
| `widenWith(other: AbstractValue)` | Widens the current value with another abstract value. |

### `IntervalValue`

| Method | Description |
|--------|-------------|
| `top()` | Returns the top interval value. |
| `ub()` | Returns the upper bound of the interval. |

### `BufOverflowHelper`

| Method | Description |
|--------|-------------|
| `updateGepObjOffsetFromBase(lhs_addrs, rhs_addrs, byte_offset)` | Updates the GEP object offset from the base. |
| `reportBufOverflow(node: pysvf.ICFGNode, msg: str)` | Reports a buffer overflow. |
| `getStrlen(abstract_state: AbstractState, arg)` | Gets the string length for a given argument. |



### `Worklist operations`

In class `AndersenPTA` in [Assignment_1_Helper.py](https://github.com/SVF-tools/Software-Security-Analysis/blob/main/Assignment-1/Python/Assignment_1_Helper.py#L3)
|Members|Meanings|
|------|------------------------------------------|
|isWorklistEmpty()| return true if the worklist is empty|
|popFromWorklist()| return a node identifier from the worklist and remove it from the worklist|
|pushIntoWorklist(NodeID id) | push/add a node into worklist|


### `Points-to Set Operations`

The following operations can be used for every pointer analysis implementation (e.g., [AndersenPTA](https://github.com/SVF-tools/Software-Security-Analysis/blob/main/Assignment-1/Python/Assignment_1_Helper.py#L28)).

A points-to set, denoted as `pts(ptr)`, in SVF is a mapping from pointer `ptr` to a set containing objects that `ptr` points to. Note that both the `ptr` and the objects are referred to as identifiers (`NodeID` type).

| Method | Description |
|--------|-------------|
| `addPts(id: int, ptd: int) ` | Add `ptd` into the points-to set of `id`; returns `True` if the points-to set of `id` is changed. |
| `unionPts(id: int, ptd: int) ` | Union the points-to set of `ptd` into that of `id`; returns `True` if the points-to set of `id` is changed after the union. |
| `getPts(id: int) ` | Return the points-to set of `id`. |
| `dumpPts(self, id: int, pts: 'PointsTo')` | print out the points-to set of ptr | 

### `Alias Relations`
Two pointers (SVFVars) are aliases if their points-to sets share common object(s) determined by points-to analysis (e.g., [AndersenPTA](https://github.com/SVF-tools/Software-Security-Analysis/blob/main/Assignment-1/Python/Assignment_1_Helper.py#L59))

| Python API | Description |
|------------|-------------|
| `alias(node1_id, node2_id)` | Returns true if the two pointers `node1_id` and `node2_id` are aliases |


## `ConstraintGraph`, `ConstraintNode`, `ConstraintEdge`


| Method | Description |
|------------|-------------|
| `consCG.getConstraintNode(node_id)` | Returns the ConstraintNode based on its identifier |
| `consCG.hasEdge(src_node, dst_node, edge_kind)` | Returns true if the edge exists on the constraint graph, e.g., `hasEdge(src, dst, ConstraintEdge.Copy)` |
| `node.getAddrInEdges()` | Returns all incoming address constraint edges (AddrCGEdge) of this node |
| `node.getAddrOutEdges()` | Returns all outgoing address constraint edges (AddrCGEdge) of this node |
| `node.getStoreInEdges()` | Returns all incoming store constraint edges (StoreCGEdge) of this node |
| `node.getStoreOutEdges()` | Returns all outgoing store constraint edges (StoreCGEdge) of this node |
| `node.getLoadInEdges()` | Returns all incoming load constraint edges (LoadCGEdge) of this node |
| `node.getLoadOutEdges()` | Returns all outgoing load constraint edges (LoadCGEdge) of this node |
| `node.getCopyInEdges()` | Returns all incoming copy constraint edges of this node |
| `node.getCopyOutEdges()` | Returns all outgoing copy constraint edges of this node |
| `node.getGepInEdges()` | Returns all incoming gep (field access) constraint edges of this node |
| `node.getGepOutEdges()` | Returns all outgoing gep (field access) constraint edges of this node |
| `edge.getSrcID()` | Returns the source node id of this edge |
| `edge.getDstID()` | Returns the target node id of this edge |
| `edge.getSrcNode()` | Returns the source node of this edge |
| `edge.getDstNode()` | Returns the target node of this edge |
| `ander_base.addCopyEdge(src_id, dst_id)` | Adds a copy constraint edge (CopyCGEdge) from a source to a target node; returns true if added successfully |
| `consCG.addCopyCGEdge(src_id, dst_id)` | Adds a copy constraint edge (CopyCGEdge) from a source to a target node; returns true if added successfully |
| `pysvf.NormalGepCGEdge` | A subclass of ConstraintEdge which represents the field access of a struct object (Note: VariantGEPEdge as a subclass of GepCGEdge is used to model pointer arithmetic for field access in C. You don't need to handle VariantGEP in this assignment) |
| `edge.getConstantFieldIdx()` | Returns the field idx when accessing a struct field |
| `consCG.getGepObjVar(obj_id, field_idx)` | Returns the field object given a field index |


----

### Iterating Constraint Nodes
To iterate through every constraint node on the graph:

```python
# Iterate through all nodes in the constraint graph
for node in consCG.getNodes():
    # node is a ConstraintNode object
    # Process the node as needed
    pass
```

----
### ConstraintGraph.getGepObjVar
- Given an object `o` and a NormalGepCGEdge `gepEdge`, we could get the field object `fldObj` via the following code sample.

   ```
    fldObj = consCG.getGepObjVar(o, gepEdge.getConstantFieldIdx());
   ```

----- 

### ICFGNode.toString()

- Get the string representation of the ICFG node

**Output Sample:**

```plaintext
<bound method PyCapsule.to_string of <pysvf.pysvf.FunExitICFGNode object at 0x7f4cd2f68a30>>
```





---

### Downcasting to a Specific Subclass

In scenarios where you need to **downcast** an object to a specific subclass, it's important to first ensure that the object is an instance of that subclass. The following example demonstrates this process(assume that `edge` if an `ICFGEdge`):

## Example in Python:

```python
if edge.isCallCfgEdge():
    callEdge = edge.asCallCfgEdge()
```
