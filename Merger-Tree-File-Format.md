Basic File Format
=================

Merger trees are stored in HDF5 files for portability and convenience.
Additionally, the format is intended to be sufficiently flexible to
allow it to desribe merger trees obtained in a wide variety of ways,
including Monte Carlo algorithms (e.g. extended Press-Schechter
algorithms) and from N-body simulations.

Flexibility and Extensibility
-----------------------------

All of the groups/datasets in the file except for the
<span>forestIndex</span> and <span>forestHalos</span> groups are, in
principle, optional. This does not mean that a file created without some
of these optional groups/datasets will be useable by a given code. It is
the responsibility of a given code to check that all data that it
requires is present in the file. You are therefore encouraged to include
as much information as possible when constructing merger tree files.

Additionally, the file format is intended to be extensible. It is
permissible to add additional datasets, for example to describe some
other properties of nodes in each tree. Additional datasets should
follow the structure of currently defined datasets, i.e. they should be
stored as a single dataset combining all trees with nodes listed in the
same order as for other datasets. For additional datasets which might be
of general use you are encouraged to [contact
us](mailto:abenson@carnegiescience.edu) and recommend them for inclusion
in the standard—this allows their name to be standardized.

A Note on Scalar Attributes
---------------------------

Many of the HDF5 attributes discussed in this document are indicated to
be scalar (rank 0) attributes. It is allowable within the standard that
these be pseudo-scalars (rank 1 arrays contaning a single element). This
allows such attributes to be created using the
[h5lt](http://www.hdfgroup.org/HDF5/doc/HL/RM_H5LT.html) API for
example.

Example File Structure
----------------------

An example of the structure of such a file, called
“<span>example.hdf5</span>” is shown below using the format of
<span>h5dump</span>. Each of the groups is described in detail in the
following sections.

    HDF5 "example.hdf5" {
    GROUP "/" {
       ATTRIBUTE "formatVersion"
       GROUP "cosmology" {
       }
       GROUP "groupFinder" {
       }
       GROUP "forestHalos" {
       }
       GROUP "forests" {
       }
       GROUP "particles" {
       }
       GROUP "provenance" {
       }
       GROUP "simulation" {
       }
       GROUP "forestIndex" {
       }
       GROUP "units" {
       }
    }

Format Version Attribute
========================

The <span>formatVersion</span> attribute specifies which version of the
merger tree file format this file follows. The current standard is
version 2.

Cosmology Group
===============

The <span>cosmology</span> group describes the cosmological model within
which the merger trees contained in the file were constructed. An
example of this group, showing standard attributes, is given below.

    GROUP "cosmology" {
       ATTRIBUTE "HubbleParam" {
          DATATYPE  H5T_IEEE_F64LE
          DATASPACE  SCALAR
          DATA {
          (0): 0.73
          }
       }
       ATTRIBUTE "OmegaMatter" {
          DATATYPE  H5T_IEEE_F64LE
          DATASPACE  SCALAR
          DATA {
          (0): 0.25
          }
       }
       ATTRIBUTE "OmegaLambda" {
          DATATYPE  H5T_IEEE_F64LE
          DATASPACE  SCALAR
          DATA {
          (0): 0.75
          }
       }
       ATTRIBUTE "OmegaBaryon" {
          DATATYPE  H5T_IEEE_F64LE
          DATASPACE  SCALAR
          DATA {
          (0): 0.045
          }
       }
       ATTRIBUTE "powerSpectrumIndex" {
          DATATYPE  H5T_IEEE_F64LE
          DATASPACE  SCALAR
          DATA {
          (0): 1
          }
       }
       ATTRIBUTE "sigma_8" {
          DATATYPE  H5T_IEEE_F64LE
          DATASPACE  SCALAR
          DATA {
          (0): 0.9
          }
       }
       ATTRIBUTE "transferFunction" {
          DATATYPE  H5T_STRING {
                STRSIZE 7;
                STRPAD H5T_STR_SPACEPAD;
                CSET H5T_CSET_ASCII;
                CTYPE H5T_C_S1;
             }
          DATASPACE  SCALAR
          DATA {
          (0): "CAMB"
          }
       }
    }

Standard Attributes
-------------------

The following are standard attributes in the <span>cosmology</span>
group (others may be added as desired).

<span>HubbleParam</span>: The Hubble parameter in units of 100 km/s/Mpc at _z_=0, _h_<sub>0</sub>;

<span>OmegaMatter</span>:The density of matter (both dark and baryonic matter) in units of
    the critical density at _z_=0, &Omega;<sub>M</sub>;

<span>OmegaLambda</span>: The density of dark energy in units of the critical density at
    _z_=0, &Omega;<sub>&Lambda;</sub>;

<span>OmegaBaryon</span>: The density of matter (both dark and baryonic matter) in units of
    the critical density at _z_=0, &Omega;<sub>b</sub>;

<span>powerSpectrumIndex</span>: The index of the primordial power spectrum of matter
    fluctuations, i.e. _n_<sub>s</sub> for power spectrum _P_(_k_) &Proportional; _k_<sup>_n_<sub>s</sub></sup>;

<span>sigma_8</span>: The root-variance of mass fluctuations in real space top-hat spheres
    of radius 8 _h_<sup>-1</sup> Mpc computed from the _z_=0 linear theory power spectrum, &sigma;<sub>8</sub>;

<span>transferFunction</span>: A descriptor of the transfer function used to compute the power spectrum.

Group Finder Group
==================

This group, typically relevant only for merger trees derived from N-body
simulations, describes the characteristics of the group finding
algorithm that was used to find halos in the simulation. An example of
this group, showing standard attributes, is given below.

    GROUP "groupFinder" {
       COMMENT "Group finder parameters."
       ATTRIBUTE "code" {
          DATATYPE  H5T_STRING {
                STRSIZE 7;
                STRPAD H5T_STR_SPACEPAD;
                CSET H5T_CSET_ASCII;
                CTYPE H5T_C_S1;
             }
          DATASPACE  SCALAR
          DATA {
          (0): "SUBFIND"
          }
       }
       ATTRIBUTE "linkingLength" {
          DATATYPE  H5T_IEEE_F64LE
          DATASPACE  SCALAR
          DATA {
          (0): 0.2
          }
       }
       ATTRIBUTE "minimumParticleNumber" {
          DATATYPE  H5T_STD_I32LE
          DATASPACE  SCALAR
          DATA {
          (0): 20
          }
       }
    }

Standard Attributes
-------------------

The following are standard attributes in the <span>groupFinder</span>
group (others may be added as desired).

<span>code</span>: The name of the group finding code used in the construction of these
    merger trees;

<span>linkingLength</span>: For friends-of-friends group finding algorithms the
    dimensionless (i.e. in units of the mean interparticle spacing)
    linking length used;

<span>minimumParticleNumber</span>: The minimum number of particles that a group was required to have in
    order to be included in a merger tree.

Simulation Group
================

This group, typically relevant only for merger trees derived from N-body
simulations, describes the characteristics of the simulation from which
the trees were derived. An example of this group, showing standard
attributes, is given below.

     GROUP "simulation" {
       COMMENT "Simulation parameters."
       ATTRIBUTE "ErrTolIntAccuracy" {
          DATATYPE  H5T_IEEE_F64LE
          DATASPACE  SCALAR
          DATA {
          (0): 0.02
          }
       }
       ATTRIBUTE "TypeOfTimestepCriterion" {
          DATATYPE  H5T_STD_I32LE
          DATASPACE  SCALAR
          DATA {
          (0): 0
          }
       }
       ATTRIBUTE "boxSize" {
          DATATYPE  H5T_IEEE_F64LE
          DATASPACE  SCALAR
          DATA {
          (0): 500
          }
       }
       ATTRIBUTE "code" {
          DATATYPE  H5T_STRING {
                STRSIZE 8;
                STRPAD H5T_STR_SPACEPAD;
                CSET H5T_CSET_ASCII;
                CTYPE H5T_C_S1;
             }
          DATASPACE  SCALAR
          DATA {
          (0): "GADGET-2"
          }
       }
       ATTRIBUTE "initialConditions" {
          DATATYPE  H5T_STRING {
                STRSIZE 5;
                STRPAD H5T_STR_SPACEPAD;
                CSET H5T_CSET_ASCII;
                CTYPE H5T_C_S1;
             }
          DATASPACE  SCALAR
          DATA {
          (0): "glass"
          }
       }
       ATTRIBUTE "softeningKernel" {
          DATATYPE  H5T_STRING {
                STRSIZE 6;
                STRPAD H5T_STR_SPACEPAD;
                CSET H5T_CSET_ASCII;
                CTYPE H5T_C_S1;
             }
          DATASPACE  SCALAR
          DATA {
          (0): "spline"
          }
       }
       ATTRIBUTE "softeningPlummerEquivalent" {
          DATATYPE  H5T_IEEE_F64LE
          DATASPACE  SCALAR
          DATA {
          (0): 0.005
          }
       }
       ATTRIBUTE "startRedshift" {
          DATATYPE  H5T_IEEE_F64LE
          DATASPACE  SCALAR
          DATA {
          (0): 127
          }
       }
    }

Standard Attributes
-------------------

The following are standard attributes in the <span>simulation</span>
group (others may be added as desired).

<span>boxSize</span>: Relevant for cubic volumes typical of cosmological simulations, this
    attributes gives the length of the box in whatever unit system the
    file used (see [Units Group](https://github.com/galacticusorg/galacticus/wiki/Merger-Tree-File-Format#units-group));

<span>code</span>: The name of the code used to run the simulation;

<span>initialConditions</span>: A description of the initial conditions;

<span>softeningKernel</span>: A description of the softening kernel used;

<span>softeningPlummerEquivalent</span>: The equivalent Plummer softening length;

<span>startRedshift</span>: The redshift at which the simulation was begun.

### <span><span style="font-variant:small-caps;">Gadget</span></span>-specific Standard Attributes

The following are standard attributes in the <span>simulation</span>
group specifically relevant to simulations run with the [<span><span
style="font-variant:small-caps;">Gadget</span></span>](http://www.mpa-garching.mpg.de/gadget/)
code. They typically reflect the values of parameters used by that code.

<span>ErrTolIntAccuracy</span>: The integration accuracy used by <span><span
    style="font-variant:small-caps;">Gadget</span></span>;

<span>TypeOfTimestepCriterion</span>: The type of timestepping criterion used by <span><span
    style="font-variant:small-caps;">Gadget</span></span>;

<span>SofteningGas</span>: Specifies the (comoving) softening of the first particle group in
    <span><span style="font-variant:small-caps;">Gadget</span></span>;

<span>SofteningHalo</span>: Specifies the (comoving) softening of the second particle group in
    <span><span style="font-variant:small-caps;">Gadget</span></span>;

<span>SofteningDisk</span>: Specifies the (comoving) softening of the third particle group in
    <span><span style="font-variant:small-caps;">Gadget</span></span>;

<span>SofteningBulge</span>: Specifies the (comoving) softening of the fourth particle group in
    <span><span style="font-variant:small-caps;">Gadget</span></span>;

<span>SofteningStars</span>: Specifies the (comoving) softening of the fifth particle group in
    <span><span style="font-variant:small-caps;">Gadget</span></span>;

<span>SofteningBndry</span>: Specifies the (comoving) softening of the sixth particle group in
    <span><span style="font-variant:small-caps;">Gadget</span></span>;

<span>SofteningGasMaxPhys</span>: Specifies the maximum physical softening of the first particle group
    in <span><span
    style="font-variant:small-caps;">Gadget</span></span>;

<span>SofteningHaloMaxPhys</span>: Specifies the maximum physical softening of the second particle
    group in <span><span
    style="font-variant:small-caps;">Gadget</span></span>;

<span>SofteningDiskMaxPhys</span>: Specifies the maximum physical softening of the third particle group
    in <span><span
    style="font-variant:small-caps;">Gadget</span></span>;

<span>SofteningBulgeMaxPhys</span>: Specifies the maximum physical softening of the fourth particle
    group in <span><span
    style="font-variant:small-caps;">Gadget</span></span>;

<span>SofteningStarsMaxPhys</span>: Specifies the maximum physical softening of the fifth particle group
    in <span><span
    style="font-variant:small-caps;">Gadget</span></span>;

<span>SofteningBndryMaxPhys</span>: Specifies the maximum physical softening of the sixth particle group
    in <span><span
    style="font-variant:small-caps;">Gadget</span></span>.

Units Group
===========

This group describes the unit system used throughout the file.
Attributes should be included for length, mass and velocity units. In
each case, three attributes are required to describe the units used (in
the following <span>quantity</span> refers to <span>length</span>,
<span>mass</span>, <span>time</span> or <span>velocity</span>):

<span>quantityUnitsInSI</span>: The units of this quantity expressed in the SI system;

<span>quantityHubbleExponent</span>: The exponent of the reduced Hubble constant, _h_, appearing in the
    units for this quantity;

<span>quantityScaleFactorExponent</span>: The exponent, _n_, of the expansion factor, _a_, required to convert
    this quantity into physical units. That is, multiplying this quantity by _a_<sup>_n_</sup> will give the quantity in physical units.

For example, if lengths in the file are expressed in units of comoving
_h_<sup>-1</sup> Mpc, then we would have
```
     lengthUnitsInSI           =  3.08568e+22
     lengthHubbleExponent      = -1
     lengthScaleFactorExponent =  1
```
This allows a code reading the data from a merger tree file to
automatically convert it into whatever unit/coordinate system it
chooses.

An example of this group, showing standard attributes, is given below.

       ATTRIBUTE "lengthHubbleExponent" {
          DATATYPE  H5T_STD_I32LE
          DATASPACE  SCALAR
          DATA {
          (0): -1
          }
       }
       ATTRIBUTE "lengthScaleFactorExponent" {
          DATATYPE  H5T_STD_I32LE
          DATASPACE  SCALAR
          DATA {
          (0): 1
          }
       }
       ATTRIBUTE "lengthUnitsInSI" {
          DATATYPE  H5T_IEEE_F64LE
          DATASPACE  SCALAR
          DATA {
          (0): 3.08568e+22
          }
       }
       ATTRIBUTE "massHubbleExponent" {
          DATATYPE  H5T_STD_I32LE
          DATASPACE  SCALAR
          DATA {
          (0): -1
          }
       }
       ATTRIBUTE "massScaleFactorExponent" {
          DATATYPE  H5T_STD_I32LE
          DATASPACE  SCALAR
          DATA {
          (0): 0
          }
       }
       ATTRIBUTE "massUnitsInSI" {
          DATATYPE  H5T_IEEE_F64LE
          DATASPACE  SCALAR
          DATA {
          (0): 1.98892e+40
          }
       }
       ATTRIBUTE "timeHubbleExponent" {
          DATATYPE  H5T_STD_I32LE
          DATASPACE  SCALAR
          DATA {
          (0): 0
          }
       }
       ATTRIBUTE "timeScaleFactorExponent" {
          DATATYPE  H5T_STD_I32LE
          DATASPACE  SCALAR
          DATA {
          (0): 0
          }
       }
       ATTRIBUTE "timeUnitsInSI" {
          DATATYPE  H5T_IEEE_F64LE
          DATASPACE  SCALAR
          DATA {
          (0): 3.1556926e+16
          }
       }
    }   ATTRIBUTE "velocityHubbleExponent" {
          DATATYPE  H5T_STD_I32LE
          DATASPACE  SCALAR
          DATA {
          (0): 0
          }
       }
       ATTRIBUTE "velocityScaleFactorExponent" {
          DATATYPE  H5T_STD_I32LE
          DATASPACE  SCALAR
          DATA {
          (0): 0
          }
       }
       ATTRIBUTE "velocityUnitsInSI" {
          DATATYPE  H5T_IEEE_F64LE
          DATASPACE  SCALAR
          DATA {
          (0): 1000
          }
       }
    }

Forest Halos Group
==================

The <span>forestHalos</span> group contains the data describing the
actual merger tree forests. Nodes from each forest must be stored
contiguously. An example of this group is given below. In this example,
<span>&lt;nodeCount&gt;</span> is the total number of nodes in all merger
tree forests.

    GROUP "forestHalos" {
       ATTRIBUTE "haloMassesIncludeSubhalos" {
          DATATYPE  H5T_STD_I32LE
          DATASPACE  SCALAR
          DATA {
          (0): 0
          }
       }
       ATTRIBUTE "haloAngularMomentaIncludeSubhalos" {
          DATATYPE  H5T_STD_I32LE
          DATASPACE  SCALAR
          DATA {
          (0): 0
          }
       }
       ATTRIBUTE "forestsAreSelfContained" {
          DATATYPE  H5T_STD_I32LE
          DATASPACE  SCALAR
          DATA {
          (0): 1
          }
       }
       ATTRIBUTE "treesHaveSubhalos" {
          DATATYPE  H5T_STD_I32LE
          DATASPACE  SCALAR
          DATA {
          (0): 1
          }
       }
       ATTRIBUTE "velocitiesIncludeHubbleFlow" {
          DATATYPE  H5T_STD_I32LE
          DATASPACE  SCALAR
          DATA {
          (0): 0
          }
       }
       ATTRIBUTE "positionsArePeriodic" {
          DATATYPE  H5T_STD_I32LE
          DATASPACE  SCALAR
          DATA {
          (0): 0
          }
       }
       DATASET "descendentIndex" {
       COMMENT "The index of each descendent node."
          DATATYPE  H5T_STD_I64LE
          DATASPACE  SIMPLE { ( <nodeCount> ) / ( <nodeCount> ) }
       }
       DATASET "expansionFactor" {
       COMMENT "The expansion factor of each node."
          DATATYPE  H5T_IEEE_F64LE
          DATASPACE  SIMPLE { ( <nodeCount> ) / ( <nodeCount> ) }
       }
       DATASET "halfMassRadius" {
       COMMENT "The half mass radius of each node."
          DATATYPE  H5T_IEEE_F64LE
          DATASPACE  SIMPLE { ( <nodeCount> ) / ( <nodeCount> ) }
       }
       DATASET "hostIndex" {
       COMMENT "The index of each host node."
          DATATYPE  H5T_STD_I64LE
          DATASPACE  SIMPLE { ( <nodeCount> ) / ( <nodeCount> ) }
       }
       DATASET "nodeIndex" {
       COMMENT "The index of each node."
          DATATYPE  H5T_STD_I64LE
          DATASPACE  SIMPLE { ( <nodeCount> ) / ( <nodeCount> ) }
       }
       DATASET "nodeMass" {
       COMMENT "The mass of each node."
          DATATYPE  H5T_IEEE_F64LE
          DATASPACE  SIMPLE { ( <nodeCount> ) / ( <nodeCount> ) }
       }
       DATASET "particleCount" {
       COMMENT "The number of entries within the particles group for this node."
          DATATYPE  H5T_STD_I64LE
          DATASPACE  SIMPLE { ( <nodeCount> ) / ( <nodeCount> ) }
       }
       DATASET "particleStart" {
       COMMENT "The index within the particles group at which the particle data for this node is stored."
          DATATYPE  H5T_STD_I64LE
          DATASPACE  SIMPLE { ( <nodeCount> ) / ( <nodeCount> ) }
       }
       DATASET "position" {
       COMMENT "The position of each node."
          DATATYPE  H5T_IEEE_F64LE
          DATASPACE  SIMPLE { ( <nodeCount>, 3 ) / ( <nodeCount>, 3 ) }
       }
       DATASET "scaleRadius" {
       COMMENT "The scale radius of each node."
          DATATYPE  H5T_IEEE_F64LE
          DATASPACE  SIMPLE { ( <nodeCount> ) / ( <nodeCount> ) }
       }
       DATASET "redshift" {
       COMMENT "The redshift of each node."
          DATATYPE  H5T_IEEE_F64LE
          DATASPACE  SIMPLE { ( <nodeCount> ) / ( <nodeCount> ) }
       }
       DATASET "spin" {
       COMMENT "The spin of each node."
          DATATYPE  H5T_IEEE_F64LE
          DATASPACE  SIMPLE { ( <nodeCount>, 3 ) / ( <nodeCount>, 3 ) }
       }
       DATASET "time" {
       COMMENT "The time of each node."
          DATATYPE  H5T_IEEE_F64LE
          DATASPACE  SIMPLE { ( <nodeCount> ) / ( <nodeCount> ) }
       }
       DATASET "velocity" {
       COMMENT "The velocity of each node."
          DATATYPE  H5T_IEEE_F64LE
          DATASPACE  SIMPLE { ( <nodeCount>, 3 ) / ( <nodeCount>, 3 ) }
       }
    }

Standard Attributes
-------------------

The following are standard attributes in the <span>forestHalos</span>
group (others may be added as desired).

<span>haloMassesIncludeSubhalos</span>: Indicates whether or not the masses of halos include the masses of
    any subhalos that they may contain. A value of 0 implies that halo
    masses do not include masses of subhalos, while a value of 1
    indicates that they do;

<span>haloAngularMomentaIncludeSubhalos</span>: Indicates whether or not the angular momenta of halos include the
    angular momenta contributed by any subhalos that they may contain. A
    value of 0 implies that halo masses do not include the contribution
    of subhalos, while a value of 1 indicates that they do. If this
    attribute is not present it is assumed to be equal to the
    <span>haloMassesIncludeSubhalos</span> attribute;

<span>forestsAreSelfContained</span>: Indicates whether or not forests are self-contained, in the sense
    that nodes never transfer from one forest to another. A value of 0
    implies that nodes *can* move from one tree to another, while a
    value of 1 implies that they can not;

<span>treesHaveSubhalos</span>: Indicates whether or not trees contain information on subhalos. A
    value of 0 implies that they do not, while a value of 1 implies that
    they do. This attribute is a convenience, as subhalo presence can be
    determined from the node data directly;

<span>velocitiesIncludeHubbleFlow</span>: Indicates whether or not velocities include the Hubble flow. A value
    of 0 indicates that they do not, while a value of 1 indicates that
    they do. See §\[sec:GalacticusVelocityDefinitions\] for important
    notes on velocity definitions in .

<span>positionsArePeriodic</span>: Indicates whether or not positions are periodic (as in a
    cosmological cube simulation). A value of 0 indicates that they are
    not, while a value of 1 indicates that they are periodic, with a
    period of <span>boxSize</span>.

Standard Datasets
-----------------

The following are standard datasets in the <span>forestHalos</span>
group.

<span>angularMomentum</span>: The angular momentum of the halo. This can be either the magnitude
    of the angular momentum or a 3-D vector;

<span>expansionFactor</span>: The expansion factor (normalized to unity at the present day) at
    which this node is identified (note that only one of the
    <span>expansionFactor</span>, <span>redshift</span> and
    <span>time</span> datasets is required, since they are simply
    related, but multiple *can* be present);

<span>descendentIndex</span>: The <span>nodeIndex</span> of the descendent of this node in the
    merger tree, or -1 if there is no descendent;

<span>halfMassRadius</span>: The radius containing half the mass of the node;

<span>hostIndex</span>: The <span>nodeIndex</span> of the node which hosts this node. For
    nodes that are self-hosting (i.e. that are not subhalos inside
    another halo), the value of <span>hostIndex</span> should be set
    equal to the node’s own <span>nodeIndex</span>;

<span>nodeIndex</span>: An ID number for the node, unique at least within each tree. If
    nodes are able to move from one tree to another, the ID must be
    unique within all trees. No other constraints are placed on
    <span>nodeIndex</span> (e.g. it *does not* have to be monotonically
    increasing within the file for example);

<span>nodeMass</span>: The mass of the node;

<span>position</span>: The three dimensional position of this node;

<span>redshift</span>: The redshift at which this node is identified (note that only one of
    the <span>expansionFactor</span>, <span>redshift</span> and
    <span>time</span> datasets is required, since they are simply
    related, but multiple *can* be present);

<span>scaleRadius</span>: The characteristic scale radius in the node (typically, but not
    necessarily, the NFW scale radius);

<span>spin</span>: The spin parameter, &lambda;, of the halo. This can be either the
    spin magnitude or a 3-D vector;

<span>time</span>: The time at which this node is identified (note that only one of the
    <span>expansionFactor</span>, <span>redshift</span> and
    <span>time</span> datasets is required, since they are simply
    related, but multiple *can* be present);

<span>velocity</span>: The three dimensional velocity of the node. See
    §\[sec:GalacticusVelocityDefinitions\] for important notes on
    velocity definitions in ;

<span>particleIndexStart</span>: If the <span>particles</span> group is included, this dataset should
    give the index of the first entry in the particle datasets that
    corresponds to the particle associated with this node;

<span>particleIndexCount</span>: If the <span>particles</span> group is included, this dataset should
    give the number of entries in particle datasets that correspond to
    the particle associated with this node;

Note that, internally,  uses a different naming convention for the links
between nodes. Specifically, an isolated node’s descendent is known as
its parent, while a satellite node’s host is also referred to as the
parent. By default,  will output a <span>parentIndex</span> dataset,
which therefore specifies either the descendent or host, depending on
whether the node in question is isolated or not. To additionally output
information which matches the use of “descendent” and “host” in these
merger tree files, set both of the input parameters and to
<span>true</span>. This will result in the output of two additional
datasets, <span>descendentIndex</span> and <span>hostIndex</span> which
correspond to the definitions used in the merger tree file.

Forest Index Group
==================

The <span>forestIndex</span> group contains indexing information which
describes which sections of the datasets in the <span>forestHalos</span>
group belong to each forest. An example of this group is given below.

    GROUP "forestIndex" {
       DATASET "firstNode" {
       COMMENT "Position of the first node in each forest in the forestHalos datasets."
          DATATYPE  H5T_STD_I32LE
          DATASPACE  SIMPLE { ( <forestCount> ) / ( <forestCount> ) }
       }
       DATASET "numberOfNodes" {
       COMMENT "Number of nodes in each forst."
          DATATYPE  H5T_STD_I32LE
          DATASPACE  SIMPLE { ( <forestCount> ) / ( <forestCount> ) }
       }
       DATASET "forestIndex" {
       COMMENT "Unique index of forst."
          DATATYPE  H5T_STD_I64LE
          DATASPACE  SIMPLE { ( <forestCount> ) / ( <forestCount> ) }
       }
       DATASET "forestWeight" {
       COMMENT "The number of such forests required per unit volume to create a representative sample."
          DATATYPE  H5T_STD_F64LE
          DATASPACE  SIMPLE { ( <forestCount> ) / ( <forestCount> ) }
       }
    }

Standard Datasets
-----------------

<span>firstNode</span>: For each forest, gives the position[<sup>1</sup>](#footnote1) in the
    <span>forestHalos</span> datasets of the first node in the forest
    (note that dataset indexing begins at 0). This *does not*
    necessarily have to be a root node of the forest—nodes in a single
    forest can be stored in any order in the <span>forestHalos</span>
    datasets, providing that they are contiguous;

<span>numberOfNodes</span>: For each forest, gives the number of nodes in the forest;

<span>forestIndex</span>: A unique ID number for each forest;

<span>forestWeight</span>: A weight factor specifying the number density of each forest
    required to construct a representative sample. If not present, it is
    acceptable to assume that the weight is 1/<span>boxSize</span><sup>3</sup>
    if that attribute is present in the <span>simulation</span> group.

Forests Group
=============

The <span>forests</span> group is optional and provides a convenience
method for accessing the properties of individual forests. If present,
it contains one group for each tree in the file, named
<span>forest&lt;forestID&gt;</span> where <span>&lt;forestID&gt;</span> is
the ID of the forest. Each of these groups should contain a set of
scalar references to the sections of the datasets in the
<span>forestHalos</span> group to which this forest corresponds. For
example, the <span>descendentIndex</span> reference for the forest with
ID number 89 would be as follows:

    GROUP "forests/forest89" {
       DATASET "descendentIndex" {
          DATATYPE  H5T_REFERENCE
          DATASPACE  SCALAR
          DATA {
             DATASET /forestHalos/descendentIndex {(<indexBegin>)-(<indexEnd>)}
          }
       }
    }

Particles Group {#sec:MergerTreeFormatDescription:Particles}
===============

The <span>particles</span> group is optional and contains information on
particle trajectories. It is intended for use with merger trees derived
from N-body simulations for which it is often useful to track the
location of, for example, the most bound particle associated with a
subhalo even after that subhalo can no longer be tracked in the
simulation. An example of this group is given below. In this example,
<span>&lt;particleCount&gt;</span> is the total number of particles included
in the group.

    GROUP "particles" {
       DATASET "particleID" {
       COMMENT "The ID of each particle."
          DATATYPE  H5T_STD_I64LE
          DATASPACE  SIMPLE { ( <particleCount> ) / ( <particleCount> ) }
       }
       DATASET "redshift" {
       COMMENT "The redshift of each particle."
          DATATYPE  H5T_IEEE_F64LE
          DATASPACE  SIMPLE { ( <particleCount> ) / ( <particleCount> ) }
       }
       DATASET "time" {
       COMMENT "The time of each particle."
          DATATYPE  H5T_IEEE_F64LE
          DATASPACE  SIMPLE { ( <particleCount> ) / ( <particleCount> ) }
       }
       DATASET "expansionFactor" {
       COMMENT "The expansion factor of each particle."
          DATATYPE  H5T_IEEE_F64LE
          DATASPACE  SIMPLE { ( <particleCount> ) / ( <particleCount> ) }
       }
       DATASET "position" {
       COMMENT "The position of each node."
          DATATYPE  H5T_IEEE_F64LE
          DATASPACE  SIMPLE { ( <particleCount>, 3 ) / ( <particleCount>, 3 ) }
       }
       DATASET "velocity" {
       COMMENT "The velocity of each node."
          DATATYPE  H5T_IEEE_F64LE
          DATASPACE  SIMPLE { ( <particleCount>, 3 ) / ( <particleCount>, 3 ) }
       }
    }

Each particle should be stored contiguously (i.e. entries with the same
<span>particleID</span> should be consecutive) and it is frequently
convenient (although not required) that entries for each particle be
arranged in order of increasing cosmic time.

Standard Datasets
-----------------

<span>particleID</span>: An ID, unique within the entire simulation, for each particle;

<span>redshift</span>: The redshift at which the particle is recorded (a single particle
    can appear in these datasets at multiple times);

<span>time</span>: The time at which the particle is recorded (a single particle can
    appear in these datasets multiple times at different redshifts);

<span>expansionFactor</span>: The expansion factor at which the particle is recorded (a single
    particle can appear in these datasets multiple times at different
    expansion factors);

<span>position</span>: The spatial position of the particle;

<span>velocity</span>: The velocity of the particle. See
    §\[sec:GalacticusVelocityDefinitions\] for important notes on
    velocity definitions in .

Note that only one of the <span>expansionFactor</span>,
<span>time</span> and <span>redshift</span> datasets is required, as
they are simply related, but multiple of them *can* be present.

<a name="footnote1">[1]</a>: That is, it gives the array index of the first node of the forest
    in the <span>forestHalos/nodeIndex</span> dataset for example. It
    does *not* give the <span>nodeIndex</span> of the first node in the
    forest.
