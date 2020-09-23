# Welcome to Galacticus
[![hostedOnDockerHub](https://img.shields.io/docker/cloud/automated/galacticusorg/galacticus)](https://hub.docker.com/repository/docker/galacticusorg/galacticus) [![hostedOnDockerHub](https://img.shields.io/docker/cloud/build/galacticusorg/galacticus)](https://hub.docker.com/repository/docker/galacticusorg/galacticus) [![hostedOnSingularityHub](https://www.singularity-hub.org/static/img/hosted-singularity--hub-%23e32929.svg)](https://singularity-hub.org/collections/4251)

[![binaryBuild](https://img.shields.io/endpoint?url=https://users.obs.carnegiescience.edu/abenson/galacticus/galacticusBinaryBuild.json)](https://github.com/galacticusorg/galacticus/releases/download/masterRelease/galacticus.exe) [![documentation](https://img.shields.io/endpoint?url=https://users.obs.carnegiescience.edu/abenson/galacticus/galacticusDocumentation.json)](https://github.com/galacticusorg/galacticus/releases/download/masterRelease/Galacticus_Usage.pdf) ![testSuite](https://img.shields.io/endpoint?url=https://users.obs.carnegiescience.edu/abenson/galacticus/galacticusTestSuite.json)

Welcome to the Galacticus project. Galacticus is a semi-analytic model of galaxy formation - a powerful toolkit for modeling the physics of how galaxies form. For a scientific description of the model see the [New Astronomy article](http://arxiv.org/abs/1008.1786) on Galacticus.

## Contact

For questions about installing or using Galacticus, please contact:

* [Andrew Benson](mailto:abenson@carnegiescience.edu) (repo owner)

## Downloads

Snapshots of the entire source, along with statically-linked executables are created automatically every day. You can check the status of the automated builds [here](https://users.obs.carnegiescience.edu/abenson/galacticus/galacticusStatus.html).

* [Bundled source code](https://github.com/galacticusorg/galacticus/archive/master.zip)
* [Statically-linked binary (Linux x86_64)](https://github.com/galacticusorg/galacticus/releases/download/masterRelease/galacticus.exe)
* [Bundled datasets](https://github.com/galacticusorg/datasets/archive/master.zip)
* [Bundled external tools](https://github.com/galacticusorg/galacticus/releases/download/masterRelease/tools.tar.bz2)
* [Documentation](https://github.com/galacticusorg/galacticus/releases/download/masterRelease/Galacticus_Usage.pdf)

## How do I install and use Galacticus?

Galacticus is designed to run on Linux systems. If you want to run Galacticus on Mac OS we recommend using a containerized version using Docker or Singularity (see these [instructions](https://github.com/galacticusorg/galacticus/wiki/Containerized-Galacticus)).

### Installing using a pre-compiled binary

By far the easiest way to install and use Galacticus is to use a pre-compiled binary. To do this:

* download and unpack the [source](https://github.com/galacticusorg/galacticus/archive/master.zip) and [datasets](https://github.com/galacticusorg/datasets) that are needed at run-time:

```
wget https://github.com/galacticusorg/galacticus/archive/master.zip -O galacticus.zip
wget https://github.com/galacticusorg/datasets/archive/master.zip -O datasets.zip
unzip galacticus.zip
unzip datasets.zip
```

* download the [pre-compiled binary](https://github.com/galacticusorg/galacticus/releases/download/masterRelease/galacticus.exe), put it inside the ```galacticus``` directory and give it executable permissions:

```
cd galacticus
wget https://github.com/galacticusorg/galacticus/releases/download/masterRelease/galacticus.exe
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

### Using a container

We provide Galacticus in containerized form using both Docker and Singularity. These create virtual environments in which Galacticus is already installed and ready for use - all you have to do is download them. Instructions for how to do this are available [here](https://github.com/galacticusorg/galacticus/wiki/Containerized-Galacticus).

### Installing from source

To install Galacticus from source (necessary only if you want to modify or add to the code yourself), the recommended approach is to use the [installation script](https://raw.githubusercontent.com/galacticusorg/installationscripts/installationScripts/galacticusInstall.sh). The installation script will attempt to download and install all dependencies, before downloading and installing Galacticus.

**Note that the degree of success you experience with the installation script may be less than you hoped for!** If the script fails, open a bug report at the [installation scripts repo](https://github.com/galacticusorg/installationscripts).

Step-by-step instructions on how to compile Galacticus on [Linux](https://github.com/galacticusorg/galacticus/wiki/Installation-from-source) yourself are also available.

## Tutorials

You can find a collection of tutorials on how to use Galacticus [here](https://github.com/galacticusorg/galacticus/wiki/Tutorials).

## Contribution guidelines

* ....