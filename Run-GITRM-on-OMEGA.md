## Run GITRm without sbatch 

The simplest way of running GITRm consist in allocating the resources using a function called `gpus` and run the executable file once all inputs are ready. The simplicity of this approach comes at the cost of submitting jobs without using `sbatch` commands from SLURM.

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

Once you run `gpus` you should see your terminal indicating the omega node that was allocated to you. For instance if you have been given the node 09 you should see something like this:
```bash
[username@omega09 yourdirectory]$
```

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
./simpleRun.sh &>logfile
```
Using the `sbatch` command before `./simpleRun.sh` is not needed since job was already submitted with `gpus` function

---

## Running GITRm with SLURM (not working yet)

If you want to use `sbatch`, commands like `srun` or `mpirun` are used to run the executable. These commands are used primarily in High-Performance Computing (HPC) and parallel computing environments where multiple CPUs, GPUs, or distributed computing nodes are involved. 

The workflow is straightforward.

Workflow:
1. run bash file `sbatchRun.sh` to execute GITRm

```bash
sbatch sbatchRun.sh
```
** A working version of `sbatchRun.sh` will be posted when available **
---
# ISSUE - resource management conflicts

While running GITRm the slurm Run `srun` command could be involuntarily called twice: 
- the first time within `gpus` for resource allocation 
- the second time within `sbatchRun.sh` to execute GITRm 

If the second `srun` call includes additional or conflicting resource allocation parameters, it can cause a resource allocation conflict.
Resources allocated by the `gpus` function are automatically inherited within the session.

## Verify Resource Allocation
To confirm that the resources are being properly utilized, you can use the following commands within the session:

Check GPU usage:

```bash
nvidia-smi
```

Check allocated CPUs, memory, and nodes:

```bash
scontrol show job $SLURM_JOB_ID
```

To watch how many GPUs are running in your session, type:

```bash
watch nvidia-smi
``` 

The error message `Invalid generic resource (gres) specification` indicates an issue with the `--gres=gpu:v100:1` parameter in your `srun` command. Here are potential reasons for this error and how to resolve it:

---

### **1. GPU Type may Not Be Available**

   - **Solution**: Verify the available GPU types by running:
     ```bash
     scontrol show nodes
     ```
     Look for lines like this in the output:
     ```
     Gres=gpu:<type>:<count>
     ```
     That is the appropriate GPU type from the output. For example:
     ```bash
     --gres=gpu:<type>:1
     ```
     Example:
     ```bash
     srun -p gpus -N 1 -n 16 --gres=gpu:tesla:1 --cpu-bind=cores $bin
     ```

---

### **2. The Partition May Not Support GPUs**
   - The partition you specified (`-p gpus`) might not be configured to support GPU allocation.
   - **Solution**: Check if the partition is GPU-enabled by running:
     ```bash
     scontrol show partition gpus
     ```
     Ensure you see `Gres=gpu` in the output. If not, consult your system administrator for the correct partition to use.

---


### **3. Contact the Cluster Administrator**
If none of the above resolves the issue, contact your cluster administrator. Provide the following details:
   - The exact `srun` command you used.
   - The output of:
     ```bash
     scontrol show nodes
     ```
     and:
     ```bash
     scontrol show partition gpus
     ```

