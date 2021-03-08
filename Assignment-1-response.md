# Assignment-1 response
## 0. standard folder layout
```
tree standard
├── CMakeLists.txt
├── CMakeLists.txt.in
├── gtest_mark
│   ├── Assignment-1.h
│   ├── CMakeLists.txt
│   ├── Test1.h
│   └── standard_Assignment-1.cpp
└── standard.txt
```
#### *Your folder will be named with your name instead of 'standard'

## 1. How to review
### 1.0 Check up your docker container ID in CLI `docker container ls`
```
$ docker container ls                                                         
CONTAINER ID   IMAGE                          COMMAND      CREATED         STATUS      PORTS     NAMES
ae9e5a5ee14a   svftools/svf-teaching:latest   "/bin/bash"   40 hours ago   Up 2 hours             epic_ardinghelli

```

- So that `ae9e5a5ee14a` is the current container ID number
### 1.1 Copy the folder to the current docker container
```
cd $file_path_you_downloaded
docker cp standard ae9e5a5ee14a:/home
```
### 1.2 Open your docker container

#### change the folder to `/home/standard`
[[https://raw.githubusercontent.com/charles32110/svfpic/main/pathfolder.png|width=400px]]

[[https://raw.githubusercontent.com/charles32110/svfpic/main/shortlists.png|width=400px]]

### 1.3 Set gtest break on failure
`export GTEST_BREAK_ON_FAILURE=1`

### 1.4 execute the test and inspect the details
#### *If there is one test not passed, you will get the report below from the `Terminal` shows that your program doesn't give the right answer of the expected paths.
```
[ RUN      ] Assignment1.test1
/home/standard/gtest_mark/Test1.h:89: Failure
Expected equality of these values:
  dfs->getPaths()
    Which is: { "START: 1->2->4->5->END", "START: 1->3->4->5->END" }
  expected
    Which is: { "START: 1->3->4->5->END", "START: 1>2->4->5->END" }
```
#### To skip the current wrong exceptions press `F5` on keyboard or press continue
![](https://raw.githubusercontent.com/charles32110/svfpic/main/continue.png)
## 2. Report or Arguments
- If you are not content with the test or scoring, please further contact to Guanqin: Guanqin.Zhang@uts.edu.au