0) Before starting it is recommended creating a dedicated environment.

In case you are using a conda/mamba environment manager, you could use the following script, you can personalize the environment name (envname) as you wish:

```bash
mamba create -n envname python=3.11 matplotlib numpy spyder=5.5`
mamba activate envname`
cd GITRmProject/gmsh_automated_scripts
poetry install
```
In case you are missing the liblglui package pleasa install it via this command line:

```bash
sudo apt-get -y install libglu1
```

1) Install poetry in a system wide config

If you utilize conda/mamba, activate the base enviromnent and run in the shell
```bash
mamba install pipx
```
then execute in the shell 
```bash
pipx install poetry
```
Make sure that the location of the poetry executable is in the environement variable PATH. For bash shell, add to the .bashrc:
```bash
export PATH=~/.local/bin:$PATH
```  

2) Import and install mesh generation scripts 

Clone the GITRmProject
```bash
git clone https://github.com/DIII-D/GITRmProject
```
Move into the location of the mesh generator package:
```
cd GITRmProject/gmsh_automated_scripts
```
and install the package by executing

```bash
poetry install
```

3) Generate a mesh

An example is provided in `GITRmProject/gmsh_automated_scripts/example/DiMES_mesh_generation.py`. 




 

