To install and run Dumux-Rosi or CPlantBox on a Jülich supercomputer (juwels or jureca), run the following commands:

```
module --force purge
module load Stages/2020
module load GCC/10.3.0
module load ParaStationMPI/5.4.10-1
module load GCCcore/.10.3.0
module load Python/3.8.5
module load OpenCV
module load CMake
module load SciPy-Stack

```
If you want to use CPlantBox, you can then install it directly:
```
git clone --depth 1 -b stable_v2.1 https://github.com/Plant-Root-Soil-Interactions-Modelling/CPlantBox.git
cd CPlantBox
cmake .
make
```
If you want to use Dumux-rosi, you can upload and run the installation script  [installdrosi_JSC.py](https://github.com/Plant-Root-Soil-Interactions-Modelling/dumux-rosi/blob/master/installdrosi_JSC.py) .\
When using dumux-rosi, import plantbox before importing rosi_richards:
```
import plantbox
from rosi_richards import RichardsSP  
```