
### Method 1: Pull the image in docker hub
1. Enter the command in cmd or terminal: `docker pull svftools/teaching-software-analysis:latest`
1. Create and Run a container of the image: `docker run -it svftools/teaching-software-analysis:latest /bin/bash`

### Method 2: Build the dockerfile with VSCode extensions interface
#### (1) Right or secondary click the docker file in VSCode interface hub and select `Build Image...`
[[https://raw.githubusercontent.com/charles32110/svfpic/main/dockerbuildimage.png|width=800px]]
#### (2) Name and tag the docker image (e.g. svf-ex:latest)
[[https://raw.githubusercontent.com/charles32110/svfpic/main/dockernameImage.png|width=800px]]
#### (3) Once finish building, you can notice in VS Code terminal session 
[[ https://raw.githubusercontent.com/charles32110/svfpic/main/dockerfinshbuilt.png|width=800px]]
#### (4) You can find the docker image in docker images bar
[[https://raw.githubusercontent.com/charles32110/svfpic/main/dockerimage.png|width=800px]]
#### (5) Create and run the container of svf-ex image:`docker run -it svf-ex:latest /bin/bash`
[[https://raw.githubusercontent.com/charles32110/svfpic/main/runinCLI.png|width=800px]]
#### (6) You can find the docker container now is running
[[https://raw.githubusercontent.com/charles32110/svfpic/main/dockercontainer.png|width=800px]]


#### [* using docker tips]()