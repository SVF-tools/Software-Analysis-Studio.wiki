# 1. Install docker
https://www.docker.com/get-started

For further understanding docker, you can have useful following links - [12 mins video to understand Docker](https://www.youtube.com/watch?v=YFl2mCHdv24)

# 2. Install VSCode
https://code.visualstudio.com/download

For further using and learning VSCode resources link - [Learn with VSCode](https://code.visualstudio.com/learn)

## 2.1 Install docker extension in VSCode
![Install the Docker extension](https://raw.githubusercontent.com/charles32110/svfpic/main/installdockerext.png)
## 2.2 Install the Remote-Containers extension in VSCode
![](https://raw.githubusercontent.com/charles32110/svfpic/main/installRCext.png)


## 3. Working on the docker image of the SVF-example project
### 3.1 Pull the image in docker hub
1. Enter the command in cmd or terminal: `docker pull svftools/svf-teaching:latest`
1. Create and Run a container of the image: `docker run -it svftools/svf-teaching:latest /bin/bash`
[[https://raw.githubusercontent.com/charles32110/svfpic/main/runinCLI.png|width=800px]]

- You can briefly press "contrl+ ~" to call out terminal in VS Code and enter the instructions
##### For further reading and using docker: [other ways to build docker image of the SVF-example project](https://github.com/SVF-tools/SVF-Teaching/wiki/Other-ways-to-build-docker-image-of-SVF-example-project) / [using docker tips]()

### 3.2 Build, run and debug SVF-example in docker container
#### Install/enable C/C++ extension in container
[[https://raw.githubusercontent.com/charles32110/svfpic/main/installC:C++Ext.png|width=800px]]
#### VS Code configurations have been prepared, for further learning and settings please refer to [tasks.json](https://github.com/SVF-tools/SVF-Teaching/wiki/VS-Code-Execution_&&_Debugging-configurations#copy-and-create-file-in-svf-examplevscodetaskjson), [c_cpp_properties.json](https://github.com/SVF-tools/SVF-Teaching/wiki/VS-Code-Execution_&&_Debugging-configurations#copy-and-create-file-in-svf-examplevscodec_cpp_propertiesjson) and [launch.json](https://github.com/SVF-tools/SVF-Teaching/wiki/VS-Code-Execution_&&_Debugging-configurations#copy-and-create-file-in-svf-examplevscodelaunchjson)
#### Set breakpoints and start your debugging
![](https://raw.githubusercontent.com/charles32110/svfpic/main/dockerdb10.jpeg)