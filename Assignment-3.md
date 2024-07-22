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

Make sure to [switch your program to `ass3`](Installation-of-Docker,-VSCode-and-its-extensions#21-switching-programs) before coding.

[[https://github.com/SVF-tools/Software-Security-Analysis/blob/slides/images/Update.png|width=600px]]

## 2. Assignment 3 task
1. Implement `updateStateOnCopy`, `updateStateOnStore`, `updateStateOnLoad`, `updateStateOnGep`, `updateStateOnBinary`, `updateStateOnPhi`, `bufOverflowDetection`, `handleCycleWTO`, methods of class `AbstractExecution` in [`Assignment-3.cpp`](../blob/main/Assignment-3/Assignment-3.cpp)
2. Run `ctest -R ass3 -VV` Pass the test without any assertion by [`test-ae.cpp`](../blob/main/Assignment-3/Tests/test-ae.cpp). 
3. Upload `Assignment-3.cpp` to UNSW [`WebCMS`](https://webcms3.cse.unsw.edu.au/COMP6131/24T2/resources/96551) for your submission when you are finished with this assignment.  Your implementation will be evaluated against our internal tests. You will get full marks if your code can pass them all. Unfortunately, our internal tests are publicly unavailable. Here, we only provided limited test cases 3 test cases under `Assignment-3/Tests/testcases`. You are encouraged to add more test cases by yourself to validate the correctness of your implementation.


#### *You will be working on `Assignment-3.cpp` only and there is **NO** need to modify other files under the Assignment-3 folder
SVF AE APIs to help with your implementation [SVF AE API](AE-APIs).

### 2.1 Write updateStateOnGep and updateStateOnStore
In Assignment-3.cpp, we provide implementations for functions such as `updateStateOnAddr` and `updateStateOnCopy`. These functions translate SVF Statements, including `AddrStmt`, `BinaryOpStmt`, `CmpStmt`, `LoadStmt`, etc.

Your task is to implement `StoreStmt` and `GepStmt`. The `updateStateOnStore `function should store the RHS value at the memory address corresponding to the LHS value in `AbstractState` which is from calling `getAbsState`. Note that the RHS variable can be either `IntervalValue` or `AddressValue`.

The `updateStateOnGep` function aims to compute the virtual address by adding an offset to the base pointer and then store the updated state in LHS value in `AbstractState` which is from calling `getAbsState`.

### 2.2 Implement handleCycle
The handleCycle function needs enhancements to include widening and narrowing logic. This will enable the function to handle large loop bounds efficiently (e.g., `for i = 0; i < 10000; ++i`), allowing it to exit the loop after several iterations and determine the correct value of i.

### 2.3 Implement Buffer Overflow Detection
This task involves implementing the function `bufOverflowDetection`. This function takes an `SVFStmt` as input. If the statement is an `AddrStmt`, it indicates a pointer, array, or variable memory allocation point. You need to record the effective byte size of the `VarID` in `obj2size`. If it is a `GepStmt`, it means that there is an attempt to access an offset of a pointer or array. At this point, you must update the record in `obj2size` to adjust the effective byte size of the `VarID`.

It is important to note that a buffer overflow bug may occur during a `GepStmt`. For example:
```
int arr[5];
arr[10] = 1;
```
A buffer overflow might also emerge after multiple `GepStmt`s, such as:
```
int arr[5];
int* ptr = arr + 3;
ptr[4] = 1;
```
Therefore, each `GepStmt` must be checked to ensure that the RHS variable's effective length still supports the current offset. If a bug is detected, an `Assign3Exception` should be thrown.


## 3. Configuration && debugging 

### 3.1 [launch.json](../blob/main/.vscode/launch.json)
To enable debugging and running, switch your executable by setting the `program` and `args` fields as described [here](https://github.com/SVF-tools/Software-Security-Analysis/wiki/Installation-of-Docker,-VSCode-and-its-extensions#21-switching-programs) or follow the below screenshot.

[[https://github.com/SVF-tools/Software-Security-Analysis/blob/slides/images/launch3.png|width=800px]]

### 3.2 Debugging
If you want to see the value of `AbstractValue`, you can call `toString()` to print the value (either `IntervalValue` or `AddressValue`).

```
int main() {
    AbstractValue a = IntervalValue(1, 1);
    std::cout << a.toString() << std::end;
}
```
-------

#### More information about C++

- https://www.learn-cpp.org
- https://www.w3schools.com/cpp/ 
- https://www.learncpp.com
- https://www.programiz.com/cpp-programming 
- https://www.tutorialspoint.com/cplusplus/

