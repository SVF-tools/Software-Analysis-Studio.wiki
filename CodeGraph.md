- CodeGraph is the demo program sample to understand LLVM IR and their graph representations, i.e., ICFG and PAG 

## CodeGraph Layout
```
CodeGraph/

|-- CMakeLists.txt
|-- CodeGraph.cpp
`-- src
    |-- swap.c
    `-- example.c
    
```

## 1. LLVM IR Generation

### Option 1: Generate LLVM via the following command line
```
cd ./CodeGraph/src
clang -S -c -Xclang -disable-O0-optnone -fno-discard-value-names -emit-llvm swap.c -o swap.ll
opt -S -mem2reg swap.ll -o swap.ll
```

#### Option 2:  Generate LLVM IR via `compile.sh`
```
cd /home/SVF-tools/SVF-Teaching/CodeGraph
./compile.sh src/swap.c
```

- you can notice the dot files have been generated in `/home/SVF-tools/SVF-Teaching/CodeGraph/src` folder
- if you have `permission denied ` when running `./compile.sh src/swap.c`, you can type ` chmod a+x compile.sh` in the terminal

## 2. Debug and visualize ICFG
#### 2.1 VSCode Graphviz Interactive Preview extensions

[[https://raw.githubusercontent.com/charles32110/svfpic/main/graphviz.png |width=650px]]
#### 2.2 Open the dot file and graph visualization

- Open the dot file under, for example, `/home/SVF-tools/SVF-Teaching/CodeGraph/src` which is the ICFG of the program and call out the command palette

[[https://raw.githubusercontent.com/charles32110/svfpic/main/hviz_0.png|width=650px]]

- Enter `Graphviz` and select `Interactive Preview (beside)

[[https://raw.githubusercontent.com/charles32110/svfpic/main/hviz_1.png|width=650px]]

- You will see the ICFG on the right hand side

[[https://raw.githubusercontent.com/charles32110/svfpic/main/hviz_2.png|width=650px]]


