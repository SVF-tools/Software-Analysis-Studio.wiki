# 1. Build the SVF-example docker image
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








# 2. Build SVF-example in docker container
![](https://raw.githubusercontent.com/charles32110/svfpic/main/installCMakeExt.png)

![](https://raw.githubusercontent.com/charles32110/svfpic/main/dockerdb3.jpg)
![](https://raw.githubusercontent.com/charles32110/svfpic/main/dockerdb4.jpg)

----
# 3. Debug SVF-example in docker container
### Install C/C++ extension in container
![](https://raw.githubusercontent.com/charles32110/svfpic/main/installC:C++Ext.png)

### Setup debugging 

#### If you are the first time to debug in container, please create the /SVF-example/.vscode/launch.json

![](https://raw.githubusercontent.com/charles32110/svfpic/main/dockerdb6.jpeg)

![](https://raw.githubusercontent.com/charles32110/svfpic/main/dockerdb7.png)

![](https://raw.githubusercontent.com/charles32110/svfpic/main/dockerdb8.png)

![](https://raw.githubusercontent.com/charles32110/svfpic/main/dockerdb9.jpeg)

#### /SVF-example/.vscode/launch.json
```
{
    // Use IntelliSense to learn about possible attributes.
    // Hover to view descriptions of existing attributes.
    // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
    "version": "0.2.0",
    "configurations": [
        {
            "name": "cpp - Build and debug active file",
            "type": "cppdbg",
            "request": "launch",
            "program": "${workspaceFolder}/bin/svf-ex",
            "args": ["${workspaceFolder}/test1.bc"], // your target input bc file
            "stopAtEntry": false,
            "cwd": "${workspaceFolder}",
            "environment": [],
            "MIMode": "gdb",
            "setupCommands": [
                {
                    "description": "Enable pretty-printing for gdb",
                    "text": "-enable-pretty-printing",
                    "ignoreFailures": true
                }
            ],
            "miDebuggerPath": "/usr/bin/gdb"
        }
    ]
}

```


## Start your debugging
![](https://raw.githubusercontent.com/charles32110/svfpic/main/dockerdb10.jpeg)