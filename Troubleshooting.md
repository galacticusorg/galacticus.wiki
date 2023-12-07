This page contains guidance on solving various problems that you
might encounter when running Galacticus.

# Error Message Diagnosis and Reporting

If a Galacticus run fails, this flowchart can help to diagnose a failed Galacticus run. You can click the highlighted "See here" boxes to find solutions. (Note that you may need to ctrl-click these links for them to open.) If the flowchart doesn't allow you to resolve the problem, you can ask questions from the community in our [discussion forums](https://github.com/galacticusorg/galacticus/discussions), or open a [bug report](https://github.com/galacticusorg/galacticus/issues/new?assignees=abensonca&labels=bug&projects=&template=Bug-Report.yml&title=%5BBug%5D%3A+).

```mermaid
flowchart TB
  Start{{Error message includes the phrase 'Fatal error:'?}}
  Start --yes--> DynamicNotExistQ
  Start --no--> System
  DynamicNotExistQ{{"Error message includes the phrase 
                    'dataset 'xyz' does not exist in 'datasets/dynamic/..'?"}}
  DynamicNotExistQ --yes--> DynamicNotExist
  DynamicNotExist(See here)
  style DynamicNotExist fill:#74c7db
  click DynamicNotExist href "https://github.com/galacticusorg/galacticus/wiki/Troubleshooting#dataset-xyz-does-not-exist-in-datasetsdynamic" "dummy"
  System{{Error message includes the phrase:}}
  System --Floating point exception--> FPE
  System --Segmentation fault--> SegFault
  System --Bus error--> Bus
  System --Illegal instruction--> Illegal
  FPE(See here)
  style FPE fill:#74c7db
  click FPE href "https://github.com/galacticusorg/galacticus/wiki/Troubleshooting#floating-point-errors-and-segfaults" "dummy"
  SegFault(See here)
  style SegFault fill:#74c7db
  click SegFault href "https://github.com/galacticusorg/galacticus/wiki/Troubleshooting#floating-point-errors-and-segfaults" "dummy"
  Bus(See here)
  style Bus fill:#74c7db
  click Bus href "https://github.com/galacticusorg/galacticus/wiki/Troubleshooting#bus-errors-and-illegal-instructions" "dummy"
  Illegal(See here)
  style Illegal fill:#74c7db
  click Illegal href "https://github.com/galacticusorg/galacticus/wiki/Troubleshooting#bus-errors-and-illegal-instructions" "dummy"
```

## Floating point errors and Segfaults

