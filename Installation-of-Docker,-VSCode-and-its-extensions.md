# 0. Prerequisite: 
- [Install Docker](https://docs.docker.com/get-docker/)  
     - To know more about Docker - 12 mins video to understand Docker:[YouTube](https://www.youtube.com/watch?v=YFl2mCHdv24) [Bilibili](https://www.bilibili.com/video/BV12x411Y7D8?from=search&seid=9671876010358693359&spm_id_from=333.337.0.0)
     - If you have installation problems on Windows. Please refer to [windows-docker-problem-solutions](https://github.com/SVF-tools/Teaching-Software-Analysis/wiki/Windows-docker-installation)
- [Install VSCode](https://code.visualstudio.com/download)
     - For further using and learning VSCode - [Learn to code with VSCode](https://code.visualstudio.com/learn)
- If you are using M1/M2-chip machine and need debug/step-in your machine, please refer to [GCP](https://github.com/SVF-tools/Teaching-Software-Analysis/wiki/Set-up-SVF-Teaching-using-Google-Computer-Platform-(GCP)#problem-debugging-with-the-m1-chip-does-not-work) and [M1/M2-build](https://github.com/SVF-tools/Teaching-Software-Analysis/wiki/Troubleshooting-for-VSCode-configuration#m1m2-chip-mac) then follow this wiki later.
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

`docker pull svftools/teaching-software-analysis:latest`

#### Step2: Create and run a container of the image: 

- Mac & Linux: `docker run -itd svftools/teaching-software-analysis:latest /bin/bash`

- Windows: `docker run -itd svftools/teaching-software-analysis:latest `

[[https://raw.githubusercontent.com/SVF-tools/Teaching-Software-Analysis/images/pullDockerImage.png|width=400px]]


#### For further reading and using Docker: [Build docker image of the Teaching-Software-Analysis project using Dockerfile](https://github.com/SVF-tools/Teaching-Software-Analysis/wiki/Other-ways-to-build-docker-image-of-SVF-example-project) 

-----
### 1.3 Load Docker container in VSCode 

Right click the container item and select 'Attach to Visual Studio Code'

[[https://raw.githubusercontent.com/SVF-tools/Teaching-Software-Analysis/images/openContainer.jpg|width=400px]]

#### If you can't see the working directory, please select `file -> open (folder)... ` then enter the `/home/SVF-tools/Teaching-Software-Analysis`
[[https://raw.githubusercontent.com/SVF-tools/Teaching-Software-Analysis/images/workingDirectory.png|width=400px]]

-----
### 1.4 Install/Enable C/C++ extension in container
#### - To install the extension, open the Extensions view (MAC: ⇧⌘X, Windows: Ctrl+Shift+X, Linux: Ctrl+Shift+X)
#### - Search for `C/C++ ` and select Docker extension authored by Microsoft.
[[https://raw.githubusercontent.com/charles32110/svfpic/main/installC:C++Ext.png|width=400px]]

----
# 2. Run and debug your program
- VSCode's built-in debugger helps your editing, compilation and debugging.
- SVF-Teaching has prepared configurations in [`launch.json`](https://github.com/SVF-tools/SVF-Teaching/edit/main/.vscode/launch.json) to  debug [hello.cpp](https://github.com/SVF-tools/SVF-Teaching/blob/main/HelloWorld/hello.cpp)
- Take a look at [this page](https://github.com/SVF-tools/Teaching-Software-Analysis/wiki/Troubleshooting-for-VSCode-configuration) which contains several  troubleshootings when configuring VSCode debugging environment.
- More information [VSCode-debugging](https://code.visualstudio.com/docs/editor/debugging)

[[https://raw.githubusercontent.com/charles32110/svfpic/main/debug-new.png|width=400px]]

[[https://raw.githubusercontent.com/charles32110/svfpic/main/debug-new2.png|width=400px]]

## 2.1 Switching programs

When working on different assignments, change the `"program"` field in [`launch.json`](https://github.com/SVF-tools/Teaching-Software-Analysis/blob/main/.vscode/launch.json) (line 9). Values can be `assign-1` for Assignment 1, `assign-2` for Assignment 2, `assign-3` for Assignment 3, `assign-4` for Assignment 4, `hello` for the hello world program, and `codegraph` for the code graph project.

