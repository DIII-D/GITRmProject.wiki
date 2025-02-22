create a gpus_gitrm function to get allocated working node with gpu on omega and call it
```bash
function gpus_gitrm() { 
      srun --mem=16G -p gpus --ntasks=1 --cpus-per-task=8 -N 1 --gres=gpu:1 --pty /bin/bash 
      }
```

To run gitrm interactively amd copy std/err stream to the file 'log', execute:
```
./run_interactive.sh 2>&1 | tee log
``` 

run_interactive.sh file:
```
#!/bin/bash   
#SBATCH --job-name=GITRM_dhyan_test    # Job name
#SBATCH --output=log.%j                # Standard output and error log
#SBATCH --error=log.%j                 # error written in log for this case
#SBATCH --ntasks=1                     # Number of tasks (default is 1)
#SBATCH --cpus-per-task=8              # Number of CPU cores per task
#SBATCH --mem=16G                       # Memory per node (e.g., 8GB)
#SBATCH --time=02:00:00                # Time limit (hh:mm:ss)
#SBATCH --partition=gpus               # Partition or queue to use (run sinfo to list available partitions)
#SBATCH --nodes=1                      # Number of nodes (default 1). 1 Node refer to a complete computer system or server that is part of the cluster
#SBATCH --gres=gpu:1                   # Request 1 GPU                                       # MPI is to run across multiple nodes (i.e. multiple computers)

# #!/bin/bash must be first line of file if you want to use also batch commands!
# each shell (.sh) file beginning with #!/bin/bash must be executed using the sbatch command otherwise SLURM commands won't be read

# SBATCH commands need to immediately follow: #!/bin/bash 

# attention: with #!/bin/bash lines starting with '#command_line' will not be considered commented but batch commands
# to comment you nedd a white space between '#' and 'command_line'

# echo commands will be printed in log file

#echo "Job started on $(hostname) at $(date)"  
#echo "SLURM_JOB_ID: ${SLURM_JOB_ID}"

# -------- MODULE MANAGEMENT -------- #

echo "Purging modules..."
module purge

echo "Loading gcc/8.x..."
module load gcc/8.x                      # Loads GCC version 8.x

echo "Loading env/gcc8.x..."             # Loads GCC version 8.x from related environment
module load env/gcc8.x

echo "Loading nvidia_hpc_sdk/20.11..."   # Loads the NVIDIA HPC SDK version 20.11, which includes tools and libraries for GPU programming
module load mfem/4.6-nvhpc23.11-mpi-cuda
# module load nvidia_hpc_sdk/20.11

echo "Modules loaded:"
module list



# -------- DETERMINE SLURM RESOURCES VARIABLES -------- #

# Dynamically calculates the number of tasks (SLURM_NPROCS) and tasks per node (SLURM_NTASKS_PER_NODE) based on the SLURM environment variables:
# . SLURM_NPROCS: Total number of tasks requested for the job.
# . SLURM_NTASKS_PER_NODE: Number of tasks per node.

# If these variables are not set by SLURM, the script assigns default values:
# . 1 task per node if SLURM_NTASKS_PER_NODE is undefined.
# . Total tasks = nodes × tasks per node if SLURM_NPROCS is undefined.
                  
if [ "x$SLURM_NPROCS" = "x" ]                   # checks if $SLURM_NPROCS is empty checking if adding a "x"to the variable you still get "x":  "x$SLURM_NPROCS" = "x"
then
  echo "SLURM_NPROCS is not set. Calculating it..."
  
  if [ "x$SLURM_NTASKS_PER_NODE" = "x" ]
  then
    echo "SLURM_NTASKS_PER_NODE is also not set. Defaulting to 1 task per node."
    SLURM_NTASKS_PER_NODE=1
  fi
  
  SLURM_NPROCS=`expr $SLURM_JOB_NUM_NODES \* $SLURM_NTASKS_PER_NODE`
  echo "Calculated SLURM_NPROCS as: $SLURM_NPROCS (SLURM_JOB_NUM_NODES=$SLURM_JOB_NUM_NODES, SLURM_NTASKS_PER_NODE=$SLURM_NTASKS_PER_NODE)"
else
  echo "SLURM_NPROCS is already set to: $SLURM_NPROCS"
  
  if [ "x$SLURM_NTASKS_PER_NODE" = "x" ]
  then
    SLURM_NTASKS_PER_NODE=`expr $SLURM_NPROCS / $SLURM_JOB_NUM_NODES`
    echo "Calculated SLURM_NTASKS_PER_NODE as: $SLURM_NTASKS_PER_NODE (SLURM_NPROCS=$SLURM_NPROCS, SLURM_JOB_NUM_NODES=$SLURM_JOB_NUM_NODES)"
  else
    echo "SLURM_NTASKS_PER_NODE is already set to: $SLURM_NTASKS_PER_NODE"
  fi
fi

# Final values for verification
echo "Final SLURM_NPROCS: $SLURM_NPROCS"
echo "Final SLURM_NTASKS_PER_NODE: $SLURM_NTASKS_PER_NODE"


# -------- SET GITRM PATHS -------- #


# define working directory root paths
export ROOT=/home/guterlj/boundary/

echo "Root directory: $ROOT"

# define GITRM executable file path
bin=$ROOT/GITRm_multi/build_OmegaGA-gitrm/GITRm

echo "Executable path: $bin"

# path to directory containing input files and output files (td = target directory)
td=$ROOT/DIII-D-Shot_176971_GA

echo "Target directory with input and output files: $td"

# Define input files names
prof_solps=profiles_solps_final_new.nc     # plasma profile
prof_flux=DIII-D_flux.nc                   # sampling flux distribution
solps_matrix=lu.nc                         # transfer data from plasma matrix to GITRm matrix (linear algebra)
bfile=bField.nc                            # magnetic field file
mesh=176971_2.osh                          # mesh file

# Run the simulation using MPI (message passing interface with GPUS) PREFERRED

echo "Launching executable."



 mpirun $bin --kokkos-ndevices=1 \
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
 ${td}/particle_source_dimes_W3.nc

echo "run command executed."

#echo "==== NVIDIA-SMI AT END ===="
#nvidia-smi

```