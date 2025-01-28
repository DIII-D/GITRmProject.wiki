# BEFORE INSTALLATION

GITRm consists of multiple GitHub projects. During installation, each module is fetched and compiled locally (you can verify this by reviewing the 'install_gitrm.sh' file, which is provided in the next section of this wiki page). Therefore, it is essential to have access to all GitHub repositories before beginning the installation process.

Here is a list of all the projects you will need access to (note that access to the parent repositories as SCOREC could be also required):

- KOKKOS (https://github.com/kokkos/kokkos.git)
- OMEGA_H (https://github.com/SCOREC/omega_h.git)
- ENGPAR (https://github.com/SCOREC/EnGPar.git engpar)
- CABANA (https://github.com/ECP-copa/Cabana.git cabana)
- PUMIPIC (https://github.com/SCOREC/pumi-pic.git)
- GITRM (git@github.com:DIII-D/gitrm.git)

# INSTALLATION

Once you have obtained all the necessary GitHub authorizations, installing GITRm on Omega should be straightforward.

1) Choose your root path **in omega** (i.e. the path where you intend to install GITRm). For instance this could be: /home/username/GITRm_install

2) Copy and save the following bash script (which we will call 'install_gitrm.sh') in your root directory (e.g. in GITRm_install)

```bash
#!/bin/bash
module purge
#git clone --branch env-gcc-11 git@github.com:GAmfe/css-omega-modules.git 
#module use ${PWD}/css-omega-modules
module load env/gcc8.x

# PATHS SETTING

export ROOT=/home/username/GITRm_install
export BUILD=build_OmegaGA
export KK=$ROOT/${BUILD}-kokkos/install
export PP=$ROOT/${BUILD}-pumipic/install
export ENGPAR=$ROOT/${BUILD}-engpar/install
export OH=$ROOT/${BUILD}-omegah/install
export H5=$ROOT/${BUILD}-hdf5
export CAB=$ROOT/${BUILD}-cabana/install
export H5_INCLUDE_=${H5}/include/hdf5.h
export OMPI_CXX=$ROOT/kokkos/bin/nvcc_wrapper
export GITRM=$ROOT/${BUILD}-gitrm/install
export OMPI_CC=gcc
export CMAKE_PREFIX_PATH=$PP:$KK:$OH:$CAB:$ENGPAR:$PP:$OMPI_CXX:$CMAKE_PREFIX_PATH
export MPICC=/fusion/usc/c8/opt/env/gcc-8.3.1/bin/mpicc
cd $ROOT
if [ ! -d $H5 ]
then
mkdir -p $H5
wget https://support.hdfgroup.org/ftp/HDF5/current/src/CMake-hdf5-1.10.5.tar.gz
tar -xvzf CMake-hdf5-1.10.5.tar.gz
cd CMake-hdf5-1.10.5/hdf5-1.10.5/
rm -r CMakeCache.txt CMakeFiles/
./configure --enable-cxx --prefix=$H5
#cd hdf5-1.4.4
#./configure --prefix=$H5 --enable-cxx --share
make -j 24 install
echo "\n---------- HDF5 install completed -------------\n"
cd $ROOT

fi 
module load nvidia_hpc_sdk/20.11
mkdir -p $ROOT
cd $ROOT

# INSTALL NETCDF
#NETCDF >=4.6.3 (git checkout #VERSION)

if [ ! -d $NETCDF ]
then
mkdir -p $NETCDF
git clone https://github.com/Unidata/netcdf-c.git


cd ${NETCDF%%install}
cmake ../netcdf-c -DCMAKE_CXX_COMPILER=$ROOT/kokkos/bin/nvcc_wrapper -DCMAKE_INSTALL_PREFIX=$NETCDF
make -j 8 install
cd ..
fi 
echo "\n---------- netcdf-c install completed -------------\n"


# INSTALL KOKKOS
#KOKKOS -> 3.7.01 (git checkout #VERSION)

if [ ! -d $KK ]
then
mkdir -p $KK
git clone https://github.com/kokkos/kokkos.git
cd kokkos
# git checkout 3.7.01
git checkout 3.7.01
cd ..

cd ${KK%%install}
cmake ../kokkos -DCMAKE_CXX_COMPILER=$ROOT/kokkos/bin/nvcc_wrapper \ 
 -DKokkos_ARCH_VOLTA70=ON \
 -DKokkos_ENABLE_SERIAL=ON \
 -DKokkos_ENABLE_OPENMP=off \
 -DKokkos_ENABLE_CUDA=on \
 -DKokkos_ENABLE_CUDA_LAMBDA=on \
 -DKokkos_ENABLE_DEBUG=on \
 -DKokkos_ENABLE_PROFILING=on \
 -DCMAKE_INSTALL_PREFIX=$KK

make -j 8 install
cd ..
fi 
echo "\n---------- kokkos install completed -------------\n"

# omega_h
if [ ! -d $OH ]
then
git clone https://github.com/SCOREC/omega_h.git
cd omega_h
git checkout e1be29b09848166ed17899de88af7851b94f7ba5
[ -d $OH ] && rm -rf ${OH%%install}
mkdir -p $OH
cd ${OH%%install}
cmake ../omega_h \
  -DCMAKE_INSTALL_PREFIX=$OH \
  -DBUILD_SHARED_LIBS=OFF \
  -DOmega_h_USE_Kokkos=ON \
  -DOmega_h_USE_CUDA=on \
  -DOmega_h_CUDA_ARCH=70 \
  -DOmega_h_USE_MPI=on  \
  -DBUILD_TESTING=on  \
  -DCMAKE_CXX_COMPILER=$ROOT/kokkos/bin/nvcc_wrapper \
  -DMPIEXEC_EXECUTABLE=/fusion/usc/c8/opt/env/gcc-8.3.1/bin/mpiexec \
  -DKokkos_PREFIX=$KK/lib64/cmake
make VERBOSE=1 -j8 install
cd ..
fi

echo "\n---------- Omega_h install completed -------------\n"

# engpar
if [ ! -d $ENGPAR ]
then
git clone https://github.com/SCOREC/EnGPar.git engpar
[ -d $ENGPAR ] && rm -rf ${ENGPAR%%install}
mkdir -p $ENGPAR
cd ${ENGPAR%%install}
cmake ../engpar \
  -DCMAKE_INSTALL_PREFIX=$ENGPAR \
  -DCMAKE_C_COMPILER="mpicc" \
  -DCMAKE_CXX_COMPILER="mpicxx" \
  -DCMAKE_CXX_FLAGS="-std=c++11" \
  -DENABLE_PARMETIS=OFF \
  -DENABLE_PUMI=OFF \
  -DIS_TESTING=OFF
make install -j8 
cd ..
fi
echo "\n---------- ENGPAR install completed -------------\n"

if [ ! -d $CAB ]
then
git clone https://github.com/ECP-copa/Cabana.git cabana
cd cabana
git checkout 6d490ad170283cffac9cd8543a24d1dbfe889ba1
cd ..
mkdir -p $CAB
cd ${CAB%%install}
cmake -S $ROOT/cabana -B ${CAB%%install}\
  -DCMAKE_BUILD_TYPE=RelWithDebInfo \
  -DCMAKE_CXX_COMPILER=$ROOT/kokkos/bin/nvcc_wrapper \
  -DCMAKE_PREFIX_PATH=$KK \
  -DCMAKE_INSTALL_PREFIX=$CAB
make -j 24 install
cd ..
fi
echo "\n---------- Cabana install completed -------------\n"
cd $ROOT

if [ ! -d $PP ]
then

git clone https://github.com/SCOREC/pumi-pic.git
cd pumi-pic
git checkout ac/dps
git checkout d6a53c534f416b9e3f37643fecb95855adbb789a
sed -i -e 's!git@github.com:!https://github.com/!g' .gitmodules #use ssh
git submodule init 
git submodule update # download test data
cd $ROOT

mkdir -p $PP
cd ${PP%%install}
cmake ../pumi-pic \
  -DCMAKE_CXX_COMPILER=mpicxx  \
  -DIS_TESTING=ON  \
  -DPS_IS_TESTING=ON  \
  -DTEST_DATA_DIR=$ROOT/pumi-pic/pumipic-data  \
  -DOmega_h_PREFIX=$OH  \
  -DKokkos_PREFIX=$KK  \
  -DEnGPar_PREFIX=$ENGPAR  \
  -DCabana_INSTALL_DIR=$CAB \
  -DCabana_LIBRARY=$CAB/lib64 \
  -DENABLE_CABANA=on \
  -DCMAKE_INSTALL_PREFIX=$PP

make -j8 install
cd ..
fi

cd $ROOT

git clone -b MultiSpecies git@github.com:SCOREC/gitrm.git
cd gitrm
git pull
#sed -i "s,<hdf5.h>,\"${H5_INCLUDE_}\",g" src/GitrmInputOutput.hpp
#sed -i "s,<hdf5.h>,\"${H5_INCLUDE_}\",g" src/GitrmSpectroscopy.cpp
cd ..
cd $ROOT
mkdir -p $GITRM
cd ${GITRM%%install}
cmake -S $ROOT/gitrm -B${GITRM%%install} \
 -DCMAKE_CXX_COMPILER=$ROOT/kokkos/bin/nvcc_wrapper \
 -DCMAKE_INSTALL_PREFIX=$GITRM \
 -DGITRm_USE_NETCDF=0 \
 -DGITRm_USE_HDF5=1 \
 -DHDF5_INCLUDE_DIRS=$H5/include \
 -DHDF5_ROOT=$H5 \
 -DHDF5_PREFIX=$H5 \
 -DHDF5_PATH=$H5/lib \
 -DHDF5_DIR=$H5 \
 -DHDF5_ROOT=$H5
make -j8
cd $ROOT
```

3) Substitute the first path in 'install_gitrm.sh' with your root path. The line you should modify is here reported, it should be just after the command **PATHS SETTING**

```bash
export ROOT=/home/username/GITRm_install
```

4) choose the GITRm version to install selecting the branch from the SCOREC project. To date, the most updated branch is called: 'MultiSpecies', your 'install_gitrm.sh' should indeed contain this line:

```bash
git clone -b MultiSpecies git@github.com:SCOREC/gitrm.git
```
Removing `-b <branchname>` from your git clone line automatically retrieves the main version of GITRm.

5) Before running `install_gitrm.sh`, it’s crucial to carefully review the options provided to the `cmake` command (which should be at the end of 'install_gitrm.sh'). A key consideration is ensuring that GITRm is configured to handle the file format you plan to use (either classic NetCDF or HDF5/NetCDF4).

If you intend to use input files in the classic NetCDF format, make sure to set the following `cmake` options accordingly:

```bash
 -DGITRm_USE_NETCDF=1\
 -DGITRm_USE_HDF5=0      
```

Otherwise (HDF5/NetCDF4 - better formats for large data files):

```bash
 -DGITRm_USE_NETCDF=0\
 -DGITRm_USE_HDF5=1      
```

**ATTENTION**: both classic NetCDF and NetCDF4 formats share the same extension `.nc` despite NetCDF4 is based on HDF5 format. To check if your input files are in the right `.nc` (classic NetCDF or NetCDF4) run the following commands:

a) Check for classic NetCDF: 
```bash 
ncdump -k input_file.nc 
```

b) Conversion to NetCDF4 from classic: 
```bash 
nccopy -k netCDF-4 input_file.nc output_file.nc
```

6) Now your `install_gitrm.sh` should be ready. Make it executable by running the following command:

```bash
chmod +x install_gitrm.sh
```

7) Launch the installer, if you are still in your root you could simply run:

```bash
./install_gitrm.sh
```

