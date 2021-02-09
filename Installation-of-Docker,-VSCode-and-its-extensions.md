
### Method 1: Pull the image in docker hub
1. Enter the command in cmd or terminal: `docker pull svftools/svf-teaching:latest`
1. Create and Run a container of the image: `docker run -it svftools/svf-teaching:latest /bin/bash`


### Method 2: Build with dockerfile on your device
1. Download the [Dockerfile](https://raw.githubusercontent.com/SVF-tools/SVF-Teaching/main/Dockerfile) on your pc
1. Open the cmd or terminal in the same path and enter: `docker build -t svf-teaching:latest`
1. Create and Run a container of the imag: `docker run -it svf-teaching:latest /bin/bash`

### Method 3: Build the dockerfile with VSCode extensions interface
![ ](https://raw.githubusercontent.com/charles32110/svfpic/main/dockerbuild.png)

![ ](https://raw.githubusercontent.com/charles32110/svfpic/main/dockerbuild2.jpg)

![ ](https://raw.githubusercontent.com/charles32110/svfpic/main/dockerbuild3.jpg)

![ ](https://raw.githubusercontent.com/charles32110/svfpic/main/dockerbuild4.png)

![](https://raw.githubusercontent.com/charles32110/svfpic/main/dockerbuild5.jpg)
