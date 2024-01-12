If you are developing Galacticus (adding new features, or modifying existing ones) it's very likely that you'll eventually run into an error while trying to compile Galacticus. This page lists common types of such compile-time errors, along with guidance on what they mean and how to fix them.

For _run-time_ errors (i.e. things that go wrong when you are actually running the compiled executable, `Galacticus.exe`) you should refer to this [page](https://github.com/galacticusorg/galacticus/wiki/Troubleshooting).

To use the information on this page, search for an error message that most closely resembles that which you receive when you try to compile your code. Note that, throughout this page, we make use of the commonly used placeholder names, [`foo`, `bar`, and `baz`](https://en.wikipedia.org/wiki/Foobar) to represent the names of variables and functions. Of course, your error message will contain the names of the _actual_ variables and functions in Galacticus.

# Understanding the general content of error messages

## Errors from the `gfortran` compiler

An error message originating from the `gfortran` compiler will typically have a form like this:
```
source/foo.F90; line 76 [preprocessed line 86]; code 34

   86 |   call bar(baz)
      |                                  1
Error: Symbol 'baz' at (1) has no IMPLICIT type
make: *** [work/build/foo.o] Error 1
```
The first line:
```
source/foo.F90; line 76 [preprocessed line 86]; code 34
```
tells you where the error occurred. In this case, the error occurs in file `source/foo.F90`, and at (or close to) line `76` of that file. Also reported is the error code (`34` here), which is typically not too useful. You'll also see that this line reports `preprocessed line 86`. Galacticus first pre-processes any Fortran file from the `source/` directory (manipulating the code in a variety of ways), and emits it to a similarly named file in `work/build/` with an extension `.p.F90` (so, `source/foo.F90` is pre-processed to become `work/build/foo.p.F90`). This part of the error message tells you the corresponding line causing the error in the pre-processed file - which is sometimes useful in tracking down errors that arise as a result of that pre-processing.

The middle part of the error message:
```
   86 |   call bar(baz)
      |                                  1
Error: Symbol 'baz' at (1) has no IMPLICIT type
```
shows you the line of code that caused the error, along with the error message itself. Here the compiler is telling us that we're trying to use a symbol (a "symbol" refers to either a variable or a function name) `baz` of which it is unaware.

The last line:
```
make: *** [work/build/foo.o] Error 1
```
is simply the `make` command telling you that, because an error occurred (in trying to make `work/build/foo.o` in this case) it is giving up.

## Errors from the pre-processor

You may also see errors that originate from Galacticus' pre-processor itself, which typically look something like:
```
foo: no matching unit closer was found for opener 'function bar(a,b,c) result(self)' at ./perl/Galacticus/Build/Baz.pm line 354, <$code> line 78
```

These can be identified by the path `perl/Galacticus/Build` which corresponds to the pre-processor. In the above, `foo` indicates the name of the preprocessor function which identified the error, and `./perl/Galacticus/Build/Baz.pm` indicates the file in which that function can be found. The error message itself is, in this case, `no matching unit closer was found for opener 'function bar(a,b,c) result(self)'` (which means that a `function` statement in a source file had no matching `end function` line).

# Common error messages

## Missing (or misnamed) function closer

`Build_Children: no matching unit closer was found for opener 'function foo(a,b,c) result(self)' at /galacticus/perl/Galacticus/Build/SourceTree.pm line XYZ, <$code> line ABC.`

This error means that the preprocessor could not find a matching closer line in a source file. An _opener_ is a line which begins a function (or subroutine, or module, or other code unit), such as `function foo` in the above. Every such opener must have a matching _closer_, in this case `end function foo`.

If this error occurs then either:
1. The closer line is entirely missing;
2. The name of the function is incorrect, e.g. `end function foob` would not match `function foo`; or
3. The name of of the function is missing from the closer, e.g. `end function` does not match `function foo`.

## Derived-type must be abstract

Error: Derived-type ‘foo’ declared at (1) must be ABSTRACT because ‘bar’ is DEFERRED and not overridden

    Generally means that the named method has not been given a concrete implementation in the class - so the class can not be a concrete class. Commonly occurs if you forget to implement a function for the method, implement the function but forget to add a suitable procedure :: methodName => functionName or misspell methodName

## Result mismatches

procedure :: bar => fooBar; Error: Result mismatch for the overriding procedure ‘bar’ at (1): Rank mismatch in function result (2/1)

    Function result variable must match that in the parent class

## Private components

Error: Component ‘foo’ at (1) is a PRIVATE component of ‘bar’

    Compiler thinks you’re trying to call the default constructor - but you are not! Usually a mismatch in the arguments you are passing to the constructor with the ones it expects.

## No rule to make target

```
Parse_Directives: failed parsing with message:

mismatched tag at line 12, column 2, byte 579 at /home/abenson/perl5/lib/perl5/x86_64-linux-thread-multi/XML/Parser.pm line 187.

<functionClass>
<name>starFormationRateDisks</name>
<descriptiveName>Rates for star formation in disks.</descriptiveName>
<description>Class providing models of rates of star formation in disks.</description>
<default>intgrtdSurfaceDensity</default>
<method name="rate" >
<description>Returns the rate (in units of $\mathrm{M}_\odot$ Gyr$^{-1}$) for star formation in the disk component of {\normalfont \ttfamily node}.</description>
<type>double precision</type>
<pass>yes</pass>
<selfTarget>yes</selfTarget>
<argument>type(treeNode), intent(inout), target :: node</argument>
</functionClass>

mismatched tag at line 12, column 2, byte 579 at /home/abenson/perl5/lib/perl5/x86_64-linux-thread-multi/XML/Parser.pm line 187.
        ...propagated at /home/abenson/Galacticus/galacticus/perl/Galacticus/Build/SourceTree/Parse/Directives.pm line 101, <$code> line 19.
```

    Badly formed XML in a directive.
