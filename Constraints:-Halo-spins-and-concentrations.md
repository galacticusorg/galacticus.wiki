To constrain random-walk models of dark matter halo spin and concentration in Galacticus we calibrate to the suite of [MultiDark](https://www.cosmosim.org/cms/documentation/projects/multidark-bolshoi-project/) Planck cold dark matter N-body simulations.

We make use of the Rockstar halo catalogs/merger trees for the [VSMDPL](https://www.cosmosim.org/cms/simulations/vsmdpl/), [SMDPL](https://www.cosmosim.org/cms/simulations/smdpl/), [MDPL2](https://www.cosmosim.org/cms/simulations/mdpl2/), [BigMDPL](https://www.cosmosim.org/cms/simulations/bigmdpl/), and [HugeMDPL](https://www.cosmosim.org/cms/simulations/hugemdpl/) simulations. We remove backsplash halos following the methodology of [Benson (2017)](https://ui.adsabs.harvard.edu/abs/2017MNRAS.467.3454B/abstract), and then construct _z_=0 distributions of halo spins averaged over all reliable halo masses (corresponding to at least 300 particles), and distributions of concentrations in bins of mass with width 0.5 dex starting at the lowest integer or half-integer log<sub>10</sub>(mass) which exceeds the minimum threshold of 300 particles. This workflow is implemented in the [`constraints/pipelines/darkMatter/spinConcentrationPreProcess.pl`](https://github.com/galacticusorg/galacticus/blob/master/constraints/pipelines/darkMatter/spinConcentrationPreProcess.pl) script.

We use the [PCH+](https://github.com/galacticusorg/galacticus/releases/download/bleeding-edge/Galacticus_Development.pdf#class.mergerTreeBranchingProbabilityPCHPlus) model for constructing merger trees (and, therefore, progenitor mass functions) with parameters optimized as described [here](https://github.com/galacticusorg/galacticus/wiki/Constraints:-Dark-matter-progenitor-halo-mass-functions), and the [Sheth-Tormen](https://ui.adsabs.harvard.edu/abs/2002MNRAS.329...61S/abstract) halo mass function, with parameter values optimized as described [here](https://github.com/galacticusorg/galacticus/wiki/Constraints:-Dark-matter-halo-mass-function). We utilize the "random walk in angular momentum" model for halo spins of [Benson, Behrens, & Lu (2020)](https://ui.adsabs.harvard.edu/abs/2020MNRAS.496.3371B) to model halo spins, and the "random walk in halo energy" model for halo concentrations of [Johnson, Benson, & Grin (2021)](https://ui.adsabs.harvard.edu/abs/2021ApJ...908...33J). When fitting to the N-body data the spin and concentration distributions are convolved with the appropriate N-body uncertainty distributions (see [Benson (2017)](https://ui.adsabs.harvard.edu/abs/2017MNRAS.471.2871B) and [Benson, Ludlow, & Cole (2019)](https://ui.adsabs.harvard.edu/abs/2019MNRAS.485.5010B)). A particle swarm optimization algorithm is then used to optimize the parameters of the [Benson, Behrens, & Lu (2020)](https://ui.adsabs.harvard.edu/abs/2020MNRAS.496.3371B) and [Johnson, Benson, & Grin (2021)](https://ui.adsabs.harvard.edu/abs/2021ApJ...908...33J) algorithms to maximize the log-likelihood of the model given the N-body data. In constructing this log-likelihood we assume Poisson statistics in the number of N-body halos in each bin to estimate the variance of the distribution functions. The likelihoods of the five MultiDark Planck simulations are assumed to be independent, and so we sum the log-likelihoods to obtain the final log-likelihood which we maximize. This workflow is part of the dark matter constraints pipeline implemented in the [`constraints/pipelines/darkMatter/pipeline.pl`](https://github.com/galacticusorg/galacticus/blob/master/constraints/pipelines/darkMatter/pipeline.pl) script.


The resulting optimized parameters for the [Benson, Behrens, & Lu (2020)](https://ui.adsabs.harvard.edu/abs/2020MNRAS.496.3371B) and [Johnson, Benson, & Grin (2021)](https://ui.adsabs.harvard.edu/abs/2021ApJ...908...33J) algorithms are:
```
spinVitvitskaMassExponent                       = 0.9253
virialOrbit::alpha                              = 0.1556
darkMatterProfileScaleVirialTheoremEnergyBoost  = 0.7970
darkMatterProfileScaleVirialTheoremMassExponent = 2.1684
```

The following figures show the resulting spin and concentration distribution functions. Open circles correspond to individual [MultiDark](https://www.cosmosim.org/cms/documentation/projects/multidark-bolshoi-project/) Planck N-body simulations. Yellow circles with red outlines and error bars show the results from the [Benson, Behrens, & Lu (2020)](https://ui.adsabs.harvard.edu/abs/2020MNRAS.496.3371B) and [Johnson, Benson, & Grin (2021)](https://ui.adsabs.harvard.edu/abs/2021ApJ...908...33J) algorithms with the best-fit parameters given above. 

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/spinDistributionVSMDPL.png|alt=spinDistributionFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/spinDistributionSMDPL.png|alt=spinDistributionFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/spinDistributionMDPL2.png|alt=spinDistributionFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/spinDistributionBigMDPL.png|alt=spinDistributionFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/spinDistributionHugeMDPL.png|alt=spinDistributionFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/concentrationDistributionVSMDPL_10_10.5.png|alt=concentrationDistributionFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/concentrationDistributionVSMDPL_10.5_11.png|alt=concentrationDistributionFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/concentrationDistributionVSMDPL_11_11.5.png|alt=concentrationDistributionFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/concentrationDistributionVSMDPL_11.5_12.png|alt=concentrationDistributionFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/concentrationDistributionVSMDPL_12_12.5.png|alt=concentrationDistributionFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/concentrationDistributionVSMDPL_12.5_13.png|alt=concentrationDistributionFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/concentrationDistributionVSMDPL_13_13.5.png|alt=concentrationDistributionFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/concentrationDistributionVSMDPL_13.5_14.png|alt=concentrationDistributionFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/concentrationDistributionVSMDPL_14_14.5.png|alt=concentrationDistributionFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/concentrationDistributionVSMDPL_14.5_15.png|alt=concentrationDistributionFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/concentrationDistributionSMDPL_11_11.5.png|alt=concentrationDistributionFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/concentrationDistributionSMDPL_11.5_12.png|alt=concentrationDistributionFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/concentrationDistributionSMDPL_12_12.5.png|alt=concentrationDistributionFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/concentrationDistributionSMDPL_12.5_13.png|alt=concentrationDistributionFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/concentrationDistributionSMDPL_13_13.5.png|alt=concentrationDistributionFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/concentrationDistributionSMDPL_13.5_14.png|alt=concentrationDistributionFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/concentrationDistributionSMDPL_14_14.5.png|alt=concentrationDistributionFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/concentrationDistributionSMDPL_14.5_15.png|alt=concentrationDistributionFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/concentrationDistributionMDPL2_12.5_13.png|alt=concentrationDistributionFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/concentrationDistributionMDPL2_13_13.5.png|alt=concentrationDistributionFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/concentrationDistributionMDPL2_13.5_14.png|alt=concentrationDistributionFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/concentrationDistributionMDPL2_14_14.5.png|alt=concentrationDistributionFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/concentrationDistributionMDPL2_14.5_15.png|alt=concentrationDistributionFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/concentrationDistributionBigMDPL_13.5_14.png|alt=concentrationDistributionFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/concentrationDistributionBigMDPL_14_14.5.png|alt=concentrationDistributionFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/concentrationDistributionBigMDPL_14.5_15.png|alt=concentrationDistributionFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/concentrationDistributionHugeMDPL_14_14.5.png|alt=concentrationDistributionFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/concentrationDistributionHugeMDPL_14.5_15.png|alt=concentrationDistributionFunction]]
