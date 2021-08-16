# User interface

See also [[Installation and Set-up]]

## Invocation

We anticipate that scalems client scripts will be invoked at a slightly higher level of execution abstraction than in the gmxapi approach. Users will be assumed to be `import`ing the `scalems` package and manipulating workflow specifications from a single Python interpreter process prior to configuring any parallel resources.

For instance, instead of running `mpiexec -N $NNODES python -m mpi4py my_gmxapi_script.py` in an HPC job script, a user will run `python my_scalems_script.py`, and the configured Execution Module (and associated ResourceConfig) will manage configuration and acquisition of computing resources.

In the case of a backend based on RADICAL Pilot, the RP layer will expect to acquire HPC resources by launching and managing pilot jobs on its own, so it seems likely that the user will not directly launch an HPC job at all, and the client package does not need to consider the possibility that it is in a preexisting MPI environment when imported by a user, but these details will need further investigation and codification.

Reference https://scale-ms.readthedocs.io/en/latest/userguide.html#module-scalems.invocation

## Command / input multiplicity

A core feature of the Python scripting interface is to gracefully handle arrays (or sets) of work units performing similar tasks with different inputs.

Consider the array of simulations described in https://github.com/SCALE-MS/scale-ms/issues/32:

There are a few cases here, but the gist is that (a) once we know what "shape" of input to expect, we can implicitly convert higher-dimensional data to parallel data and lower-dimensional data to broadcasts, and (b) if implicit handling is not sufficient, we can add helpers like `scalems.broadcast`.

For `commandline_operation` to work with syntax as simple as we've illustrated so far, we have to assume that `input_files` may be lists of files, so we need either additional annotation or a list of dicts to provide an array of input. (`commandline_operation` is implemented as a function that declares that its `input_files` input has type `Mapping[str, Sequence[File]]`)

More generally, a particular `make_input` implementation could declare an input to accept a single value, and the framework will automatically convert array input to an array of functions.

The `format` function for a `scalems.Text` object necessarily has input of type `Mapping[str, str]`, so providing a list of filenames to the lammps input-maker would cause an array of scalems.Text objects, and a corresponding array of simulations.

Example: https://github.com/SCALE-MS/scale-ms/pull/24/files#diff-f87e0bc71b7e6ef1934c7bbf474febf3R42 consumed at https://github.com/SCALE-MS/scale-ms/pull/24/files#diff-f87e0bc71b7e6ef1934c7bbf474febf3R59

Also Ref https://github.com/SCALE-MS/scale-ms/issues/14 and https://github.com/SCALE-MS/scale-ms/issues/33 

## Scripting

Initially, we are demonstrating the following key functionalities.

* Scripting interface is uncoupled from execution mechanism. See [[Invocation]]
* Outputs of commands can be used as inputs to other commands. (SCALE-MS manages data flow dependencies.) See [[Chaining Commands]].
* Arrays of commands or data can be treated as arrays at the scripting interface. (SCALE-MS manages workflow graph topology and work/data decomposition so that users can express large workflows or data sets even though they cannot be entirely co-local.) See [[Ensemble Workflow]].
* Workflow graphs can be extended at run time, allowing iterative and conditional execution. See [[Dynamic Commands]].
