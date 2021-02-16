## Assignment-1 workspaceFolder
```
$tree Assignment-1
├── Assignment-1.cpp
├── Assignment-1.h
├── Test.h
├── CMakeLists.txt
```
## Target

1. Finish the code in Assignment-1.cpp/.h
2. Pass three tests without any abortions from the test assertion

## Configuration
### 1. launch.json
```
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "(gdb) Launch",
            "type": "cppdbg",
            "request": "launch",
            "program": "${workspaceFolder}/bin/assign-1", //may change to your working assignment target e.g. Assignment-1: assign-1
            "args": [], // may give the test bc file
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
            "preLaunchTask": "C/C++: cpp build active file"
        }
    ]
}
```
As we previous instructions in configuration of VS Code and docker, now you need to set the `"program": "${workspaceFolder}/bin/assign-1"` in
launch.json in order to run the executable file of assign-1
### 2. debug in your code

#### *When you finish your code and run, the assertion triggered the abortion or stop then you need to inspect what's wrong with your program.

## Testing







