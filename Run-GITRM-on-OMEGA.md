bashrc file:

**GPU nodes request**
```bash
function worker_node() {
      local partition="${1:-preemptable}"
      local nnodes="${2:-1}"
      local ncores="${3:-16}"
      srun -p $partition -n $ncores -N $nnodes --pty /bin/bash
}


function gpus() {
      local partition="gpus"
      local nnodes="${2:-1}"
      local ncores="${3:-16}"
      srun -p $partition -n $ncores -N $nnodes --gres=gpu:v100:1 --pty /bin/bash
      }

```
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
