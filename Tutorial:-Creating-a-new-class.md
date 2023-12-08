# Overview of Classes

Galacticus uses an [object-oriented programming](https://en.wikipedia.org/wiki/Object-oriented_programming) model. This means that most of the functionality in Galacticus is provided by "[_classes_](https://en.wikipedia.org/wiki/Class-based_programming)".

The easiest way to think about these as used by Galacticus is that each of these represents a "class" of calculation or physical process (e.g. a class might represent the rate of star formation in a galaxy).

The class itself defines _only_ the interfaces of the functions (also known as "_methods_") needed for that calculation - the arguments to those functions, and the types of result they return. For example, in the case of a star formation rate class, it might define a method "`rate`" which takes as an argument a `component` object (representing, for example, the disk or spheroid of a galaxy) and returns a single number, the star formation rate in that component.

Importantly, the class itself _does not_ actually do the calculation - all it does is define the interface to the method that _will_ do the calculation. This allows us to separate interface and implementation - any other part of the Galacticus code can now make use of the star formation rate class without having to know anything about how the star formation rate is computed - it just passes the appropriate `component` to the star formation rate class and gets back an answer.

The actual calculation (of star formation rate in this case) is carried out by an "_implementation_" of the class - an object that provides the actual functions implementing the methods that the class defined. There can be many different implementations of each class, which can be selected between via Galacticus' parameter files. This is where the flexibility and modularity of Galacticus arises - you can switch between different implementations of any calculation simply by changing the parameter file.

# Creating a new class

As you might expect, creating a new class involves first creating the class itself, and then creating an implementation (a class without an implementation is not very useful). These go in two separate files, which we'll see examples of below. For the purposes of this tutorial, we're going to use as an example the star formation timescale class. 

We'll begin by looking at the file that defines the class itself.

## The class file

Below is the content of the file [`source/star_formation.timescale.F90`](https://github.com/galacticusorg/galacticus/blob/master/source/star_formation.timescales.F90). Source files always go in the `source/` folder, and are given a name in which concepts (here "star formation" and "timescale" are the two concepts relevant to this class) are separated by `.` and words within concepts are separated by `_`.

```
!!{
Contains a module which provides a class that implements timescales for star formation.
!!}

module Star_Formation_Timescales
  !!{
  Provides a class that implements calculations of timescales for star formation.
  !!}
  use :: Galacticus_Nodes, only : nodeComponent
  private

  !![
  <functionClass>
   <name>starFormationTimescale</name>
   <descriptiveName>Timescales for star formation</descriptiveName>
   <description>
    Class providing models of timescales for star formation.
   </description>
   <default>dynamicalTime</default>
   <method name="timescale" >
    <description>Returns the timescale (in Gyr) for star formation in the provided {\normalfont \ttfamily component}.</description>
    <type>double precision</type>
    <pass>yes</pass>
    <argument>class(nodeComponent), intent(inout) :: component</argument>
   </method>
  </functionClass>
  !!]

end module Star_Formation_Timescales
```

We will now go through each component of this file one at a time.

### Opening comment

This section:
```
!!{
Provides a class that implements timescales for star formation.
!!}
```
is just a comment that tells someone reading this file what to expect to find in this file. Content inside `!!{` `!!}` blocks in Galacticus should be in LaTeX format - it will be included into our PDF documentation.

### Module opener

Every class is placed inside its own [`module`](https://fortran-lang.org/learn/best_practices/modules_programs/) - this allows it to be imported into other parts of Galacticus wherever it's needed. The module is begun by this line:
```
module Star_Formation_Timescales
```
We give the module a descriptive name - usually this is similar to the name of the file, but with words capitalized, separated by `_`, and pluralized. So, `source/star_formation.timescale.F90` becomes `Star_Formation_Timescales`

The module is closed at the end of the file by the line:
```
end module Star_Formation_Timescales
```

### Module comment

Next, we have:
```
  !!{
  Provides a class that implements calculations of timescales for star formation.
  !!}
```
This is another comment, this time associated with the `module` instead of the entire file. Once again, it just provides a brief description of what this module does.

### Imports

If the class is going to make use of any other objects or classes, we need to import them here. In our example case we want to be able to pass a `nodeComponent` object as an argument to one of the class methods. So, we import that with a [`use`](https://fortran-lang.org/learn/best_practices/modules_programs/) statement. 
```
  use :: Galacticus_Nodes, only : nodeComponent
```
Note that we import `only` the object we want. The `Galacticus_Nodes` module contains _many_ objects and variables. It's good practice to only import the one we want to avoid any possible conflicts with objects/variables that we may import from other modules.

### Exports

The next line:
```
  private
```
declares that all content of this module is private by default - it can be exported to other parts of the code. Setting this default is also good practice - it prevents the rest of the code from accessing module content that it shouldn't. Of course, our module needs to export _something_ in order to be useful! Galacticus knows that it needs to exploit that class that we are about to create in this module, and will do so automatically.

### The class!

Finally we get to define our class. This is enclosed inside a `!![` `!!]` section. Code inside such sections is interpreted as [XML](https://en.wikipedia.org/wiki/XML), and is used when Galacticus is built to automatically generate lots of extra code.

This section begins with:
```
  <functionClass>
```
which simply tells Galacticus that we want to create a new class (referred to as a `functionClass` internally).

Next, we give a name for our class:
```
   <name>starFormationTimescale</name>
   <descriptiveName>Timescales for star formation</descriptiveName>
```
The `name` element here should be a simple, descriptive name. It should contain the same "concepts" used in naming the file and module, but uses `camelCaseConvention` where the first word is lower case, and the rest have their first letter uppercased - there are no separators between words. The `descriptiveName` element gives a descriptive name for this class - this will appear in the documentation so should be something that a reader will readily understand.

Next we provide a description for the class - this will be incorporated into the PDF documentation.
```
   <description>
    Class providing models of timescales for star formation.
   </description>
```

Every class has a default implementation. If a class is needed by Galacticus, but the parameter file does not specify which implementation to use, the default implementation is chosen. In this case, we make the `dynamicalTime` implementation the default option.
```
   <default>dynamicalTime</default>
```

We now get to define any methods that we want our class to have. Our example class has just one, but we can include as many as we want (just add additional `method` sections below the first). Our `method` section looks like this:
```
   <method name="timescale" >
    <description>Returns the timescale (in Gyr) for star formation in the provided {\normalfont \ttfamily component}.</description>
    <type>double precision</type>
    <pass>yes</pass>
    <argument>class(nodeComponent), intent(inout) :: component</argument>
   </method>
```
In the first line, we give a `name` for our method - in this case that name is `timescale`. This name is how other parts of the code will call this method. So, it should be descriptive of what the method computes. In this case, our method computes the timescale for star formation - so `timescale` is an appropriate name.

Next we include a `description` - this should be in LaTeX format and will be incorporated into the PDF documentation - it should explain clearly what the method does (and it's good to include details of what units are expected for arguments and the return value).

The `type` element specifies the type of quantity that the method should return. In our example case, we want to return a timescale, so a single `double precision` value. So, we just set the `type` to `double precision`. Any valid Fortran type can be included here. For methods that don't return any value, set this to `void` - these will be implemented as `subroutines` in the generated code.

Next, the `pass` arguments specifies whether the object of this class (i.e. the specific object created from whichever implementation of the class was chosen at run time) should be passed as the first argument to the method. Almost always this should be `yes`.

Finally, we need to specify what arguments our method expects. Arguments are given by `argument` elements - you can include multiple of these if needed. In our case we have:
```
    <argument>class(nodeComponent), intent(inout) :: component</argument>
```
This specifies that we want an argument of the `nodeComponent` `class` (which is used to represent components of galaxies in Galacticus). The `intent(inout)` specifies that the argument must have a defined value when passed to the method, and may be modified (and returned) by the method. Last, we give the name of the argument, `component` in this case. Any valid Fortran argument definition is allowed here.

Last, we close the `functionClass` element.
```
  </functionClass>
```

That's all we need to define our class. When you compile Galacticus, the `functionClass` definition is used to generate the class itself in Fortran code. Additionally, a lot of useful infrastructure associated with your class is automatically built - including functions that allow duplication of class objects across parallel threads, serialization/deserialization of the class to/from files, descriptor strings used to ensure tabulated results are unique, and functionality to allow the class to be built from the contents of the parameter file provided at run time. You should never need to think about this infrastructure - it's created automatically and should "just work".

Next, we'll look at creating an implementation of this class.

## The implementation file

Below is the content of the file [`source/star_formation.timescale.dynamical_time.F90`](https://github.com/galacticusorg/galacticus/blob/master/source/star_formation.timescales.dynamical_time.F90). The name for this file should follow the name for the corresponding class file, but with a suffix that specifies the concepts for this implementation - `.dynamical_time` in this example.
```fortran
  !!{
  Implementation of a timescale for star formation which scales with the component dynamical time.
  !!}

  !![
  <starFormationTimescale name="starFormationTimescaleDynamicalTime">
   <description>
    A star formation timescale class in which the star formation timescale scales with the component dynamical
    time. Specifically:
    \begin{equation}
     \tau_\star = \epsilon_\star^{-1} \tau_\mathrm{dynamical} \left( {V \over 200\hbox{km/s}} \right)^{\alpha_\star},
    \end{equation}
    where $\epsilon_\star=${\normalfont \ttfamily [efficiency]} and $\alpha_\star=${\normalfont \ttfamily [exponentVelocity]}
    are input parameters, $\tau_\mathrm{dynamical}\equiv r/V$ is the dynamical timescale of the \gls{component} and $r$ and $V$
    are the characteristic radius and velocity respectively of the component. The timescale is not allowed to fall below a
    minimum value specified by {\normalfont \ttfamily [timescaleMinimum]} (in Gyr).
   </description>
  </starFormationTimescale>
  !!]
  type, extends(starFormationTimescaleClass) :: starFormationTimescaleDynamicalTime
     !!{
     Implementation of a timescale for star formation which scales with the dynamical time.
     !!}
     private
     double precision :: efficiency      , exponentVelocity , &
          &              timescaleMinimum
     logical          :: diskSupported   , spheroidSupported
   contains
     procedure :: timescale => dynamicalTimeTimescale
  end type starFormationTimescaleDynamicalTime

  interface starFormationTimescaleDynamicalTime
     !!{
     Constructors for the {\normalfont \ttfamily dynamicalTime} timescale for star formation class.
     !!}
     module procedure dynamicalTimeConstructorParameters
     module procedure dynamicalTimeConstructorInternal
  end interface starFormationTimescaleDynamicalTime

contains

  function dynamicalTimeConstructorParameters(parameters) result(self)
    !!{
    Constructor for the {\normalfont \ttfamily dynamicalTime} timescale for star formation class which takes a parameter set as
    input.
    !!}
    use :: Input_Parameters, only : inputParameter, inputParameters
    implicit none
    type            (starFormationTimescaleDynamicalTime)                :: self
    type            (inputParameters                    ), intent(inout) :: parameters
    double precision                                                     :: efficiency      , exponentVelocity, &
         &                                                                  timescaleMinimum

    !![
    <inputParameter>
      <name>efficiency</name>
      <defaultValue>0.01d0</defaultValue>
      <description>The efficiency of star formation for the dynamical time method.</description>
      <source>parameters</source>
    </inputParameter>
    <inputParameter>
      <name>exponentVelocity</name>
      <defaultValue>-1.50d0</defaultValue>
      <description>The velocity exponent for star formation for the dynamical time method.</description>
      <source>parameters</source>
    </inputParameter>
    <inputParameter>
      <name>timescaleMinimum</name>
      <defaultValue>1.0d-3</defaultValue>
      <description>The minimum timescale for star formation.</description>
      <source>parameters</source>
    </inputParameter>
    !!]
    self=starFormationTimescaleDynamicalTime(efficiency,exponentVelocity,timescaleMinimum)
    !![
    <inputParametersValidate source="parameters"/>
    !!]
    return
  end function dynamicalTimeConstructorParameters

  function dynamicalTimeConstructorInternal(efficiency,exponentVelocity,timescaleMinimum) result(self)
    !!{
    Internal constructor for the {\normalfont \ttfamily dynamicalTime} timescale for star formation class.
    !!}
    use :: Galacticus_Nodes, only : defaultDiskComponent, defaultSpheroidComponent
    implicit none
    type            (starFormationTimescaleDynamicalTime)                :: self
    double precision                                     , intent(in   ) :: efficiency      , exponentVelocity, &
         &                                                                  timescaleMinimum
    !![
    <constructorAssign variables="efficiency, exponentVelocity, timescaleMinimum"/>
    !!]
    
    self%diskSupported    = defaultDiskComponent    %velocityIsGettable() &
         &                 .and.                                          &
         &                  defaultDiskComponent    %  radiusIsGettable() 
    self%spheroidSupported= defaultSpheroidComponent%velocityIsGettable() &
         &                 .and.                                          &
         &                  defaultSpheroidComponent%  radiusIsGettable() 
    return
  end function dynamicalTimeConstructorInternal

  double precision function dynamicalTimeTimescale(self,component)
    !!{
    Returns the timescale (in Gyr) for star formation in the given {\normalfont \ttfamily component}. The timescale is given by
    \begin{equation}
    \tau_\star = \epsilon_\star^{-1} \tau_\mathrm{dynamical} \left( {V \over 200\hbox{km/s}} \right)^{\alpha_\star},
    \end{equation}
    where $\epsilon_\star$(={\normalfont \ttfamily efficiency}) is a star formation efficiency and $\alpha_\star$(={\normalfont \ttfamily
    exponentVelocity}) controls the scaling with velocity. Note that $\tau_\mathrm{dynamical}=R/V$ where the radius and
    velocity are whatever characteristic values returned by the component. This scaling is functionally similar to that adopted
    by \cite{cole_hierarchical_2000}, but they specifically used the half-mass radius and circular velocity at that
    radius.
    !!}
    use :: Array_Utilities                 , only : operator(.intersection.)
    use :: Error                           , only : Error_Report
    use :: Galacticus_Nodes                , only : defaultDiskComponent    , defaultSpheroidComponent, nodeComponent, nodeComponentDisk, &
          &                                         nodeComponentSpheroid
    use :: Numerical_Constants_Astronomical, only : Mpc_per_km_per_s_To_Gyr
    implicit none
    class           (starFormationTimescaleDynamicalTime), intent(inout) :: self
    class           (nodeComponent                      ), intent(inout) :: component
    double precision                                     , parameter     :: velocityZeroPoint=200.0d0            !   (km/s)
    double precision                                                     :: velocity                 , radius, &
         &                                                                  timeDynamical

    select type (component)
    class is (nodeComponentDisk    )
       if (.not.self%diskSupported) then
          call Error_Report(                                                                                          &
               &            'disk component must have gettable radius and velocity properties.'                    // &
               &            Component_List(                                                                           &
               &                           'disk'                                                                  ,  &
               &                            defaultDiskComponent    %velocityAttributeMatch(requireGettable=.true.)   &
               &                           .intersection.                                                             &
               &                            defaultDiskComponent    %  radiusAttributeMatch(requireGettable=.true.)   &
               &                          )                                                                        // &
               &            {introspection:location}                                                                  &
               &           )
       end if
       velocity=component%velocity()
       radius  =component%radius  ()
    class is (nodeComponentSpheroid)
       if (.not.self%spheroidSupported) then
          call Error_Report(                                                                                          &
               &            'spheroid component must have gettable radius and velocity properties.'                // &
               &            Component_List(                                                                           &
               &                           'spheroid'                                                              ,  &
               &                            defaultSpheroidComponent%velocityAttributeMatch(requireGettable=.true.)   &
               &                           .intersection.                                                             &
               &                            defaultSpheroidComponent%  radiusAttributeMatch(requireGettable=.true.)   &
               &                          )                                                                        // &
               &            {introspection:location}                                                                  &
               &           )
       end if
       velocity=component%velocity()
       radius  =component%radius  ()
    class default
       velocity=0.0d0
       radius  =0.0d0
       call Error_Report('unsupported component'//{introspection:location})
    end select
    ! Check for zero velocity.
    if (velocity <= 0.0d0) then
       ! No well defined answer in this case.
       dynamicalTimeTimescale=0.0d0
    else if (self%efficiency == 0.0d0) then
       ! No star formation occurs if the efficiency is zero.
       dynamicalTimeTimescale=0.0d0
    else
       ! Get the dynamical time in Gyr.
       timeDynamical=+Mpc_per_km_per_s_To_Gyr &
            &        *radius                  &
            &        /velocity
       ! Compute the star formation timescale using a simple scaling factor.
       dynamicalTimeTimescale=max(                           &
            &                     +timeDynamical             &
            &                     *(                         &
            &                       +velocity                &
            &                       /velocityZeroPoint       &
            &                      )**self%exponentVelocity  &
            &                     /self%efficiency         , &
            &                     +self%timescaleMinimum     &
            &                    )
    end if
    return
  end function dynamicalTimeTimescale
```

We'll now go through each part of this file step-by-step.