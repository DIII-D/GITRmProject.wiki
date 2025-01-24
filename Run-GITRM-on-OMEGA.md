# Procedure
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
