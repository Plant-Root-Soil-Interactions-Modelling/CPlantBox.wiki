# Compilation on the cluster

CPlantBox: just git clone, cmake . & make, and everything should work

Dumux-rosi: currently we are having problems building. The script [installDumuxRosi_Ubuntu.py](https://github.com/Plant-Root-Soil-Interactions-Modelling/CPlantBox/blob/master/installDumuxRosi_Ubuntu.py) will be adapted to work on the cluster.  

# How to run a job

Do not run simulations directly on the master node. The master node is used only for installation, compilation, or small tests. The cluster uses _slurm_ as job management. 

A job can be started by `$ sbatch some_job.sh`. The command `$ squeue` will show all running jobs including job id, `$ scancel [jobid]`, will terminate the job. Two example batch files: [job_single.sh](https://github.com/Plant-Root-Soil-Interactions-Modelling/dumux-rosi/blob/master/python/coupled/upscaling/jobs/job_single.sh) to start a single threaded job, and [job.sh](https://github.com/Plant-Root-Soil-Interactions-Modelling/dumux-rosi/blob/master/python/coupled/upscaling/jobs/job.sh) to start multiple single threaded jobs.


# Useful tools