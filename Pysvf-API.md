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
| `to_string()` | Get the string representation of the ICFG node. |
| `get_id()` | Get the ID of the ICFG node. |
| `get_fun()` | Get the function that the ICFG node belongs to. |
| `get_bb()` | Get the basic block that the ICFG node belongs to. |
| `get_svf_stmts()` | Get the SVF statements associated with the ICFG node. |
| `as_fun_entry()` | Downcast to `FunEntryICFGNode`. |
| `as_fun_exit()` | Downcast to `FunExitICFGNode`. |
| `as_call()` | Downcast to `CallICFGNode`. |
| `as_ret()` | Downcast to `RetICFGNode`. |
| `is_fun_entry()` | Check if the ICFG node is a function entry node. |
| `is_fun_exit()` | Check if the ICFG node is a function exit node. |
| `is_call()` | Check if the ICFG node is a function call node. |
| `is_ret()` | Check if the ICFG node is a function return node. |
| `get_out_edges()` | Get the out edges of the ICFG node. |
| `get_in_edges()` | Get the in edges of the ICFG node. |

### `ICFGEdge`

| Method | Description |
|--------|-------------|
| `to_string()` | Get the string representation of the ICFG edge. |
| `is_cfg_edge()` | Check if the edge is a CFG edge. |
| `is_call_cfg_edge()` | Check if the edge is a call CFG edge. |
| `is_ret_cfg_edge()` | Check if the edge is a return CFG edge. |
| `is_intra_cfg_edge()` | Check if the edge is an intra CFG edge. |
| `get_src()` | Get the source node of the edge. |
| `get_dst()` | Get the destination node of the edge. |
| `as_intra_cfg_edge()` | Downcast to `IntraCFGEdge`. |
| `as_call_cfg_edge()` | Downcast to `CallCFGEdge`. |
| `as_ret_cfg_edge()` | Downcast to `RetCFGEdge`. |

### `IntraCFGEdge`

| Method | Description |
|--------|-------------|
| `get_condition()` | Returns the branch condition variable of the edge. |
| `get_successor_cond_value()` | Returns the actual condition value when the branch is executed. |

### `CallCFGEdge`

| Method | Description |
|--------|-------------|
| `get_call_pes()` | Get the call parameter expressions. |

### `RetCFGEdge`

| Method | Description |
|--------|-------------|
| `get_ret_pe()` | Get the return parameter expression. |

### `SVFVar`

| Method | Description |
|--------|-------------|
| `get_name()` | Get the name of the SVF variable. |
| `get_id()` | Get the ID of the SVF variable. |
| `is_pointer()` | Check if the SVF variable is a pointer. |
| `is_const_data_or_agg_data_but_not_null_ptr()` | Check if the SVF variable is const data or agg data but not a null pointer. |
| `is_isolated_node()` | Check if the SVF variable is an isolated node. |
| `get_value_name()` | Get the value name of the SVF variable. |
| `get_function()` | Get the function that the SVF variable belongs to. |
| `ptr_in_uncalled_function()` | Check if the pointer is in an uncalled function. |
| `is_const_data_or_agg_data()` | Check if the SVF variable is const data or agg data. |
| `to_string()` | Get the string representation of the SVF variable. |

### `SVFStmt`

