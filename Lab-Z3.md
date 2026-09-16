# Lab Z3: Manual Z3 Expressions

Lab Z3 is an **ungraded** warm-up for [Assignment 4](Assignment-4). It asks you to manually translate small C/C++ programs into Z3 expressions before Assignment 4 automates the same process over SVF statements and ICFG paths.

The lab is C++ only. There is nothing to submit.

## 1. Get the latest code

From the repository root inside the course Docker environment, update your checkout and build the lab:

```bash
git pull origin main
cmake .
make lab-z3 -j8
```

Run the completed reference example:

```bash
./bin/lab-z3 test0
```

Expected output:

```text
test0 passed!!
```

To debug the lab in VS Code, use:

```json
"program": "${workspaceFolder}/bin/lab-z3",
"args": ["test0"]
```

## 2. Folder layout

```text
Lab-Z3
|-- CMakeLists.txt
|-- Z3Examples.cpp
|-- Z3Examples.h
|-- Z3Mgr.cpp
|-- Z3Mgr.h
`-- test.cpp
```

You normally only need to edit:

| File | Task |
| --- | --- |
| `Z3Examples.cpp` | Translate each program statement into a Z3 expression or memory operation. |
| `test.cpp` | Construct the final assertion expression and call `checkNegateAssert`. |

`Z3Mgr.*`, `Z3Examples.h`, and `CMakeLists.txt` provide the lab infrastructure and should not need changes.

## 3. Workflow for each exercise

For `test1` through `test10`:

1. Read the C/C++ program in the comment above the matching method in `Z3Examples.cpp`.
2. Encode its assignments, pointer operations, branches, and calls using the provided helper methods.
3. In `test.cpp`, encode the assertion shown in the matching branch and assign the result of `checkNegateAssert(...)` to `result`.
4. Rebuild and run only that test, for example:

```bash
make lab-z3 -j8
./bin/lab-z3 test3
```

The starter code intentionally passes only `test0`. The other tests fail until both their program constraints and assertion checks are implemented.

## 4. Lab API

| API | Meaning |
| --- | --- |
| `getZ3Expr("x")` | Get or create the symbolic integer expression named `x`. |
| `getZ3Expr(5)` | Create the integer value `5`. |
| `getMemObjAddress("obj")` | Create an abstract address for a named memory object. |
| `getGepObjAddress(pointer, offset)` | Get an abstract address for a field or array element. |
| `addToSolver(expression)` | Add a program constraint to the solver. |
| `storeValue(pointer, value)` | Store a value at an abstract address. |
| `loadValue(pointer)` | Load a value from an abstract address. |
| `checkNegateAssert(condition)` | Return `true` when the assertion cannot be violated under the current constraints. |
| `z3::ite(condition, trueExpr, falseExpr)` | Build an if-then-else expression. |

Use `test0` as the reference for declaring variables, allocating an abstract object, storing through a pointer, loading through a pointer, and checking an assertion.

> **Important:** `getZ3Expr(5)` creates the integer value `5` in this lab. In Assignment 4, `SSE::getZ3Expr(5)` instead looks up the SVF variable whose ID is `5`; use `getCtx().int_val(5)` for an integer literal there.

## 5. Exercises

| Test | Topic |
| --- | --- |
| `test0` | Completed pointer store/load example |
| `test1` | Integer assignments and arithmetic |
| `test2` | One-level pointers |
| `test3` | Multiple-level pointers |
| `test4` | Arrays and pointer offsets |
| `test5` | Symbolic branches |
| `test6` | Comparisons and pointer selection |
| `test7` | If-then-else expressions |
| `test8` | Arrays with conditional pointer selection |
| `test9` | Structure fields and pointers |
| `test10` | Function-call effects |

The lab is complete when each implemented test prints `testN passed!!`. Since it is ungraded, use it to experiment with constraints and solver models before starting Assignment 4.

## 6. Connection to Assignment 4

Lab Z3 performs the translation manually. Assignment 4 asks you to generate equivalent constraints automatically:

| Lab Z3 | Assignment 4 |
| --- | --- |
| Handwritten variable expressions | `SSE::getZ3Expr(NodeID)` |
| Handwritten loads and stores | `LoadStmt` and `StoreStmt` translation |
| Handwritten field/array offsets | `GepStmt` translation |
| Handwritten branch constraints | `SSE::handleBranch` |
| Handwritten assertion check | `SSE::assertchecking` |

After completing this lab, continue with the [Assignment 4 guide](Assignment-4) and its [Z3 API reference](Z3-API).
