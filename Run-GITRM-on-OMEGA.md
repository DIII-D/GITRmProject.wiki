## Simplest way to run GITRm

The simplest way of running GITRm consist in simply running the executable file once all inputs are ready. The simplicity of this approach comes at the cost of performing simulations with only 1 node and 1 thread.

Workflow:
1. access OMEGA GPUs using `gpus` function
2. run bash file `simpleRun.sh` to execute GITRm

### Accessing Omega GPUs

GITRm is usually compiled to run on GPUs, for this reason you might want to access GPUs in your cluster before launching the executable.
In Omega GPUs can be accessed using the function called `gpus`. Suggestion: save `gpus` in your `~/.bashrc` file and source it: `source ~/.bashrc`.

The `gpus` function is here reported, please NOTE even if `gpus` can allocate an amount of resources greater than 1 node, in the simple run of GITRm only one node will be used anyway.

```bash
function gpus() {
    # Set the partition to 'gpus'
    local partition="gpus"
    
    # Assign the second argument to 'nnodes', or default to 1
    local nnodes="${2:-1}"
    
    # Assign the third argument to 'ncores', or default to 16
    local ncores="${3:-16}"
    
    # Use the srun command to allocate GPU resources and open an interactive shell
    # -p $partition: Specifies the partition ('gpus')
    # -n $ncores: Number of tasks (cores)
    # -N $nnodes: Number of nodes
    # --gres=gpu:v100:1: Requests 1 GPU of type 'v100' (type depends on machine! Omega GPU type is 'v100' or 'v70'?)
    #  In case of issues, check if 'v100' GPU type matches the GPU type given to kokkos (should be v70 look in https://github.com/DIII- 
    # D/GITRmProject/wiki/Install-GITRm-on-Omega))
    # --pty /bin/bash: Opens an interactive bash shell

    srun -p $partition -n $ncores -N $nnodes --gres=gpu:v100:1 --pty /bin/bash
}
```

**Default Behavior of gpus function**
If no arguments are provided:
- `gpus` defaults to:
  - Partition: `gpus`
  - Nodes: `1`
  - Cores: `16`
  - 1 GPU of type `v100`.

Please edit the default behavior if you want a different amount of nodes and cores without having to manually insert them each time.

#### Example of gpus function usage

**Run `gpus` with default parameters:**
```bash
gpus
```
- Allocates 1 node with 16 cores and 1 `v100` GPU on the `gpus` partition.

**Run `gpus` with custom parameters:**
```bash
gpus "gpus" 2 32
```
- Allocates 2 nodes with 32 cores and 1 `v100` GPU on the `gpus` partition.


---

### Run bash file to execute GITRm

Here is an example file `simpleRun.sh` to execute GITRm in the simplest way possible.

```bash
# -------- SET GITRM PATHS -------- #

# define working directory root paths
export ROOT=/home/user/GITRMProject

echo "Root directory: $ROOT"

# define GITRM executable file path
bin=$ROOT/MultiSpecies/build_OmegaGA-gitrm/GITRm

echo "Executable path: $bin"

# path to directory containing input files and output files (td = target directory)
td=$ROOT/your/path/to/input/files

echo "Target directory with input and output files: $td"

# Define input files names
prof_solps=profiles_solps_final_new.nc     # plasma profile
prof_flux=DIII-D_flux.nc                   # sampling flux distribution
solps_matrix=lu.nc                         # transfer data from plasma matrix to GITRm matrix (linear algebra)
bfile=bField.nc                            # magnetic field file
mesh=176971_2.osh                          # mesh file

# list of parameters GITRm takes as input = input files; $bin runs GITRm executable.
$bin \
 ${td}/${mesh}\
 ${td}/gitrm_sep_1.ptn \
 ${td}/$prof_solps \
 ${td}/$prof_flux \
 ${td}/$bfile \
 ${td}/$solps_matrix \
 ${td}/ADAS_Rates_C.nc \
 ${td}/ADAS_Rates_W.nc \
 ${td}/ftridynSelf.nc \
 ${td}/surface_model_GITRm_rustbca_C_W_d.nc \
 -
```
From your target directory (`td`) run the following command and GITRm will be executed on single GPU:

