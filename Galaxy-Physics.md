Below is a flowchart indicating the physical components and processes that typically occur in the evolution of a galaxy in Galacticus. (Galacticus is highly modular - many different components and processes can be included and excluded - this is intended just as a typical example.)

```mermaid
flowchart TB
    subgraph Disk
     direction TB
     DiskISM[ISM]
     DiskStars[Stars]
    end
    subgraph Spheroid
     direction TB
     SpheroidISM[ISM]
     SpheroidStars[Stars]
    end
    IGM
    CGM
    SMBH
    IGM -- accretion --> CGM
    CGM -- cooling --> DiskISM
    CGM -- accretion --> SMBH
    CGM -- reincorporation --> CGM
    CGM -- AGN-driven outflow --> IGM
    DiskISM -- star formation --> DiskStars
    SpheroidISM -- star formation --> SpheroidStars
    Disk -- instability --> Spheroid
    SpheroidISM -- accretion --> SMBH
    DiskISM -- SNe-driven outflow --> CGM
    SpheroidISM -- SNe-driven outflow --> CGM
    DiskISM -- SNe-driven outflow --> IGM
    SpheroidISM -- SNe-driven outflow --> IGM
    SpheroidISM -- AGN-driven outflow --> IGM
```
