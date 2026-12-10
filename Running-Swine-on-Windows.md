# Running Swine using Windows:
The Swine Programming Language provides a batch script for building and executing the program from the source code.

# Using the batch script to build the compiler:
The provided batch script, build.bat, builds the Swine compiler from source and then immediately runs it on a Swine source file you give it. It needs no manual setup beyond the prerequisites below.

## Prerequisites
1. Visual Studio or Visual Studio Build Tools with the Desktop development with C++ workload. The script uses vswhere to find your Visual Studio install and loads the 64-bit developer environment. It looks for the newest installation, including prerelease versions.
2. clang++ (LLVM). Install it from a terminal with:
```
winget install LLVM.LLVM
```
After installing, open a new terminal so clang++ is on your PATH.

## Usage
From the project's root folder (where build.bat and main.cpp live), run:
```
build.bat <input-file>
```
For example:
```
build.bat examples\hello.swi
```