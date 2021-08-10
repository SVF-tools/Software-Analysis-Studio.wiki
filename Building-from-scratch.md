These are instructions for building LLVM, SVF, and the assignments (SVF-Teaching) from scratch. This is useful if you like to work with your own editor or terminal or have trouble with Docker, the image, or VSCode (M1 Macs currently do).

## 0 - Pre-requisites

These instructions are for UNIX-y systems like Linux or macOS. Windows Subsystem for Linux might do as well.

## 1 - Install CMake

Install CMake through your package manager. Some possibilities (these commands may require use of `sudo`):
* Debian and Ubuntu based systems
```
$ apt-get install cmake
```

* macOS using Homebrew
```
$ brew install cmake
```

* macOS using MacPorts
```
$ port install cmake
```

If you run into an error about permissions, prefix the command with `sudo`, e.g. `sudo apt-get install cmake`.

Alternatively, install CMake according to the [CMake website](https://cmake.org/install/) (make sure to update your `PATH` to include `cmake`).

## 2 - Create a fresh directory

We will do everything in this directory.
```
$ mkdir ses1b
$ cd ses1b
```

## 3 - Build LLVM

Retrieve the LLVM sources and extract them.
```
$ curl -L https://github.com/llvm/llvm-project/releases/download/llvmorg-12.0.0/llvm-12.0.0.src.tar.xz > llvm.tar.xz
$ tar -xvf llvm.tar.xz
```

Create a directory to build LLVM in.
```
$ mkdir llvm-12-build
$ cd llvm-12-build
```

Configure.
```
$ cmake ../llvm-12.0.0.src/
```

Build. 8 can be replaced with the number of available CPU cores on your machine. On an 8GB M1 MacBook Air, this should take about 20 minutes.
```
$ make -j8
```

Save the full path to our LLVM build in a variable (which will be used to build SVF and SVF-Teaching later).
```
$ export LLVM_DIR=$(pwd)
```

Finally, move up a level.
```
$ cd ..
```

(Optional.) Delete the sources to save disk space. We've built what we need from them.
```
rm -r llvm.tar.xz
```

## 4 - Build SVF

Grab the SVF sources.
```
$ git clone https://github.com/SVF-Tools/SVF.git
$ cd SVF
```

Build. This should take a few minutes.
```
$ ./build.sh
```

Save the full path to our SVF build in a variable (which will be used to build SVF-Teaching next).
```
$ export SVF_DIR=$(pwd)
```

Finally, move up a level.
```
$ cd ..
```

## 5 - Build SVF-Teaching

Grab the SVF-Teaching sources.
```
$ git clone https://github.com/SVF-tools/SVF-Teaching
$ cd SVF-Teaching
```

Configure. We use the `Debug` build type to make debugging your assignments easier.
```
$ cmake -DCMAKE_BUILD_TYPE=Debug .
```

Build.
```
$ make
```

Congratulations! All built.

## 6 - Running and debugging your assignments

If you take a peak in the `bin` directory, you can see your assignments, the hello world program, and the code graph program. To run the hello world program for example, you can
```
$ ./bin/hello
```

With your favourite text editor, you can modify the sources in directories like `Assignment-1` or `HelloWorld`, run `make` again, and then rerun your programs.

To debug assignments, simply run your assignment with a debugger (like LLDB or GDB), for example:
```
$ lldb ./bin/hello
```

Some resources on LLDB:
* [Tutorial](https://lldb.llvm.org/use/tutorial.html)
* [A simpler tutorial](https://aaronbloomfield.github.io/pdr/tutorials/02-lldb/index.html)
* [LLDB for GDB users (useful reference even for those new to either)](https://lldb.llvm.org/use/map.html)