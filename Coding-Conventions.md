The following are coding conventions employed in Galacticus' source code.

# Variable names

* Variable names use `camelCase` form;
* Variable names should be descriptive, `massStellarDisk` is preferred over `m`, or `mass` for example;

## Matching parameter names

* For variables which are set via a parameter, the internal variable name should match the parameter name. (This allows automatic handling of the creation of descriptor functions). In some cases this is not possible if the parameter name matches the name of a method of the class. For example, the `stellarFeedbackOutflowsPowerLaw` class has a method `velocityCharacteristic`, and also reads a parameter of this name. In such cases the internal variable name should match the parameter name with a `_` suffix. This convention allows such variables to be correctly included in the creation of descriptor functions.

# Function classes

`functionClass` objects are the primary object class used within Galacticus to represent physical processes and other actors.

# Formatting

## Variable declarations

* Only two variables per line, use continuation lines for more than two variables, i.e. instead of:
```
    logical                   , intent(  out)                            :: diskRequired, spheroidRequired, radiusVirialRequired, radiusScaleRequired
```
write
```
    logical                   , intent(  out)                            :: diskRequired        , spheroidRequired   , &
         &                                                                  radiusVirialRequired, radiusScaleRequired
```