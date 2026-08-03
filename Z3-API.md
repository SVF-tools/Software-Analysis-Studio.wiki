# Z3 API for Assignment 4

Assignment 4 uses [`Z3Mgr`](https://github.com/SVF-tools/Software-Analysis-Studio/blob/main/Assignment-4/Z3Mgr.h), [`Z3SSEMgr`](https://github.com/SVF-tools/Software-Analysis-Studio/blob/main/Assignment-4/Z3SSEMgr.h), and the convenience methods exposed by [`SSE`](https://github.com/SVF-tools/Software-Analysis-Studio/blob/main/Assignment-4/Assignment-4.h).

## `Z3Mgr`

| Member | Meaning |
| --- | --- |
| `storeValue(loc, value)` | Store `value` at the abstract address `loc` in the Z3 memory array. |
| `loadValue(loc)` | Load the value at abstract address `loc`. |
| `getEvalExpr(expr)` | Evaluate an expression using a satisfying model for the current constraints. |
| `getSolver()` | Return the Z3 solver. Use `check()` to test satisfiability. |
| `getCtx()` | Return the Z3 context used to construct constants and expressions. |
| `checkNegateAssert(expr)` | Return `true` when the negation of `expr` is unsatisfiable, meaning no counterexample exists. |
| `solver.push()` / `solver.pop()` | Save and restore a solver scope when temporarily adding constraints. |

## `Z3SSEMgr` and `SSE`

| Member | Meaning |
| --- | --- |
| `SSE::getZ3Expr(varId)` | Return the Z3 expression for an SVF variable in the current `callingCtx`. |
| `SSE::getMemObjAddress(objId)` | Return the abstract address of an `ObjVar`. |
| `Z3SSEMgr::getGepObjAddress(pointer, offset)` | Return the abstract address of a field or array element. |
| `Z3SSEMgr::getGepOffset(gep, callingCtx)` | Compute the flattened offset represented by a `GepStmt`. |
| `SSE::addToSolver(expr)` | Add a constraint to the current solver. |
| `SSE::resetSolver()` | Clear solver constraints and the path-translation calling context. |
| `SSE::pushCallingCtx(callNode)` / `popCallingCtx()` | Enter or leave a call context while translating a path. |
| `SSE::getEvalExpr(expr)` | Evaluate an expression in a satisfying model. |
| `SSE::printExprValues()` | Print the evaluated SVF variables and abstract memory objects. |

`callstack` is used while traversing the ICFG. `callingCtx` is a separate stack used while translating the collected path into context-sensitive Z3 expressions.

Use `getCtx().int_val(n)` for an integer literal such as `0` or `1`. `getZ3Expr(n)` treats `n` as an SVF variable ID, not as a literal value.

## Common Z3 expressions

| Expression | Meaning |
| --- | --- |
| `lhs == rhs`, `lhs != rhs` | Equality and inequality constraints. |
| `lhs < rhs`, `lhs <= rhs`, `lhs > rhs`, `lhs >= rhs` | Integer ordering constraints. |
| `cond && other`, `cond || other`, `!cond` | Boolean conjunction, disjunction, and negation. |
| `ite(cond, trueExpr, falseExpr)` | If-then-else expression. |
| `getSolver().check() == z3::unsat` | The current path constraints have no solution. |
| `getSolver().get_model()` | A model, and therefore a potential counterexample, for satisfiable constraints. |