A floating point exception or segmentation fault ("segfault") indicate a bug in Galacticus. These should never happen! If they do, please file a bug report using this [form](https://github.com/galacticusorg/galacticus/issues/new?assignees=abensonca&labels=bug&projects=&template=Bug-Report.yml&title=%5BBug%5D%3A+), providing as much information as you can so that we can diagnose and fix the problem.

## Bus errors and Illegal instructions

Bus errors and Illegal instructions can sometimes occur if Galacticus runs out of memory. To see if this is a likely cause of the error, first look at the output log from Galacticus - you should see some reports of memory usage, which will look something like this:
```
Memory usage: 222.029 MB / 62.813 GB
```
The first number if the memory currently used, the second is the total memory available on the system. If the first number is close to the second, an out of memory error is likely. 

But, keep in mind that out of memory errors can occur even if the reported memory usage is lower than the memory available. Other processes running on the system will be using some of that memory and, if you're running an a compute cluster, your job may have limited memory assigned to it. In that case, try adjusting your job submission parameters to request more memory.

Also keep in mind that Galacticus reports memory usage only periodically, so actual usage may be greater than the last reported value. You can look at peak memory usage using the `time` command. If you normally run a model using, e.g.:
```
./Galacticus.exe parameters.xml
```
try instead:
```
/usr/bin/time -v ./Galacticus.exe parameters.xml
```
When this model finishes (or fails with a bus error) you'll see a report like this:
```
        Command being timed: "./Galacticus.exe parameters.xml"
        User time (seconds): 31.99
        System time (seconds): 3.24
        Percent of CPU this job got: 515%
        Elapsed (wall clock) time (h:mm:ss or m:ss): 0:06.83
        Average shared text size (kbytes): 0
        Average unshared data size (kbytes): 0
        Average stack size (kbytes): 0
        Average total size (kbytes): 0
        Maximum resident set size (kbytes): 4046928
        Average resident set size (kbytes): 0
        Major (requiring I/O) page faults: 1
        Minor (reclaiming a frame) page faults: 273030
        Voluntary context switches: 409900
        Involuntary context switches: 12038
        Swaps: 0
        File system inputs: 1824
        File system outputs: 432
        Socket messages sent: 0
        Socket messages received: 0
        Signals delivered: 0
        Page size (bytes): 4096
        Exit status: 0
```
The line:
```
        Maximum resident set size (kbytes): 4046928
```
reports the peak memory used. (Note that some older versions of the `time` command [incorrectly report](https://access.redhat.com/errata/RHBA-2015:0710.html) the memory use as four times higher than it actually is...)

If an out of memory issue does not seem to be the cause of the error please file a bug report using this [form](https://github.com/galacticusorg/galacticus/issues/new?assignees=abensonca&labels=bug&projects=&template=Bug-Report.yml&title=%5BBug%5D%3A+), providing as much information as you can so that we can diagnose and fix the problem.

## `dataset 'xyz' does not exist in 'datasets/dynamic/.....`

When you run Galacticus, lots of files get created in the `datasets/dynamic/` path - these are often tabulations of functions that are expensive to evaluate (so they are computed once, saved to file, and then quickly re-read on future runs).

Error messages which state:
```
dataset 'xyz' does not exist in 'datasets/dynamic/.....
```
usually mean that the creation of one of these files was interrupted - leaving the file in a non-usable state. This could happen because some other error occurred, or because you killed a model.

If you see this error, the first thing to try is to simply remove the file mentioned in the error message, and then try running your model again. All files in `datasets/dynamic/` will be re-made as needed - so deleting them will just cause Galacticus to remake the file - hopefully successfully this time.

If the same error occurs again, please file a bug report using this [form](https://github.com/galacticusorg/galacticus/issues/new?assignees=abensonca&labels=bug&projects=&template=Bug-Report.yml&title=%5BBug%5D%3A+), providing as much information as you can so that we can diagnose and fix the problem.

## Mis-spelled parameters

# Inconsistent assumptions

* [Component not supported by `ramPressureStripping` class](https://github.com/galacticusorg/galacticus/wiki/Troubleshooting:-Component-not-supported-by-ramPressureStripping-class)

# Unrecognized parameter names

## Migrating parameter files to new versions

**_Versioning of Galacticus is currently being revised - parameter migration may not work successfully until this is resolved_**

The names and allowed values of parameters often change between versions
of Galacticus. To permit easy and error-free migration between versions a script
is provided to translate parameter files from earlier to later versions.
To migrate a parameter file simply use:
```
    ./scripts/aux/parametersMigrate.pl parameters.xml newParameters.xml
```
By default, this script will translate from the previous to the current
version of Galacticus. If your parameter file contains a `version`
element then this will be used to determine which version of Galacticus the
parameter file was constructed for. The migration script will then
migrate the parameter file through all intermediate versions to bring it
into compliance with the current version. You can also specify input and
output versions directly:
```
    ./scripts/aux/parametersMigrate.pl parameters.xml newParameters.xml --inputVersion 0.9.0 --outputVersion 0.9.3
```
will convert `parameters.xml` from version 0.9.0 syntax to version 0.9.3 syntax.

# Low CPU utilization with large numbers of output redshifts

If a  model is failing to make use of the majority of the available CPU cycles, and you are running a model with a large number of output redshifts the problem may be that I/O to disk is limiting the rate at which merger trees can be processed. I/O occurs through the HDF5 library which provides caching functionality. Therefore, this problem can often
be mitigated by expanding the size of the HDF5 library’s cache. Galacticus allows you to do this using a set of input parameters:

*   `[hdf5CacheElementsCount]`: HDF5 limits the number of objects that it will store in its cache.
    Increasing this number will allow more data to be cached and
    potentially make disk I/O more efficient. We have had good results
    by setting this number to some factor (e.g. 2) times the product of
    the number of output redshifts and the number of properties being
    output in each snapshot.

*   `[hdf5CacheSizeBytes]`: HDF5 also limits the size of the cache in bytes. We have had good
    results setting this to a factor of a few above the product of , the
    chunk size (see below) and the size of each output property
    (8 bytes).

*   `[hdf5SieveBufferSize]`: HDF5 uses a sieve buffer to speed reading/writing of
    partial datasets. Increasing the buffer size (specified here
    in bytes) may improve I/O performance. We have had good results
    using a value of 512Kb.

*   `[hdf5UseLatestFormat]`: Normally, HDF5 selects an internal file format to used based on
    maximum portability. If you set this option to `true`
    HDF5 will instead use the latest format that it supports—typically
    allowing it to employ optimizations unavailable to older versions
    of HDF5. Note that this can make the output file unreadable by older
    versions of the HDF5 library.

Additionally, you can ensure that compression is switched off in the
HDF5 output by setting `[hdf5CompressionLevel]`=-1. Finally, adjusting the HDF5 chunk size via
the `[hdf5ChunkSize]` parameter may make for more efficient I/O. HDF5 datasets are
read/written in chunks of this size. Increasing the size may improve I/O
performance.
