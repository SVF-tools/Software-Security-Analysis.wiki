

####  Running Tests

You can run `Test.py` under `Python` folder to check your implementation. The test cases are located in the `testcases` under `Tests` folder. You can add your own test cases in the `testcases` folder and run the test script to validate your implementation.
If you have any wrong code, the output will be like this(change URL):
[[https://github.com/SVF-tools/Software-Security-Analysis/blob/slides/img.png|width=800px]]

If your code is correct, the output will be like this(change URL):
[[https://github.com/SVF-tools/Software-Security-Analysis/blob/slides/img_6.png|width=800px]]



#### 🔧 Workflow: Convert C++(C) to SVG for ICFG Visualization

This guide walks you through converting a C++(C) source file to an interactive SVG representation of its Interprocedural Control Flow Graph (ICFG) using SVF tools.  
Press `Alt + F12` to open a terminal first.



##### 🧾 Step 1. Convert `.cpp` to `.ll` (LLVM IR)

```bash
clang++ -S -emit-llvm source.cpp(c) -o output.ll
```

- `-S`: Generate assembly (LLVM IR).
- `-emit-llvm`: Emit LLVM IR instead of machine code.
- `-o output.ll`: Output filename for the IR.

##### 🛠️ Step 2. Generate a `.dot` file from `.ll` using SVF

```bash
wpa -ander -dump-icfg output.ll
```

- `wpa`: Whole Program Analysis tool from SVF.
- `-ander`: Enables Andersen’s pointer analysis.
- `-dump-icfg`: Dumps the Interprocedural Control Flow Graph (ICFG) into a DOT file.


##### ✏️ Step 3. Rename the ICFG dot file

```bash
mv svfir_initial.dot output.dot
```

- Rename the auto-generated dot file to something meaningful.



##### 🎨 Step 4. Convert the `.dot` file to `.svg` for visualization

```bash
dot -Tsvg output.dot -o output.svg
```

- `dot`: Graphviz command-line tool.
- `-Tsvg`: Output format as SVG.
- `-o output.svg`: Specifies the output file name.



##### 🌐 Step 5. Open the `.svg` file in Chrome


```bash
google-chrome output.svg
```
However, if you're working inside a container, this command won’t work because GUI applications like Chrome can't run inside most containers.
Instead, copy the `absolute path` to the .svg file, then `paste it into the address bar` of Chrome on your host machine to view it  
If you're successful, you'll see something similar to the output below.
[[https://github.com/SVF-tools/Software-Security-Analysis/blob/slides/images/Python-ICFG.png|width=800px]]
> ✅ Alternatively, you can open it directly in VSCode with the [Graphviz Preview extension](https://marketplace.visualstudio.com/items?itemName=EFanZh.graphviz-preview).



##### ✅ Example: Full Command Pipeline

```bash
clang++ -S -emit-llvm test1.cpp -o test1.ll
wpa -ander -dump-icfg test1.ll
mv svfir_initial.dot test1.dot
dot -Tsvg test1.dot -o test1.svg
google-chrome test1.svg
```


#### 🔍 Debugging Tips for ICFG

When debugging your `reachability` implementation, add the `-dump-icfg` option alongside `-icfg` when running your `ass1` executable.  
This will output the ICFG as a `.dot` file, which you can then convert to an `.svg` for visualization.  
You can open the `.svg` file in a browser like Google Chrome to inspect the control-flow graph.


---

#### 🧠 Debugging tips for ConstraintGraph and Points-to Sets

You can use the following commands to view the **expected results** for constraint graphs and points-to sets.  
⚠️ **Note:** These outputs are `NOT` the results of your implementation — they represent the correct answers.  
You should use them to compare with your own program’s output and debug accordingly.

- Use ` wpa -ander -print-pts test1.ll` to print the final points-to set of each node to validate `MAYALIAS` and `NOALIAS`.
[[https://github.com/SVF-tools/Software-Security-Analysis/blob/slides/images/Python-print-pts.png|width=800ps]]
- Use ` wpa -ander -print-constraint-graph test1.ll` to print edges and nodes of the constraint graph.
[[https://github.com/SVF-tools/Software-Security-Analysis/blob/slides/images/Python-print-constraint.png|width=800ps]]
- Use `wpa -ander -dump-constraint-graph test1.ll` to export the graph to a dot file for visualization.
[[https://github.com/SVF-tools/Software-Security-Analysis/blob/slides/images/Python-constraint-graph.png|width=800ps]]

Retrieve or manipulate a variable's points-to set using the SVF APIs shown [here](Pysvf-API#points-to-set-operations).


|Constraint Edge | Corresponding Color in Dot graphs <br>(PAG and ConstraintGraph)|
|-|-|
|ADDR|Green|
|COPY|Black or (dashed arrow for interprocedural COPY edges)|
|LOAD|Red|
|STORE|Blue|
|GEP|Purple|

#### Submitting Your Work
- Upload `Assignment1.py` to UNSW [`WebCMS`](https://webcms3.cse.unsw.edu.au/COMP6131/24T2/resources/96490) for your submission.

Your implementation will be evaluated against our 10 internal tests. You will get the full marks if your code can pass them all. Our internal tests are private. Here, we only provided a handful test cases under `Assignment-1/Tests/testcases`. You are encouraged to add more test cases by yourself to validate the correctness of your implementation.

#### - You will be working on `Assignment1.py` only and there is **NO** need to modify other files under the Assignment-1 folder

## 3. Configuration && debugging

To debug in `PyCharm` with `parameters`, first set the parameters in Run > Edit Configurations, like below
[[https://github.com/SVF-tools/Software-Security-Analysis/blob/slides/images/Python-ass1-Debug1.png|width=800px]]
[[https://github.com/SVF-tools/Software-Security-Analysis/blob/slides/images/Python-launch1.png|width=800px]]

After you set parameters, then set a breakpoint in your code, and finally right-click the script and select Debug to start debugging.

[[https://github.com/SVF-tools/Software-Security-Analysis/blob/slides/images/Python-ass1-Debug2.png|width=800px]]
[[https://github.com/SVF-tools/Software-Security-Analysis/blob/slides/images/Python-ass1-Debug3.png|width=800px]]