# Trouble Shooting for IDE

This document aims to solve various problems students may encounter when configuring the IDE environment while completing assignments. First, we strongly recommend using the VSCode + Docker environment for development, as it has all the necessary dependencies and plugins configured to avoid many potential issues, please refer to [Installation of Docker, VSCode and its extensions](https://github.com/SVF-tools/Teaching-Software-Analysis/wiki/Installation-of-Docker,-VSCode-and-its-extensions). However, if you still want to compile SVF and Software-Security-Analysis from source code in the local environment. The followings are some trouble shooting and issue solutions

### Q1: Wrong Launch.json Configuration

[[https://github.com/SVF-tools/Software-Security-Analysis/blob/slides/images/trouble1.png|width=800px]]

This is due to not configuring `launch.json` properly. The most important parts are setting `"program"` and `"args"`. As noted in the comments of `launch.json`, you need to strictly follow the instructions in the table when debugging different Labs and Assignments.

### Q2: Running ctest has no response
`ctest -R lab1 -VV`
passes tests 1-3 when there is no implementation. This situation generally occurs when the compilation is not successful, and the corresponding executable file is not generated. Make sure that the program is compiled correctly.

### Q3: VSCode shows code issues

[[https://github.com/SVF-tools/Software-Security-Analysis/blob/slides/images/trouble3.png|width=800px]]
[[https://github.com/SVF-tools/Software-Security-Analysis/blob/slides/images/trouble2.png|width=800px]]

This may be due to VSCode's slow indexing as it searches through the paths in `c_cpp_properties.json`'s `includePath`. We need to include the system's include folder, the SVF folder, and the llvm folder. Note that: 1) try to click the error information and it may direct you to the library code and the error may disapear. 2) The dependency search for displaying code and compiling code is independent, which means your code may display errors but can still be compiled.

### Q4: Issues configuring LLDB

[[https://github.com/SVF-tools/Software-Security-Analysis/blob/slides/images/trouble4.png|width=800px]]
[[https://github.com/SVF-tools/Software-Security-Analysis/blob/slides/images/trouble5.png|width=800px]]

We recommend installing the CodeLLDB plugin, so you don't need to configure `MIMode`, `miDebuggerPath`, etc. For details, see [Install VSCode Plugins C/C++ and CodeLLDB](https://github.com/SVF-tools/Software-Security-Analysis/wiki/Building-Software-Security-Analysis-Repo-from-scratch#install-vscode-plugins-cc-and-codelldb). If you are using the docker image or working on Windows machines, you could configure using `gdb` instead.

### Q5: @__cxa_throw Issue with LLDB Debugging
[[https://github.com/SVF-tools/Software-Security-Analysis/blob/slides/images/lldb-cxa-throw.png|width=800px]]

lldb in VSCode might throw the above issue when debugging though the terminal debugging is fine. You could try modifying launch.json by change "type" to **"cppdbg"** and add **"MIMode": "lldb"** as shown below to fix the issue when debugging in VSCode using lldb.

[[https://github.com/SVF-tools/Software-Security-Analysis/blob/slides/images/lldb-cppdbg.jpg|width=800px]]


### Q5: Missing libzstd

[[https://github.com/SVF-tools/Software-Security-Analysis/blob/slides/images/trouble6.png|width=800px]]

This is due to the lack of `libzstd`. You can run `apt-get install libzstd-dev` in the Ubuntu environment, or `brew install zstd` if you are using MacOS.

### Q6: Issues related to LLVM_DIR

[[https://github.com/SVF-tools/Software-Security-Analysis/blob/slides/images/trouble7.png|width=800px]]

This may be because LLVM `21.1.0` is not installed correctly or the path to LLVM is not set. You can specify the dependency paths during the cmake phase:
`cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DSVF_DIR=$SVF_DIR -DLLVM_DIR=$LLVM_DIR -DZ3_DIR=$Z3_DIR`

[[https://github.com/SVF-tools/Software-Security-Analysis/blob/slides/images/trouble8.png|width=800px]]

This may be because LLVM `21.1.0` is not installed correctly, or the folder containing LLVM does not have permissions. You can check by running `echo $LLVM_DIR`. If there is no output, you need to run `source env.sh`. If `LLVM_DIR` is set and the corresponding path exists, check the permissions of that path. If permissions are insufficient, run `chmod +x $LLVM_DIR`, then rebuild.

### Q7: IDE Opening Directory

[[https://github.com/SVF-tools/Software-Security-Analysis/blob/slides/images/q8.png|width=800px]]

This issue may occur if the IDE is not set to open using the course root directory `Software-Security-Analysis`:

[[https://github.com/SVF-tools/Software-Security-Analysis/blob/slides/images/q8-2.png|width=800px]]
