# 1. Install Docker
https://www.docker.com/get-started

#### *If you have installation problems on Windows. Please refer to [windows-docker-problem-solutions](https://github.com/SVF-tools/SVF-Teaching/wiki/Windows-docker-installation)

To know more about Docker - [12 mins video to understand Docker](https://www.youtube.com/watch?v=YFl2mCHdv24)

# 2. Install VSCode
https://code.visualstudio.com/download

For further using and learning VSCode resources link - [Learn to code with VSCode](https://code.visualstudio.com/learn)

## 2.1 Install Docker extension in VSCode
![Install the Docker extension](https://raw.githubusercontent.com/charles32110/svfpic/main/installdockerext.png)
## 2.2 Install the Remote-Containers extension in VSCode

[[https://raw.githubusercontent.com/charles32110/svfpic/main/connect1.jpg|width=800px]]

## 3. Working on the Docker image of the SVF-Teaching project
### 3.1 Pull the image in docker hub
1. Enter the command in cmd or terminal: `docker pull svftools/svf-teaching:latest`
1. Create and Run a container of the image: `docker run -it svftools/svf-teaching:latest /bin/bash`
[[https://raw.githubusercontent.com/charles32110/svfpic/main/screen.png|width=800px]]

Or `docker run -itd svftools/svf-teaching:latest /bin/bash`
##### For further reading and using docker: [Build docker image of the SVF-Teaching project using Dockerfile](https://github.com/SVF-tools/SVF-Teaching/wiki/Other-ways-to-build-docker-image-of-SVF-example-project) 

### 3.2 Open Docker in VSCode 
[[https://raw.githubusercontent.com/charles32110/svfpic/main/connect2.png|width=800px]]
[[https://raw.githubusercontent.com/charles32110/svfpic/main/connect3.png|width=800px]]
[[https://raw.githubusercontent.com/charles32110/svfpic/main/start1.png|width=800px]]
#### If you can't see the working directory, please select `file -> open ... ` then enter the `/home/SVF-tools/SVF-teaching`
[[https://raw.githubusercontent.com/charles32110/svfpic/main/openfile.png|width=800px]]

### 3.3 Build, run and debug SVF-Teaching in Docker container
#### Install/enable C/C++ extension in container
[[https://raw.githubusercontent.com/charles32110/svfpic/main/installC:C++Ext.png|width=800px]]
#### VS Code configurations have been prepared, for further learning and settings please refer to [tasks.json](https://github.com/SVF-tools/SVF-Teaching/blob/main/.vscode/tasks.json), [c_cpp_properties.json](https://github.com/SVF-tools/SVF-Teaching/blob/main/.vscode/c_cpp_properties.json) and [launch.json](https://github.com/SVF-tools/SVF-Teaching/blob/main/.vscode/launch.json)
#### Set breakpoints and start your debugging
![](https://raw.githubusercontent.com/charles32110/svfpic/main/dockerdb10.jpeg)

### 3.4 SVF-Teaching folder layout
```
$tree SVF-Teaching
├── .vscode
├── HelloWorld
├── Assignment-1
├── Assignment-2
├── Assignment-3
├── Assignment-4
├── CMakeLists.txt
├── Dockerfile
├── LICENSE
...
```
- In the future, you are required to finish Assignment-1 to Assignment-4
- HelloWorld project gives you a hands-on opportunity to get familiar with using VSCode, you are free to try debugging and coding.

#### Next chapter [Hello World](https://github.com/SVF-tools/SVF-Teaching/wiki/HelloWorld)