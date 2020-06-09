Choosing `stellarPopulationPropertiesMethod=instantaneous` will cause Galacticus to use the
instantaneous recycling approximation for all calculations of stellar
populations. The recyling rate and yield to use are set by the and
parameters respectively, where `NAME` is the name of the
appropriate .

Setting `stellarPopulationPropertiesMethod=noninstantaneous` causes Galacticus to use a fully
non-instantaneous, metal-depdendent calculation of recycling, metal
production and rates. However, it is possible to force this method to
operate in the instantaneous recycling approximation limit (which can be
useful for testing and comparison) by setting:
```
      <!-- Force the calculation of recycling, yields etc. to   -->
      <!-- be done assuming instantaneous recycling             -->
      <starFormationImfInstantaneousApproximation value="true"/>
      <!-- Set the mass of stars which should be used as the    -->
      <!-- dividing line between long-lived and instantaneously -->
      <!-- evolving in this approximation.                      -->
      <starFormationImfInstantaneousApproximationMassLongLived value="1.0"/>
      <!-- Set the effective age of populations to use in this -->
      <!-- approximation when computing SNe numbers.           -->
      <starFormationImfInstantaneousApproximationEffectiveAge value="13.8"/>
```