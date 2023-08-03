# File format

Galacticus parameter files are formatted as [XML](https://en.wikipedia.org/wiki/XML) - a widely used and supported format. Most text editors will recognize XML (providing formatting and highlighting support), and most languages provide tools to work with and manipulate XML files (e.g. the [`elementTree`](https://docs.python.org/3/library/xml.etree.elementtree.html) module in Python).

An extremely simple parameter file ([taken from the power spectrum tutorial](https://github.com/galacticusorg/galacticus/wiki/Tutorial:-Power-Spectra)) might look like:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!-- Parameters for tutorial on computing the power spectrum - https://github.com/galacticusorg/galacticus/wiki/Tutorial%3A-Power-spectra -->
<parameters>
  <formatVersion>2</formatVersion>
  <version>0.9.4</version>

  <!-- Specify tasks to perform -->
  <task value="powerSpectra"/>

  <!-- Cosmological parameters -->
  <cosmologyFunctions value="matterLambda"/>
  <cosmologyParameters value="simple">
    <HubbleConstant value="70.20000"/>
    <OmegaMatter value=" 0.27250"/>
    <OmegaDarkEnergy value=" 0.72750"/>
    <OmegaBaryon value=" 0.04550"/>
    <temperatureCMB value=" 2.72548"/>
  </cosmologyParameters>

  <!-- Power spectrum options -->
  <transferFunction value="eisensteinHu1999">
    <neutrinoNumberEffective value="3.046"/>
    <neutrinoMassSummed value="0.000"/>
  </transferFunction>
  <powerSpectrumPrimordial value="powerLaw">
    <index value="0.961"/>
    <wavenumberReference value="1.000"/>
    <running value="0.000"/>
  </powerSpectrumPrimordial>
  <powerSpectrumPrimordialTransferred value="simple"/>
  <cosmologicalMassVariance value="filteredPower">
    <sigma_8 value="0.807"/>
    <tolerance value="1.0e-3"/>
  </cosmologicalMassVariance>

  <!-- Structure formation options -->
  <linearGrowth value="collisionlessMatter"/>

  <!-- Output options -->
  <outputFileName value="powerSpectrum.hdf5"/>
  <outputTimes value="list">
    <redshifts value="0.0 1.0"/>
  </outputTimes>

</parameters>
```

The first few lines:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!-- Parameters for tutorial on computing the power spectrum - https://github.com/galacticusorg/galacticus/wiki/Tutorial%3A-Power-spectra -->
<parameters>
  <formatVersion>2</formatVersion>
  <version>0.9.4</version>
```
contain some header information. 

The first line just indicates the XML version and encoding (in general, this never needs to be changed). 

The line starting with `<!--` and ending with `-->` is a comment line - you can add comments anywhere in your file to help make it clear what the parameter means, why they were chosen, etc.

This is followed by a line:
```xml
<parameters>
```
which marks the start of the actual parameters. This will be matched by a corresponding
```xml
</parameters>
```
element at the end of the file.

The remaining two lines in this opening section:
```xml
  <formatVersion>2</formatVersion>
  <version>0.9.4</version>
```
give some useful metadata. They are optional but are usually included. The first, `formatVersion`, identifies the version of the parameter file format used - it should currently be set to `2` (an older format, version `1`, is no longer supported). The second, `version`, can be used to indicate the version of Galacticus with which this parameter file is intended to be used.

# Parameters

