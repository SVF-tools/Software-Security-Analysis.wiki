
### Run Tests
Use `control + ~` to open a terminal in VSCode and then type the below command line  

| Your implementation     | ctest command line       |
|-------------------------|--------------------------|
| The sample programs     | `ctest -R ass3-cpp -VV`  |
| The entire Assignment-3 | `ctest -R ass3.*cpp -VV` |
### Upload
 Upload **both `Assignment_3.h` and `Assignment_3.cpp`** to UNSW [`WebCMS`](https://webcms3.cse.unsw.edu.au/COMP6131/24T2/resources/96551) for your submission when you are finished with this assignment. **These are the only two files accepted — any other file under `Assignment-3/` will be ignored by the autograder**, so put every declaration and helper you add inside `Assignment_3.h` / `Assignment_3.cpp`. **Your implementation will be evaluated against a set of internal tests; your mark is the fraction of them that your implementation passes.** Only a few small sample programs ship under `Assignment-3/Tests` so you can sanity-check your build; you are encouraged to write more test cases of your own to validate your implementation.


#### *You work in `Assignment_3.h` and `Assignment_3.cpp` only — do **NOT** modify any other file under the Assignment-3 folder (the harness `AEHelper.cpp` / `AEReporter.*` and the test driver are not part of your submission and are replaced during marking).
[SVF AE C++ API](AE-CPP-APIs) to help with your implementation.


## 3. Configuration && debugging 

### 3.1 Configuration
To enable debugging and running, switch your executable by setting the `program` and `args` fields as described in [Configure IDE](Configure-IDE) or follow the below screenshot.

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
