
### Method 1: Pull the image in docker hub
1. Enter the command in cmd or terminal: `docker pull svftools/software-analysis-studio:latest`
1. Create and run a container with the permissions required by GDB: `docker run -it --cap-add=SYS_PTRACE --security-opt seccomp=unconfined svftools/software-analysis-studio:latest /bin/bash`

### Method 2: Build the dockerfile with VSCode extensions interface
#### (1) Right or secondary click the docker file in VSCode interface hub and select `Build Image...`
[[https://raw.githubusercontent.com/charles32110/svfpic/main/dockerbuildimage.png|width=800px]]
#### (2) Name and tag the docker image (e.g. software-analysis-studio:latest)
[[ https://raw.githubusercontent.com/SVF-tools/software-analysis-studio/images/nameDockerImage.png|width=800px]]
#### (3) Once finish building, you can notice in VS Code terminal session and you can find the docker image in docker images bar
[[ https://raw.githubusercontent.com/SVF-tools/software-analysis-studio/images/dockerBuildImage.png|width=800px]]

#### Then you can go back to [mainsteps](https://github.com/SVF-tools/software-analysis-studio/wiki/Installation-of-Docker,-VSCode-and-its-extensions#13-load-docker-container-in-vscode)
