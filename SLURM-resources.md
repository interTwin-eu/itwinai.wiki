Here you can find a minimal set of resources to use SLURM job scheduler on an HPC cluster.

## Commands

- `sinfo`: get cluster status (e.g., number of free nodes at the moment).
- `squeue -u USERNAME`: queue of jobs of `USERNAME` user.
- `sbatch JOBSCRIPT`: submit a [job script](#job-scripts-for-batch-jobs) to the SLURM queue.
- `scontrol show job JOBID`: get detailed info of job with `JOBID` id.
- `scancel JOBID`: cancel job with `JOBID` id.
- `scancel -u USERNAME`: cancel all jobs of `USERNAME` user.

More commands here: https://docs.rc.fas.harvard.edu/kb/convenient-slurm-commands/

## Job scripts for batch jobs

## Interactive shell on a compute node

## Environment variables