# Getting started ||  Setup
For setting up the simulation framework, several steps have to be taken into account. 
Before the framework can be compiled, the following dependencies have to be installed:
* MinGW gcc environment
* CMake, (ideally Version 3.9.4)
* Google Protobuf (any version)
* Open Simulation Interface 3.2.0
* boost library (Version 1.72 or newer)
* Google Test / Google Mock (ideally 1.10 or newer)
* Modeon FMILibrary 2.0.3   TODO: brauchen wir das? (if Algorithm_FmuWrapper is to be used)

These third-party libraries have to be copied to the directory, where `OpenPassSlave.exe` is located: 

From `OpenPASS/thirdParty/lib` directory: 
* `libprotobuf.dll`
* `libopen_simulation_interface.dll`
* `libfmilib_shared.dll`

From Qt installation directory:
* `Qt5Xml.dll`
* `Qt5Core.dl`

From MinGW install dircetory:
* `libwinpthread-1.dll`
* `libstdc++-6.dll`
* `libgcc_s_seh-1.dll`


### Compiling openPASS using qmake
After these requirements have been met, the `EXTRA_LIB_PATH` and `EXTRA_INCLUDE_PATH` variables in `sim/defaults.pri` may have to be changed to the current location of the `thirdParty/lib` and `thirdParty/include` directory. The `OpenPASS_OSI_UseCase.pro` project can now be built.
Alternatively, a compilation using CMake is possible.

The [Installation](Installation) page contains a more detailed description of the necessary setup steps. The core framework's installation guide can also provide valuable information: [openPASS / World_OSI](https://openpass.eclipse.org/resources/osi_world_setup_guide.pdf)


# Editing the config files
After finishing the starting setup, you will want to edit or replace the preset configuration files. 
The config folder can be found under `/bin/core/configs` and contains all configuration files needed by the core simulation framework and the DReaM extension. Given below is a brief explanation of every configuration file and its meaning, further information is linked and included in this wiki.

### OpenPASS configurations

#### SceneryConfiguration.xodr
The `sceneryconfiguration.xodr` contains a representation of a given road network in the [OpenDRIVE](https://www.asam.net/standards/detail/opendrive/) format. The framework supports [Open Drive Standard 1.4](https://www.asam.net/standards/detail/opendrive/older/), although there are some aspects that are not being modelled. 

see: [OpenDrive](OpenDrive-file-format)

#### Scenario.xosc
The `Scenario.xosc` contains information regarding the dynamic components of a simulation, particularly vehicles and pedestrians, using the [OpenSCENARIO](https://www.asam.net/standards/detail/openscenario/) format.

see: [OpenScenario](OpenScenario-File-Format)

#### PedestrianModelsCatalog.xosc
Defines models for different types of pedestrians in OpenSCENARIO format.

#### VehicleModelsCatalog.xosc
Defines models for different types of vehicles in OpenSCENARIO format.

#### systemConfigBlueprint.xml
Modules that are to be imported and channels linking distinct modules are defined here. Unless further modules are added, no changes to the preset file are required. 

see: [System Blueprint Config](System-Blueprint-Configuration)

#### ProfilesCatalog.xml

#### slaveConfig.xml
The `slaveConfig.xml` file defines core values of the simulation, most notably specifying other files and libraries that need to be imported and default traffic and environment values.

see: [slaveConfig](slaveConfig)

### Driver Reaction Model Configurations

#### Behaviour Configuration

# Execution and Results


While the siumlation is running, the `simulationOutput.xml` is created by the OpenPASS framework.  
In addition to that, data and information that result from the DReaM Module are collected and written to `DReaMOutput.xml`.  
Both files and placed in the `/bin/results` directory.
The latter contains information about:
* Agents and their stopping points
* Possible Conflict Points
* For every timestep in the simulation: Information about e.g. visible entities, crossing phases... for every agent present



Using further third-party software, such as [vincents schöner stuff](), the simulation's outputs can be used to generate a graphic representation of the results. 

A more detailed overview on the `DReaMOutput.xml` and its contents can be found here: [Simulation Output](Simulation-Output)