If you receive an error message of:
```
only "disk" components are supported by the "simpleCylindrical" ramPressureStripping class
```
or
```
only "spheroid" components are supported by the "simpleSpherical" ramPressureStripping class
```
you are most likely attempting to use a ram pressure stripping model with a symmetry mismatched to the component to which it is being applied. For example, galactic disks have cylindrical symmetry - if you try to apply a ram pressure stripping model which assumes spherical symmetry to a disk component, you'll get an error like the above.

The recommended approach is to include the relevant `ramPressureStripping` parameter inside the corresponding `nodeOperator`. For example:
```
<nodeOperator value="ramPressureMassLossSpheroids">
  <ramPressureStripping value="simpleSpherical">
    <rateFractionalMaximum value="10.0"/>
    <beta value="1"/>
  </ramPressureStripping>
</nodeOperator>
<nodeOperator value="ramPressureMassLossDisks">
  <ramPressureStripping value="simpleCylindrical"> 
    <rateFractionalMaximum value="10.0"/>
    <beta value="1"/>
  </ramPressureStripping> 
</nodeOperator>
```
This ensures that the ram pressure stripping model of the correct symmetry is found and utilized by the correct `nodeOperator`.