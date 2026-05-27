

### Run Tests
Use `Alt + F12` to open a terminal in VSCode and then type the below command line  

| Your implementation        | ctest command line      |
|----------------------------|-------------------------|
| Your AE tests              | `ctest -R ass3-ae-py `  |
| Your buffer overflow tests | `ctest -R ass3-buf-py ` |
| The entire Assignment-3    | `ctest -R ass3.*py `    |

### Upload
- Upload `Assignment_3.py` to UNSW [`WebCMS`](https://webcms3.cse.unsw.edu.au/COMP6131/24T2/resources/96551) for your submission when you are finished with this assignment.
- You can also submit `Assignment_3.py` using `give`, you may find [[this guide|Uploading submissions using give]] helpful.

**Your implementation will be evaluated against X number of our internal tests. If you pass Y tests, you will receive Y/X * 100% marks**. Here, we only provided several simple test cases under `Assignment-3/Tests/ae` for assertion validation and `Assignment-3/Tests/buf` for buffer overflow detection. You are encouraged to add more test cases by yourself to validate the correctness of your implementation.


#### *You will be working on `Assignment_3.py` only and there is **NO** need to modify other files under the Assignment-3 folder
[SVF AE Python API](AE-Python-APIs) to help with your implementation.

When implementing `handleICFGCycle`, remember that `self.post_abs_trace[node]` returns a reference to the C++ `AbstractState`. Use `.clone()` when saving a previous iteration state before mutating the trace.


## 3. Configuration && debugging 

### 3.1 [launch.json](../blob/main/.vscode/launch.json)
To enable debugging and running, switch your executable by setting the `program` and `args` fields as described [here](Assignment-1-Python#3-configuration--debugging) or follow the below screenshot.

[[https://github.com/SVF-tools/Software-Security-Analysis/blob/slides/images/Python-launch3.png|width=800px]]

### 3.2 Debugging
If you want to see the value of `AbstractValue`, you can call `to_string()` to print the value (either `IntervalValue` or `AddressValue`).

```
a = IntervalValue(1,1)
print(a.toString())
```
-------

#### More information about Python

- https://www.learnpython.org
- https://www.w3schools.com/python/
- https://www.programiz.com/python-programming
- https://realpython.com/
- https://www.tutorialspoint.com/python/
