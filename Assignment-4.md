## Assignment-4 folder layout
```
$tree Assignment-4
|-- Assignment-4.cpp
|-- Assignment-4.h
|-- CMakeLists.txt
|-- Test4.cpp
`-- testcase
    |-- bc
    |   |-- test1.ll
    `-- src
        |-- test1.c
```
## 1. Get the latest Assignment-4 code template
#### * Before coding, please type `cd $HOME/Teaching-Software-Analysis` and `git pull` in your terminal to make sure you always have the latest version of the code template before each assignment.


##### If `git pull` fails due to the conflict with your local changes, type `git stash` to store your current code in a temporal branch and type `git pull ` again. If you want to retrieve your code back, type `git stash pop`.

[[https://raw.githubusercontent.com/SVF-tools/Teaching-Software-Analysis/images/Update.png|width=600px]]

Make sure to [switch your program to `assign-4`](https://github.com/SVF-tools/Teaching-Software-Analysis/wiki/Installation-of-Docker,-VSCode-and-its-extensions#21-switching-programs) before coding.

## 2. Assignment 4 task
1. Implement `readSrcSnkFromFile`, `printICFGPath` and `aliasCheck` of class `TaintGraphTraversal` in [`Assignment-4.cpp`](https://github.com/SVF-tools/Teaching-Software-Analysis/blob/main/Assignment-4/Assignment-4.cpp)
2. Pass the test without any assertion by [`Test4.cpp`](https://github.com/SVF-tools/SVF-Teaching/blob/main/Assignment-4/Test4.cpp)
3. Submit `Assignment-4.cpp` to canvas. Your implementation will be evaluated against our 10 internal tests. You will get the full marks if your code can pass them all. Unfortunately, our internal tests are publicly available. Here, we only provided limited test cases in `Test4.cpp`. You are encouraged to add more test cases by yourself to validate the correctness of your implementation.

SVF APIs to help with your implementation [SVF CPP API](https://github.com/SVF-tools/Teaching-Software-Analysis/wiki/SVF-CPP-API).


#### *You will be working on `Assignment-4.cpp` only and there is **NO** need to modify other files under the Assignment-4 folder

## 3. Debugging and test cases.
We provided [two test cases with their corresponding LLVM bc files](https://github.com/SVF-tools/Teaching-Software-Analysis/tree/main/Assignment-4/testcase).

Make sure you previously implemented [Assignment-2.cpp](https://github.com/SVF-tools/Teaching-Software-Analysis/blob/main/Assignment-2/Assignment-2.cpp) and [Assignment-3.cpp](https://github.com/SVF-tools/Teaching-Software-Analysis/blob/main/Assignment-3/Assignment-3.cpp) are in place. Class `TaintGraphTraversal` is a child class of `ICFGTraversal` and will use the [DFS](https://github.com/SVF-tools/Teaching-Software-Analysis/blob/main/Assignment-4/Assignment-4.cpp#L88) method implemented in Assignment 2 for control-flow traversal. Andersen's analysis implemented in Assignment 3 will also be used for [checking aliases](https://github.com/SVF-tools/Teaching-Software-Analysis/blob/main/Assignment-4/Assignment-4.cpp#L87) between two pointers. 

* `readSrcSnkFromFile`: general C++ file reading [link1](https://www.tutorialspoint.com/cplusplus/cpp\_files\_streams.htm),
    [link2](https://www.cplusplus.com/doc/tutorial/files/),
    [link3](https://linuxhint.com/cplusplus_read_write/) or
    [link4](https://opensource.com/article/21/3/ccc-input-output).
* `printICFGPath` : similar to `printICFGPath` in Assignments 2 and 3.
* `aliasCheck`: please follow the SVF APIs [link1](https://github.com/SVF-tools/Teaching-Software-Analysis/wiki/SVF-CPP-API#icfgnode), [link2](https://github.com/SVF-tools/Teaching-Software-Analysis/wiki/SVF-CPP-API#alias-relations), and [link3](https://github.com/SVF-tools/Teaching-Software-Analysis/wiki/SVF-Cpp-API#svfutil)