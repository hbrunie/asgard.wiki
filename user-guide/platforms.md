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

access the login node:
```
ssh cori.nersc.gov
```

load some required modules:
```
module purge
module load esslurm intel PrgEnv-gnu cuda cmake
```

next, request an allocation on a GPU node:
```
salloc -C gpu --nodes=1 --ntasks=1 --cpus-per-task=80 -t 40 --exclusive --gres=gpu:1 -A [project name]
```
(the `cpus-per-task` argument is for all 40 cores (hyperthreading))

make a build directory, make project:
```
mkdir build
cd build
cmake ../ -DASGARD_USE_CUDA=1
make -j
```

finally, use `srun` to launch the application:
```
export OMP_NUM_THREADS=40
srun asgard -p continuity_6 -l 3 -d 4
```

### Cori GPU node, multiple GPUs, same node

access the login node:
```
ssh cori.nersc.gov
```

load some required modules:
```
module purge
module load esslurm intel PrgEnv-gnu cuda cmake openmpi
```

next, request an allocation on a GPU node:
```
salloc -C gpu --nodes=1 --ntasks-per-node=2 --cpus-per-task=40 -t 40 --exclusive --gres=gpu:2 -A [project name]
```
(the `cpus-per-task` argument is for all 40 cores (hyperthreading), split between 2 ranks)

make a build directory, make project:
```
mkdir build
cd build
cmake ../ -DASGARD_USE_CUDA=1 -DASGARD_USE_MPI=1 -DCMAKE_CXX_COMPILER=mpicxx
make -j
```

finally, use `mpirun` to launch the application:
```
export OMP_NUM_THREADS=20
mpirun -n 2 asgard -p continuity_6 -l 3 -d 4
```
(note `-n 2` matches `--ntasks-per-node` and `--gres=gpu:2` above. `OMP_NUM_THREADS` should be set to ranks/cores.)