| Method | Description |
|--------|-------------|
| `to_string()` | Get the string representation of the SVF statement. |
| `get_edge_id()` | Get the ID of the SVF statement. |
| `get_icfg_node()` | Get the ICFG node that the SVF statement belongs to. |
| `get_value()` | Get the value of the SVF statement. |
| `get_bb()` | Get the basic block that the SVF statement belongs to. |
| `is_addr_stmt()` | Check if the SVF statement is an address statement. |
| `is_copy_stmt()` | Check if the SVF statement is a copy statement. |
| `is_store_stmt()` | Check if the SVF statement is a store statement. |
| `is_load_stmt()` | Check if the SVF statement is a load statement. |
| `is_call_pe()` | Check if the SVF statement is a call PE. |
| `is_ret_pe()` | Check if the SVF statement is a return PE. |
| `is_gep_stmt()` | Check if the SVF statement is a GEP statement. |
| `is_phi_stmt()` | Check if the SVF statement is a phi statement. |
| `is_select_stmt()` | Check if the SVF statement is a select statement. |
| `is_cmp_stmt()` | Check if the SVF statement is a compare statement. |
| `is_binary_op_stmt()` | Check if the SVF statement is a binary operation statement. |
| `is_unary_op_stmt()` | Check if the SVF statement is a unary operation statement. |
| `is_branch_stmt()` | Check if the SVF statement is a branch statement. |
| `as_addr_stmt()` | Downcast the SVF statement to an address statement. |
| `as_copy_stmt()` | Downcast the SVF statement to a copy statement. |
| `as_store_stmt()` | Downcast the SVF statement to a store statement. |
| `as_load_stmt()` | Downcast the SVF statement to a load statement. |
| `as_call_pe()` | Downcast the SVF statement to a call PE. |
| `as_ret_pe()` | Downcast the SVF statement to a return PE. |
| `as_gep_stmt()` | Downcast the SVF statement to a GEP statement. |
| `as_phi_stmt()` | Downcast the SVF statement to a phi statement. |
| `as_select_stmt()` | Downcast the SVF statement to a select statement. |
| `as_cmp_stmt()` | Downcast the SVF statement to a compare statement. |
| `as_binary_op_stmt()` | Downcast the SVF statement to a binary operation statement. |
| `as_unary_op_stmt()` | Downcast the SVF statement to a unary operation statement. |
| `as_branch_stmt()` | Downcast the SVF statement to a branch statement. |
| `as_binary_op_stmt()` | Downcast the SVF statement to a binary operation statement. |
| `as_phi_stmt()` | Downcast the SVF statement to a phi statement. |

## Additional Classes and Methods

### `CallGraphNode`

| Method | Description |
|--------|-------------|
| `get_function()` | Get the function of the call graph node. |
| `get_id()` | Get the ID of the call graph node. |
| `get_name()` | Get the name of the function. |
| `get_in_edges()` | Get incoming edges of this node. |
| `get_out_edges()` | Get outgoing edges of this node. |
| `is_reachable_from_prog_entry()` | Check if this function is reachable from program entry. |
| `to_string()` | Get string representation of this node. |

### `CallGraphEdge`

| Method | Description |
|--------|-------------|
| `get_src()` | Get the source node of the call graph edge. |
| `get_dst()` | Get the destination node of the call graph edge. |
| `get_call_site()` | Get the call site of the call graph edge. |
| `get_call_site_id()` | Get the call site ID. |
| `get_src_id()` | Get source node ID. |
| `get_dst_id()` | Get destination node ID. |
| `get_direct_calls()` | Get direct call ICFG nodes. |
| `get_indirect_calls()` | Get indirect call ICFG nodes. |
| `is_direct_call_edge()` | Check if this is a direct call edge. |
| `is_indirect_call_edge()` | Check if this is an indirect call edge. |
| `to_string()` | Get string representation. |

### `CallGraph`

| Method | Description |
|--------|-------------|
| `get_gnode(id: int)` | Get the call graph node by ID. |
| `dump()` | Dump the call graph to console. |
| `view()` | View the call graph (opens visualization). |
| `get_call_graph_node(fun: "SVFFunction")` | Get the call graph node for the given function. |
| `get_call_graph_node_by_id(id: int)` | Get the call graph node by ID. |
| `get_call_graph_node_by_name(name: str)` | Get the call graph node by function name. |
| `get_nodes()` | Get all nodes in this call graph. |
| `is_reachable_between_functions(src: "SVFFunction", dst: "SVFFunction")` | Check if there's a path between two functions. |

### `SVFIR`

