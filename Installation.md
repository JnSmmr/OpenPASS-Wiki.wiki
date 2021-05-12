# Installation Guide

To utilize the DReaM Module, the OpenPASS simulation framework first has to be set up properly. Therefore this guide provides a detailed step by step explanation to the OpenPASS setup. (wiki) can be used as an additional resource but could become inaccurate due to the project still being in development. The World_OSI environment provides an implementation of the WorldInterface using Open Simulation Interface (OSI)(link) as a "backend storage". To meet more specific requirements concerning traffic objects, an (OSI WorldInterface Pull Request)(link) is needed. 

## Prereqisities  
The World_OSI has been developed using Qt 5.12.3.(link) As Qt libraries are used in the project, Qt 5.12.3 or newer is needed to compile. As QT recently complicated the usage for research perposes, we are currently working on removing any QT dependencies.
TODO: MinGW/gcc

## CMake  
For compilation of both protobuf and OSI, the CMake build system is required. Version 3.9.4 has been used during testing. 

## Protobuf  
Before being able to compile OSI, the protobuf(link) headers and library habe to be built. 
Version 3.6.1 is used as an example although other versions should work out fine as well. 

* 1. Download `protobuf-cpp-3.6.1.zip` and extract to the `C:\OpenPASS\thirdParty\sources` please adapt to the path of your `OpenPASS` folder. 
* 2. Open a CMD with MinGW from the extraction directory (`C:\OpenPASS\thirdParty\sources`)
* 3. Create the build directory   
`> cd cmake`  
`> mkdir build`  
`> cd build`  

* 4. Run CMake   
`>cmake -G "MinGW Makefiles" -MCMAKE_BUILD_TYPE=Release`  
`  -DCMAKE_INSTALL__PREFIX=C:/OpenPASS/thirdParty`  
`  -Dprotobuf_BUILD_SHARED_LIBS=ON`  
`  -Dprotobuf_BUILD_TESTS=OFF ..`  

* 5. Copilation   
` > mingw32-make -j3`

* 6. Installation  
` > mingw32-make install

* 7. Final steps   
 a. Copy the MinGW runtime libraries from the MinGW installation directory to the `thirdPary/bin` directory (`libgcc_s_seh-1.dll`, `libwinpthread-1.dll`, `libstdc++6.dee`).  
 b. Copy `libprotobuf.dll` from subfolder `bin` to `lib`.  

## World_OSI
With cmake and protobuf prepared and the OSI project source and pull request (see above) at hand, the Open Simulation Interface can be compiled.  
* 1. Create a build directory   
`> mkdir build`  
`> cd build`  

* 2. Run CMake. Please pay attention to change the given directories if necessary.  
`> cmake -G "MnGW Makefiles" -DCMAKE_ BUILD_TYPE=Release   
-DCMAKE_INSTALL_PREFIX=C:/OpenPASS/thirdParty   
-DProtobuf_INCLUDE_DIR=C:/OpenPASS/thirdParty/include   
-DProtobuf_PROTOC_EXECUTABLE=C:/OpenPASS/thirdParty/bin/protoc.exe  
-DProtobuf_LIBRARIES=C:/OpenPASS/thirdParty/lib ..`  

* 3. Add linker flags for protobuf  
Edit the file `C:\OpenPASS\thirdParty\source\open-simulation-interface\build\CMakeFiles\open_simulation_interface.dir\linklibs.rsp`  
Add `"-LC:/OpenPASS/thirdParty/lib -lprotobuf"` to the end of the line.

## 

 

