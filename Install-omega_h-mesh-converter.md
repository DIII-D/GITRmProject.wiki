## Omega-h

The library omega_h is required to install and run GITR-M and to convert a mesh file, e.g. from SimModeler or GMSH, into an omega_h format. 
The instructions below are for installing omega_h for the purpose of converting meshes.

## Install on GA Omega cluster (Omega is the name of the cluster... omega_h is the library...)

**Authorizations first!**
You must first request permission to access this GitHub project: git@github.com:SCOREC/omega_h.git

**Define your project directory and .sh installation file**

a) Choose a directory for omega_h installation, this is going to be your project directory

b) Move into your project_directory and create a file called for example `install_omega_h.sh`

c) Copy the bash script down below and paste it into `install_omega_h.sh`

d) Save it

e) Make it executable running the following command

```bash
chmod +x install_omega_h.sh
```
To run `install_omega_h.sh` you'll only need to type:

```bash
./install_omega_h
```

**Before starting - Modify your installation file**

Before running `install_omega_h.sh', remember to always set the root path first (i.e. your project directory path) in it, as reported down below:

```bash
export ROOT=/home/username/boundary/project_dir
```

- IF YOU ARE CONVERTING A MESH FROM GMSH follow these steps

1. Remove all lines with the word SIMMETRIX contained in `install_omega_h.sh':

2. Disable building of omega_h to support simmetrix in cmake options:

```bash 
-DOmega_h_USE_SimModSuite=off \
```

### Script to copy in your installation file and modify

```bash
export ROOT=/home/username/boundary/project_dir
export OH=$ROOT/omega_h-install
export CMAKE_PREFIX_PATH=$OH:$CMAKE_PREFIX_PATH
export BDIR=$ROOT/build-omegah-kokkosOff-cudaOff-simOn/install
export SIMMETRIX_ROOT=/home/guterlj/boundary/simmetrix/ 
export SIMMETRIX_INCLUDE_DIR=$SIMMETRIX_ROOT/2023.1-231028/include
export SIMMETRIX_LIB_DIR=$SIMMETRIX_ROOT/2023.1-231028/lib/x64_rhel8_gcc83
#mpicxx here /fusion/usc/c8/opt/env/gcc-8.3.1/bin/

module purge
module load env/gcc8.x
cd $ROOT
git clone --branch master git@github.com:SCOREC/omega_h.git
git pull
rm -rf $BDIR
mkdir -p $BDIR
mkdir -p $OH
cmake -S omega_h -B ${BDIR%%install}\
  -DCMAKE_INSTALL_PREFIX=$OH \
  -DBUILD_SHARED_LIBS=ON \
  -DOmega_h_USE_CUDA=OFF \
  -DOmega_h_USE_MPI=OFF \
  -DBUILD_TESTING=on \
  -DOmega_h_USE_SimModSuite=on \
  -DSIMMETRIX_INCLUDE_DIR=$SIMMETRIX_INCLUDE_DIR \
  -DSIMMETRIX_LIB_DIR=$SIMMETRIX_LIB_DIR \
  -DCMAKE_C_COMPILER=/fusion/usc/c8/opt/env/gcc-8.3.1/bin/mpicc \
  -DCMAKE_CXX_COMPILER=/fusion/usc/c8/opt/env/gcc-8.3.1/bin/mpicxx \
  -DCMAKE_PREFIX_PATH=/fusion/usc/c8/opt/env/gcc-8.3.1/lib/

cd ${BDIR%%install}
make -j8 install
```