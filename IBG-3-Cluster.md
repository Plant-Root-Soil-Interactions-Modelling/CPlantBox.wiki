# How to run a job

Do not run simulations directly on the master node. The master node is only used for installation, compilation, or small tests. The IBG-3 cluster uses _slurm_ as job management. 

A job can be started by `$ sbatch some_job.sh`. The command `$ squeue` will show all running jobs including job id, `$ scancel [jobid]`, will terminate the job. Two example batch files: [job_single.sh](https://github.com/Plant-Root-Soil-Interactions-Modelling/dumux-rosi/blob/master/python/coupled/upscaling/jobs/job_single.sh) to start a single threaded job, and [job.sh](https://github.com/Plant-Root-Soil-Interactions-Modelling/dumux-rosi/blob/master/python/coupled/upscaling/jobs/job.sh) to start multiple single threaded jobs.

Generally, 
* Do not use graphical outputs 
* Write out useful simulation results (you need to work with those outputs in post-processing). 
* Console outputs are written to slurm-[jobid].out. Don’t write too much to the console if you send many parallel jobs. 

# Useful tools

* If you need to edit a file in the console and you don’t know how to use _vi_ or _emacs_ use nano (which is simpler)
* Jupyter Lab -> https://ibg3113.ibg.kfa-juelich.de/user/username/lab (you must be connected via VPN)
* rsync (e.g. rsync -avzP username@ibg3113.ibg.kfa-juelich.de:/home/username/DUMUX/dumux-rosi/python/coupled/upscaling/results/ results/)
* Mount cluster to have external drive (Windows: sshfs, convert key to rsa)
* FileZilla, WinSCP 

# Bash fiel sample
```
#!/bin/bash
#
#SBATCH --job-name=<JobName>
#SBATCH --cpus-per-task=1
#SBATCH --ntasks=<N_tasks>
#SBATCH --nodes=1
#SBATCH --partition=cpu128
#SBATCH --time=20-00:00:00
#SBATCH --mem=<totalmemory>
#SBATCH --mail-type=BEGIN,TIME_LIMIT_50,END,FAIL,ALL
#SBATCH --mail-user=<email>
#SBATCH --output=./slurmOut/slurm-%j.out
#SBATCH --error=./slurmErr/slurm-%j.err

<activate your virtual/conda/mamba environment>
export OMPI_MCA_btl=^openib
module load openmpi/4.1.4

cd <path to script>

python3 myScript.py $1 $2
```
The items $1, mean that you can send an input to you bash file, which will be passed to your python file:
```
sbatch myBash.sh item1 27
```

# Questions and Answers

Please use our groups slack channel, Root Modelling Lab #rosi_technial.

