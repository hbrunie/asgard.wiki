Welcome to the ASGarD User Guide!

This page contains a quickstart for building/running ASGarD. More details about
multiple topics can be found in the following pages.

- [[ASGarD user guide|user-guide]]
- [[method explanation|method]]
- [[developing on ASGarD|developing]]

# ASGarD Quickstart

Build and test ASGarD
```
$ git clone https://github.com/project-asgard/asgard.git
$ mkdir build && cd build
$ cmake ..
$ make -j
$ ctest -j8
```
- Building ASGarD
    - Requirements
        - C++17
        - CMake 3.13
        - Tested compilers: clang, g++
    - Options
        - BLAS/Lapack
        - NVIDIA GPU
        - MPI
    - Confirming the build
        - running tests
    - Special builds
        - [[Profiling and memory checking|profiling]]
        - [[Specific platforms|platforms]]
- Running ASGarD
    - [[Program options|program-options]]
    - [[Custom PDEs|custom-pdes]]
