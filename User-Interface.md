# User interface

## Command / input multiplicity

A core feature of the Python scripting interface is to gracefully handle arrays (or sets) of work units performing similar tasks with different inputs.

Consider the array of simulations described in https://github.com/SCALE-MS/scale-ms/issues/32:

There are a few cases here, but the gist is that (a) once we know what "shape" of input to expect, we can implicitly convert higher-dimensional data to parallel data and lower-dimensional data to broadcasts, and (b) if implicit handling is not sufficient, we can add helpers like `scalems.broadcast`.

For `commandline_operation` to work with syntax as simple as we've illustrated so far, we have to assume that `input_files` may be lists of files, so we need either additional annotation or a list of dicts to provide an array of input. (`commandline_operation` is implemented as a function that declares that its `input_files` input has type `Mapping[str, Sequence[File]]`)

More generally, a particular `make_input` implementation could declare an input to accept a single value, and the framework will automatically convert array input to an array of functions.

The `format` function for a `scalems.Text` object necessarily has input of type `Mapping[str, str]`, so providing a list of filenames to the lammps input-maker would cause an array of scalems.Text objects, and a corresponding array of simulations.

Example: https://github.com/SCALE-MS/scale-ms/pull/24/files#diff-f87e0bc71b7e6ef1934c7bbf474febf3R42 consumed at https://github.com/SCALE-MS/scale-ms/pull/24/files#diff-f87e0bc71b7e6ef1934c7bbf474febf3R59

Also Ref https://github.com/SCALE-MS/scale-ms/issues/14 and https://github.com/SCALE-MS/scale-ms/issues/33 