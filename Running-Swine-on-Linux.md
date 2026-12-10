# Running Swine using Linux.

The Swine repo comes with a convenient [shell script](https://github.com/MasonHoenig/Swine-Programming-Language/blob/af54bc42ac806e20f1f4c0b05bb0fd4bed21d20a/Source%20Code/build.sh) for building the compiler program from the provided source code.

# Using the shell script to build the compiler.
The provided script should be executable be default, but if for whatever reason it isn't you can use the standard `chmod u+x (path_to_file)`.

Assuming it is executable, it's as easy as `./build.sh (file_to_compile)` (Assuming that you are in Source Code). This will build the compiler from scratch and generate two files: "compiler.exe" and "output.exe".

**compiler.exe** is the built compiler. You can now just run `./compiler.exe (file_to_compile)` to avoid having to re-build the compiler every single time.

**output.exe** is the compiled executable for the *.swi program you input.