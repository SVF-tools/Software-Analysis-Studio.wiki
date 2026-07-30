## Assignment-1 folder layout
```
$tree Assignment-1
├── Assignment-1.cpp
├── Assignment-1.h
├── CMakeLists.txt
└── test-exes
    ├── Test.cpp
    ├── test1.graph.txt
    ├── test2.graph.txt
    └── test3.graph.txt
```

## 1. Assignment 1 coding task

- Implement methods `printPath` and `DFS` of class `GraphTraversal` in [`Assignment-1.cpp`](https://github.com/SVF-tools/Software-Analysis-Studio/blob/main/Assignment-1/Assignment-1.cpp).
- Pass the tests without any assertion using [`test-exes/Test.cpp`](https://github.com/SVF-tools/Software-Analysis-Studio/blob/main/Assignment-1/test-exes/Test.cpp).
- Submit `Assignment-1.cpp` to canvas. Your implementation will be evaluated against our 10 internal tests. You will get the full marks if your code can pass them all. Our internal tests are not publicly available. You are encouraged to add more test cases by yourself to validate the correctness of your implementation.


#### *You will be working on `Assignment-1.cpp` only and there is **NO** need to modify other files under the Assignment-1 folder

## 2. Configuration && debugging 
### 1. [launch.json](https://github.com/SVF-tools/Software-Analysis-Studio/blob/main/.vscode/launch.json)
You need to set the "program" to be the executable file of Assignment 1, i.e., "${workspaceFolder}/bin/ass1" and arg as "${workspaceFolder}/Assignment-1/test-exes/test1.graph.txt" in
launch.json in order to run and debug

<img width="589" height="381" alt="image" src="https://github.com/user-attachments/assets/a8b9b658-14f8-445e-a5cb-cf872b78f178" />


### 3. Debug your code

#### *If there is an assertion or unexpected output, you will need to debug and find bugs.

#### Step 1: Set the breakpoint where you want to stop your program and press the 'debug' button

[[https://raw.githubusercontent.com/charles32110/svfpic/main/ass-1debug1.png|width=800px]]

#### Step 2: 'Step over' /'Step in' / 'Step out' 
- 'Step over' to the next step of your program
- 'Step in' to the current line of your program
- 'Step out' to mainstream of your program where you stepped in before

[[https://raw.githubusercontent.com/charles32110/svfpic/main/ass-1debug2.png|width=800px]]

#### Step 3: During your debugging, you can also watch the value of a variable you are interested in. 




-------

#### More information about C++

- https://www.learn-cpp.org
- https://www.w3schools.com/cpp/ 
- https://www.learncpp.com
- https://www.programiz.com/cpp-programming 
- https://www.tutorialspoint.com/cplusplus/
