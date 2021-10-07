To constrain the dark matter halo progenitor mass function model in Galacticus we calibrate to the suite of [MultiDark](https://www.cosmosim.org/cms/documentation/projects/multidark-bolshoi-project/) Planck cold dark matter N-body simulations, plus the [Caterpillar](https://www.caterpillarproject.org/) cold dark matter N-body simulations.

We make use of the Rockstar halo catalogs/merger trees for the [VSMDPL](https://www.cosmosim.org/cms/simulations/vsmdpl/), [SMDPL](https://www.cosmosim.org/cms/simulations/smdpl/), [MDPL2](https://www.cosmosim.org/cms/simulations/mdpl2/), [BigMDPL](https://www.cosmosim.org/cms/simulations/bigmdpl/), and [HugeMDPL](https://www.cosmosim.org/cms/simulations/hugemdpl/) simulations. For the Caterpillar simulations we similarly make use of Rockstar halo catalogs provided by Alex Ji. (Note that these are constructed using the modified Rockstar described by [Griffen et al. (2016)](https://ui.adsabs.harvard.edu/abs/2016ApJ...818...10G)). We remove backsplash halos following the methodology of [Benson (2017)](https://ui.adsabs.harvard.edu/abs/2017MNRAS.467.3454B/abstract), and then construct progenitor halo mass functions by identifying progenitors of _z_=0 halos at a set of higher redshifts, and binning those progenitor halos by their mass ratio to the _z_=0 parent halo. This workflow is implemented in the [`constraints/pipelines/darkMatter/progenitorMassFunctionPreProcess.pl`](https://github.com/galacticusorg/galacticus/blob/master/constraints/pipelines/darkMatter/progenitorMassFunctionPreProcess.pl) script.

We use the [PCH+](https://github.com/galacticusorg/galacticus/releases/download/masterRelease/Galacticus_Development.pdf#class.mergerTreeBranchingProbabilityPCHPlus) model for constructing merger trees (and, therefore, progenitor mass functions), and the [Sheth-Tormen](https://ui.adsabs.harvard.edu/abs/2002MNRAS.329...61S/abstract) halo mass function, with parameter values optimized as described [here](https://github.com/galacticusorg/galacticus/wiki/Constraints:-Dark-matter-halo-mass-function). When fitting to the N-body data the progenitor mass functions are convolved with the N-body halo mass distribution function [(Trenti et al. 2010)](https://ui.adsabs.harvard.edu/abs/2010ApJ...711.1198T/abstract). A particle swarm optimization algorithm is then used to optimize the parameters of the [PCH+](https://github.com/galacticusorg/galacticus/releases/download/masterRelease/Galacticus_Development.pdf#class.mergerTreeBranchingProbabilityPCHPlus) algorithm to maximize the log-likelihood of the model given the N-body data. In constructing this log-likelihood we assume Poisson statistics in the number of N-body halos in each bin to estimate the variance of the mass function. We set a minimum root-variance equal to 10% of the progenitor mass function in each bin, and assume a log-normal distribution in each bin. Uncertainties in the model progenitor mass function are ignored. We exclude from the log-likelihood the contribution from any bin which corresponds to halos of fewer than 300 particles (below which we find that systematic deviations from higher resolution simulations become apparent), and any bin corresponding to mass ratios greater than unity. The likelihoods of the five MultiDark Planck simulations and the Caterpillar simulations are assumed to be independent, and so we sum the log-likelihoods to obtain the final log-likelihood which we maximize. This workflow is part of the dark matter constraints pipeline implemented in the [`constraints/pipelines/darkMatter/pipeline.pl`](https://github.com/galacticusorg/galacticus/blob/master/constraints/pipelines/darkMatter/pipeline.pl) script.


The resulting optimized parameters for the [PCH+](https://github.com/galacticusorg/galacticus/releases/download/masterRelease/Galacticus_Development.pdf#class.mergerTreeBranchingProbabilityPCHPlus) algorithm are:
```
G0    =+1.143
gamma1=-0.327
gamma2=+0.059
gamma3=+0.646
```

The following figures show the resulting progenitor halo mass functions. Open circles correspond to individual [MultiDark](https://www.cosmosim.org/cms/documentation/projects/multidark-bolshoi-project/) Planck N-body or Caterpillar simulations. Yellow circles with red outlines and error bars show the results from the [PCH+](https://github.com/galacticusorg/galacticus/releases/download/masterRelease/Galacticus_Development.pdf#class.mergerTreeBranchingProbabilityPCHPlus) algorithm with the best-fit parameters given above, while small purple points with error bars show results from the original [PCH](http://adsabs.harvard.edu/abs/2008MNRAS.383..557P) algorithm. Gray shading shows regions excluded from the fitting procedure. 

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionBigMDPLM1Z0.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionBigMDPLM1Z1.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionBigMDPLM1Z2.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionBigMDPLM1Z3.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionBigMDPLM2Z0.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionBigMDPLM2Z1.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionBigMDPLM2Z2.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionBigMDPLM2Z3.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionBigMDPLM3Z0.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionBigMDPLM3Z1.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionBigMDPLM3Z2.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionBigMDPLM3Z3.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionBigMDPLM4Z0.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionBigMDPLM4Z1.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionBigMDPLM4Z2.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionBigMDPLM4Z3.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionBigMDPLM5Z0.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionBigMDPLM5Z1.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionBigMDPLM5Z2.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionBigMDPLM5Z3.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionCaterpillarLX12M1Z0.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionCaterpillarLX12M1Z1.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionCaterpillarLX12M1Z2.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionCaterpillarLX12M1Z3.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionCaterpillarLX12M1Z4.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionCaterpillarLX12M2Z0.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionCaterpillarLX12M2Z1.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionCaterpillarLX12M2Z2.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionCaterpillarLX12M2Z3.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionCaterpillarLX12M2Z4.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionCaterpillarLX13M2Z0.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionCaterpillarLX13M2Z1.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionCaterpillarLX13M2Z2.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionCaterpillarLX13M2Z3.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionCaterpillarLX13M2Z4.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionCaterpillarLX14M1Z0.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionCaterpillarLX14M1Z1.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionCaterpillarLX14M1Z2.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionCaterpillarLX14M1Z3.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionCaterpillarLX14M1Z4.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionCaterpillarLX14M2Z0.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionCaterpillarLX14M2Z1.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionCaterpillarLX14M2Z2.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionCaterpillarLX14M2Z3.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionCaterpillarLX14M2Z4.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionHugeMDPLM0Z0.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionHugeMDPLM0Z1.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionHugeMDPLM0Z2.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionHugeMDPLM1Z0.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionHugeMDPLM1Z1.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionHugeMDPLM1Z2.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionHugeMDPLM1Z3.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionHugeMDPLM2Z0.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionHugeMDPLM2Z1.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionHugeMDPLM2Z2.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionHugeMDPLM2Z3.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionHugeMDPLM3Z0.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionHugeMDPLM3Z1.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionHugeMDPLM3Z2.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionHugeMDPLM3Z3.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionMDPL2M0Z0.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionMDPL2M0Z1.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionMDPL2M0Z2.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionMDPL2M1Z0.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionMDPL2M1Z1.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionMDPL2M1Z2.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionMDPL2M1Z3.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionMDPL2M2Z0.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionMDPL2M2Z1.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionMDPL2M2Z2.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionMDPL2M2Z3.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionMDPL2M3Z0.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionMDPL2M3Z1.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionMDPL2M3Z2.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionMDPL2M3Z3.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionMDPL2M3Z4.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionMDPL2M4Z0.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionMDPL2M4Z1.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionMDPL2M4Z2.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionMDPL2M4Z3.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionMDPL2M4Z4.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionMDPL2M5Z0.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionMDPL2M5Z1.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionMDPL2M5Z2.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionMDPL2M5Z3.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionMDPL2M5Z4.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionMDPL2M6Z0.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionMDPL2M6Z1.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionMDPL2M6Z2.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionMDPL2M6Z3.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionMDPL2M6Z4.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionMDPL2M7Z0.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionMDPL2M7Z1.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionMDPL2M7Z2.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionMDPL2M7Z3.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionMDPL2M7Z4.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionSMDPLM0Z0.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionSMDPLM0Z1.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionSMDPLM0Z2.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionSMDPLM0Z3.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionSMDPLM1Z0.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionSMDPLM1Z1.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionSMDPLM1Z2.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionSMDPLM1Z3.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionSMDPLM1Z4.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionSMDPLM2Z0.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionSMDPLM2Z1.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionSMDPLM2Z2.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionSMDPLM2Z3.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionSMDPLM2Z4.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionSMDPLM3Z0.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionSMDPLM3Z1.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionSMDPLM3Z2.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionSMDPLM3Z3.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionSMDPLM3Z4.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionSMDPLM4Z0.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionSMDPLM4Z1.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionSMDPLM4Z2.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionSMDPLM4Z3.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionSMDPLM4Z4.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionSMDPLM5Z0.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionSMDPLM5Z1.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionSMDPLM5Z2.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionSMDPLM5Z3.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionSMDPLM5Z4.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionSMDPLM6Z0.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionSMDPLM6Z1.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionSMDPLM6Z2.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionSMDPLM6Z3.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionSMDPLM6Z4.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionSMDPLM7Z0.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionSMDPLM7Z1.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionSMDPLM7Z2.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionSMDPLM7Z3.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionSMDPLM7Z4.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionSMDPLM8Z0.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionSMDPLM8Z1.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionSMDPLM8Z2.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionSMDPLM8Z3.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionSMDPLM8Z4.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionVSMDPLM10Z0.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionVSMDPLM10Z1.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionVSMDPLM10Z2.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionVSMDPLM10Z3.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionVSMDPLM10Z4.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionVSMDPLM11Z0.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionVSMDPLM11Z1.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionVSMDPLM11Z2.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionVSMDPLM11Z3.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionVSMDPLM11Z4.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionVSMDPLM1Z0.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionVSMDPLM1Z1.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionVSMDPLM1Z2.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionVSMDPLM1Z3.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionVSMDPLM2Z0.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionVSMDPLM2Z1.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionVSMDPLM2Z2.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionVSMDPLM2Z3.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionVSMDPLM2Z4.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionVSMDPLM3Z0.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionVSMDPLM3Z1.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionVSMDPLM3Z2.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionVSMDPLM3Z3.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionVSMDPLM3Z4.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionVSMDPLM4Z0.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionVSMDPLM4Z1.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionVSMDPLM4Z2.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionVSMDPLM4Z3.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionVSMDPLM4Z4.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionVSMDPLM5Z0.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionVSMDPLM5Z1.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionVSMDPLM5Z2.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionVSMDPLM5Z3.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionVSMDPLM5Z4.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionVSMDPLM6Z0.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionVSMDPLM6Z1.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionVSMDPLM6Z2.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionVSMDPLM6Z3.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionVSMDPLM6Z4.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionVSMDPLM7Z0.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionVSMDPLM7Z1.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionVSMDPLM7Z2.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionVSMDPLM7Z3.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionVSMDPLM7Z4.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionVSMDPLM8Z0.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionVSMDPLM8Z1.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionVSMDPLM8Z2.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionVSMDPLM8Z3.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionVSMDPLM8Z4.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionVSMDPLM9Z0.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionVSMDPLM9Z1.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionVSMDPLM9Z2.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionVSMDPLM9Z3.png|alt=progenitorMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/progenitorMassFunctionVSMDPLM9Z4.png|alt=progenitorMassFunction]]

