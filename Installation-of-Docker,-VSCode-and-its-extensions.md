# 0. Prerequisite: 
- [Install Docker](https://docs.docker.com/get-docker/)  
     - To know more about Docker - 12 mins video to understand Docker:[YouTube](https://www.youtube.com/watch?v=YFl2mCHdv24) [Bilibili](https://www.bilibili.com/video/BV12x411Y7D8?from=search&seid=9671876010358693359&spm_id_from=333.337.0.0)
     - If you have installation problems on Windows. Please refer to [windows-docker-problem-solutions](https://github.com/SVF-tools/software-analysis-studio/wiki/Windows-docker-installation)
- [Install VSCode](https://code.visualstudio.com/download)
     - For further using and learning VSCode - [Learn to code with VSCode](https://code.visualstudio.com/learn)
# 1. Working with VSCode in Docker containers

### 1.1 Install extensions in VSCode
##### *To install the extension, open the Extensions view (MAC: ⇧⌘X, Windows: Ctrl+Shift+X, Linux: Ctrl+Shift+X)

- Extension(1): Docker extension
  - Search for `docker` to filter results and select Docker extension authored by Microsoft.

[[https://raw.githubusercontent.com/charles32110/svfpic/main/installdockerext.png|width=400px]]

- Extension(2): Remote Containers extension
  - Search for `dev container` to filter results and select extension authored by Microsoft.

[[https://raw.githubusercontent.com/jumormt/images/main/devcontainer.png|width=400px]]

----
### 1.2 Pull the pre-built image in Docker hub
#### Step1: Enter the command in cmd or terminal (shortcut to open a terminal: Ctrl+`):  

- Mac X86_64, Windows X86_64, Ubuntu Linux x86_64: `docker pull svftools/software-analysis-studio:latest` 

- Mac ARM (M1-M3 chips): `docker pull svftools/software-analysis-studio:latest-arm64` 

#### Step2: Create and run a container of the image: 

GDB requires the `SYS_PTRACE` capability and an unrestricted seccomp profile. These options must be supplied when the container is created.

- Mac X86_64, Windows X86_64, Ubuntu Linux x86_64: `docker run -itd --cap-add=SYS_PTRACE --security-opt seccomp=unconfined svftools/software-analysis-studio:latest /bin/bash`

- Mac ARM (M1-M3 chips): `docker run -itd --cap-add=SYS_PTRACE --security-opt seccomp=unconfined svftools/software-analysis-studio:latest-arm64 /bin/bash`

The permissions of an existing container cannot be changed. If you previously created the container without these options, remove it and create a new one using the command above.

<img width="868" height="370" alt="image" src="https://github.com/user-attachments/assets/65d2c36e-aa20-4288-afeb-4e2531a7e647" />


#### For further reading and using Docker: [Build docker image of the software-analysis-studio project using Dockerfile](https://github.com/SVF-tools/software-analysis-studio/wiki/Other-ways-to-build-docker-image-of-SVF-example-project) 

-----
### 1.3 Load Docker container in VSCode 

Right click the container item and select 'Attach to Visual Studio Code'

<img width="791" height="559" alt="image" src="https://github.com/user-attachments/assets/b54d6921-b21f-4b2f-898f-299a367c6e3e" />


#### If you can't see the working directory, please select `file -> open (folder)... ` then enter `/home/SVF-tools/Software-Analysis-Studio`
[[https://raw.githubusercontent.com/SVF-tools/software-analysis-studio/images/workingDirectory.png|width=400px]]

-----
### 1.4 Install/Enable C/C++ extension in container
#### - To install the extension, open the Extensions view (MAC: ⇧⌘X, Windows: Ctrl+Shift+X, Linux: Ctrl+Shift+X)
#### - Search for `C/C++` and select the C/C++ extension authored by Microsoft.
[[https://raw.githubusercontent.com/charles32110/svfpic/main/installC:C++Ext.png|width=400px]]

----
# 2. Run and debug your program
- VSCode's built-in debugger helps your editing, compilation and debugging.
- Software-Analysis-Studio provides a [`launch.json`](https://github.com/SVF-tools/Software-Analysis-Studio/blob/main/.vscode/launch.json) configuration to debug [`hello.cpp`](https://github.com/SVF-tools/Software-Analysis-Studio/blob/main/HelloWorld/hello.cpp).
- Take a look at [this page](https://github.com/SVF-tools/software-analysis-studio/wiki/Troubleshooting-for-VSCode-configuration) which contains several  troubleshootings when configuring VSCode debugging environment.
- More information [VSCode-debugging](https://code.visualstudio.com/docs/editor/debugging)

[[https://raw.githubusercontent.com/charles32110/svfpic/main/debug-new.png|width=400px]]

[[https://raw.githubusercontent.com/charles32110/svfpic/main/debug-new2.png|width=400px]]

## 2.1 Switching programs

The default [`launch.json`](https://github.com/SVF-tools/software-analysis-studio/blob/main/.vscode/launch.json) configuration runs `${workspaceFolder}/bin/hello`. When working on an assignment, change `"program"` to the corresponding executable (`ass1`, `ass2`, `ass3`, or `ass4`) and update `"args"` as described on that assignment's Wiki page. Use `codegraph` for the CodeGraph project.
