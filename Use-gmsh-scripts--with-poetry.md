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




 

