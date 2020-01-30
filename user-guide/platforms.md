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

after log in, request an interactive job.
e.g., for 30 minutes in length, all cpu cores, 1 gpu:
```
salloc -C gpu -N 1 -t 30 -c 80 --gres=gpu:1 -A [project name]
```
(the `c` argument is for all 40 cores (hyperthreading))

load some required modules:
```
module purge
module load esslurm intel PrgEnv-gnu cuda cmake
```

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
export OMP_PLACES=threads
export OMP_PROC_BIND=true
srun asgard -p continuity_6 -l 3 -d 4
```
