In this tutorial we'll use Galacticus to evolve populations of subhalos within a dark matter halo merger tree and output their properties. No baryonic physics (well, almost no baryonic physics) is included in this model.

If you haven't already installed Galacticus, you can find the installation instructions [here](https://github.com/galacticusorg/galacticus/wiki#how-do-i-install-and-use-galacticus).

# Running the calculation

For this tutorial we'll use the ```parameters/tutorials/darkMatterOnlySubHalos.xml``` parameter file:

```
$ ./Galacticus.exe parameters/tutorials/darkMatterOnlySubHalos.xml
```

If everything is working you should see output which looks something like:

```
              ##                                     
   ####        #                  #                  
  #   #        #             #                       
 #       ###   #  ###   ### ###  ##   ### ## ##   ## 
 #       #  #  #  #  # #  #  #    #  #  #  #  #  #   
 #   ###  ###  #   ### #     #    #  #     #  #   #  
  #   #  #  #  #  #  # #     #    #  #     #  #    # 
   ####  #### ### ####  ###   ## ###  ###   #### ##  

 © 2009, 2010, 2011, 2012, 2013, 2014, 2015, 2016,
   2017, 2018, 2019, 2020, 2021
   - Andrew Benson

M: Memory:         code +      nodes +       misc =      total
M:            22.246Mib +   1.000  b +   9.000  b =  22.246Mib
M: -> Begin multiple tasks
.
.
.
```

and a file ```darkMatterOnlySubHalos.hdf5``` will have been created. Typically this model will take around XXXX to run, but it may be slower the first time you run it as various power spectra are computed and stored.

# Understanding the input

