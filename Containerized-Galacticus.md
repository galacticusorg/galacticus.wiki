We provide containerized versions of Galacticus using both DockerHub and SingularityHub. These provide a complete, containerized environment with Galacticus pre-installed and ready to run. It's the easiest way to get started using Galacticus.

(For Docker image build instructions see [here](https://github.com/galacticusorg/galacticus/wiki/Builiding-Docker-Images).)

# Docker

The following instructions show how to run Galacticus using a Docker container.

* Pre-requisite: you must have a [Docker](https://www.docker.com/) engine installed and running on your system

* Download the Galacticus image from the DockerHub repository:
  * `docker pull galacticusorg/galacticus:latest`
  
* Start a container from the image:
  * `docker run --rm --name galacticus -it galacticusorg/galacticus:latest bash`

* Once inside the container, you can find Galacticus in `/opt/galacticus`

* Try running a simple model to check everything works:
```
cd /opt/galacticus
./Galacticus.exe parameters/quickTest.xml
```

* You can exit the container, but note that this will lose all of your work.
  * `exit`

# Singularity

**SingularityHub no longer exists - currently no Singularity images for Galacticus are available**

The following instructions show how to run Galacticus using a Singularity container.

* Pre-requisite: you must have a [Singularity](https://sylabs.io/singularity/) engine installed and running on your system

* Download the Galacticus image from the SingularityHub repository:
  * `singularity pull shub://galacticusorg/galacticus`
  
* Start a container from the image:
  * `singularity shell galacticusorg-galacticus-master-latest.simg`

* Once inside the container, you can find Galacticus in `/opt/galacticus`

* Since Singularity doesn't allow you to write to the container you'll need to make a path for dynamically generated datasets. For example, to place this in your home directory, and link to some of the pre-built tools, do:
```
mkdir $HOME/datasets
cd $HOME/datasets
mkdir dynamic
ln -sf /opt/datasets/static
cd dynamic
ln -sf /opt/datasets/dynamic/CAMB
ln -sf /opt/datasets/dynamic/FSPS_v2.5 
ln -sf /opt/datasets/dynamic/RecFast  
ln -sf /opt/datasets/dynamic/c17.01
export GALACTICUS_DATA_PATH=$HOME/datasets
```

* Try running a simple model to check everything works:
```
cd $HOME
/opt/galacticus/Galacticus.exe /opt/galacticus/parameters/quickTest.xml
```

* You can exit the container, but note that this will lose all of your work.
  * `exit`


