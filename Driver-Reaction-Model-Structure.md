The **D**river **Rea**ction **M**odel is built from several components that work together to best simulate the behaviour and specific reactions of a human driver inside the simulation framework. The following should give a good overview about the different parts of the module as well as how they interact.

## DReaM Modules
(TODO: add updated/finished UML Diagram & shortly discribe it.)
### Interpreters

#### Collision Interpreter

#### Crossing Info Interpreter

#### Following Interpreter

#### Right of Way Interpreter

#### World Interpreter

### Gaze Movement

### Action Decision

### Navigation
The navigation module uses information from the `WorldRepresentation` as well as the `Route` and `Waypoints` imported from the `scenario.xosc` file. With every timestep, an agent ...

All necessary information for the navigation is 

### CognitiveMap

### TrafficSignMemory

## A simplified walk-through through the simulation

### Simulation start up

### What happens every timestep?
For reasons of clarity, a rough overview throughout a single agent's actions are considered.
* 1
* 2
* 3

### Simulation finish off