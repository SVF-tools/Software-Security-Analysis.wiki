
### Run Tests
Use `control + ~` to open a terminal in VSCode and then type the below command line  

| Your implementation        | ctest command line          |
|----------------------------|-----------------------------|
| Your AE tests              | `ctest -R ass3-ae-cpp -VV`  |
| Your buffer overflow tests | `ctest -R ass3-buf-cpp -VV` |
| The entire Assignment-3    | `ctest -R ass3.*cpp -VV`    |
### Upload
 Upload `Assignment-3.cpp` to UNSW [`WebCMS`](https://webcms3.cse.unsw.edu.au/COMP6131/24T2/resources/96551) for your submission when you are finished with this assignment. **Your implementation will be evaluated against X number of our internal tests. If you pass Y tests, you will receive Y/X * 100% marks**. Here, we only provided several simple test cases under `Assignment-3/Tests/ae` for assertion validation and `Assignment-3/Tests/buf` for buffer overflow detection. You are encouraged to add more test cases by yourself to validate the correctness of your implementation.


#### *You will be working on `Assignment-3.cpp` only and there is **NO** need to modify other files under the Assignment-3 folder
[SVF AE API](AE-APIs) to help with your implementation.


## 3. Configuration && debugging 

### 3.1 Configuration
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

