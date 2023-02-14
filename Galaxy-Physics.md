Below is a flowchart indicating the physical components and processe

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
    DiskISM -- star formation --> DiskStars
    SpheroidISM -- star formation --> SpheroidStars
    Disk -- instability --> Spheroid
    SpheroidISM -- accretion --> SMBH
    DiskISM -- outflow --> CGM
    SpheroidISM -- outflow --> CGM
```
