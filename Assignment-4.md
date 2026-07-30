## Assignment-4 folder layout
```
$tree Assignment-4
|-- Assignment-4.cpp
|-- Assignment-4.h
|-- CMakeLists.txt
|-- Z3Mgr.cpp
|-- Z3Mgr.h
|-- Z3SSEMgr.cpp
|-- Z3SSEMgr.h
`-- test-sse.cpp
```
## 1. Get the latest Assignment-4 code template

Make sure to [switch your program to `ass4`](https://github.com/SVF-tools/Software-Analysis-Studio/wiki/Installation-of-Docker,-VSCode-and-its-extensions#21-switching-programs) before coding.

## 2. Assignment 4 task
1. Implement `readSrcSnkFromFile`, `printICFGPath` and `aliasCheck` of class `TaintGraphTraversal` in [`Assignment-4.cpp`](https://github.com/SVF-tools/Software-Analysis-Studio/blob/main/Assignment-4/Assignment-4.cpp).
2. Pass the tests without any assertion using [`test-sse.cpp`](https://github.com/SVF-tools/Software-Analysis-Studio/blob/main/Assignment-4/test-sse.cpp).
3. Submit `Assignment-4.cpp` to canvas. Your implementation will be evaluated against our internal tests, which are not publicly available. You are encouraged to add more test cases by yourself to validate the correctness of your implementation.

SVF APIs to help with your implementation [SVF CPP API](https://github.com/SVF-tools/Software-Analysis-Studio/wiki/SVF-CPP-API).


#### *You will be working on `Assignment-4.cpp` only and there is **NO** need to modify other files under the Assignment-4 folder

## 3. Debugging and test cases.
The public test driver is [`test-sse.cpp`](https://github.com/SVF-tools/Software-Analysis-Studio/blob/main/Assignment-4/test-sse.cpp).

Make sure your implementations of [Assignment-2.cpp](https://github.com/SVF-tools/Software-Analysis-Studio/blob/main/Assignment-2/Assignment-2.cpp) and [Assignment-3.cpp](https://github.com/SVF-tools/Software-Analysis-Studio/blob/main/Assignment-3/Assignment-3.cpp) are in place. Class `TaintGraphTraversal` is a child class of `ICFGTraversal` and uses the DFS method implemented in Assignment 2 for control-flow traversal. Andersen's analysis implemented in Assignment 3 is also used for checking aliases between two pointers.

* `readSrcSnkFromFile`: general C++ file reading [link1](https://www.tutorialspoint.com/cplusplus/cpp\_files\_streams.htm),
    [link2](https://www.cplusplus.com/doc/tutorial/files/),
    [link3](https://linuxhint.com/cplusplus_read_write/) or
    [link4](https://opensource.com/article/21/3/ccc-input-output).
* `printICFGPath` : similar to `printICFGPath` in Assignments 2 and 3.
* `aliasCheck`: please follow the SVF APIs [link1](https://github.com/SVF-tools/Software-Analysis-Studio/wiki/SVF-CPP-API#icfgnode), [link2](https://github.com/SVF-tools/Software-Analysis-Studio/wiki/SVF-CPP-API#alias-relations), and [link3](https://github.com/SVF-tools/Software-Analysis-Studio/wiki/SVF-CPP-API#svfutil)
