
### Problems:
```
C:\Projects> docker version
Client:
 Version:      1.13.0-dev
 API version:  1.25
 Go version:   go1.7.3
 Git commit:   d8d3314
 Built:        Tue Nov  1 03:05:34 2016
 OS/Arch:      windows/amd64
error during connect: Get http://%2F%2F.%2Fpipe%2Fdocker_engine/v1.25/version: open //./pipe/docker_engine: The system cannot find the file
specified. In the default daemon configuration on Windows, the docker client must be run elevated to connect. This error may also indicate that the docker daemon is not running.
```
or 
```
Unable to start Docker on Windows 10. Getting the error: "Cannot enable Hyper-V service".
This settings in Win-10 - features is ON.
log.txt
Please recommend.

Diagnostic id: 90B3DB52-FDE9-4770-AF95-0F87C69FE58D/20200517174003
```

### Solution 1: please try to use the docker official installation [solutions](https://docs.docker.com/docker-for-windows/)

#### 1. Please make sure you have updated the new window10 OS
![](https://raw.githubusercontent.com/charles32110/svfpic/main/docker_sys_requirement.png)

#### 2. Please use the powershell on windows
- [Install powershell](https://docs.microsoft.com/en-us/powershell/)

#### 2. Enable the sub-system mode
- give the cmd in powershell with admin: 
`dish.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all/ norestart`
- Or refer to [ms-official methods](https://docs.microsoft.com/en-us/virtualization/hyper-v-on-windows/quick-start/enable-hyper-v)
#### 3. Install docker
##### 3.1 Please defaultly install docker with the wsl2 on your pc 
![](https://raw.githubusercontent.com/charles32110/svfpic/main/wsl_1.png)
##### 3.2 After installation of docker desktop, please restart your pc
#### 4. Install wsl 2 separately 
- if you still failed to open or run docker, please install and update wsl 2 from https://aka.ms/wsl2kernel
![](https://raw.githubusercontent.com/charles32110/svfpic/main/wsl_2.png)

#### 5. Enter `docker -v` to check the docker's version then pull the svftools/svf-teaching image
![](https://raw.githubusercontent.com/charles32110/svfpic/main/dockercmd.png)

#### 6. Verify docker with the docker default startup journey
[[https://raw.githubusercontent.com/charles32110/svfpic/main/verify_docker.png|width=1000px]]

#### 7. pull our svftools/svf-teaching image in powershell
![](https://raw.githubusercontent.com/charles32110/svfpic/main/dockercmd2.png)

#### Solution 2: you may try many other solutions on [stack-over-flow](https://stackoverflow.com/questions/40459280/docker-cannot-start-on-windows)
