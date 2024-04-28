# 0. Prerequisite: 
- [Install Docker](https://docs.docker.com/get-docker/)  
     - To know more about Docker - 12 mins video to understand Docker:[YouTube](https://www.youtube.com/watch?v=YFl2mCHdv24) [Bilibili](https://www.bilibili.com/video/BV12x411Y7D8?from=search&seid=9671876010358693359&spm_id_from=333.337.0.0)
     - If you have installation problems on Windows. Please refer to [windows-docker-problem-solutions](https://github.com/SVF-tools/Teaching-Software-Analysis/wiki/Windows-docker-installation)
- [Install VSCode](https://code.visualstudio.com/download)
     - For further using and learning VSCode - [Learn to code with VSCode](https://code.visualstudio.com/learn)
- If you are using Mac with Apple Silicon, please download image different from x86 user, which is given as follows.

# 1. Working with VSCode in Docker containers

### 1.1 Install extensions in VSCode
##### *To install the extension, open the Extensions view (MAC: ⇧⌘X, Windows: Ctrl+Shift+X, Linux: Ctrl+Shift+X)

- Extension(1): Docker extension
  - Search for `docker` to filter results and select Docker extension authored by Microsoft.

[[https://github.com/yuleisui/Software-Security-Analysis/blob/slides/Installation-of-Docker%2C-VSCode-and-its-extensions/installdockerext.png|width=400px]]

- Extension(2): Remote Containers extension
  - Search for `dev container` to filter results and select extension authored by Microsoft.

[[https://github.com/yuleisui/Software-Security-Analysis/blob/slides/Installation-of-Docker%2C-VSCode-and-its-extensions/devcontainer.png|width=400px]]

----
### 1.2 Pull the pre-built image in Docker hub
#### Step1: Enter the command in cmd or terminal (shortcut to open a terminal: Ctrl+`):  

- Windows, Mac, Linux x86_64`docker pull svftools/software-security-analysis:latest` 

- Mac Apple Silicon: `docker pull svftools/software-security-analysis:latest-aarch64` 

#### Step2: Create and run a container of the image: 

- Mac & Linux x86_64: `docker run -itd svftools/software-security-analysis:latest /bin/bash`

- Mac Apple Silicon: `docker run -itd svftools/software-security-analysis:latest-aarch64 /bin/bash`

- Windows: `docker run -itd svftools/software-security-analysis:latest `

[[https://github.com/yuleisui/Software-Security-Analysis/blob/slides/Installation-of-Docker%2C-VSCode-and-its-extensions/pullDockerImage.png|width=400px]]


#### For further reading and using Docker: [Build docker image of the Software-Security-Analysis project using Dockerfile](https://github.com/SVF-tools/Teaching-Software-Analysis/wiki/Other-ways-to-build-docker-image-of-SVF-example-project) 

-----
### 1.3 Load Docker container in VSCode 

Right click the container item and select 'Attach to Visual Studio Code'

[[https://github.com/yuleisui/Software-Security-Analysis/blob/slides/Installation-of-Docker%2C-VSCode-and-its-extensions/openContainer.png|width=400px]]

#### If you can't see the working directory, please select `file -> open (folder)... ` then enter the `/home/SVF-tools/Teaching-Software-Analysis`
[[https://github.com/yuleisui/Software-Security-Analysis/blob/slides/Installation-of-Docker%2C-VSCode-and-its-extensions/workingDirectory.png|width=400px]]

-----
### 1.4 Install/Enable C/C++ extension in container
#### - To install the extension, open the Extensions view (MAC: ⇧⌘X, Windows: Ctrl+Shift+X, Linux: Ctrl+Shift+X)
#### - Search for `C/C++ ` and select Docker extension authored by Microsoft.
[[https://github.com/yuleisui/Software-Security-Analysis/blob/slides/Installation-of-Docker%2C-VSCode-and-its-extensions//installC:C++Ext.png|width=400px]]

----
# 2. Run and debug your program
- VSCode's built-in debugger helps your editing, compilation and debugging.
- SVF-Teaching has prepared configurations in [`launch.json`](../blob/main/.vscode/launch.json) to debug [hello.cpp](https://github.com/SVF-tools/SVF-Teaching/blob/main/HelloWorld/hello.cpp)
- More information [VSCode-debugging](https://code.visualstudio.com/docs/editor/debugging)

[[https://github.com/yuleisui/Software-Security-Analysis/blob/slides/Installation-of-Docker%2C-VSCode-and-its-extensions/debug-new.png|width=400px]]

[[https://github.com/yuleisui/Software-Security-Analysis/blob/slides/Installation-of-Docker%2C-VSCode-and-its-extensions/debug-new2.png|width=400px]]

## 2.1 Switching programs

When working on different assignments, change the `"program"` field in [`launch.json`](../blob/main/.vscode/launch.json) (line 9). Values can be `assign-1` for Assignment 1, `assign-2` for Assignment 2, `assign-3` for Assignment 3, `assign-4` for Assignment 4, `hello` for the hello world program, and `codegraph` for the code graph project.

