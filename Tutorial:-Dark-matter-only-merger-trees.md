In this tutorial we'll use Galacticus to simulate a set of dark matter only merger trees. This tutorial assumes that you've already installed Galacticus (if you haven't, you can find the installation instructions [here](https://github.com/galacticusorg/galacticus/wiki#how-do-i-install-and-use-galacticus)), and have worked through the earlier tutorials so understand the basics of Galacticus parameter and output files.

# Running the calculation

Galacticus works by reading a parameter file that describes what you want it to do, and gives the numerical values for all relevant parameters (e.g. cosmological density parameters). For this tutorial we'll use the ```parameters/tutorials/darkMatterOnlyMergerTrees.xml``` parameter file. To run Galacticus on this parameter file issue the following command from the source directory where you installed Galacticus:

```
$ ./Galacticus.exe parameters/tutorials/darkMatterOnlyMergerTrees.xml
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
   2017, 2018, 2019, 2020
   - Andrew Benson

MM: Memory:         code +      nodes +       misc =      total
MM:            22.242Mib +   1.000  b +  13.149kib =  22.255Mib
MM: -> Begin task: merger tree evolution
 7:     Memory:         code +      nodes +       misc =      total
 7:                22.242Mib +   3.114Mib +   1.954Mib =  27.294Mib
10:     Memory:         code +      nodes +       misc =      total
10:                22.242Mib +   9.536Mib +   2.235Mib =  34.001Mib
 8:     Memory:         code +      nodes +       misc =      total
 8:                22.242Mib +  17.697Mib +   2.517Mib =  42.441Mib
13:     Memory:         code +      nodes +       misc =      total
13:                22.242Mib +  26.206Mib +   2.798Mib =  51.230Mib
11:     Memory:         code +      nodes +       misc =      total
11:                22.242Mib + 356.793Mib +   3.049Mib = 382.062Mib
 9:     -> Evolving tree number 4 {1}
 9:         Output tree data at t=   5.98 Gyr
 9:         Output tree data at t=  13.79 Gyr
 9:     <- Finished tree
 4:     -> Evolving tree number 2 {1}
 4:         Output tree data at t=   5.98 Gyr
 3:     -> Evolving tree number 5 {1}
 4:         Output tree data at t=  13.79 Gyr
 4:     <- Finished tree
 5:     -> Evolving tree number 3 {1}
 3:         Output tree data at t=   5.98 Gyr
 5:         Output tree data at t=   5.98 Gyr
 5:         Output tree data at t=  13.79 Gyr
 5:     <- Finished tree
 3:         Output tree data at t=  13.79 Gyr
 3:     <- Finished tree
15:     -> Evolving tree number 1 {1}
15:         Output tree data at t=   5.98 Gyr
15:         Output tree data at t=  13.79 Gyr
15:     <- Finished tree
 0:     -> Evolving tree number 6 {1}
 0:         Output tree data at t=   5.98 Gyr
 0:         Output tree data at t=  13.79 Gyr
 0:     <- Finished tree
MM: <- Done task: merger tree evolution
```

and a file ```darkMatterOnlyMergerTrees.hdf5``` will have been created.

As Galacticus runs it outputs information about its progress to the terminal. It first tells you what task it is working on:
```
MM: -> Begin task: merger tree evolution
```
and then informs you about some of the sub-tasks within that task:
```
 2:     -> Evolving tree number 3 {1}
 2:         Output tree data at t=   5.98 Gyr
 2:         Output tree data at t=  13.79 Gyr
 2:     <- Finished tree
```
Note the prefixes to these lines: "MM:" and " 2:". Galacticus runs in parallel whenever possible. In this case using [OpenMP](https://www.openmp.org/) parallelism - so if you have multiple cores on your computer Galacticus will attempt to use all of them. The "MM:" prefix indicates a message from the "master" thread, while a numerical prefix such as " 2:" indicates a message from one of the parallel threads. Note that messages from parallel threads can be interleaved in the output.

# Understanding the input

We'll explore the relevant parts of the input parameter file. Sections that we've already explored in previous tutorials and which haven't changed we'll just skip over.

The first block in the parameter file is
```
  <!-- Specify tasks to perform -->
  <taskMethod value="evolveForests"/>
```

```
  <!-- Component selection -->
  <treeNodeMethodBasic             value="standard"/>
  <treeNodeMethodBlackHole         value="null"    />
  <treeNodeMethodDarkMatterProfile value="scale"   />
  <treeNodeMethodDisk              value="null"    />
  <treeNodeMethodHotHalo           value="null"    />
  <treeNodeMethodSatellite         value="standard"/>
  <treeNodeMethodSpheroid          value="null"    />
  <treeNodeMethodSpin              value="null"    />
```

```
  <!-- Cosmological parameters and options -->
  <cosmologyFunctionsMethod  value="matterLambda"/>
  <cosmologyParametersMethod value="simple">
    <HubbleConstant  value="70.20000"/>
    <OmegaMatter     value=" 0.27250"/>
    <OmegaDarkEnergy value=" 0.72750"/>
    <OmegaBaryon     value=" 0.00000"/>
    <temperatureCMB  value=" 2.72548"/>
  </cosmologyParametersMethod>
```

```
   <!-- Power spectrum options -->
  <transferFunctionMethod value="eisensteinHu1999">
    <neutrinoNumberEffective value="3.046"/>
    <neutrinoMassSummed      value="0.000"/>
    <cosmologyParametersMethod value="simple">
      <HubbleConstant  value="70.20000"/>
      <OmegaMatter     value=" 0.27250"/>
      <OmegaDarkEnergy value=" 0.72750"/>
      <OmegaBaryon     value=" 0.04550"/>
      <temperatureCMB  value=" 2.72548"/>
    </cosmologyParametersMethod>
  </transferFunctionMethod>
```

```
  <!-- Merger tree building options -->
  <mergerTreeConstructorMethod value="build"   />
  <mergerTreeBuilderMethod     value="cole2000" >
    <accretionLimit   value="0.1"/>
    <mergeProbability value="0.1"/>
  </mergerTreeBuilderMethod>
  <mergerTreeBranchingProbabilityMethod value="parkinsonColeHelly">
    <G0                 value="+0.57"/>
    <gamma1             value="+0.38"/>
    <gamma2             value="-0.01"/>
    <accuracyFirstOrder value="+0.10"/>
  </mergerTreeBranchingProbabilityMethod>
  <mergerTreeBuildMassesMethod value="sampledDistributionUniform">
    <massTreeMinimum value="1.0e10"/>
    <massTreeMaximum value="1.0e13"/>
    <treesPerDecade  value="2"     />
  </mergerTreeBuildMassesMethod>
```
 
```
  <!-- Substructure hierarchy options -->
  <mergerTreeNodeMergerMethod value="singleLevelHierarchy"/>
```

```
  <!-- Dark matter halo structure options -->
  <darkMatterProfileDMOMethod            value="NFW"    />
  <darkMatterProfileConcentrationMethod  value="gao2008"/>
  <darkMatterProfileMinimumConcentration value="4"      />
```

```
  <!-- Switch off baryonic physics -->
  <hotHaloMassDistributionMethod value="null"/>
```

```
  <!-- Tree evolution -->
  <mergerTreeNodeEvolverMethod value="standard">
    <odeToleranceAbsolute value="0.01"/>
    <odeToleranceRelative value="0.01"/>
  </mergerTreeNodeEvolverMethod>
  <mergerTreeEvolverMethod value="standard">
    <timestepHostAbsolute value="1.0"/>
    <timestepHostRelative value="0.1"/>
  </mergerTreeEvolverMethod>
```

```
  <!-- Output options -->
  <galacticusOutputFileName value="darkMatterOnlyMergerTrees.hdf5"/>
  <outputTimesMethod value="list">
    <redshifts value="0.0 1.0"/>
  </outputTimesMethod>
  <mergerTreeOutputterMethod value="standard">
    <outputReferences value="false"/>
  </mergerTreeOutputterMethod>
```

# Understanding the output

We'll explore the output file, ```darkMatterOnlyMergerTrees.hdf5``` using the command-line tools [```h5ls```](https://portal.hdfgroup.org/display/HDF5/h5ls) and [```h5dump```](https://portal.hdfgroup.org/display/HDF5/h5dump). 
