To launch install and run CPlantBox on the Jülich supercomputer, run the following commands:

```
module --force purge
export PYTHONUSERDIR=/p/home/jusers/<USERID>/<computerName>/.local/lib/python3.8/site-packages
module load Stages/2020
module load GCC/10.3.0
module load ParaStationMPI/5.4.10-1
module load GCCcore/.10.3.0
module load Python/3.8.5
module load OpenCV
module load CMake
module load SciPy-Stack

git clone https://github.com/Plant-Root-Soil-Interactions-Modelling/CPlantBox.git
cd CPlantBox
cmake .
make
```
replace <USERID> by your user id and <computerName> by jureca or juwels