| Method | Description |
|--------|-------------|
| `get_icfg()` | Get the ICFG of the SVFIR. |
| `get_call_sites()` | Get the call sites of the SVFIR. |
| `get_pag_node_num()` | Get the number of PAG nodes. |
| `get_call_graph()` | Get the call graph of the SVFIR. |
| `get_base_object(id: int)` | Get the base object with the given ID. |
| `get_gnode(id: int)` | Get the SVFVar with the given ID. |
| `get_gep_obj_var(id: int, offset: int)` | Get the GEP object variable ID. |
| `get_num_of_flatten_elements(T: SVFType)` | Get the number of flattened elements. |
| `get_flattened_elem_idx(T: SVFType, origId: int)` | Get the flattened element index. |
| `get_fun_obj_var(fun_name: str)` | Get the function object variable with the given name. |
| `get_fun_ret(fun: FunObjVar)` | Get the function return value. |



### `Points-to Set Operations`

The following operations can be used for every pointer analysis implementation (e.g., AndersenBase).

A points-to set, denoted as `pts(ptr)`, in SVF is a mapping from pointer `ptr` to a set containing objects that `ptr` points to. Note that both the `ptr` and the objects are referred to as identifiers (`NodeID` type).

| Method | Description |
|--------|-------------|
| `add_pts(id: int, ptd: int) ` | Add `ptd` into the points-to set of `id`; returns `True` if the points-to set of `id` is changed. |
| `union_pts(id: int, ptd: int) ` | Union the points-to set of `ptd` into that of `id`; returns `True` if the points-to set of `id` is changed after the union. |
| `get_pts(id: int) ` | Return the points-to set of `id`. |
| `dump_pts(id: int, pts: List[int]) ` | Print out the points-to set of `id`. |



### `ICFGWTOCycle`

| Method | Description |
|--------|-------------|
| `head` | The head node of the cycle. |
| `components` | The components of the cycle. |

### `AbstractState`

| Method | Description |
|--------|-------------|
| `is_addr(var_id: int)` | Checks if a variable is an address. |
| `get_element_index(gep: pysvf.GepStmt)` | Gets the element index for a GEP statement. |
| `get_gep_obj_addrs(rhs: int, offset: IntervalValue)` | Gets the GEP object addresses. |
| `store_value(lhs: int, val: AbstractValue)` | Stores a value in the abstract state. |
| `load_value(rhs: int)` | Loads a value from the abstract state. |
| `widening(current_as: AbstractState)` | Performs widening on the abstract state. |
| `narrowing(current_as: AbstractState)` | Performs narrowing on the abstract state. |

### `AbstractValue`

| Method                            | Description |
|-----------------------------------|-------------|
| `join_with(other: AbstractValue)` | Joins the current value with another abstract value. |
| `meet_with(other: AbstractValue)` | meets the current value with another abstract value. |
|`narrow_with(other: AbstractValue)` | Narrows the current value with another abstract value. |
| `widen_with(other: AbstractValue)` | Widens the current value with another abstract value. |

### `IntervalValue`

| Method | Description |
|--------|-------------|
| `top()` | Returns the top interval value. |
| `ub()` | Returns the upper bound of the interval. |

### `BufOverflowHelper`

| Method | Description |
|--------|-------------|
| `update_gep_obj_offset_from_base(lhs_addrs, rhs_addrs, byte_offset)` | Updates the GEP object offset from the base. |
| `report_buf_overflow(node: pysvf.ICFGNode, msg: str)` | Reports a buffer overflow. |
| `get_strlen(abstract_state: AbstractState, arg)` | Gets the string length for a given argument. |


----
### ConstraintGraph.getGepObjVar
- Given an object `o` and a NormalGepCGEdge `gepEdge`, we could get the field object `fldObj` via the following code sample.

   ```
    fldObj = consCG.get_gep_obj_var(o, gepEdge.get_constant_field_idx());
   ```

----- 

### ICFGNode::toString()

- Get the string representation of the ICFG node

**Output Sample:**

```plaintext
<bound method PyCapsule.to_string of <pysvf.pysvf.FunExitICFGNode object at 0x7f4cd2f68a30>>
```





---

### Downcasting to a Specific Subclass

In scenarios where you need to **downcast** an object to a specific subclass, it's important to first ensure that the object is an instance of that subclass. The following example demonstrates this process:

## Example in Python:

```python
edge = ICFGEdge()
if edge.is_call_cfg_edge():
    call_edge = edge.as_call_cfg_edge()
```
