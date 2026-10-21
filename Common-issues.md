# Module not found error
Description of the issue:
* The program compiled successfully
* When trying to launch a python file, the message "ModuleNotFoundError: No module named 'plantbox'" was received.

## Option 1
The program compiled for a different python version than the one used to launch the python file.
To test:
* Get the python version currently used by running `python3 --version` in the linux command line.
* Go to the CPlantBox root folder. You will find two files with the extension ".so". One of them has a name similar to "plantbox.cpython-YYY-x86_64-linux-gnu.so" . Instead of YYY, you will have the version of python for which CPlantBox was built.
* If YYY does not correspond to the python version currently used, this might be causing the error.
Solutions:
Two solutions are possible:
1. Delete the "CPlantBox/CMakeFiles" folder, the CMakeCache.txt file and the two .so files. Then re-compile the CPlantBox program. The compiler should use automatically the python version currently used.
2. Create and activate a conda environment where the default python version is the one for which CPlantBox was built.

## Option 2
The python software cannot find the plantbox.cpython-YYY-x86_64-linux-gnu.so file
To test:
* go to the folder where the plantbox.cpython-YYY-x86_64-linux-gnu.so is located
* launch python by sending `python3` in the linux command line
* try to import plantbox by entering `import plantbox` in the python environment
* If the plantbox package is imported without error, it could be that the search paths in the other python file are wrong

Solution:

Add/adapt the python search path in the relevant python file by adding:

```
import sys

sys.path.append("relative path between the current working directory and the location of the .so file")
```

 The working directory of the program when launching the python file might not be the file location. Check the working directory by running:

```
import os

print(os.getcwd()) #current working directory

```

## Option 3
If you are using VSCode, the working directory will often be the root directory of the folder, whereas the CPlantBox python files assumer that the working directory is the corrent directory of the file. Moreover, it could be that VSCode is not using the virtual environment in which CPlantBox was compiled and the necessary libraries were downloaded. To change accordingly the behavior of VSCode, follow the steps below:
- open VScode and connect to WSL
- type on the keyboard keys "ctrl" + "shift" + "P"
- type: "Preferences: Open Remote Settings (JSON)" and select the first element in the list of files recommended by VSCode
- paste the following line in the file: 

```
{
  "python.defaultInterpreterPath": <path to python in your virtual environment>
}
```

- restart VSCode.
```
<path to python in your virtual environment> 
``` 
could be for example "~/cpbenv/bin/python3.12".

## Option 4

When using VSCode, the terminal might need to restart once in a while. After this restart VSCode will not use the virtual environment. To use everything again enter:
```
source /home/<username>/<environment name>/bin/activate
```
into your terminal.

# Definition of the lateral growth delay

The growth delay of the laterals is represented according to the value of the seed parameter *DelayDefinition* parameter (either 0, 1, or 2):

0. according to the growth rate (*r*) and the apical distance (*la*) of the parent organ
1. from the growth delay value (*ldelay*) of the parrent organ
2. from the growth delay value (*ldelay*) of the lateral

# The CPlantBox repository is too big/heavy
Currently the CPlantBox repository is quite heavy, in part because of the history. We will remove unwanted history. in the mean time, you can use `git clone --single-branch --depth=1 -b [branch] https://github.com/Plant-Root-Soil-Interactions-Modelling/CPlantBox.git` to have lighter (shallow) repo locally. This is the cloning method currently used in the install scripts.

# I want to switch the CPlantBox branch
if you want to switch to the <remote_branch_name> branch after the first CPlantBox installation, 
you can use the script:
```
python3 switch_branch.py <remote_branch_name>
```
or do it by hand:
```
git remote set-branches origin <remote_branch_name>
git fetch -v --depth=1
git stash
git checkout -b <new_local_branch_name> origin/<remote_branch_name>
git branch -a # check that you are on <new_local_branch_name>
git submodule update --recursive --init
cmake .
make
```
or just download all history (instead of using the shallow clone):
```
git fetch --unshallow origin
```

