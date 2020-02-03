In this tutorial we'll use Galacticus to simulate a set of dark matter only [merger trees](https://en.wikipedia.org/wiki/Galaxy_merger#Merger_history_trees). This tutorial assumes that you've already installed Galacticus (if you haven't, you can find the installation instructions [here](https://github.com/galacticusorg/galacticus/wiki#how-do-i-install-and-use-galacticus)), and have worked through the earlier tutorials so understand the basics of Galacticus parameter and output files.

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

The first block in the parameter file is:
```
  <!-- Specify tasks to perform -->
  <taskMethod value="evolveForests"/>
```
As usual, we have to tell Galacticus what task we want it to perform (although, in this case we could omit this parameter as "```evolveForests```" is the default task). The "```evolveForests```" tasks tells Galacticus to generate a set of merger trees for dark matter halos, then evolve them forward in time according to whatever physics you specify and output the results.

A merger tree is made up of a collection of "nodes" - you can think of a node as representing a single dark matter halo (or subhalo) along with everything inside it, such as gas, stars, black holes, etc. Each thing that a node may contain is called a "component" - so we next specify what components we want to use:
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
In this tutorial we're going to run a dark matter only model, so most of the components above which describe baryonic content are set to "null" - this deactivates those components. We set three components to something other than "null":
*  The "basic" component tracks the total mass of each node and the time at which the node exists - so is (almost) always needed - we choose the "standard" implementation of this component (don't worry yet about what other choices there might be). 
* The "darkMatterProfile" component tracks properties of the dark matter halo density profile. We're going to use NFW profiles for our halos, and these are defined by a scale-length. So, we choose the "scale" implementation of this component to allow Galacticus to track those scale-lengths.
* The "satellite" component tracks details about the orbits of subhalos within their host halo. We choose the "standard" implementation which just tracks how long until the subhalo merges with its host halo, ignoring any other details.

We next specify cosmological parameters - we've already seen this in previous tutorials, but there's a slight difference:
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
Note that we've set the "```OmegaBaryon```" parameter to zero since we want to run a dark matter only calculation.

Next we specify the power spectrum. We've already seen this in previous tutorials, but here we again do something slightly different:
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
Note that within the transfer function block we include a block of cosmological parameters. We've already specified cosmological parameters above, so why do so again here? Notice that here we've set a non-zero value for "```OmegaBaryon```", while above we set this parameter to zero. What's going on? Often, in dark matter-only N-body simulations the initial conditions (i.e. the density field, derived from the power spectrum) is computed assuming that the universe contains baryons (which is important since the baryons affect the power spectrum) even though the simulation itself is going to be run using only dark matter. This can be useful to capture features such as BAO in the simulation.

Here we're doing the same thing. We want to run our calculation with no baryons, but construct our power spectrum including the effects of baryons. In this case, the transfer function method we've selected ([Eisenstein & Hu 1999](http://adsabs.harvard.edu/abs/1999ApJ...511....5E)) needs to know the cosmological model. It will first look for a cosmological model specified inside its own block in the parameter file. If it finds one there, it will use it. If not, it moves up one level in the parameters structure and looks again, and uses whatever cosmological parameters it finds there.

The task we've selected will generate and evolve a set of merger trees. Our next block of parameters therefore specifies what trees to create:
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
First we specify how to generate the trees. We select the "```build```" method, which means trees are built internally within Galacticus (other options including reading trees from a file). Then we need to specify the algorithm to use for that tree building - we go with the [Cole et al. (2000)[(http://adsabs.harvard.edu/abs/2000MNRAS.319..168C) algorithm and specify two parameter values that control the numerical precision of the algorithm. That method requires some description of the branching probabilities in trees (i.e. the merger rates of dark matter halos) - we select the [Parkinson, Cole, & Helly (2008)](http://adsabs.harvard.edu/abs/2008MNRAS.383..557P) branching probabilties, and choose parameter values for that algorithm taken from their paper (we also specify the "```accuracyFirstOrder```" parameter which controls the numerical precision of the algorithm).

Finally in this section we need to specify the _z_=0 masses of the trees and how many trees to create. There are many ways to do this, but we're going to use a uniform distribution of tree masses sampled from a distribution (the default distribution is just the halo mass function). We specify the minimum and maximum tree masses to use (masses are always in units of Solar masses, M<sub>☉</sub> - **not** h<sup>-1</sup>M<sub>☉</sub>). We also specify ```treesPerDecade```=2 - this is the number of trees per decade of halo mass to generate. In this case we have log<sub>10</sub>(1.0e13/1.0e10)=3 decades of halo mass, so we'll get a total of 6 trees.

The next block of parameters specifies how Galacticus should handle the hierarchy of substructures that form as halos merge. We'll choose "```singleLevelHierarchy```" (currently the only option) which means that we don't allow for any levels of the hierarchy deeper than the first - so there are substructures, but not sub-substructures etc.
```
  <!-- Substructure hierarchy options -->
  <mergerTreeNodeMergerMethod value="singleLevelHierarchy"/>
```

We next specify how the structure of our dark matter halos is to be determined. We'll use [NFW](http://adsabs.harvard.edu/abs/1997ApJ...490..493N) density profiles, and choose their concentrations using the [Gao et al. (2008)](http://adsabs.harvard.edu/abs/2008MNRAS.387..536G) fitting function. We'll also set a limit on the concentration so that it can never go below 4 (which is unphysical, but can happen if the fitting function is applied far outside its range of validity):
```
  <!-- Dark matter halo structure options -->
  <darkMatterProfileDMOMethod            value="NFW"    />
  <darkMatterProfileConcentrationMethod  value="gao2008"/>
  <darkMatterProfileMinimumConcentration value="4"      />
```

Since we want to run a dark matter-only calculation we need to switch off some baryonic physics that is on by default. Specifically we set the distribution of hot gas in halos to "```null```".
```
  <!-- Switch off baryonic physics -->
  <hotHaloMassDistributionMethod value="null"/>
```

We've chosen how to build our merger trees, next we need to choose how to evolve them. We're just going to choose the standard evolvers for trees and nodes, and choose some reasonable values for the numerical precision parameters:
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

Finally we specify what we want to be output. We'll choose a file name for the output, specify the redshifts at which we want to output the properties of nodes in the merger tree, and finally choose the outputter itself - we'll use the standard outputter which just writes lists of node properties to the file:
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
