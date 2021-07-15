Galacticus follows the concepts of [semantic versioning](https://semver.org/), such that version numbers are of the form `X.Y.Z` where `X`, `Y`, and `Z` are integers which are incremented according to the following rules:

1. The major version, `X`, is incremented when incompatible API changes are made;
2. The minor version, `Y`, is incremented when adding functionality that is backward compatible; and,
3. The patch version, `Z`, is incremented when a backwards compatible big fix is made.

Versions are implemented through GitHub's "[release](https://docs.github.com/en/github/administering-a-repository/releasing-projects-on-github/about-releases)" mechanism, and so are based on `git` "[tags](https://git-scm.com/book/en/Git-Basics-Tagging)". Associated with each release are a statically-linked binary executable and documentation. Additionally a Docker image is built for each version, which can be retrieved using `docker pull galacticusorg/galacticus:X.Y.Z`.

The Galacticus `datasets` repo has corresponding versions - it's recommended to using match versions of [`Galacticus`](https://github.com/galacticusorg/galacticus) and [`datasets`](https://github.com/galacticusorg/galacticus) repos.