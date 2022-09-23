# Welcome to Galacticus

[![Builder](https://github.com/galacticusorg/galacticus/actions/workflows/buildCode.yml/badge.svg)](https://github.com/galacticusorg/galacticus/actions/workflows/buildCode.yml)[![Builder-MacOS](https://github.com/galacticusorg/galacticus/actions/workflows/buildCodeMacOS.yml/badge.svg)](https://github.com/galacticusorg/galacticus/actions/workflows/buildCodeMacOS.yml) 

[![Builder-Library](https://github.com/galacticusorg/galacticus/actions/workflows/buildLibrary.yml/badge.svg)](https://github.com/galacticusorg/galacticus/actions/workflows/buildLibrary.yml)[![Builder-Library-MacOS](https://github.com/galacticusorg/galacticus/actions/workflows/buildLibraryMacOS.yml/badge.svg)](https://github.com/galacticusorg/galacticus/actions/workflows/buildLibraryMacOS.yml)

[![Tools](https://github.com/galacticusorg/galacticus/actions/workflows/buildTools.yml/badge.svg)](https://github.com/galacticusorg/galacticus/actions/workflows/buildTools.yml)[![Tools-MacOS](https://github.com/galacticusorg/galacticus/actions/workflows/buildToolsMacOS.yml/badge.svg)](https://github.com/galacticusorg/galacticus/actions/workflows/buildToolsMacOS.yml)

[![Documentation](https://github.com/galacticusorg/galacticus/actions/workflows/buildDocs.yml/badge.svg)](https://github.com/galacticusorg/galacticus/actions/workflows/buildDocs.yml)

[![Test-Codes](https://github.com/galacticusorg/galacticus/actions/workflows/testCodes.yml/badge.svg)](https://github.com/galacticusorg/galacticus/actions/workflows/testCodes.yml)[![Test-Codes-MPI](https://github.com/galacticusorg/galacticus/actions/workflows/testCodesMPI.yml/badge.svg)](https://github.com/galacticusorg/galacticus/actions/workflows/testCodesMPI.yml)[![Test-Codes-MPI](https://github.com/galacticusorg/galacticus/actions/workflows/testCodesMPI.yml/badge.svg)](https://github.com/galacticusorg/galacticus/actions/workflows/testCodesMPI.yml)[![Test-Misc](https://github.com/galacticusorg/galacticus/actions/workflows/testMisc.yml/badge.svg)](https://github.com/galacticusorg/galacticus/actions/workflows/testMisc.yml)[![Test-Misc-MPI](https://github.com/galacticusorg/galacticus/actions/workflows/testMiscMPI.yml/badge.svg)](https://github.com/galacticusorg/galacticus/actions/workflows/testMiscMPI.yml)[![Test-Regressions](https://github.com/galacticusorg/galacticus/actions/workflows/testRegressions.yml/badge.svg)](https://github.com/galacticusorg/galacticus/actions/workflows/testRegressions.yml)[![Test-Cosmology](https://github.com/galacticusorg/galacticus/actions/workflows/testCosmology.yml/badge.svg)](https://github.com/galacticusorg/galacticus/actions/workflows/testCosmology.yml)[![Test-Mass-Conservation](https://github.com/galacticusorg/galacticus/actions/workflows/testMassConservation.yml/badge.svg)](https://github.com/galacticusorg/galacticus/actions/workflows/testMassConservation.yml)[![Test-Merger-Trees](https://github.com/galacticusorg/galacticus/actions/workflows/testMergerTrees.yml/badge.svg)](https://github.com/galacticusorg/galacticus/actions/workflows/testMergerTrees.yml)[![Test-Methods](https://github.com/galacticusorg/galacticus/actions/workflows/testMethods.yml/badge.svg)](https://github.com/galacticusorg/galacticus/actions/workflows/testMethods.yml)[![Test-Methods-MPI](https://github.com/galacticusorg/galacticus/actions/workflows/testMethodsMPI.yml/badge.svg)](https://github.com/galacticusorg/galacticus/actions/workflows/testMethodsMPI.yml)[![Test-Model-Integration](https://github.com/galacticusorg/galacticus/actions/workflows/testModelIntegration.yml/badge.svg)](https://github.com/galacticusorg/galacticus/actions/workflows/testModelIntegration.yml)[![Test-Outputs](https://github.com/galacticusorg/galacticus/actions/workflows/testOutputs.yml/badge.svg)](https://github.com/galacticusorg/galacticus/actions/workflows/testOutputs.yml)[![Test-Python-Interface](https://github.com/galacticusorg/galacticus/actions/workflows/testPythonInterface.yml/badge.svg)](https://github.com/galacticusorg/galacticus/actions/workflows/testPythonInterface.yml)[![Test-Python-Interface-MacOS](https://github.com/galacticusorg/galacticus/actions/workflows/testPythonInterfaceMacOS.yml/badge.svg)](https://github.com/galacticusorg/galacticus/actions/workflows/testPythonInterfaceMacOS.yml)

[![Benchmarks](https://github.com/galacticusorg/galacticus/actions/workflows/benchmarks.yml/badge.svg)](https://github.com/galacticusorg/galacticus/actions/workflows/benchmarks.yml)

Welcome to the Galacticus project. Galacticus is a semi-analytic model of galaxy formation - a powerful toolkit for modeling the physics of how galaxies form. For a scientific description of the model see the [New Astronomy article](http://arxiv.org/abs/1008.1786) on Galacticus.

## Contact

For questions about installing or using Galacticus, please contact:

* [Andrew Benson](mailto:abenson@carnegiescience.edu) (repo owner)

## Downloads

Snapshots of the entire source, along with statically-linked executables are created after every update to the code. You can check the status of the automated builds shown in the badges at the top of this page.

* [Bundled source code](https://github.com/galacticusorg/galacticus/archive/master.zip)
* [Statically-linked binary (Linux x86_64)](https://github.com/galacticusorg/galacticus/releases/download/bleeding-edge/Galacticus.exe)
* [Bundled datasets](https://github.com/galacticusorg/datasets/archive/master.zip)
* [Bundled external tools](https://github.com/galacticusorg/galacticus/releases/download/bleeding-edge/tools.tar.bz2)
* [Documentation](https://github.com/galacticusorg/galacticus/releases/download/bleeding-edge/Galacticus_Usage.pdf)

## How do I install and use Galacticus?

Galacticus is designed to run on Linux, with experimental support for MacOS systems.

### Installing using a pre-compiled binary

**(These instructions are for Linux systems. For MacOS systems, see [here](https://github.com/galacticusorg/galacticus/wiki/Using-Precompiled-Binaries-on-MacOS).)**

By far the easiest way to install and use Galacticus is to use a pre-compiled binary. To do this:

* download and unpack the [source](https://github.com/galacticusorg/galacticus/archive/master.zip) and [datasets](https://github.com/galacticusorg/datasets) that are needed at run-time:

```
wget https://github.com/galacticusorg/galacticus/archive/master.zip -O galacticus.zip
wget https://github.com/galacticusorg/datasets/archive/master.zip -O datasets.zip
unzip galacticus.zip
unzip datasets.zip
```

* download and unpack the [tools](https://github.com/galacticusorg/galacticus/releases/download/bleeding-edge/tools.tar.bz2) that are needed at run-time:
```
cd datasets-master
wget https://github.com/galacticusorg/galacticus/releases/download/bleeding-edge/tools.tar.bz2
tar xvfj tools.tar.bz2
```

* download the [pre-compiled binary](https://github.com/galacticusorg/galacticus/releases/download/bleeding-edge/Galacticus.exe), put it inside the ```galacticus``` directory and give it executable permissions:

```
cd galacticus
wget https://github.com/galacticusorg/galacticus/releases/download/bleeding-edge/galacticus.exe
chmod u=wrx galacticus.exe
```

* set environment variables to indicate the locations at which you downloaded the source and data:

```
export GALACTICUS_EXEC_PATH=/path/to/galacticus/folder
export GALACTICUS_DATA_PATH=/path/to/datasets/folder
```

(Galacticus needs to write some data files to disk at run time. Usually these are written to ``$GALACTICUS_DATA_PATH/dynamic/``. If you do not have write permission to that location, you should set the environment variable ``GALACTICUS_DYNAMIC_DATA_PATH`` to a path where dynamically-generated files can be written.)

You can then run a quick test model using:

```
./galacticus.exe parameters/quickTest.xml
```

#### Notes for WSL

We have successfully run Galacticus on Windows using WSL (Windows Subsystem for Linux), version 2, but found that version 1 did not allow Galacticus to run successfully. Therefore, to run Galacticus on WSL you should check that you are running version 2 of WSL and, if necessary, upgrade to version 2. Details on how to do this are available [here](https://learn.microsoft.com/en-us/windows/wsl/install#upgrade-version-from-wsl-1-to-wsl-2).

### Using a container

We provide Galacticus in containerized form using Docker. This creates a virtual environment in which Galacticus is already installed and ready for use - all you have to do is download the container. Instructions for how to do this are available [here](https://github.com/galacticusorg/galacticus/wiki/Containerized-Galacticus).

### Installing from source

To install Galacticus from source (necessary only if you want to modify or add to the code yourself), the recommended approach is to use the [installation script](https://raw.githubusercontent.com/galacticusorg/installationscripts/installationScripts/galacticusInstall.sh). The installation script will attempt to download and install all dependencies, before downloading and installing Galacticus.

**Note that the degree of success you experience with the installation script may be less than you hoped for!** If the script fails, open a bug report at the [installation scripts repo](https://github.com/galacticusorg/installationscripts).

Step-by-step instructions on how to compile Galacticus on [Linux](https://github.com/galacticusorg/galacticus/wiki/Installation-from-source) yourself are also available.

## Tutorials

You can find a collection of tutorials on how to use Galacticus [here](https://github.com/galacticusorg/galacticus/wiki/Tutorials).

## Contribution guidelines

You can find full guidelines for contributing to the Galacticus project [here](https://github.com/galacticusorg/galacticus/wiki/Contributing).
