Below is a flowchart indicating the ingredients of Galacticus structure formation model. (Galacticus is highly modular - many different ingredients can be included and excluded - this is intended just as a typical example.)

```mermaid
flowchart LR
    Cosmology[<a href='https://github.com/galacticusorg/galacticus/releases/download/bleeding-edge/Galacticus_Physics.pdf#physics.cosmologyParameters' style='text-decoration: none'>Cosmology</a>]
    Power[<a href='https://github.com/galacticusorg/galacticus/releases/download/bleeding-edge/Galacticus_Physics.pdf#physics.powerSpectrumPrimordial' style='text-decoration: none'>Power spectrum</a>]
    Transfer[<a href='https://github.com/galacticusorg/galacticus/releases/download/bleeding-edge/Galacticus_Physics.pdf#physics.transferFunction' style='text-decoration: none'>Transfer function</a>]
    Window[<a href='https://github.com/galacticusorg/galacticus/releases/download/bleeding-edge/Galacticus_Physics.pdf#physics.powerSpectrumWindowFunction' style='text-decoration: none'>Window function</a>]
    Linear[<a href='https://github.com/galacticusorg/galacticus/releases/download/bleeding-edge/Galacticus_Physics.pdf#physics.linearGrowth' style='text-decoration: none'>Linear growth</a>]
    Variance["<a href='https://github.com/galacticusorg/galacticus/releases/download/bleeding-edge/Galacticus_Physics.pdf#physics.cosmologicalMassVariance' style='text-decoration: none'>δ<sub>c</sub>(t)</a>"]
    Critical["<a href='https://github.com/galacticusorg/galacticus/releases/download/bleeding-edge/Galacticus_Physics.pdf#physics.criticalOverdensity' style='text-decoration: none'>σ(M)</a>"]
    Environment["<a href='https://github.com/galacticusorg/galacticus/releases/download/bleeding-edge/Galacticus_Physics.pdf#physics.haloEnvironment' style='text-decoration: none'>Environment</a>"]
    HMF[<a href='https://github.com/galacticusorg/galacticus/releases/download/bleeding-edge/Galacticus_Physics.pdf#physics.haloMassFunction' style='text-decoration: none'>Halo mass function</a>]
    Cosmology --> Linear
    Cosmology --> Transfer
    Power --> Transfer
    Environment --> Variance
    Transfer --> Variance
    Window --> Variance
    Linear --> Critical
    Critical --> HMF
    Cosmology --> HMF
    Variance --> HMF
```
