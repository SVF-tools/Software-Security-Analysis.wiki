# Essential API Documentation for Labs and Assignments

## Lab-Exercise-1


| API                                       | Introduction                                                                                          |
|-------------------------------------------|------------------------------------------------------------------------------------------------------|
| `Node::getNodeID()`                       | Retrieves the node's ID.                                                                              |
| `Node::getOutEdges()`                     | Retrieves all outgoing edges of the node.                                                             |
| `CGEdge::getType()`                       | Retrieves the type of the edge.                                                                       |
| `CGEdge::ADDR`                            | Represents an address edge type.                                                                      |
| `CGEdge::COPY`                            | Represents a copy edge type.                                                                          |
| `CGEdge::LOAD`                            | Represents a load edge type.                                                                          |
| `CGEdge::STORE`                           | Represents a store edge type.                                                                         |
| `CGraph::addPts(dst, src)`                | Adds the points-to set of the source node to the destination node.                                     |
| `CGraph::pushIntoWorklist(nodeId)`        | Pushes the node ID into the worklist.                                                                 |
| `CGraph::getNode(nodeId)`                 | Retrieves the node based on the node ID.                                                              |
| `CGraph::getPts(nodeId)`                  | Retrieves the points-to set of the node.                                                              |
| `CGNode::getInEdges()`                    | Retrieves all incoming edges of the node.                                                             |
| `CGraph::addEdge(src, dst, type)`         | Adds an edge to the graph.                                                                            |
| `CGNode::getOutEdges()`                   | Retrieves all outgoing edges of the node.                                                             |
| `CGraph::unionPts(dst, src)`              | Merges the points-to sets of the source node and the destination node.                                 |

## Lab-Exercise-2

| API                                       | Introduction                                                                                          |
|-------------------------------------------|------------------------------------------------------------------------------------------------------|
| `getZ3Expr("variable")`                   | Retrieves the Z3 expression of the specified variable.                                                |
| `addToSolver(expr)`                       | Adds the expression to the solver.                                                                    |
| `getMemObjAddress("variable")`            | Retrieves the memory object address of the specified variable.                                        |
| `storeValue(pointer, value)`              | Stores the value at the location pointed to by the pointer.                                           |
| `loadValue(pointer)`                      | Loads the value from the location pointed to by the pointer.                                          |
| `getGepObjAddress(base, offset)`          | Retrieves the address of the GEP object based on the base address and offset.                         |
| `solver.push()`                           | Pushes the current solver state onto the stack.                                                       |
| `solver.pop()`                            | Pops the solver state from the stack.                                                                 |
| `solver.check()`                          | Checks if the current solver state satisfies the constraints.                                         |
| `solver.get_model()`                      | Retrieves the model of the solver.                                                                    |
| `z3::model::eval(expr)`                   | Evaluates the expression in the model.                                                                |
| `z3::sat`                                 | Indicates that the constraints are satisfiable.                                                       |

## Lab-Exercise-3


| API                                       | Introduction                                                                                          |
|-------------------------------------------|------------------------------------------------------------------------------------------------------|
| `getNodeID("variable")`                   | Retrieves the node ID of the specified variable.                                                      |
| `IntervalValue(lower, upper)`             | Creates an interval value.                                                                            |
| `AbstractState::getInterval()`            | Retrieves the interval value of the abstract state.                                                   |
| `AbstractState::store(addr, value)`       | Stores the value at the specified address.                                                            |
| `AbstractState::load(addr)`               | Loads the value from the specified address.                                                           |
| `AbstractValue::join_with(value)`         | Merges the current value with another value.                                                          |
| `svf_assert(condition)`                   | Performs an assertion check and throws an exception if the condition is not met.                      |
| `getMemObjAddress("variable")`            | Retrieves the memory object address of the specified variable.                                        |
| `AbstractState::getAddrs()`               | Retrieves the set of addresses in the abstract state.                                                 |
| `AddressValue(getMemObjAddress("variable"))` | Creates an address value initialized to the memory object address of the specified variable.        |
| `AbstractState::widening(state)`          | Performs widening on the given state.                                                                 |
| `AbstractState::narrowing(state)`         | Performs narrowing on the given state.                                                                |
| `AbstractState::joinWith(state)`          | Merges the current state with another state.                                                          |
| `IntervalValue::plus_infinity()`          | Retrieves an interval value representing positive infinity.                                           |
| `IntervalValue::minus_infinity()`         | Retrieves an interval value representing negative infinity.                                           |
| `AbstractValue::meet_with(value)`         | Performs an intersection operation between the current value and another value.                       |

## Assignment-1


