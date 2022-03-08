Datasets containing dust extinctions for simple galactic geometries, computed using the methods described by [Benson (2018)](https://ui.adsabs.harvard.edu/abs/2018RNAAS...2..188B) and in a format compatible with the [`DustCompendium`](https://github.com/galacticusorg/analysis-python/blob/master/galacticus/dust/dustCompendium.py) class in the [`analysis-python`](https://github.com/galacticusorg/analysis-python) tools are available for download. The individual datasets are linked to and described below.

Any questions about these datasets should be directed to [Andrew Benson](mailto:abenson@carnegiescience.edu).

## Draine (2003) grains

Dust grain properties are taken from [Draine (2003)](http://adsabs.harvard.edu/abs/2003ARA%26A..41..241D) for three different values of _R_<sub>V</sub>.

### Stellar Geometry

Galactic disks follow exponential profiles in the radial direction, and sech2 distributions in the vertical direction. The vertical scale height is set to a multiple, _h_<sub>d</sub>, of the stellar disk scale length, and its value is encoded in each file name. Spheroids follow spherical [Hernquist (1990)](http://adsabs.harvard.edu/abs/2003ARA%26A..41..241D) profiles.

### Dust Geometry

Dust is distributed in the disk, and follows exponential profiles in both radial and vertical directions. The vertical scale height is set to a multiple, _h_<sub>z</sub>, of the stellar disk scale length, and its value is encoded in each file name.

### Files

* [_R_<sub>V</sub>=3.1](https://doi.org/10.5281/zenodo.6335021)
* [_R_<sub>V</sub>=4.0](https://doi.org/10.5281/zenodo.6335545)
* [_R_<sub>V</sub>=5.5](https://doi.org/10.5281/zenodo.6335642)

## Kim, Martin, and Hendry (1994) (2003) grains

Dust grain properties are taken from [Kim, Martin, and Hendry (1994)](http://adsabs.harvard.edu/abs/1994ApJ...422..164K), specifically their model with with _R_<sub>V</sub>=3.1 and either a full scattering calculation or Henyey-Greenstein scattering.

### Stellar Geometry

Galactic disks follow exponential profiles in the radial direction, and sech2 distributions in the vertical direction. The vertical scale height is set to a multiple, _h_<sub>d</sub>, of the stellar disk scale length, and its value is encoded in each file name. Spheroids follow spherical [Hernquist (1990)](http://adsabs.harvard.edu/abs/2003ARA%26A..41..241D) profiles.

### Dust Geometry

Dust is distributed in the disk, and follows exponential profiles in both radial and vertical directions. The vertical scale height is set to a multiple, _h_<sub>z</sub>, of the stellar disk scale length, and its value is encoded in each file name.

### Files

* [_R_<sub>V</sub>=3.1 and full scattering calculation](https://doi.org/10.5281/zenodo.6335668)
* [_R_<sub>V</sub>=3.1 and Henyey-Greenstein scattering](https://doi.org/10.5281/zenodo.6335670)

## Grasil-like models

These models are intended to mimic the mimic the geometries used by [Grasil](https://adlibitum.oats.inaf.it/silva/grasil/grasil.html).

Dust grain properties are taken from [Draine (2003)](http://adsabs.harvard.edu/abs/2003ARA%26A..41..241D) - specifically their model with either _R_<sub>V</sub>=3.1 or _R_<sub>V</sub>=5.5 as encoded in the file name with prefix `dustD03`.

### Stellar Geometry

Galactic disks follow exponential profiles in both radial and vertical directions, with the vertical scale height equal to 0.1 or 0.5 times the radial scale length as encoded in the file name with prefix `hzStars`. Note that spheroid radii in this work are listed as the scale radius, _r_<sub>s</sub>, while Ferrara et al. (1999) listed the corresponding effective radius, _r_<sub>e</sub>=_r_<sub>s</sub>/1.16.

### Dust Geometry

Dust is distributed in the disk, and follows exponential profiles in both radial and vertical directions. The vertical scale height is set to a multiple, _h_<sub>z</sub>, of the stellar disk scale height. The value of _h_<sub>z</sub> is encoded in each file name with prefix `hzDust`.

### Files

* All files can be found [here](https://doi.org/10.5281/zenodo.6335951).

## Ferrara et al. (1999)-like models

These models are intended to closely match the models run by [Ferrara et al. (1999)](http://adsabs.harvard.edu/abs/1999ApJS..123..437F) - they use the same dust grain properties and galactic geometry. 

### Files

* ["Original"](https://doi.org/10.5281/zenodo.6336095) - models tabulated at the same inclinations, optical depths, wavelengths, and morphologies as in [Ferrara et al. (1999)](http://adsabs.harvard.edu/abs/1999ApJS..123..437F).
* ["HiRes"](https://doi.org/10.5281/zenodo.6336097) - models tabulated with a much higher resolution grid of inclinations, optical depths, wavelengths, and morphologies than in [Ferrara et al. (1999)](http://adsabs.harvard.edu/abs/1999ApJS..123..437F), but with the same dust properties and galactic mass distributions.
