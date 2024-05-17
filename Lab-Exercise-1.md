## Lab-Exercise-1 folder layout
```
$tree Lab-Exercise-1
├── GraphAlgorithm.cpp
├── GraphAlgorithm.h
├── test.cpp
├── CMakeLists.txt
```

## * You need to update the docker image with the steps in this [page](Update%E2%80%90to%E2%80%90the%E2%80%90latest%E2%80%90Docker%E2%80%90Image).
## 1. Lab-Exercise-1 coding task

- Implement methods `reachability` and `solveWorklist` of class `GraphAlgorithm` in [`GraphAlgorithm.cpp`](../blob/main/Lab-Exercise-1/GraphAlgorithm.cpp). 
- Run `ctest -R lab1 -VV` and pass the test without any assertion by [`test.cpp`](../blob/main/Lab-Exercise-1/test.cpp)
- Submit `GraphAlgorithm.cpp` to UNSW `WebCMS` or `give`. Your implementation will be evaluated against our internal tests. You will get the full marks if your code can pass them all. Unfortunately, internal tests are private. Here, we only provided two test cases in `test.cpp`. You are encouraged to add more test cases by yourself to validate the correctness of your implementation.


#### *You will be working on `GraphAlgorithm.cpp` only and there is **NO** need to modify other files under the Lab-Exercise-1 folder

## 2. Configuration && debugging 
### 1. [launch.json](../blob/main/.vscode/launch.json)
You need to set the `"program"` to be the executable file of Lab 1, i.e., `"${workspaceFolder}/bin/lab1"` and `"args"` to include one of the tests, e.g., `["test1"]` in `launch.json` in order to run and debug

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "(gdb) Launch",
      "type": "cppdbg",
      "request": "launch",
      // Please change to executable of your working assignment e.g. Assignment-1: assign-1
      "program": "${workspaceFolder}/bin/lab1",
      "args": ["test1"], // may input the test llvm bc file or other options may use
      "stopAtEntry": false,
      "cwd": "${workspaceFolder}",
      "environment": [],
      "MIMode": "gdb",
      "setupCommands": [
        {
          "description": "Enable pretty-printing for gdb",
          "text": "-enable-pretty-printing",
          "ignoreFailures": true
        }
      ],
      "preLaunchTask": "C/C++: cpp build active file"
    }
  ]
}
```


### 2. Debug your code

#### *If there is an assertion or unexpected output, you will need to debug and find bugs.

#### Step 1: Set the breakpoint where you want to stop your program and press the 'debug' button

[[https://github.com/SVF-tools/Software-Security-Analysis/blob/slides/images/ass-1debug1.png|width=800px]]

#### Step 2: 'Step over' /'Step in' / 'Step out' 
- 'Step over' to the next step of your program
- 'Step in' to the current line of your program
- 'Step out' to mainstream of your program where you stepped in before

[[https://github.com/SVF-tools/Software-Security-Analysis/blob/slides/images/ass-1debug2.png|width=800px]]

#### Step 3: During your debugging, you can also watch the value of a variable you are interested in. 




-------

#### More information about C++

- https://www.learn-cpp.org
- https://www.w3schools.com/cpp/ 
- https://www.learncpp.com
- https://www.programiz.com/cpp-programming 
- https://www.tutorialspoint.com/cplusplus/

