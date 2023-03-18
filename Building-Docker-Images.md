As DockerHub no longer support free automated builds of Docker images the current solution is to build them locally. This requires a machine with `docker` installed and requires root access.

# Build Environment

To build the Galacticus build environment, follow these steps:
1. Enter the `galacticusDockerBuildEnv` repo;
2. `sudo docker build .` - to build the image - keep note of the `imageID` output at the end of the successful build;
3. `sudo docker tag <imageI> galacticusorg/buildenv:latest` - to assign a tag to the image; 
4. `sudo docker push ghcr.io/galacticusorg/buildenv:latest` - to push the new image to DockerHub

# Galacticus itself

To build the Galacticus itself, follow these steps:
1. Enter the `galacticus` repo;
2. `sudo docker build --build-arg tag=latest .` - to build the image - keep note of the `imageID` output at the end of the successful build;
3. `sudo docker tag <imageI> galacticusorg/galacticus:latest` - to assign a tag to the image; 
4. `sudo docker push ghcr.io/galacticusorg/galacticus:latest` - to push the new image to DockerHub

Note that the `tag` argument in the above controls which tagged version of `galacticusDockerBuildEnv` is used as the base image for this build. If you wanted to build using the `v1.0.0` tag of `galacticusDockerBuildEnv`, for example, you would use:
```
sudo docker build --build-arg tag=v1.0.0 .
```