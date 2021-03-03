# 1. [Install Docker](https://docs.docker.com/get-docker/)

#### *If you have installation problems on Windows. Please refer to [windows-docker-problem-solutions](https://github.com/SVF-tools/SVF-Teaching/wiki/Windows-docker-installation)

#### To know more about Docker - [12 mins video to understand Docker](https://www.youtube.com/watch?v=YFl2mCHdv24)

# 2. [Install VSCode](https://code.visualstudio.com/download)

#### For further using and learning VSCode resources link - [Learn to code with VSCode](https://code.visualstudio.com/learn)

# 3. Working with containers
### 3.1 Install Docker extension in VSCode
#### - To install the extension, open the Extensions view (MAC: ⇧⌘X, Windows: Ctrl+Shift+X, Linux: Ctrl+Shift+X)
#### - Search for `docker` to filter results and select Docker extension authored by Microsoft.

[[https://raw.githubusercontent.com/charles32110/svfpic/main/installdockerext.png|width=400px]]

### 3.2 Install the Remote-Containers extension in VSCode
#### - Search for `remote-container` to filter results and select extension authored by Microsoft.
[[https://raw.githubusercontent.com/charles32110/svfpic/main/connect1.jpg|width=400px]]

### 3.3 Pull the image in docker hub
#### Step1: Enter the command in cmd or terminal: 

`docker pull svftools/svf-teaching:latest`

#### Step2: Create and Run a container of the image: 

- Mac & Linux: `docker run -it svftools/svf-teaching:latest /bin/bash`

- Windows: `docker run -it svftools/svf-teaching:latest `

[[https://raw.githubusercontent.com/charles32110/svfpic/main/screen.png|width=400px]]

#### You can also use `-itd` option to run the docker container in background process alternatively
- Mac & Linux: `docker run -itd svftools/svf-teaching:latest /bin/bash`

- Windows: `docker run -itd svftools/svf-teaching:latest `
#### For further reading and using docker: [Build docker image of the SVF-Teaching project using Dockerfile](https://github.com/SVF-tools/SVF-Teaching/wiki/Other-ways-to-build-docker-image-of-SVF-example-project) 

### 3.4 Connect Docker container in VSCode 

[[https://raw.githubusercontent.com/charles32110/svfpic/main/connect2.png|width=400px]]

[[https://raw.githubusercontent.com/charles32110/svfpic/main/connect3.png|width=400px]]

[[https://raw.githubusercontent.com/charles32110/svfpic/main/start1.png|width=400px]]

#### If you can't see the working directory, please select `file -> open ... ` then enter the `/home/SVF-tools/SVF-teaching`
[[https://raw.githubusercontent.com/charles32110/svfpic/main/openfile.png|width=400px]]

### 3.5 Install/enable C/C++ extension in container
#### - To install the extension, open the Extensions view (MAC: ⇧⌘X, Windows: Ctrl+Shift+X, Linux: Ctrl+Shift+X)
#### - Search for `c/c++ ` to filter results and select Docker extension authored by Microsoft.
[[https://raw.githubusercontent.com/charles32110/svfpic/main/installC:C++Ext.png|width=400px]]

# 4. Run and debug your program
- VSCode's built-in debugger helps accelerate your edit, compile and debug loop.
- SVF-Teaching has prepared configurations in [`launch.json`](https://github.com/SVF-tools/SVF-Teaching/edit/main/.vscode/launch.json) to  debug [hello.cpp](https://github.com/SVF-tools/SVF-Teaching/blob/main/HelloWorld/hello.cpp)
- More information [VSCode-debugging](https://code.visualstudio.com/docs/editor/debugging)

[[https://raw.githubusercontent.com/charles32110/svfpic/main/debug-new.png|width=400px]]

[[https://raw.githubusercontent.com/charles32110/svfpic/main/debug-new2.png|width=400px]] 

