# Specific build instructions
## OSX (tested on Mojave)
```
git clone https://github.com/project-asgard/asgard.git
cd asgard
mkdir build
cd build
cmake ../ -DASGARD_BUILD_OPENBLAS=1
make
ctest
./asgard
```

## Cori GPU Node (NERSC)

1. Access the Cori login node:
```
ssh cori.nersc.gov
```

2. Purge all modules and start with only `esslurm`, which allows access to the Cori GPU nodes:

```
module purge
module load esslum
```

3. Request an allocation on a GPU node. This allocates approximately 1/8 of the CPUs, GPUs, and memory on 1 Cori GPU node:

```
salloc -C gpu --nodes=1 --ntasks=1 --cpus-per-task=10 -t 40 --exclusive --gpus=1 -A [project name]
```
(the `--cpus-per-task` argument is for logical cores, so set to 2x the number of physical cores you want.)

4. Then load some required modules. One typically compiles the CPU code with GCC and the GPU code with CUDA:

```
module load gcc cuda cmake
```

If one plans to compile an MPI version of the code, one also needs OpenMPI:

```
module load openmpi/4.0.3
```

Note that this specific version of the `openmpi` module is required, since the other `openmpi` modules are not configured for Cori GPU.

5. Make a build directory, compile the code. For a GPU version of the code *without* MPI:

```
mkdir build
cd build
cmake ../ -DASGARD_USE_CUDA=1
make -j
```

For a GPU version *with* MPI:

```
cmake ../ -DASGARD_USE_CUDA=1 -DASGARD_USE_MPI=1 -DCMAKE_CXX_COMPILER=mpicxx
```

You should find that ASGarD is able to detect an existing installation of BLAS on the Cori GPU nodes:

```
-- Found BLAS: /usr/lib64/libopenblas.so  
```

so it is no longer required to use Intel MKL, or to download and build OpenBLAS by hand. In fact it is recommended to avoid Intel MKL altogether, because the way Intel MKL uses OpenMP threads will cause Nsight Systems to hang when one attempts to profile the code.

6. Finally, use `srun` to launch the application. `srun` should be used regardless of whether the code was compiled with or without MPI, because GPUs are visible to the code in interactive jobs only when `srun` is used:

To run ASGarD using a single task (either 1 MPI rank, or without MPI at all), and with 1 OpenMP thread per core:

```
export OMP_NUM_THREADS=5
export OMP_PROC_BIND=spread
export OMP_PLACES=cores
srun -n 1 -c 10 asgard -p continuity_6 -l 3 -d 4
```

To run the code using multiple MPI ranks, with 1 GPU per rank:

```
export OMP_NUM_THREADS=2
export OMP_PROC_BIND=spread
export OMP_PLACES=cores
srun -n 2 -c 4 asgard -p continuity_6 -l 3 -d 4
```

Note that due to a constraint in the code, one must allocate as many GPUs as MPI tasks. So in the above example, the job would need to be allocated with `--gpus=2`, or else the code will fail at run time.