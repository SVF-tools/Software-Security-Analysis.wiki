## Assignment-3 folder layout
```
$tree Assignment-3
├── Assignment-3-Helper.cpp
├── Assignment-3.cpp
├── Assignment-3.h
├── CMakeLists.txt
└── Tests
    ├── CMakeLists.txt
    ├── ae
    │   ├── test1.c
    │   ├── test1.ll    
    │   ├── test2.c
    │   ├── test2.ll
    │   ├── test3.c
    │   ├── test3.ll
    │   ├── test4.c
    │   ├── test4.ll
    │   ├── test5.c
    │   ├── test5.ll
    │   ├── test6.c
    │   └── test6.ll
    ├── buf
    │   ├── test1.c
    │   ├── test1.ll
    │   ├── test2.c
    │   └── test2.ll
    └── test-ae.cpp

```

## 1. Get the latest code template
#### * Before coding, please type `cd $HOME/Software-Security-Analysis` and `git pull` in your terminal to make sure you always have the latest version of the code template before each assignment.

Make sure to [switch your program to `assign-3`](Installation-of-Docker,-VSCode-and-its-extensions#21-switching-programs) before coding.

[[https://github.com/SVF-tools/Software-Security-Analysis/blob/slides/images/Update.png|width=600px]]
## 2. Assignment 3 coding task

### 2.1 write updateStateOnGep and updateStateOnStore

In Assignment-3.cpp we provide implementations such as `updateStateOnAddr`, `updateStateOnCopy`. Their role is to translate SVF Statement, including `AddrStmt`, `BinaryOpStmt`, `CmpStmt`, `LoadStmt`, etc.

- This task is to implement `StoreStmt` and `GepStmt`. `UpdateStateOnStore` and `updateStateOnGep` need to be implemented. The purpose of the `updateStateOnStore` function is to save the Value of RHS to the state of LHS on `postAbstractTrace`. It should be noted that RHS Var is `IntervalValue` and
`AddressValue` has two situations. The purpose of the `updateStateOnGep` function is to obtain the virtual address with the offset added to the base pointer based on the base pointer and offset of the RHS to save the state of the LHS on `postAbstractTrace`.

## 2.2 Implement handleCycle

In the `handleCycle` function, we need to add widening and narrowing logic to enable handleCycle to operate under a large loop bound (such as `for i = 0; i < 10000; ++i`) after several iterations. Exit the loop and get the correct i value.

## 2.3 Implement buffer flow detection
In this task, we need to implement the two functions `recordObjSizeOnAddr` and `detectBufOverflowOnGep`. Among them, the function of recordObjSizeOnAddr function is to record the allocated byte size in each `AddrStmt`. The function of `detectBufOverflowOnGep` is to update the effective length of Var corresponding to each `GepStmt`. If an out-of-bounds error occurs, you need to throw `Assign3Exception` and call the `addBugToReporter` function to record the bug into the final report.

Submit Assignment-3.cpp to UNSW `WebCMS` or `give`. Your implementation will be evaluated against our 60 internal tests. You will get the full marks if your code can pass them all. Unfortunately, our internal tests are publicly available. Here, we only provided limited test cases in Test3.cpp. You are encouraged to add more test cases by yourself to validate the correctness of your implementation.


## 3. Configuration && debugging 
### 1. [launch.json](../blob/main/.vscode/launch.json)
You need to set the `"program" to be the executable file of Assignment 3, i.e., "${workspaceFolder}/bin/assign-3"` in
launch.json in order to run and debug

[[https://raw.githubusercontent.com/charles32110/svfpic/main/launch1.png|width=800px]]



-------

#### More information about C++

- https://www.learn-cpp.org
- https://www.w3schools.com/cpp/ 
- https://www.learncpp.com
- https://www.programiz.com/cpp-programming 
- https://www.tutorialspoint.com/cplusplus/

