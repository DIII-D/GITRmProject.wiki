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
# Set the ROOT environment variable to the directory containing the omega_h_mesh_converter project
export ROOT=/home/cappellil/omega_h_mesh_converter

# Set the OH environment variable to the omega_h installation file/directory within the project omega_h_mesh_converter
export OH=$ROOT/omega_h-install

# Add the OH path to the CMAKE_PREFIX_PATH environment variable to help CMake find dependencies
export CMAKE_PREFIX_PATH=$OH:$CMAKE_PREFIX_PATH

# Set the build directory BDIR for omega_h with specific configurations (Kokkos off, CUDA off, SimModSuite on)
# directory where build files are located

export BDIR=$ROOT/build-omegah-kokkosOff-cudaOff-simOn/install

# Commented out line for setting custom mpicxx compiler path (was possibly used for MPI builds)
# mpicxx here /fusion/usc/c8/opt/env/gcc-8.3.1/bin/

# Remove all currently loaded modules
module purge

# Load a specific environment module for GCC version 8.x
module load env/gcc8.x

# Change to the project root directory
cd $ROOT

# Clone the omega_h repository from GitHub, checking out the master branch 
git clone --branch master git@github.com:SCOREC/omega_h.git

# Pull the latest changes from the repository (in case the repository was already cloned)
git pull

# Remove the current build directory to ensure a clean build
rm -rf $BDIR

# Create the necessary directories for the new build and installation
mkdir -p $BDIR
mkdir -p $OH

# For comment on cmake read text below

cmake -S omega_h -B ${BDIR%%install} \
  -DCMAKE_INSTALL_PREFIX=$OH \
  -DBUILD_SHARED_LIBS=ON \
  -DOmega_h_USE_CUDA=OFF \
  -DOmega_h_USE_MPI=OFF \
  -DBUILD_TESTING=on \
  -DOmega_h_USE_SimModSuite=off \
  -DCMAKE_C_COMPILER=/fusion/usc/c8/opt/env/gcc-8.3.1/bin/mpicc \
  -DCMAKE_CXX_COMPILER=/fusion/usc/c8/opt/env/gcc-8.3.1/bin/mpicxx \
  -DCMAKE_PREFIX_PATH=/fusion/usc/c8/opt/env/gcc-8.3.1/lib/

# Navigate to the build directory (excluding 'install' from the path)
cd ${BDIR%%install}

# Compile and install the project using 8 parallel jobs
make -j8 install


### CMAKE CODE EXPLAINATION

# Run CMake to configure the build system with various options:
# cmake: checks the project’s configuration files (typically CMakeLists.txt) to set up the environment, find dependencies, and generate necessary build files.

# -S :specify the Source directory as "omega_h" (where Cmake configuration files are located, such as CmakeLists.txt to setup the environment, 
# find dependencies and generate build files)

# -B: specify the Build directory using ${BDIR%%install} (removing 'install' from $BDIR). this is the directory where CMake will generate the build system
# (such as Makefiles or project files) and store intermediate files during compilation.

# ${BDIR%%install}: this syintax in bash means you take the path variable BDIR and %%install means to remove the longest possible match of pattern (install)
# from the end of the variable's value

# -DCMAKE_INSTALL_PREFIX=$OH \ Set the installation prefix to $OH. This defines the installation directory where the built project (executables, libraries, headers, etc.) 
# will be installed after the make install command is run.
# in this case the installed file is in OH=$ROOT/omega_h-install. So it expands to /home/cappellil/omega_h_mesh_converter/omega_h-install

# -DBUILD_SHARED_LIBS=ON:
# This tells CMake to build shared libraries (dynamically linked) rather than static libraries.
# Shared libraries are .so files on Linux (or .dll on Windows). These files are loaded at runtime, and multiple programs can use the same library without 
# embedding the entire code.
# Turning this on makes the project generate shared libraries, which is beneficial for reducing the size of the binaries and allowing for dynamic updates.

# -DOmega_h_USE_CUDA=OFF:
# This disables CUDA support in the Omega_h project.
# CUDA is a parallel computing platform and programming model developed by NVIDIA for using GPUs. If set to ON, Omega_h would be built with support 
# for running on NVIDIA GPUs.
# In this case, the script turns it off, indicating the build is for CPU only (no GPU acceleration).

# -DOmega_h_USE_MPI=OFF:
# This disables MPI (Message Passing Interface) support in Omega_h.
# MPI is a standard for distributed computing, commonly used in high-performance computing (HPC) environments for parallel processing across different nodes.
# It is set to off, because as a conservative move (avoid problems related to MPI) when installing omega_h outside of GITRm where MPI for omega_h is not needed.
# Since MPI is off this build will not support distributed-memory parallelism using MPI, meaning it will only run in single-process or shared-memory environments.

# -DBUILD_TESTING=on:
# This enables the building of tests for the Omega_h project.
# By setting this option to on, CMake will build the project's test suite, allowing you to verify the correctness of the software by running those tests after the build process.
# It is useful for development environments where validation and regression testing are essential.

# -DOmega_h_USE_SimModSuite=off:
# This disables the use of SimModSuite in the Omega_h project.
# SimModSuite is a set of tools developed by Simmetrix for simulation modeling, typically used for mesh generation and geometry handling in scientific computing.
# Setting this to ensure that Omega_h will not be built to support SimModSuite and Simmetrix. 

# -DCMAKE_C_COMPILER=/fusion/usc/c8/opt/env/gcc-8.3.1/bin/mpicc:
# This specifies the C compiler to be used for building the project.
# In this case, the script uses mpicc, which is the MPI-enabled C compiler, part of the GCC 8.3.1 environment on the system.
# Even though MPI is disabled (DOmega_h_USE_MPI=OFF), this C compiler is still used. This could be because the MPI compilers are also capable of non-MPI builds.

# -DCMAKE_CXX_COMPILER=/fusion/usc/c8/opt/env/gcc-8.3.1/bin/mpicxx:
# This specifies the C++ compiler to be used for building the project.
# Similar to the previous line, the script uses mpicxx, which is the MPI-enabled C++ compiler (part of GCC 8.3.1), even though MPI support is disabled in the configuration.

# -DCMAKE_PREFIX_PATH=/fusion/usc/c8/opt/env/gcc-8.3.1/lib/:
# This tells CMake where to look for additional libraries or packages during the configuration process.
# The specified path /fusion/usc/c8/opt/env/gcc-8.3.1/lib/ likely contains the GCC 8.3.1 libraries or other dependencies needed by the build system.
# Setting the CMAKE_PREFIX_PATH ensures that CMake can find these libraries when linking the project during the build.

# If MPI is off (-DOmega_h_USE_MPI=OFF), 
# it is more appropriate to use the standard compilers, gcc and g++, rather than the MPI-enabled versions. 

# -DCMAKE_C_COMPILER=/fusion/usc/c8/opt/env/gcc-8.3.1/bin/mpicc \
# -DCMAKE_CXX_COMPILER=/fusion/usc/c8/opt/env/gcc-8.3.1/bin/mpicxx \

# for simplicity the mpi versions will be left since they work anyway.

```