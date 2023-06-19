# Testing new modules
Once new modules have been added/existing modules have been modified, check for backward compatibility by running the scripts in the test folder.
In the root folder run:
`cd test
for f in *.py; do python3 "$f"; done`
This will launch all the test files. 
# Troubleshooting
If an error is thrown in the C++ core code while using the python wrapping, it might be easier to debug by running troubleshoot assistants for C++.
- install the gdb debugger
- open CPlantBox/CMakeLists.txt
- replace `set(CMAKE_BUILD_TYPE Release)` by `set(CMAKE_BUILD_TYPE Debug)` and `#add_subdirectory(tutorial)` by `add_subdirectory(tutorial)`. Delete the  CMakeCache.txt file and the two .so fies in the CPlantBox root folder. Re-compile CPlantBox.
- got to CPlantBox/tutorial/examples/old_cpp
- create a .cpp file based on the python script which threw the error. Use the pre-existing .cpp files as templates
- open CPlantBox/tutorial/examples/old_cpp/CMakeLists.txt 
- replace `add_executable(test test_plant.cpp)` by `add_executable(test <the name of your cpp file>.cpp)`
- go back to the root folder and rebuild CPlantBox
- go back to CPlantBox/tutorial/examples/old_cpp
- run `gdb test` (or `gdb --args executablename arg1` to pass commandline arguments) and then `r`. If an error occurs, send `bt` to do backtracking.
