Below is a flowchart indicating the physical components and processes that typically occur in the evolution of a galaxy in Galacticus. (Galacticus is highly modular - many different components and processes can be included and excluded - this is intended just as a typical example.)

```mermaid
flowchart LR
    subgraph Disk
     direction TB
     DiskISM[ISM]
     DiskStars[Stars]
    end
    subgraph Spheroid
     direction LR
     SpheroidISM[ISM]
     SpheroidStars[Stars]
    end
    subgraph Environment
     direction LR
     CGM
     IGM
    end
    CGM -->|<a href='https://github.com/galacticusorg/galacticus/wiki/CGM-Cooling-Physics' style='text-decoration: none'>cooling</a>| DiskISM
    DiskISM -- star formation --> DiskStars
    DiskStars -->|<a href='https://github.com/galacticusorg/galacticus/releases/download/bleeding-edge/Galacticus_Physics.pdf#physics.stellarPopulationProperties' style='text-decoration: none'>recycling</a>| DiskISM
    SpheroidISM -- star formation --> SpheroidStars
    SpheroidStars -->|<a href='https://github.com/galacticusorg/galacticus/releases/download/bleeding-edge/Galacticus_Physics.pdf#physics.stellarPopulationProperties' style='text-decoration: none'>recycling</a>| SpheroidISM
    Disk -->|<a href='https://github.com/galacticusorg/galacticus/releases/download/bleeding-edge/Galacticus_Physics.pdf#physics.galacticDynamicsBarInstability' style='text-decoration: none'>instability</a>| Spheroid
    DiskISM -- outflow --> Environment
    SpheroidISM -- outflow --> Environment
```
