# Semantic Versioning

Galacticus follows the concepts of [semantic versioning](https://semver.org/), such that version numbers are of the form `X.Y.Z` where `X`, `Y`, and `Z` are integers which are incremented according to the following rules:

1. The major version, `X`, is incremented when incompatible [API](https://en.wikipedia.org/wiki/API) changes are made;
2. The minor version, `Y`, is incremented when adding functionality that is backward compatible; and,
3. The patch version, `Z`, is incremented when a backwards compatible big fix is made.

The "API" for Galacticus consists of:
1. Inputs:
    1. The parameter file passed to Galacticus on the command line;
    2. Any data files (e.g. merger tree files) used by Galacticus.
2. Outputs:
    1. The main output HDF5 file;
    2. Any auxiliary files that are output.

Changes to the format or syntax of any of these files are considered to incompatible API changes. Note that additions to the formats that don't break backward compatibility (e.g. adding a new class with new parameters) _are_ backwards compatible and so do not require a major version increment. 

Versions are implemented through GitHub's "[release](https://docs.github.com/en/github/administering-a-repository/releasing-projects-on-github/about-releases)" mechanism, and so are based on `git` "[tags](https://git-scm.com/book/en/Git-Basics-Tagging)". Associated with each release are a statically-linked binary executable and documentation. Additionally a Docker image is built for each version, which can be retrieved using `docker pull galacticusorg/galacticus:X.Y.Z`.

The Galacticus `datasets` repo has corresponding versions - it's recommended to using matching versions of the [`galacticus`](https://github.com/galacticusorg/galacticus) and [`datasets`](https://github.com/galacticusorg/galacticus) repos.

# Release Steps

1. Both MPI and non-MPI builds must compile cleanly without errors or warnings;
2. Documentation (for both [`galacticus`](https://github.com/galacticusorg/galacticus) and [`analysis-perl`](https://github.com/galacticusorg/analysis-perl) repos) must build cleanly without any missing references;
3. Test suites (for both [`galacticus`](https://github.com/galacticusorg/galacticus) and [`analysis-perl`](https://github.com/galacticusorg/analysis-perl) repos) must pass with no failures;
4. Update the `Dockerfile` in `galacticus` to use the corresponding tagged version of `galacticusBuildEnv` as its base image;
5. Create releases on GitHub:
    1. [`galacticus`](https://github.com/galacticusorg/galacticus), with assets:
        1. Statically-linked binary, `galacticus.exe`;
        2. Documentation PDFs.
    2. [`datasets`](https://github.com/galacticusorg/datasets) release in GitHub;
    3. [`analysis-perl`](https://github.com/galacticusorg/analysis-perl), with assets:
        1. Documentation PDF.
    4. [`galacticusDockerBuildEnv`](https://github.com/galacticusorg/galacticusDockerBuildEnv)
6. Add archives of external dependencies to the GitHub release. Currently these are:
    1. [CAMB](https://github.com/cmbant/CAMB)
        1. plus [forutils](https://github.com/cmbant/forutils)
    2. [RecFast](https://www.astro.ubc.ca/people/scott/recfast.html)
    3. [FSPS](https://github.com/cconroy20/fsps)
    4. [Cloudy](https://gitlab.nublado.org/cloudy/cloudy/-/wikis/home) 
    5. [FFTLog](http://jila.colorado.edu/~ajsh/FFTLog/fftlog.tgz)
    6. [FoX](https://github.com/andreww/fox)
    7. [ANN](http://www.cs.umd.edu/~mount/ANN)
    8. [libmatheval](https://www.gnu.org/software/libmatheval/)
    9. [FFTW3](https://www.fftw.org/)
    10. [HDF5](https://www.hdfgroup.org/solutions/hdf5/)
    11. [gfortran](https://gfortran.meteodat.ch/)
    12. [GSL](https://www.gnu.org/software/gsl/)
    13. [Guile](https://www.gnu.org/software/guile/)
7. Archive to Google drive (in a subfolder of the [Releases](https://drive.google.com/drive/u/0/folders/1fgq_AINWhSVzXr0jYST152QfxFKtQtaM) folder):
    1. All release assets listed above;
    2. Docker images for both the build environment and Galacticus itself

Docker images can be built locally following the instructions [here](https://github.com/galacticusorg/galacticus/wiki/Building-Docker-Images).

Docker images can be exported as follows:
```
sudo docker pull galacticusorg/buildenv
sudo docker run --name buildenvV1.0.0 galacticusorg/buildenv
sudo docker export --output="/home/abensonca/Scratch/galacticusorg_buildenv_v1.0.0.tar" buildenvV1.0.0
sudo docker stop buildenvV1.0.0
sudo bzip2 galacticusorg_buildenv_v1.0.0.tar
```
