# Omega-h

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

## Convert a Gmsh mesh file (.msh) into an Omega_h mesh file (.osh)

Converting a mesh file (.msh) generated with Gmsh into an omega_h mesh file (.osh) is performed in Omega_h with the `msh2osh` tool, which comes with Omega_h to handle this conversion.

Once Omega_h is installed in your root (e.g. ROOT=/home/username/project_dir) you should have the `msh2osh` executable in the following path:
ROOT/omega_h-install/bin/.

The user is invited to add this location to the list of _environment paths_ copying and pasting the following line to its ~/.bashrc file

```bash
export PATH=/home/username/project_dir/omega_h-install/bin/:$PATH
```
In this way the bin path will be added to the environment path variable ($PATH) of your machine. $PATH contains all environment paths as a string separated by `:`.

Update your environmental paths:

```bash
source ~/.bashrc
```
Check again all your environment paths:

```bash
echo $PATH
```

If the path is well set (e.g. no typos) and updated, running this line should output only your new environment path where msh2osh is present

```bash
which msh2osh
```

In order to avoid missing necessary libraries for conversion you would have to add /home/username/project_dir/omega_h-install/lib64 to 
the library path variable of your environment (called $LD_LIBRARY_PATH). Repeat steps precedents to modify your ~/.bashrc file.

```bash
export LD_LIBRARY_PATH=/home/username/project_dir/omega_h-install/lib64:$LD_LIBRARY_PATH
```

The tool `msh2osh` can be directly used from the command line to convert a filename.msh ---> filename.osh as here shown

```bash
msh2osh filename.msh filename.osh
```

### Example of function created to convert files automatically

This is function is an executable called `convert_msh` wrote in bash.

```bash
function convert_msh
{
    if [ $# -lt 1 ]; then # if less than one argument passed to function convert_msh -> print messages and return
        echo "msh file missing...";
        echo "usage: convert_msh *.msh";
        return;
    fi; 
    file=$1 # first argument is stored in variable file
    if [[ ! $file == *.msh ]]; then # check if file is a .msh file
        echo "error: file extension must be .msh";
        return;
    else
        echo "converting with msh2osh: $file --> ${file%.msh}.osh"
        msh2osh $file ${file%.msh}.osh; # if file is .msh then use msh2osh file to perform conversion into a .osh file
    fi
}
```