```bash
./simpleRun.sh
```
Using the `sbatch` command before `./simpleRun.sh` is not needed since only the local node is requested.

---

## Running GITRm with multicores and multithreads in Omega

For heavy computations GITRm can use multiple GPUs. In such case, the user will need to ask more resources than 1 node to the cluster and this can be done in Omega by using the [SLURM](http://mkdocs.gat.com/Software/Slurm/) manager. 

For parallel computing GITRm cannot be simply executed as shown in `simpleRun.sh`. Commands like `srun` or `mpirun` are needed to run the executable. These commands are used primarily in High-Performance Computing (HPC) and parallel computing environments where multiple CPUs, GPUs, or distributed computing nodes are involved. 

To summarize: you can use `./exe` for simple, single-node, and non-parallel programs. However:
- Use **`srun`** (Slurm Run) for resource management in a cluster with Slurm.
- Use **`mpirun`** (Message Passing Interface) or **`mpiexec`** for running MPI-based parallel programs.
- These tools are necessary in HPC environments to ensure efficient, scalable, and conflict-free execution of distributed or parallel applications.

The workflow is the same as for the simple run case. 

Workflow:
1. access OMEGA GPUs using `gpus` function
2. run bash file `simpleRun.sh` to execute GITRm

To read more about the gpus function and how to use it refer to the previous section of this page [Accessing Omega GPUs](###_Accessing_Omega_GPUs).

1. Ask for resources in omega: you can ask CPUs or GPUs using the functions `worker_node` and `gpus` respectively which are reported down below. **Suggestion**: copy these functions in your `~/.bashrc` file, then source it `source ~/.bashrc`.
2. Run a `.sh` file with instructions for the resources manager SLURM and to run executable using `sbatch` command (you can personalize it as you want). An example of `.sh` file for this purpose 
  - example: 
    ```bash
    sbatch file.sh
    ``` 
Once the job is submitted you can check the status of your job with:

```bash
squeue -u yourusername
```

**ATTENTION!** If you ask for resources using `worker_node` or `gpus` functions you may get an squeue output showing R (running code) status even if executable failed. This is because the request of resources is still running. Check your log to understand exactly what is going on in this case.

# Functions to ask for resources

### **Function: `worker_node`**
This function allocates resources on a specific partition for CPU-based jobs.

```bash
function worker_node() {
    # Assign the first argument to 'partition', or default to 'preemptable' if not provided
    local partition="${1:-preemptable}"
    
    # Assign the second argument to 'nnodes' (number of nodes), or default to 1
    local nnodes="${2:-1}"
    
    # Assign the third argument to 'ncores' (number of cores), or default to 16
    local ncores="${3:-16}"
    
    # Use the srun command to allocate resources and open an interactive shell
    # -p $partition: Specifies the partition (e.g., 'preemptable')
    # -n $ncores: Number of tasks (cores)
    # -N $nnodes: Number of nodes
    # --pty /bin/bash: Opens an interactive bash shell
    srun -p $partition -n $ncores -N $nnodes --pty /bin/bash
}
```

### **Function: `gpus`**
This function allocates resources for GPU-based jobs in the `gpus` partition.

```bash
function gpus() {
    # Set the partition to 'gpus'
    local partition="gpus"
    
    # Assign the second argument to 'nnodes', or default to 1
    local nnodes="${2:-1}"
    
    # Assign the third argument to 'ncores', or default to 16
    local ncores="${3:-16}"
    
    # Use the srun command to allocate GPU resources and open an interactive shell
    # -p $partition: Specifies the partition ('gpus')
    # -n $ncores: Number of tasks (cores)
    # -N $nnodes: Number of nodes
    # --gres=gpu:v100:1: Requests 1 GPU of type 'v100'
    # --pty /bin/bash: Opens an interactive bash shell
    srun -p $partition -n $ncores -N $nnodes --gres=gpu:v100:1 --pty /bin/bash
}
```

---

## **Explanation of Parameters**
1. **Partition (`$partition`)**:
   - Specifies the partition to use for resource allocation.
   - Defaults:
     - `worker_node`: `preemptable`
     - `gpus`: `gpus`

2. **Number of Nodes (`$nnodes`)**:
   - Specifies how many nodes to allocate.
   - Default: `1`.

3. **Number of Cores (`$ncores`)**:
   - Specifies how many cores to allocate per node.
   - Default: `16`.

4. **GPU Request (`--gres`)** (in `gpus` function):
   - Requests 1 GPU of type `v100`.

---

## **Default Behavior**
If no arguments are provided:
- `worker_node` defaults to:
  - Partition: `preemptable`
  - Nodes: `1`
  - Cores: `16`
- `gpus` defaults to:
  - Partition: `gpus`
  - Nodes: `1`
  - Cores: `16`
  - 1 GPU of type `v100`.

---

Please edit the default behavior if you want a different amount of nodes and cores without having to manually insert them each time.


## **Usage Examples**

### **1. Run `worker_node` with default parameters:**
```bash
worker_node
```
- Allocates 1 node with 16 cores on the `preemptable` partition.

### **2. Run `worker_node` with custom parameters:**
```bash
worker_node "standard" 2 32
```
- Allocates 2 nodes with 32 cores on the `standard` partition.

### **3. Run `gpus` with default parameters:**
```bash
gpus
```
- Allocates 1 node with 16 cores and 1 `v100` GPU on the `gpus` partition.

### **4. Run `gpus` with custom parameters:**
```bash
gpus "gpus" 2 32
```
- Allocates 2 nodes with 32 cores and 1 `v100` GPU on the `gpus` partition.

---

### **Key Notes**
- The `srun` command is used to allocate resources interactively in a batch scheduling system.
- **Default values** are set using the `:-` syntax in `Bash`, e.g., `${1:-default_value}`.
- `--pty /bin/bash` ensures the user gets an interactive shell on the allocated resources.
**omega_h** should be also in pyGITRM copy it from there

!when you use the gpus function you are not using the slurm to organize your job in the cluster
you should use a .sh batch file with all slurm commands. Something like:

# -------- SLURM Directives --------- #

# --job-name=NAME: Sets the name of the job as NAME for identification.
# --output=log.%j: Redirects standard output file (stdout) to a log file named log.<job_id>, where %j is replaced with the SLURM job ID.
# --error=log.%j: Redirects standard error (stderr) to the same log file.

# you could also write: --output=log-%x-%j.out, %x: This placeholder will be replaced with the job name, %j will be replaced by the job ID.

# THE FOLLOWING LINES ARE NOT COMMENTED IN THE CONTEXT OF A SLURM JOB!

# only if you call sbatch command in console these lines will be read


#SBATCH --job-name=GITRM_dhyan_test
#SBATCH --output=log.%j
#SBATCH --error=log.%j


- environment and library paths for omega_h mesh converter
```bash
export PATH=/home/cappellil/omega_h_mesh_converter/omega_h-install/bin:$PATH
export LD_LIBRARY_PATH=/home/cappellil/omega_h_mesh_converter/omega_h-install/lib64:$LD_LIBRARY_PATH
```
- function to convert .msh mesh file to .osh using msh2osh executable in omega_h for GITRm input

```bash
 function convert_msh
{
    if [ $# -lt 1 ]; then
        echo "msh file missing...";
        echo "usage: convert_msh *.msh";
        return;
    fi;
    file=$1
    if [[ ! $file == *.msh ]]; then
        echo "error: file extension must be .msh";
        return;
    else
        echo "converting with msh2osh: $file --> ${file%.msh}.osh"
        msh2osh $file ${file%.msh}.osh;
    fi
}
```
