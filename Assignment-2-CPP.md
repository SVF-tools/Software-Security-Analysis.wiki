

####  Run Tests
- Run `ctest -R ass2.*cpp -VV` Pass the test without any assertion by [`test-sse.cpp`](../blob/main/Assignment-2/Tests/test-sse.cpp). 
####  Submitting Your Work
- Upload `Assignment_2.cpp` to UNSW [`WebCMS`](https://webcms3.cse.unsw.edu.au/COMP6131/24T2/resources/96550) for your submission when you are finished with this assignment. 

**Your implementation will be evaluated against X number of our internal tests. If you pass Y tests, you will receive Y/X * 100% marks**. Unfortunately, our internal tests are publicly unavailable. Here, we only provided limited test cases 3 test cases under `Assignment-2/Tests/testcases/sse
   `. You are encouraged to add more test cases by yourself to validate the correctness of your implementation.


#### *You will be working on `Assignment_2.cpp` only and there is **NO** need to modify other files under the Assignment-2 folder
SVF APIs to help with your implementation [SVF Z3 API](https://github.com/SVF-tools/Software-Security-Analysis/wiki/SVF-Z3-API).

## 3. Configuration, Debug and visualize ICFG

To enable debugging and running, switch your executable by setting the `program` and `args` fields as described [here](https://github.com/SVF-tools/Software-Security-Analysis/wiki/Installation-of-Docker,-VSCode-and-its-extensions#21-switching-programs) or follow the below screenshot.

[[https://github.com/SVF-tools/Software-Security-Analysis/blob/slides/images/launch2.png|width=800px]]

Visualize ICFG by following [here](SVFIR#4-visualize-icfg-and-pag)
