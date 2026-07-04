## Lab-Exercise-2 folder layout
```
$tree
├── CMakeLists.txt
├── CPP
│   ├── Z3Examples.cpp
│   ├── Z3Examples.h
│   ├── Z3Mgr.cpp
│   ├── Z3Mgr.h
│   └── test.cpp
└── Python
    └── Lab2.ipynb

```
## 1. Get the latest Lab-Exercise-2 code template
#### * Before coding, please type `cd $HOME/Software-Security-Analysis` and `git pull` in your terminal to make sure you always have the latest version of the code template before coding.

If `git pull` fails due to the conflict with your local changes, type `git stash` to store your current code in a temporal branch and type `git pull` again. If you want to retrieve your code back, type `git stash pop`.

[[https://github.com/SVF-tools/Software-Security-Analysis/blob/slides/images/GitPull.png|width=600px]]


### 1.1 [launch.json](../blob/main/.vscode/launch.json)
For C++, please refer to [`this section`](Lab-Exercise-2-CPP#11-launchjson) 
For Python, please refer to [`this section`](Lab-Exercise-2-Python#11-launchjson)


## 2. Lab-Exercise-2 

### 2.1 Tasks
Implement methods `Z3Examples::test1()` through `Z3Examples::test10()` in class `Z3Examples` in [`Z3Examples.cpp`](https://github.com/SVF-tools/Software-Security-Analysis/blob/main/Lab-Exercise-2/CPP/Z3Examples.cpp).

You can complete the implementation either:
- In C++ by implementing the methods directly in `Z3Examples.cpp`, or
- In Python using Jupyter notebook, with each test in its own code cell in [`Z3Examples.ipynb`](https://github.com/SVF-tools/Software-Security-Analysis/blob/main/Lab-Exercise-2/Python/Z3Examples.ipynb)

The goal is to translate C code into Z3 logic expressions and solve them to prove assertions. Use the [SVF Z3Mgr API](https://github.com/SVF-tools/Teaching-Software-Verification/wiki/Z3-API) (or [Python-Z3-API](SVF-Python-Z3-API)) to help with your implementation.

For reference, we have provided implementations of `test0()` along with validation code in [test.cpp](https://github.com/SVF-tools/Software-Security-Analysis/blob/main/Lab-Exercise-2/CPP/test.cpp#L49). Use these as examples to help write validation for the remaining methods `test4()` through `test10()`.

### 2.2 Check your results and finish your evaluation tests 
 Note that the validation code in `test1()` to `test2()` is not meant to be complete. Given a program prog and an assert `Q`, you are expected to (1) translate the negation of `Q` and check unsat of `prog ∧ ¬Q` to prove the non-existence of counterexamples by using `checkNegateAssert` method in `test.cpp`/`Z3Examples.ipynb`, and (2) also evaluate individual variables’ values (e.g., `a`) if you know `a`’s value is 3. For example, z3Mgr->getEvalExpr(`a`) == 3. When we do the marking, we will also evaluate the values of some Z3 expressions given their string names, so it is better to name them consistently with the names of the C variables. We will evaluate variables which we have provided at the start of the `testN` functions.

|Method|Description|Marks|
|-|-|-|
|`test1`|Code statements with simple integers|10%|
|`test2`|Code statements with single-level pointers|10%|
|`test3`|Code statements with multi-level pointers|10%|
|`test4`|Code statements with array and pointers|10%|
|`test5`|Code statements with branches |10%|
|`test6`|Code statements with comparison and pointers |10%|
|`test7`|Code statements with binary operations|10%|
|`test8`|Code statements with array and branches|10%|
|`test9`|Code statements with struct and pointers|10%|
|`test10`|Code statements with calls |10%|

### 2.3 Z3 Expressions and SSA (Static Single Assignment) Form

SVF IR and LLVM IR represent top-level variables in SSA form. In this lab, when translating high-level C code to Z3, you should follow the same idea where needed: each assignment to the same C variable `x` should be represented by a fresh SSA version, such as `x0`, `x1`, and `x2`. Each version captures the value of the variable after a particular assignment, and later uses should refer to the latest SSA version visible at that program point. If different program variables already have distinct names, no additional SSA versioning is needed for them.

For example, without fresh SSA versions, different assignments to the same variable may be encoded as conflicting Z3 constraints, making the formula incorrectly unsatisfiable even though the original assertion is valid.

| High-level C code | Correct SSA-style Z3 encoding | Incorrect non-versioned Z3 encoding |
|---|---|---|
| `x = 1;`<br>`x = 2;`<br>`assert(x == 2);` | `(assert (= x0 1))`<br>`(assert (= x1 2))`<br>`(assert (= x1 2))` | `(assert (= x 1))`<br>`(assert (= x 2))`<br>`(assert (= x 2))`<br>`; UNSAT due to conflicting assignments` |


| High-level C code | Correct SSA-style Z3 encoding | Incorrect non-versioned Z3 encoding |
|---|---|---|
| `if (c) x = 1;`<br>`else x = 2;`<br>`assert(x >= 1);` | `(assert (= x1 1))`<br>`(assert (= x2 2))`<br>`(assert (= x3 (ite c x1 x2)))`<br>`(assert (>= x3 1))` | `(assert (= x 1))`<br>`(assert (= x 2))`<br>`(assert (>= x 1))`<br>`; UNSAT due to conflicting branches` |

### 2.4 ctest your implementation 
Run `ctest -R lab2 -VV` to execute the test suite and ensure all assertions in [`test.cpp`](https://github.com/SVF-tools/Software-Security-Analysis/blob/main/Lab-Exercise-2/CPP/test.cpp) pass successfully.  
If using Jupyter notebook, execute each code cell sequentially to validate your implementation.  


### 2.5 Your submission 
Upload `Z3Examples.cpp` (or `Z3Examples.ipynb`) to UNSW [`WebCMS`](https://webcms3.cse.unsw.edu.au/COMP6131/26T2/resources/121563) for your submission when you are finished with this lab. You can also use the `give` command (available on CSE servers), a guide can be found [[here|Uploading submissions using give]].

Your implementation will be evaluated against our internal tests. You will get the full marks if your code can pass them all.

#### *You will be working on `Z3Examples` (or `test code cell`) only. There is **NO** need to modify other files under the Lab-Exercise-2 folder.

## 3. Debugging
For C++, please refer to [`this section`](Lab-Exercise-2-CPP#debugging)
For Python, please refer to [`this section`](Lab-Exercise-2-Python#debugging)
