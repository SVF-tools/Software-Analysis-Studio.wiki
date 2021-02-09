
### Method 1: Pull the image in docker hub
- enter the command in cmd or terminal: 
```shell
docker pull svftools/svf-teaching:latest
```
- enter the command in cmd or terminal to run the image and create the container: 
```
docker run -it svftools/svf-teaching:latest /bin/bash
```
The successful results is similar as the pictures below:

![](https://raw.githubusercontent.com/charles32110/svfpic/main/dockerpull.png)
##### 
![](https://raw.githubusercontent.com/charles32110/svfpic/main/dockerpull2.png)




### Method 1: Build with dockerfile on your device

- step 1 Copy the dockerfile to your: [Dockerfile](https://raw.githubusercontent.com/SVF-tools/SVF-Teaching/main/Dockerfile)
```
FROM ubuntu:18.04

# Stop script if any individual command fails.
RUN set -e

# Define LLVM version.
ENV llvm_version=10.0.0

# Define dependencies.
ENV lib_deps="make g++ git zlib1g-dev libncurses5-dev libssl-dev libpcre2-dev zip vim"
ENV build_deps="wget xz-utils cmake python git gdb"

# Fetch dependencies.
RUN apt-get update
RUN apt-get install -y $build_deps $lib_deps

# Fetch and extract SVF source.
RUN echo "Downloading LLVM and building SVF"
WORKDIR /home
RUN wget "https://github.com/SVF-tools/SVF/archive/master.zip"
RUN git clone "https://github.com/SVF-tools/SVF-example.git"
# should be changed to your own github classroom
RUN unzip master.zip
WORKDIR /home/SVF-master
RUN bash ./build.sh debug
RUN echo "Building SVF-example"
# ENV PATH=/SVF-master/Debug-build/bin:$PATH
ENV SVF_DIR=/home/SVF-master
WORKDIR /home/SVF-example
RUN cmake -DCMAKE_BUILD_TYPE=Debug .
RUN make
RUN rm -rf /master.zip
```
- step 2 enter the command in cmd or terminal: `docker build -t svf-teaching`
- step 3 check the image in cmd or terminal: `docker images`

### Method 2: Pull the image in docker hub
- enter the command in cmd or terminal: `docker pull svftools/svf-teaching:latest`

### Create a container with the docker image
- enter the command in cmd or terminal: `docker run -it svftools/svf-teaching:latest /bin/bash`
----