You can look at the entire parameter file for this tutorial [here](https://raw.githubusercontent.com/galacticusorg/galacticus/master/parameters/tutorials/darkMatterOnlySubHalos.xml). Below we'll explore sections of the file to understand what they do. (Sections that have been explored in previous tutorials, e.g. cosmological parameters, will not be reexamined here.)

```
  <!-- Task -->
  <taskMethod                   value="multi"  >
    <taskMethod value="powerSpectra"      >
      <wavenumberMinimum value="1.0e-3"/>
      <wavenumberMaximum value="1.0e+2"/>
      <pointsPerDecade   value="10"    />
    </taskMethod>
    <taskMethod value="haloMassFunction"  >
      <haloMassMinimum value="1.0e06"/>
      <haloMassMaximum value="1.0e15"/>
      <pointsPerDecade value="10"    />
    </taskMethod>
    <taskMethod value="evolveForests"    />
  </taskMethod>
  <evolveForestsWorkShareMethod value="cyclic"/>
```

This block tells Galacticus what task we want it to perform - here we're just asking it to compute a halo mass function.

Next we set up the linear theory power spectrum. We choose to use the [Eisenstein & Hu (1999)](http://adsabs.harvard.edu/abs/1999ApJ...511....5E) CDM transfer function, a power-law primordial power spectrum (with no running of the index). The "```powerSpectrumPrimordialTransferredMethod```" options specifies how to combine these into the linear theory power spectrum. The "```simple```" option just multiplies the primordial power spectrum by the transfer function squared. Finally, we specify a normalization for the power spectrum by choosing an option for computing the variance of the mas density field ("```filteredPower```" just means that we integrate the power spectrum under some window function - a top-hat function by default - to compute the variance), and then giving a value for the sigma_8 parameter.

```
  <!-- Structure formation options -->
  <linearGrowthMethod          value="baryonsDarkMatter"                    />
  <criticalOverdensityMethod   value="sphericalCollapseBrynsDrkMttrDrkEnrgy"/>
  <virialDensityContrastMethod value="sphericalCollapseBrynsDrkMttrDrkEnrgy"/>
  <haloMassFunctionMethod      value="shethTormen"                           >
    <a             value="0.791"/> <!-- Best fit values from Benson, Ludlow, & Cole (2019). -->
    <normalization value="0.302"/>
    <p             value="0.218"/>
  </haloMassFunctionMethod>
  <excursionSetBarrierMethod value="remapScale"     >
    <!-- Remap the barrier height by a constant factor to account for the difference in sigma(M) on large scales introduced by our
         choice of using a sharp-in-k-space filter on the power spectrum. -->
    <factor                    value="1.1965"            />
    <applyTo                   value="nonRates"          />
    <!-- Remap the barrier height according to the parameterization of Sheth, Mo, & Tormen (2001) to account for ellipsoidal
         collapse. -->
    <excursionSetBarrierMethod value="remapShethMoTormen" >
      <a                         value="0.707"              />
      <b                         value="0.500"              />
      <c                         value="0.600"              />
      <applyTo                   value="nonRates"           />
      <!-- Use the critical overdensity as the barrier height in the excursion set problem. -->
      <excursionSetBarrierMethod value="criticalOverdensity"/>
    </excursionSetBarrierMethod>
  </excursionSetBarrierMethod>
  <excursionSetFirstCrossingMethod value="linearBarrier"/>
```

```
  <intergalacticMediumStateMethod value="instantReionization">
    <reionizationRedshift           value="8.0e0"  />
    <reionizationTemperature        value="1.5e4"  />
    <presentDayTemperature          value="1.0e3"  />
    <intergalacticMediumStateMethod value="recFast"/>
  </intergalacticMediumStateMethod>
```

```

  <!-- Dark matter halo structure options -->
  <darkMatterProfileDMOMethod         value="heated"              >
    <darkMatterProfileDMOMethod value="NFW"      />
    <nonAnalyticSolver          value="numerical"/>
  </darkMatterProfileDMOMethod>
  <darkMatterProfileHeatingMethod     value="tidal"              />
  <darkMatterProfileScaleRadiusMethod value="ludlow2016"          >
    <C                                  value="700.27000"    /> <!-- Best fit values from Johnson, Benson, & Grin (2020). -->
    <f                                  value="  0.07534"    />
    <timeFormationSeekDelta             value="  0.00000"    />
    <darkMatterProfileScaleRadiusMethod value="concentration" >
      <correctForConcentrationDefinition    value="true"              />
      <darkMatterProfileConcentrationMethod value="diemerKravtsov2014" >
	<alpha   value="1.12"/>
	<beta    value="1.69"/>
	<eta0    value="6.82"/>
	<eta1    value="1.42"/>
	<kappa   value="0.69"/>
	<phi0    value="6.58"/>
	<phi1    value="1.37"/>
	<scatter value="0.00"/>
      </darkMatterProfileConcentrationMethod>
    </darkMatterProfileScaleRadiusMethod>
  </darkMatterProfileScaleRadiusMethod>
  <darkMatterProfileMinimumConcentration value="  4.0"/>
  <darkMatterProfileMaximumConcentration value="100.0"/>

  <!-- Concentration model -->
  <darkMatterProfileScaleVirialTheoremUnresolvedEnergy value="0.5500"/> <!-- Best fit value from Johnson, Benson, & Grin (2020) -->
  <darkMatterProfileScaleVirialTheoremMassExponent     value="1.5552"/>
  <darkMatterProfileScaleVirialTheoremEnergyBoost      value="0.6773"/>
```




This section deals with structure growth. We choose to model linear growth assuming collisionless matter, specify that critical overdensities for collapse of halos (as used in [Press-Schechter](http://adsabs.harvard.edu/abs/1974ApJ...187..425P)-type models) and virial density contrasts of halos are computed using the spherical collapse model, and that the halo mass function should be computed using the fitting function of [Tinker et al. (2008)](http://adsabs.harvard.edu/abs/2008ApJ...688..709T).

```
  <!-- Dark matter halo spin -->
  <haloSpinDistributionMethod value="bett2007"> <!-- Values from Benson (2017) -->
    <alpha   value="1.7091800"/>
    <lambda0 value="0.0420190"/>
  </haloSpinDistributionMethod>
  <spinVitvitskaMassExponent value="0.10475"/> <!-- Best fit value from Benson, Behrens, & Lu (2020) -->
```






```
  <!-- Halo accretion options -->
  <accretionHaloMethod value="zero"/>

  <!-- Hot halo gas model options -->
  <hotHaloMassDistributionMethod value="null"          />

  <!-- Galactic structure solver options -->
  <galacticStructureSolverMethod value="null"          />
  <darkMatterProfileMethod       value="darkMatterOnly"/>

  <!-- Galaxy mergers -->
  <mergerRemnantSizeMethod value="null"/>
```


```
  <!-- Satellite orbit options -->
  <virialOrbitMethod value="spinCorrelated">
    <alpha             value="0.47263"  /> <!-- Best fit value from Benson, Behrens, & Lu (2020) -->
    <virialOrbitMethod value="jiang2014" >
      <!-- Best fit value from Benson, Behrens, & Lu (2020) -->
      <bRatioHigh             value="+2.88333 +4.06371 +3.86726"/>
      <bRatioIntermediate     value="+1.05361 +1.56868 +2.89027"/>
      <bRatioLow              value="+0.07432 +0.54554 +1.04721"/>
      <gammaRatioHigh         value="+0.07124 +0.04737 -0.01913"/>
      <gammaRatioIntermediate value="+0.10069 +0.07821 +0.04231"/>
      <gammaRatioLow          value="+0.10866 +0.11260 +0.11698"/>
      <muRatioHigh            value="+1.10168 +1.09639 +1.09819"/>
      <muRatioIntermediate    value="+1.18205 +1.19573 +1.24581"/>
      <muRatioLow             value="+1.22053 +1.22992 +1.25528"/>
      <sigmaRatioHigh         value="+0.09244 +0.14335 +0.21079"/>
      <sigmaRatioIntermediate value="+0.07397 +0.09590 +0.10941"/>
      <sigmaRatioLow          value="+0.07458 +0.09040 +0.06981"/>
    </virialOrbitMethod>
  </virialOrbitMethod>
  <satelliteOrbitStoreOrbitalParameters value="true"/>
```

```
  <!-- Orbiting model of satellites -->
  <!-- Values taken from Yang et al. (2020) for their gamma=0 case using the Caterpillar simulations as calibration target -->
  <satelliteDynamicalFrictionMethod value="chandrasekhar1943">
    <logarithmCoulomb value="1.53"/>
  </satelliteDynamicalFrictionMethod>
  <satelliteTidalHeatingRateMethod  value="gnedin1999"       >
    <epsilon          value="0.33"/>
    <gamma            value="0.00"/>
  </satelliteTidalHeatingRateMethod>
  <satelliteTidalStrippingMethod    value="zentner2005"      >
    <efficiency       value="2.86"/>
  </satelliteTidalStrippingMethod>
```

```
  <!-- Node evolution and physics -->
  <nodeOperatorMethod value="multi">
    <!-- Subhalo hierarchy -->
    <nodeOperatorMethod value="subsubhaloPromotion"   />
    <!-- Subhalo orbits -->
    <nodeOperatorMethod value="satelliteOrbit"                   />
    <nodeOperatorMethod value="satelliteDynamicalFriction"       />
    <nodeOperatorMethod value="satelliteTidalMassLoss"           />
    <nodeOperatorMethod value="satelliteTidalHeating"            />
    <nodeOperatorMethod value="satelliteMergingRadiusTrigger"     >
      <radiusVirialFraction      value="0.01"/>
    </nodeOperatorMethod>
    <nodeOperatorMethod value="satelliteDestructionMassThreshold" >
      <massDestruction           value="=[mergerTreeMassResolutionMethod::massResolution]"/>
      <massDestructionFractional value="0.0e0"/>
    </nodeOperatorMethod>
  </nodeOperatorMethod>
```
 
```

  <!-- Output options -->
  <galacticusOutputFileName value="darkMatterOnlySubHalos.hdf5"/>
  <mergerTreeOutputterMethod value="multi">
    <mergerTreeOutputterMethod value="standard">
      <outputReferences value="false"/>
    </mergerTreeOutputterMethod>
    <mergerTreeOutputterMethod value="analyzer"/>
  </mergerTreeOutputterMethod>
  <outputTimesMethod value="list">
    <redshifts value="0.5"/>
  </outputTimesMethod>
  <nodePropertyExtractorMethod value="multi">
    <nodePropertyExtractorMethod value="nodeIndices"          />
    <nodePropertyExtractorMethod value="indicesTree"          />
    <nodePropertyExtractorMethod value="redshiftLastIsolated" />
    <nodePropertyExtractorMethod value="radiusTidal"          />
    <nodePropertyExtractorMethod value="radiusBoundMass"      />
    <nodePropertyExtractorMethod value="virialProperties"     />
    <nodePropertyExtractorMethod value="radiusVelocityMaximum"/>
    <nodePropertyExtractorMethod value="velocityMaximum"      />
    <nodePropertyExtractorMethod value="positionOrbital"      />
    <nodePropertyExtractorMethod value="densityProfile"        >
      <includeRadii     value="true"                                                                                                                                                                            />
      <radiusSpecifiers value="darkMatterScaleRadius:all:all:0.3 darkMatterScaleRadius:all:all:1.0 darkMatterScaleRadius:all:all:3.0 virialRadius:all:all:0.1 virialRadius:all:all:0.3 virialRadius:all:all:1.0"/>
    </nodePropertyExtractorMethod>
    <nodePropertyExtractorMethod value="projectedDensity"     >
      <includeRadii     value="true"                                                                                                                                                                            />
      <radiusSpecifiers value="darkMatterScaleRadius:all:all:0.3 darkMatterScaleRadius:all:all:1.0 darkMatterScaleRadius:all:all:3.0 virialRadius:all:all:0.1 virialRadius:all:all:0.3 virialRadius:all:all:1.0"/>
    </nodePropertyExtractorMethod>
  </nodePropertyExtractorMethod>
  <outputAnalysisMethod value="multi">
    <outputAnalysisMethod value="subhaloMassFunction">
      <fileName                          value="%DATASTATICPATH%/darkMatter/subhaloDistributionsCaterpillar.hdf5"/>
      <negativeBinomialScatterFractional value="0.18"                                                            /> <!-- Boylan-Kolchin et al. (2010) -->
      <virialDensityContrastMethod       value="bryanNorman1998"                                                 />
      <redshift                          value="0.0"                                                             />
    </outputAnalysisMethod>
    <outputAnalysisMethod value="subhaloRadialDistribution">
      <fileName                          value="%DATASTATICPATH%/darkMatter/subhaloDistributionsCaterpillar.hdf5"/>
      <negativeBinomialScatterFractional value="0.18"                                                            /> <!-- Boylan-Kolchin et al. (2010) -->
      <virialDensityContrastMethod       value="bryanNorman1998"                                                 />
      <redshift                          value="0.0"                                                             />
    </outputAnalysisMethod>
    <outputAnalysisMethod value="subhaloVMaxVsMass">
      <fileName                          value="%DATASTATICPATH%/darkMatter/subhaloDistributionsCaterpillar.hdf5"/>
      <virialDensityContrastMethod       value="bryanNorman1998"                                                 />
      <redshift                          value="0.0"                                                             />
    </outputAnalysisMethod>
  </outputAnalysisMethod>
```


## Controlling the range of masses

The range and resolution of the mass tabulation can be controlled by three optional parameters, passed to the `haloMassFunction` task, e.g.
```
  <taskMethod value="haloMassFunction">
   <haloMassMinimum value="1.0e06"/>
   <haloMassMaximum value="1.0e15"/>
   <pointsPerDecade value="30"    />
  </taskMethod>
```

The parameters have the following meanings:
* `haloMassMinimum`: The lowest mass halo (in units of _M_<sub>&#9737;</sub>) at which to tabulate;
* `haloMassMaximum`: The highest mass halo (in units of _M_<sub>&#9737;</sub>) at which to tabulate;
* `pointsPerDecade`: The number of points per decade of halo mass at which to tabulate.

# Understanding the output

The output file ```haloMassFunction.hdf5``` is an [HDF5](https://support.hdfgroup.org/HDF5/whatishdf5.html) file - it contains datasets organized into a hierarchical tree of "groups" (like files in a directories in a filesystem). Most programming languages have tools to interact with HDF5 files. Here we'll explore the output file using the command-line tools [```h5ls```](https://portal.hdfgroup.org/display/HDF5/h5ls) and [```h5dump```](https://portal.hdfgroup.org/display/HDF5/h5dump). 

To see the content of the file use:
```
$ h5ls haloMassFunction.hdf5
Build                    Group
Outputs                  Group
Parameters               Group
Version                  Group
cosmology                Group
```

The ```h5ls``` command shows the content of the top-level group of the output file. We'll ignore most of the groups in this tutorial, and focus just on ```Outputs``` which contains the main output quantities. We can look inside this group using:

```
$ h5ls haloMassFunction.hdf5/Outputs
Output1                  Group
Output2                  Group
```

There are two output groups - corresponding to the two output redshifts specified in our parameter file. Output groups are numbered from the earliest to latest times, so in this case ```Output1``` is the earliest time (_z_=1) and ```Output2``` is the latest time (_z_=0). 

Let's look at the output for _z_=0:

```
$ h5ls haloMassFunction.hdf5/Outputs/Output2
haloAlpha                Dataset {51}
haloBias                 Dataset {51}
haloMass                 Dataset {51}
haloMassFractionCumulative Dataset {51}
haloMassFunctionCumulative Dataset {51}
haloMassFunctionLnM      Dataset {51}
haloMassFunctionLnMBinAveraged Dataset {51}
haloMassFunctionM        Dataset {51}
haloMassFunctionNuFNu    Dataset {51}
haloPeakHeightNu         Dataset {51}
haloScaleRadius          Dataset {51}
haloSigma                Dataset {51}
haloVelocityMaximum      Dataset {51}
haloVirialRadius         Dataset {51}
haloVirialTemperature    Dataset {51}
haloVirialVelocity       Dataset {51}
```

Finally we find the halo mass function information! We'll ignore most of these datasets for now (more on them below) and just focus on ```haloMass``` and ```haloMassFunctionLnM```. You can see the content of these datasets using:

```
$ h5ls -d haloMassFunction.hdf5/Outputs/Output2/haloMass
haloMass                 Dataset {51}
    Data:
        (0) 10000000000, 12589254117.9417, 15848931924.6112, 19952623149.6888, 25118864315.0958, 31622776601.6838,
        (6) 39810717055.3498, 50118723362.7273, 63095734448.0193, 79432823472.4281, 100000000000, 125892541179.417,
        (12) 158489319246.111, 199526231496.888, 251188643150.958, 316227766016.838, 398107170553.497, 501187233627.273,
        (18) 630957344480.194, 794328234724.281, 999999999999.999, 1258925411794.16, 1584893192461.11, 1995262314968.88,
        (24) 2511886431509.59, 3162277660168.38, 3981071705534.97, 5011872336272.72, 6309573444801.92, 7943282347242.82,
        (30) 10000000000000, 12589254117941.7, 15848931924611.1, 19952623149688.8, 25118864315095.8, 31622776601683.8,
        (36) 39810717055349.6, 50118723362727.1, 63095734448019.3, 79432823472427.8, 99999999999999.4, 125892541179417,
        (42) 158489319246111, 199526231496888, 251188643150957, 316227766016837, 398107170553498, 501187233627273,
        (48) 630957344480194, 794328234724281, 999999999999999
```
and
```
$ h5ls -d haloMassFunction.hdf5/Outputs/Output2/haloMassFunctionLnM
haloMassFunctionLnM      Dataset {51}
    Data:
        (0) 0.102089448017817, 0.0828171612887022, 0.0672008803636811, 0.0545437280552853, 0.0442819649125888,
        (5) 0.0359599258177283, 0.0292090625629812, 0.0237311702401966, 0.01928494203462, 0.0156750547925035,
        (10) 0.0127433541026886, 0.0103617588580126, 0.00842650559954858, 0.00685351336731697, 0.00557462703726862,
        (15) 0.00453458700517561, 0.00368857537608279, 0.00300023229695999, 0.00244005052208817, 0.00198407691243919,
        (20) 0.00161286097807425, 0.00131060349717597, 0.00106446708551513, 0.000864017697775054, 0.000700771988079618,
        (25) 0.000567830431014216, 0.000459579860410537, 0.000371452186163999, 0.000299728655123172, 0.000241380985979144,
        (30) 0.000193942397008319, 0.000155402865211002, 0.000124124033905483, 9.87700567388156e-05, 7.82513690942053e-05,
        (35) 6.16789544141317e-05, 4.83271231039452e-05, 3.76032088600067e-05, 2.90228844294305e-05, 2.21900393502974e-05,
        (40) 1.6780375318062e-05, 1.25280265154478e-05, 9.21465310325886e-06, 6.66056119352857e-06, 4.71749332015699e-06,
        (45) 3.26280662152348e-06, 2.19481196482058e-06, 1.42909146602241e-06, 8.95638243190209e-07, 5.3668178845726e-07,
        (50) 3.05048538970939e-07
```
The "```-d```" option to ```h5ls``` tells it to actually output the content of the dataset. 

As you'd expect, ```haloMass``` contains a list of halo masses (in units of Solar masses) at which the halo mass function was tabulated, while ```haloMassFunctionLnM``` contains the halo mass function (specifically the number of halos per unit mass, per natural logarithm of halo mass; in units of Mpc<sup>-3</sup>).

You can also explore the content of the HDF5 file using the ```h5dump``` tool, which shows some extra, useful information (I'll cut out much of the very long output for brevity):
```
$ h5dump -A -g Outputs/Output2 haloMassFunction.hdf5
HDF5 "haloMassFunction.hdf5" {
GROUP "Outputs/Output2" {
   COMMENT "Data for output number 2"
   ATTRIBUTE "criticalOverdensity" {
      DATATYPE  H5T_IEEE_F64LE
      DATASPACE  SCALAR
      DATA {
      (0): 1.67463
      }
   }
   .
   .
   .
   DATASET "haloMass" {
   COMMENT "The mass of the halo."
      DATATYPE  H5T_IEEE_F64LE
      DATASPACE  SIMPLE { ( 51 ) / ( 51 ) }
      ATTRIBUTE "unitsInSI" {
         DATATYPE  H5T_IEEE_F64LE
         DATASPACE  SCALAR
         DATA {
         (0): 1.98892e+30
         }
      }
   }
   .
   .
   .
}
}
```

For example, you can see that the output group contains some "attributes" such as the critical linear theory overdensity for collapse at this epoch, and that each dataset has a description and a "```unitsInSI```" attribute which is the value you would multiply this dataset by to convert to SI units (and from there you can convert it to whatever units you want).

## More details on the output

The `Outputs/OutputN` groups contain atrributes and datasets which give properties at the corresponding output time as follows:

* `massHaloCharacteristic`: The characteristic mass scale (in units of M<sub>&#9737;</sub>), _M_<sub>*</sub>, at which &#963;(_M_)=&#948;<sub>c</sub>(_z_);
* `criticalOverdensity`: The critical overdensity for collapse of halos, &#948;<sub>c</sub>;
* `outputExpansionFactor`: The expansion factor;
* `growthFactor`: The linear growth factor;
* `outputRedshift`: The redshift;
* `outputTime`: The cosmic time (in units of Gyr);
* `virialDensityContrast`: The virial density contrast of halos.
* `haloMass`: The mass of the halo, _M_<sub>halo</sub> (in M<sub>&#9737;</sub>);
* `haloSigma`: The root-variance of the mass field smoothed in top-hat spheres, &#963;(_M_);
* `haloAlpha`: The loagrithmic gradient of the root-variance of the mass field smoothed in top-hat spheres with mass, d log&#963;(_M_)/d log _M_<sub>halo</sub>;
* `haloPeakHeightNu`: The peak height of the halo, &#957; = &#948;<sub>c</sub>/&#963;(_M_);
* `haloMassFunctionM`: The halo mass function per halo mass, d_n_/d_M_<sub>halo</sub> (in units of Mpc<sup>-3</sup> M<sub>&#9737;</sub><sup>-1</sup>);
* `haloMassFunctionLnM`: The halo mass function per logarithmic halo mass, d_n_/d log _M_<sub>halo</sub> (in units of Mpc<sup>-3}</sup>);
* `haloMassFunctionLnMBinAveraged`: The halo mass function per logarithmic halo mass averaged over the finite width of the bin (in units of Mpc<sup>-3}</sup>);
* `haloMassFunctionNuFNu`: The halo mass function defined in terms of the peak-height parameter, &#957; F(&#957;);
* `haloMassFractionCumulative`: The mass fraction in halos above the current halo mass;
* `haloMassFunctionCumulative`: The cumulative number of halos per unit volume above the current halo mass (in units of Mpc<sup>-3</sup>);
* `subhaloMassFunctionCumulative`: The cumulative number of sub-halos per unit volume above the current halo mass (in units of Mpc<sup>-3</sup>);
* `haloBias`: The large scale linear theory bias of the halo;
* `haloVirialRadius`: The virial radius (in units of Mpc) of the current halo mass;
* `haloVirialTemperature`: The virial temperature (in units of Kelvin) of the current halo mass;
* `haloVirialVelocity`: The virial velocity (in units of km/s) of the current halo mass;
* `haloScaleRadius`: The scale radius (in units of Mpc) of the current halo mass;
* `haloVelocityMaximum`: The peak of the rotation curve (in units of km/s) of the current halo mass;

Dimensionful datasets have a `unitsInSI` attribute that gives their units in the SI system.

Additionally, an attribute giving the critical density of the universe (in units of M<sub>&#9737;</sub> Mpc<sup>-3</sup>) is written to the `cosmology` group and, if such a scale is well-defined, an attribute given the mass corresponding to the scale at which the power spectrum is reduce by half relative to a CDM power spectrum in units of M<sub>&#9737;</sub> is written as `massHalfMode` to the `powerSpectrum` group.