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
## 1. Get the latest code template
#### * Before coding, please type `cd $HOME/Software-Analysis-Studio` and `git pull` in your terminal to make sure you always have the latest version of the code template.

<img width="423" height="85" alt="image" src="https://github.com/user-attachments/assets/3e5b2623-1ee2-4a63-ab38-601e9688ba9d" />


## 2. LLVM IR Generation
#### * Use `control + ~` to call out command line
#### Option 1: Generate LLVM IR of `swap.c` via the following command line 
```
cd /home/SVF-tools/Software-Analysis-Studio/CodeGraph
clang -S -c -O0 -fno-discard-value-names -emit-llvm src/swap.c -o swap.ll
opt -S -p=mem2reg swap.ll -o swap.ll
```

#### Option 2:  Generate LLVM IR via `compile.sh`
```
cd /home/SVF-tools/Software-Analysis-Studio/CodeGraph
sh compile.sh src/swap.c
```

The two .ll file (i.e., swap.ll) will be generated under the `/home/SVF-tools/Software-Analysis-Studio/CodeGraph` folder


## 3. Run and Debug your CodeGraph 
#### 3.1 [launch.json](https://github.com/SVF-tools/Software-Analysis-Studio/edit/main/.vscode/launch.json)
You need to set the `"program"` to be the executable file of CodeGraph, i.e., `"${workspaceFolder}/bin/codegraph"` in
launch.json in order to run and debug

You need to set the `"args"` to be the .ll file you have just generated, i.e., `"${workspaceFolder}/CodeGraph/swap.ll"` in
launch.json in order to run and debug

#### 3.2 Click the run button

- The two dot files (i.e, `swap.ll.icfg.dot` and `swap.ll.pag.dot`) will be generated under the `/home/SVF-tools/Software-Analysis-Studio/CodeGraph` folder

## 4. Visualize ICFG and PAG (SVFIR graph)
#### 4.1 VSCode Graphviz Interactive Preview extensions

[[https://raw.githubusercontent.com/charles32110/svfpic/main/graphviz.png |width=650px]]
#### 4.2 Open the dot file and graph visualization

- Open the dot file under, for example, `/home/SVF-tools/Software-Analysis-Studio/CodeGraph/swap.ll.icfg.dot` which is the ICFG of the program and call out the command palette

[[https://raw.githubusercontent.com/charles32110/svfpic/main/hviz_0.png|width=650px]]

- Enter `Graphviz` and select `Interactive Preview (beside)

[[https://raw.githubusercontent.com/charles32110/svfpic/main/hviz_1.png|width=650px]]

- You will see the ICFG on the right hand side

[[https://raw.githubusercontent.com/charles32110/svfpic/main/hviz_2.png|width=650px]]

