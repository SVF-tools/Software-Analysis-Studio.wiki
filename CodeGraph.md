- CodeGraph is the demo program to dump PAG and ICFG

## CodeGraph Layout
```
CodeGraph/

|-- CMakeLists.txt
|-- CodeGraph.cpp
|-- graph
`-- src
    |-- swap.c
    `-- example.c
    
```
## LLVM IR Generation
```
cd ./CodeGraph/src
clang -S -c -Xclang -disable-O0-optnone -fno-discard-value-names -emit-llvm swap.c -o swap.ll
opt -S -mem2reg swap.ll -o swap.ll
```
## Run CodeGraph to generate PAG & ICFG

#### 1. cd to the CodeGraph folder and run compile.sh
```
cd /home/SVF-tools/SVF-Teaching/CodeGraph
./compile.sh src/swap.c
```
- you can notice the dot files have been generated in `/home/SVF-tools/SVF-Teaching/CodeGraph/src` folder
- if you have wrong with `permission denied ` when `./compile.sh src/swap.c`, you can enter ` chmod a+x compile.sh`

#### 2. Inspect the graph with extension

- you can refer to [visualize dot via extension](https://github.com/SVF-tools/SVF-Teaching/wiki/Assignment-2#3-debug-and-visualize-icfg)



