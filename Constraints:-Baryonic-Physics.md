To constrain the baryonic physics of Galacticus we use a variety of observational datasets. This is work in progress, as we gradually add more datasets to the set used to constrain Galacticus.

Currently, the datasets used to constrain the parameters of baryonic physics in Galacticus are:
* the stellar mass-halo mass relation of [Leauthaud et al. (2012)](https://ui.adsabs.harvard.edu/abs/2012ApJ...744..159L) (at _z_=0.22 to 0.48 and _z_=0.74 to 1.00);
* the scatter in the stellar mass-halo mass relation at fixed halo mass, assumed to be σ<sub>log M</sub>=0.16 ([More et al. 2009](https://ui.adsabs.harvard.edu/abs/2009MNRAS.392..801M); at _z_=0.22 to 0.48 and _z_=0.74 to 1.00);
* the _z_<0.06 stellar mass function of galaxies from the GAMA survey ([Baldry et al. 2012](https://ui.adsabs.harvard.edu/abs/2012MNRAS.421..621B)).

We allow 39 model parameters (of which 11 which model systematic errors in the observational data, with the remaining 28 describing the baryonic physics of Galacticus) to vary, and optimize their values using a particle swarm optimization (PSO) algorithm.

The resulting best-fit model parameters are given in this [file](https://github.com/galacticusorg/galacticus/blob/master/parameters/baryonicPhysicsConstrained.xml), while the parameter file to perform the PSO can be found [here](https://github.com/galacticusorg/galacticus/blob/master/parameters/baryonicPhysicsConfig.xml).

Plots of the datasets used to constrain Galacticus, along with the results from the best-fit model are shown below.

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/stellarHaloMassRelationLeauthaud2012z1.png|alt=stellarHaloMassRelation]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/stellarHaloMassRelationLeauthaud2012z3.png|alt=stellarHaloMassRelation]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/stellarHaloMassRelationScatterLeauthaud2012z1.png|alt=stellarHaloMassRelationScatter]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/stellarHaloMassRelationScatterLeauthaud2012z3.png|alt=stellarHaloMassRelationScatter]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/massFunctionStellarBaldry2012GAMA.png|alt=massFunctionStellarGAMA]]

