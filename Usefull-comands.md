## Run to update and install libraries: <br>
git submodule update --init --recursive <br>
<br>
***
## Run once to prime your build: <br>
cmake -S . -B build -G "Visual Studio 17 2022" <br>
<br>
***
## Run to build and run program: <br>
cmake --build build --config Debug <br>
.\build\Debug\FluidSim.exe <br>
<br>
***