| API                                            | Introduction                                                                                          |
|------------------------------------------------|------------------------------------------------------------------------------------------------------|
| `AndersenPTA::analyze()`                       | Performs alias analysis on the program.                                                               |
| `ICFGTraversal::identifySources()`             | Identifies sources in taint analysis.                                                                 |
| `ICFGTraversal::identifySinks()`               | Identifies sinks in taint analysis.                                                                   |
| `ICFGTraversal::aliasCheck(const CallICFGNode*, const CallICFGNode*)` | Checks for aliasing between two nodes.                                              |
| `ICFGTraversal::reachability(const ICFGNode*, const ICFGNode*)`    | Checks reachability between two nodes and records all feasible paths.                                |
| `ICFGTraversal::readSrcSnkFromFile(const string&)` | Reads sources and sinks for taint analysis from a file.                                              |
| `CallICFGNode::getActualParms()`               | Retrieves the actual parameters of a function call node.                                              |
| `CallICFGNode::getRetICFGNode()`               | Retrieves the return node of a function call node.                                                    |
| `SVFVar::getId()`                              | Retrieves the ID of a variable.                                                                       |
| `AndersenPTA::alias(NodeID, NodeID)`           | Checks for aliasing between two nodes.                                                                |


## Assignment-2

| API                                       | Introduction                                                                                          |
|-------------------------------------------|------------------------------------------------------------------------------------------------------|
| `ICFGEdge::getDstNode()`                  | Retrieves the destination node of the current edge.                                                   |
| `ICFGNode::getOutEdges()`                 | Retrieves all outgoing edges of the current ICFG node.                                                |
| `ICFGEdge::isIntraCFGEdge()`              | Checks if the current edge is an intra-CFG edge.                                                      |
| `SVFUtil::dyn_cast`                       | Performs dynamic type casting; returns null pointer if the cast fails.                                |
| `CallCFGEdge::getCallSite()`              | Retrieves the call site of the call edge.                                                             |
| `RetCFGEdge::getCallSite()`               | Retrieves the call site of the return edge.                                                           |
| `std::set::count`                         | Checks if the set contains the specified element.                                                     |
| `std::set::insert`                        | Inserts an element into the set.                                                                      |
| `std::vector::push_back`                  | Adds an element to the end of the vector.                                                             |
| `std::vector::pop_back`                   | Removes the last element from the vector.                                                             |
| `std::pair::make_pair`                    | Creates a `std::pair` from two elements.                                                              |
| `SSE::collectICFGPath()`                  | Collects the current path and adds it to the path set.                                                |
| `CallCFGEdge::getSrcNode()`               | Retrieves the source node of the call edge.                                                           |
| `ICFGNode::toString()`                    | Converts the ICFG node to a string representation.                                                    |
| `SVFUtil::cast`                           | Performs static type casting.                                                                         |
| `CallCFGEdge::getDstNode()`               | Retrieves the destination node of the call edge.                                                      |
| `CallICFGNode::getSVFStmts()`             | Retrieves all SVF statements of the call ICFG node.                                                   |
| `CallICFGNode::getActualParms()`          | Retrieves the actual parameters of the call ICFG node.                                                |
| `AndersenPTA::getSolver()`                | Retrieves the solver for alias analysis.                                                              |
| `AndersenPTA::push()`                     | Pushes the current state onto the solver's stack.                                                     |
| `CallCFGEdge::getCallPEs()`               | Retrieves all call statements of the call edge.                                                       |
| `getZ3Expr`                               | Converts a variable ID to a Z3 expression.                                                            |
| `AndersenPTA::addToSolver(expr)`          | Adds the expression to the solver.                                                                    |
| `RetCFGEdge::getDstNode()`                | Retrieves the destination node of the return edge.                                                    |
| `RetCFGEdge::getSrcNode()`                | Retrieves the source node of the return edge.                                                         |
| `RetICFGNode::getSVFStmts()`              | Retrieves all SVF statements of the return ICFG node.                                                 |
| `RetCFGEdge::getRetPE()`                  | Retrieves the return statement of the return edge.                                                    |
| `getEvalExpr`                             | Evaluates the value of a Z3 expression.                                                               |
| `AndersenPTA::pop()`                      | Pops the current state from the solver's stack.                                                       |
| `IntraCFGEdge::getCondition()`            | Retrieves the condition of the intra-CFG edge.                                                        |
| `getCtx().int_val()`                      | Retrieves an integer value from the Z3 context.                                                       |
| `getEvalExpr(cond == successorVal)`       | Evaluates the value of a conditional expression.                                                      |
| `AndersenPTA::addToSolver(cond != successorVal)` | Adds the conditional expression to the solver.                                               |
| `ICFGNode::getSVFStmts()`                 | Retrieves all SVF statements of the ICFG node.                                                        |
| `AddrStmt::getRHSVarID()`                 | Retrieves the right-hand side variable ID of the address statement.                                   |
| `AddrStmt::getLHSVarID()`                 | Retrieves the left-hand side variable ID of the address statement.                                    |
| `getMemObjAddress`                        | Retrieves the address of the memory object.                                                           |
| `CopyStmt::getRHSVarID()`                 | Retrieves the right-hand side variable ID of the copy statement.                                      |
| `CopyStmt::getLHSVarID()`                 | Retrieves the left-hand side variable ID of the copy statement.                                       |
| `LoadStmt::getRHSVarID()`                 | Retrieves the right-hand side variable ID of the load statement.                                      |
| `LoadStmt::getLHSVarID()`                 | Retrieves the left-hand side variable ID of the load statement.                                       |
| `z3Mgr->loadValue(rhs)`                   | Loads a value using the Z3 manager.                                                                   |
| `StoreStmt::getRHSVarID()`                | Retrieves the right-hand side variable ID of the store statement.                                     |
| `StoreStmt::getLHSVarID()`                | Retrieves the left-hand side variable ID of the store statement.                                      |
| `z3Mgr->storeValue(lhs, rhs)`             | Stores a value using the Z3 manager.                                                                  |
| `GepStmt::getRHSVarID()`                  | Retrieves the right-hand side variable ID of the GEP statement.                                       |
| `GepStmt::getLHSVarID()`                  | Retrieves the left-hand side variable ID of the GEP statement.                                        |
| `z3Mgr->getGepOffset(gep)`                | Retrieves the GEP offset.                                                                             |
| `z3Mgr->getGepObjAddress(rhs, offset)`    | Retrieves the GEP object address.                                                                     |
| `BinaryOPStmt::getOpVarID(0)`             | Retrieves the variable ID of the first operand of the binary operation statement.                     |
| `BinaryOPStmt::getOpVarID(1)`             | Retrieves the variable ID of the second operand of the binary operation statement.                    |
| `BinaryOPStmt::getResID()`                | Retrieves the result variable ID of the binary operation statement.                                   |
| `BinaryOperator::Add`                     | Represents the addition operator.                                                                     |
| `BinaryOperator::Sub`                     | Represents the subtraction operator.                                                                  |
| `BinaryOperator::Mul`                     | Represents the multiplication operator.                                                               |
| `BinaryOperator::SDiv`                    | Represents the signed division operator.                                                              |
| `BinaryOperator::SRem`                    | Represents the signed remainder operator.                                                             |
| `BinaryOperator::Xor`                     | Represents the bitwise XOR operator.                                                                  |
| `BinaryOperator::And`                     | Represents the bitwise AND operator.                                                                  |
| `BinaryOperator::Or`                      | Represents the bitwise OR operator.                                                                   |
| `BinaryOperator::AShr`                    | Represents the arithmetic right shift operator.                                                       |
| `BinaryOperator::Shl`                     | Represents the left shift operator.                                                                   |
| `CmpStmt::getOpVarID(0)`                  | Retrieves the variable ID of the first operand of the comparison statement.                           |
| `CmpStmt::getOpVarID(1)`                  | Retrieves the variable ID of the second operand of the comparison statement.                          |
| `CmpStmt::getResID()`                     | Retrieves the result variable ID of the comparison statement.                                         |
| `CmpInst::ICMP_EQ`                        | Represents the integer equality comparison operator.                                                  |
| `CmpInst::ICMP_NE`                        | Represents the integer inequality comparison operator.                                                |
| `CmpInst::ICMP_UGT`                       | Represents the unsigned greater than comparison operator.                                             |
| `CmpInst::ICMP_SGT`                       | Represents the signed greater than comparison operator.                                               |
| `CmpInst::ICMP_UGE`                       | Represents the unsigned greater than or equal comparison operator.                                    |
| `CmpInst::ICMP_SGE`                       | Represents the signed greater than or equal comparison operator.                                      |
| `CmpInst::ICMP_ULT`                       | Represents the unsigned less than comparison operator.                                                |
| `CmpInst::ICMP_SLT`                       | Represents the signed less than comparison operator.                                                  |
| `CmpInst::ICMP_ULE`                       | Represents the unsigned less than or equal comparison operator.                                       |
| `CmpInst::ICMP_SLE`                       | Represents the signed less than or equal comparison operator.                                         |
| `UnaryOPStmt`                             | Base class for unary operation statements.                                                            |
| `BranchStmt`                              | Base class for branch statements.                                                                     |
| `SelectStmt::getResID()`                  | Retrieves the result variable ID of the select statement.                                             |
| `SelectStmt::getTrueValue()`              | Retrieves the true value of the select statement.                                                     |
| `SelectStmt::getFalseValue()`             | Retrieves the false value of the select statement.                                                    |
| `SelectStmt::getCondition()`              | Retrieves the condition of the select statement.                                                      |
| `PhiStmt::getResID()`                     | Retrieves the result variable ID of the Phi statement.                                                |
| `PhiStmt::getOpVarNum()`                  | Retrieves the number of operands of the Phi statement.                                                |
| `PhiStmt::getOpVar(i)`                    | Retrieves the variable ID of the ith operand of the Phi statement.                                     |
| `PhiStmt::getOpICFGNode(i)`               | Retrieves the ith operand node of the Phi statement.                                                  |
| `CallPE`                                  | Base class for call points.                                                                           |
| `RetPE`                                   | Base class for return points.                                                                         |