# I cannot push my branch to the remote repository
If you have installed CPlantBox via the python install scripts, the remote repository is saved by git is formated as "https://[...]", which does not allow you to push your branch. You can check if that is the case by running in the CPlantBox root folder:
```
git remote -v
```
If you get:
```
https://github.com/Plant-Root-Soil-Interactions-Modelling/CPlantBox.git
```
you need to change the format.\
Run:
```
git remote set-url origin git@github.com:Plant-Root-Soil-Interactions-Modelling/CPlantBox.git
```
You should now be able to push. In case of conflicting histories, you will need to download all git-history first, i.e.
```
git fetch --unshallow origin
```

# Issues with the OpenGL
If, after using the python install scripts, you get the error message \
`vtkXOpenGLRenderWindow (0x55b2f1b0cbb0): Cannot create GLX context.  Aborting.`\
when running some of the CPlantBox examples, try the following commands:
```
sudo apt-get update 
sudo apt-get upgrade
sudo apt install mesa-utils libglu1-mesa-dev freeglut3-dev mesa-common-dev 
export DISPLAY=:0 
export LIBGL_ALWAYS_INDIRECT=0
```
to avoid having to run
```bash
export DISPLAY=:0 
export LIBGL_ALWAYS_INDIRECT=0
```
For each new WSL session, you can add these commands at the end of either the "/etc/bash.bashrc" or "~/.bashrc" file.

# Wrong default backend for matplotlib
If, when using matplotlib.pyplot (e.g., `plt.show(1,1)`), you get the following error message:
```
Failed to create wl_display (No such file or directory)
qt.qpa.plugin: Could not load the Qt platform plugin "wayland" in "" even though it was found.
```
It is necessary to change the default backend for matplotlib to `tk`:
```bash
touch ~/.config/matplotlib/matplotlibrc # creates the files if it does not exist
echo "backend: TkAgg" >> ~/.config/matplotlib/matplotlibrc ## append to the file
```
# Using CPlantBox without installing
If you would like to use CPlantBox without having to install it, you can add this code snippet at the begining of your scripts (before all the imports):

```
import types
import importlib
import os
import sys
SRC_PATH = "../../src/" # change to the path to the root folder
sys.path.append(SRC_PATH); sys.path.append("../.."); 

# Create a fake plantbox namespace
plantbox = types.SimpleNamespace()

# Automatically import all folders inside src and attach to plantbox
for name in os.listdir(SRC_PATH):
    folder_path = os.path.join(SRC_PATH, name)
    if os.path.isdir(folder_path) and not name.startswith('__'):
        try:
            module = importlib.import_module(name)
            setattr(plantbox, name, module)
            sys.modules[f'plantbox.{name}'] = module
        except ModuleNotFoundError:
            # skip folders that are not importable as modules
            pass
```


# updating PyBind11 for old CPlantBox installations
If you would liek to use an ald CPlantBox version but need to update the inner pybind11 library, use the code below:
```
"""
clone pybind11
"""
import os
import sys
import shutil
import subprocess

if os.path.exists("./src/external/pybind11"):
    subprocess.run(['rm', '-rf', 'src/external/pybind11'])  # delete folder
subprocess.run(['git', 'rm', '-r', '--cached', 'src/external/pybind11'])  # take out git cache for pybind11
subprocess.run(['git', 'submodule', 'add', '--force', '-b', 'stable', 'https://github.com/pybind/pybind11.git', './src/external/pybind11'])

subprocess.run(['cmake', '.'])
subprocess.run(['make'])
os.chdir("..")
```

# conflicting installation of dumux
When dumux has been installed outside of a virtual environment on the Linux user, the installation script for dumux-rosi will fail after installing CPlantBox with the following error:
```
ERROR: multiple definition of module dumux-rosi
previous defined in:
  /home/*username*/testdumux/dumux/dumux-rosi/dune.module
redefined in:
  /usr/local/lib/dunecontrol/dumux-rosi/dune.module
```

Going to /usr/local/lib and deleting dunecontrol resolves the issue.