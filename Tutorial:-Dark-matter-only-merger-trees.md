In this tutorial we'll use Galacticus to simulate a set of dark matter only merger trees. This tutorial assumes that you've already installed Galacticus (if you haven't, you can find the installation instructions [here](https://github.com/galacticusorg/galacticus/wiki#how-do-i-install-and-use-galacticus)), and have worked through the earlier tutorials so understand the basics of Galacticus parameter and output files.

# Running the calculation

Galacticus works by reading a parameter file that describes what you want it to do, and gives the numerical values for all relevant parameters (e.g. cosmological density parameters). For this tutorial we'll use the ```parameters/tutorials/darkMatterOnlyMergerTrees.xml``` parameter file. To run Galacticus on this parameter file issue the following command from the source directory where you installed Galacticus:

```
$ ./Galacticus.exe parameters/tutorials/darkMatterOnlyMergerTrees.xml
```

If everything is working you should see output which looks something like:

```

```

and a file ```darkMatterOnlyMergerTrees.hdf5``` will have been created.

# Understanding the input


# Understanding the output

We'll explore the output file, ```darkMatterOnlyMergerTrees.hdf5``` using the command-line tools [```h5ls```](https://portal.hdfgroup.org/display/HDF5/h5ls) and [```h5dump```](https://portal.hdfgroup.org/display/HDF5/h5dump). 