## Assignment-3


| API                                       | Introduction                                                         |
|-------------------------------------------|----------------------------------------------------------------------|
| `SVFUtil::isa<CallICFGNode>(stmt)`        | Checks if the given statement is a call ICFG node.                   |
| `SVFUtil::dyn_cast<GepStmt>(stmt)`        | Dynamically casts the given statement to a `GepStmt` type.           |
| `AbstractExecution::getAbsState(node)`    | Retrieves the abstract state of the given ICFG node.                 |
| `GepStmt::getLHSVarID()`                  | Retrieves the left-hand side variable ID of the `GepStmt`.           |
| `GepStmt::getRHSVarID()`                  | Retrieves the right-hand side variable ID of the `GepStmt`.          |
| `AbstractState::getAddrs()`               | Retrieves the address values in the abstract state.                  |
| `AbstractState::getInternalID(addr)`      | Retrieves the internal ID of the given address.                      |
| `SVFUtil::cast<GepObjVar>(node)`          | Statically casts the given node to a `GepObjVar` type.               |
| `_svfir->getGNode(id)`                    | Retrieves the SVFVar with the given ID.                              |
| `_bufOverflowHelper.addToGepObjOffsetFromBase(objVar, offset)` | Adds the offset to the GEP object from the base.                     |
| `_bufOverflowHelper.hasGepObjOffsetFromBase(objVar)` | Checks if the GEP object has an offset from the base.                |
| `_bufOverflowHelper.getGepObjOffsetFromBase(objVar)` | Retrieves the offset of the GEP object from the base.                |
| `_svfir->getBaseObj(id)->getByteSizeOfObj()` | Retrieves the byte size of the base object.                          |
| `_bufOverflowHelper.addBugToReporter(bug, node)` | Adds the detected bug to the reporter.                               |
| `Options::WidenDelay()`                   | Retrieves the value of the widen delay option.                       |
| `AbstractState::widening(state)`          | Performs widening on the given state.                                |
| `AbstractState::narrowing(state)`         | Performs narrowing on the given state.                               |
| `handleSingletonWTO(wto)`                 | Handles a singleton WTO (Weak Topological Order).                    |
| `handleWTOComponents(components)`         | Handles WTO components.                                              |
| `mergeStatesFromPredecessors(node, state)` | Merges states from predecessor nodes.                                |
| `CopyStmt::getLHSVarID()`                 | Retrieves the left-hand side variable ID of the copy statement.      |
| `CopyStmt::getRHSVarID()`                 | Retrieves the right-hand side variable ID of the copy statement.     |
| `BinaryOPStmt::getOpVarID(index)`         | Retrieves the operand variable ID of the binary operation statement. |
| `BinaryOPStmt::getResID()`                | Retrieves the result variable ID of the binary operation statement.  |
| `BinaryOPStmt::getOpcode()`               | Retrieves the opcode of the binary operation statement.              |
| `AbstractState::load(addr)`               | Loads the abstract value of the given address.                       |
| `AbstractState::store(addr, val)`         | Stores the abstract value at the given address.                      |
| `LoadStmt::getRHSVarID()`                 | Retrieves the right-hand side variable ID of the load statement.     |
| `LoadStmt::getLHSVarID()`                 | Retrieves the left-hand side variable ID of the load statement.      |
| `IntervalValue::getIntNumeral()`          | Retrieves the integer representation of the interval value.          |
| `getByteOffset(state, gep)`               | Retrieves the byte offset of the GEP statement.                      |
| `getElementIndex(state, gep)`             | Retrieves the element index of the GEP statement.                    |
| `getGepObjAddress(state, varID, offset)`  | Retrieves the address of the GEP object.                             |

