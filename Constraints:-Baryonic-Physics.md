To constrain the baryonic physics of Galacticus we use a variety of observational datasets. This is work in progress, as we gradually add more datasets to the set used to constrain Galacticus.

Currently, the datasets used to constrain the parameters of baryonic physics in Galacticus are:
* the stellar mass-halo mass relation of [Leauthaud et al. (2012)](https://ui.adsabs.harvard.edu/abs/2012ApJ...744..159L) (at _z_=0.22 to 0.48 and _z_=0.74 to 1.00);
* the scatter in the stellar mass-halo mass relation at fixed halo mass, assumed to be σ<sub>log M</sub>=0.16 ([More et al. 2009](https://ui.adsabs.harvard.edu/abs/2009MNRAS.392..801M); at _z_=0.22 to 0.48 and _z_=0.74 to 1.00);
* the _z_ < 0.06 stellar mass function of galaxies from the GAMA survey ([Baldry et al. 2012](https://ui.adsabs.harvard.edu/abs/2012MNRAS.421..621B));
* the _z_ = 2.5-3.0 stellar mass function of galaxies from the ULTRAVISTA survey ([Muzzin et al. 2013](http://adsabs.harvard.edu/abs/2013ApJ...777...18M));
* the _z_ ≅ 0.00 HI mass function of galaxies from the ALFALFA survey ([Martin et al. 2010](http://adsabs.harvard.edu/abs/2010ApJ...723.1359M));
* the _z_ ≅ 0.00 black hole mass-bulge mass relation ([Kormedy & Ho 2013](http://adsabs.harvard.edu/abs/2013ARA%26A..51..511K));
* size distributions of early- and late-type SDSS galaxies in diffrent mass ranges ([Shen et al. (2003)](http://adsabs.harvard.edu/abs/2003MNRAS.343..978S));
* the Hα luminosity functions from HiZELS ([Sobral et al. (2013)](http://adsabs.harvard.edu/abs/2013MNRAS.428.1128S)) and GAMA ([Gunawardhana et al. (2013)](http://adsabs.harvard.edu/abs/2013MNRAS.433.2764G));
* the _g_ and _r_-band luminosity functions of SDSS galaxies ([Montero-Dorta & Prada (2009)](http://adsabs.harvard.edu/abs/2009MNRAS.399.1106M));
* the gas-phase mass-metallicity relation ([Blanc et al. (2019)](https://ui.adsabs.harvard.edu/abs/2019ApJ...877....6B));
* the morphological fraction as a function of stellar mass from GAMA ([Moffett et al. (2016)](http://adsabs.harvard.edu/abs/2016MNRAS.462.4336M)).
* the luminosity function of Milky Way satellite galaxies;

We allow 50 model parameters (of which 20 which model systematic errors in the observational data, with the remaining 30 describing the baryonic physics of Galacticus) to vary, and optimize their values using a particle swarm optimization (PSO) algorithm.

The resulting best-fit model parameters are given in this [file](https://github.com/galacticusorg/galacticus/blob/master/parameters/baryonicPhysicsConstrained.xml), while the parameter file to perform the PSO can be found [here](https://github.com/galacticusorg/galacticus/blob/master/parameters/baryonicPhysicsConfig.xml).

Plots of the datasets used to constrain Galacticus, along with the results from the best-fit model are shown below.

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/stellarHaloMassRelationLeauthaud2012z1.png|alt=stellarHaloMassRelation]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/stellarHaloMassRelationLeauthaud2012z3.png|alt=stellarHaloMassRelation]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/stellarHaloMassRelationScatterLeauthaud2012z1.png|alt=stellarHaloMassRelationScatter]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/stellarHaloMassRelationScatterLeauthaud2012z3.png|alt=stellarHaloMassRelationScatter]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/massFunctionStellarBaldry2012GAMA.png|alt=massFunctionStellarGAMA]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/massFunctionStellarMuzzin2013ULTRAVISTAz5.png|alt=massFunctionStellarULTRAVISTA]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/massFunctionHIMartin2010ALFALFA.png|alt=massFunctionHIALFALFA]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/blackHoleBulgeRelation.png|alt=blackHoleBulgeRelation]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/galaxySizesSDSS10.png|alt=galaxySizesSDSS10]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/galaxySizesSDSS15.png|alt=galaxySizesSDSS15]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/galaxySizesSDSS24.png|alt=galaxySizesSDSS24]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/galaxySizesSDSS29.png|alt=galaxySizesSDSS29]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/localGroupStellarMassFunction.png|alt=localGroupStellarMassFunction]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/luminosityFunctionHalphaGunawardhana2013SDSS.png|alt=luminosityFunctionHalphaGunawardhana2013SDSS]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/luminosityFunctionHalphaSobral2013HiZELSZ4.png|alt=luminosityFunctionHalphaSobral2013HiZELSZ4]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/luminosityFunctionMonteroDorta2009SDSSg.png|alt=luminosityFunctionMonteroDorta2009SDSSg]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/luminosityFunctionMonteroDorta2009SDSSr.png|alt=luminosityFunctionMonteroDorta2009SDSSr]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/massMetallicityBlanc2017.png|alt=massMetallicityBlanc2017]]

[[https://raw.githubusercontent.com/wiki/galacticusorg/galacticus/morphologicalFractionGAMAMoffett2016.png|alt=morphologicalFractionGAMAMoffett2016]]
