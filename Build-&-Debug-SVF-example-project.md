## Build SVF-example
![](https://raw.githubusercontent.com/charles32110/svfpic/main/dockerdb1.jpg)
![](https://raw.githubusercontent.com/charles32110/svfpic/main/dockerdb2.jpg)
![](https://raw.githubusercontent.com/charles32110/svfpic/main/dockerdb3.jpg)
![](https://raw.githubusercontent.com/charles32110/svfpic/main/dockerdb4.jpg)

----
## Debug SVF-example
### Install C/C++ extension in container

![](https://raw.githubusercontent.com/charles32110/svfpic/main/dockerdb5.png)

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