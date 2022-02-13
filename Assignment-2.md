## Assignment-2 folder layout
```
$tree Assignment-2
├── Assignment-2.cpp
├── Assignment-2.h
├── CMakeLists.txt
├── Test2.cpp
└── testcase
    ├── bc
    │   ├── test1.ll
    │   └── test2.ll
    ├── dot
    │   ├── icfg_test1.dot
    │   └── icfg_test2.dot
    └── src
        ├── test1.c
        └── test2.c
```
## 1. Get the latest assignment-2 code template
#### * Before coding, please type `cd $HOME/Teaching-Software-Analysis` and `git pull` in your terminal to make sure you always have the latest version of the code template before each assignment.

If `git pull` fails due to the conflict with your local changes, type `git stash` to store your current code in a temporal branch and type `git pull ` again. If you want to retrieve your code back, type `git stash pop`.

[[https://raw.githubusercontent.com/SVF-tools/Teaching-Software-Analysis/images/Update.png|width=600px]]

Make sure to [switch your program to `assign-2`](https://github.com/SVF-tools/Teaching-Software-Analysis/wiki/Installation-of-Docker,-VSCode-and-its-extensions#21-switching-programs) before coding.

## 2. Assignment 2 task
1. Implement `DFS` methods of class `ICFGTraversal` in [`Assignment-2.cpp`](https://github.com/SVF-tools/Teaching-Software-Analysis/blob/main/Assignment-2/Assignment-2.cpp)
2. Pass the test without any assertion by [`Test2.cpp`](https://github.com/SVF-tools/Teaching-Software-Analysis/blob/main/Assignment-2/Test2.cpp). 
3. Submit `Assignment-2.cpp` to canvas.  Your implementation will be evaluated against our 10 internal tests. You will get the full marks if your code can pass them all. Unfortunately, our internal tests are publicly available. Here, we only provided limited test cases in `Test2.cpp`. You are encouraged to add more test cases by yourself to validate the correctness of your implementation.


#### *You will be working on `Assignment-2.cpp` only and there is **NO** need to modify other files under the Assignment-2 folder
SVF APIs to help with your implementation [SVF CPP API](https://github.com/SVF-tools/Teaching-Software-Analysis/wiki/SVF-CPP-API).

## 3. Debug and visualize ICFG
Visualize ICFG by following [here](https://github.com/SVF-tools/Teaching-Software-Analysis/wiki/CodeGraphs#4-visualize-icfg-and-pag)

We have also provided two test cases `testcase/src/test1.c` and `testcase/src/test2.c` and their corresponding LLVM bc files. You are encouraged to add more test cases by yourself to validate the correctness of your implementation.

