# User interface

See also [[Installation and Set-up]]

## Invocation

We anticipate that scalems client scripts will be invoked at a slightly higher level of execution abstraction than in the gmxapi approach. Users will be assumed to be `import`ing the `scalems` package and manipulating workflow specifications from a single Python interpreter process prior to configuring any parallel resources.

For instance, instead of running `mpiexec -N $NNODES python -m mpi4py my_gmxapi_script.py` in an HPC job script, a user will run `python my_scalems_script.py`, and the configured Execution Module (and associated ResourceConfig) will manage configuration and acquisition of computing resources.

In the case of a backend based on RADICAL Pilot, the RP layer will expect to acquire HPC resources by launching and managing pilot jobs on its own, so it seems likely that the user will not directly launch an HPC job at all, and the client package does not need to consider the possibility that it is in a preexisting MPI environment when imported by a user, but these details will need further investigation and codification.

Reference https://scale-ms.readthedocs.io/en/latest/userguide.html#module-scalems.invocation

### Run time options

Example from [#121](https://github.com/SCALE-MS/scale-ms/issues/121)

```shell
python ../rp-ensemble.py \
  --workers $SIZE \
  --threads 56 \
  --ensemble-size $SIZE \
  --resource frontera \
  --input $INPUT \
  --pairs $PAIRS \
  --walltime $HOURS \
  --workdir /scratch1/02634/eirrgang/brer-rp-gmx2019-$SIZE \
  --pre "module purge && module load intel/19.1.1 impi/19.0.9 git/2.24.1 autotools/1.2 python3/3.7.0 cmake/3.20.3 pmix/3.1.4 hwloc/1.11.12 xalt/2.10.13 TACC" \
  --pre ". /work2/02634/eirrgang/frontera/lccf/gromacs2019/bin/GMXRC" \
  --pre "umask 007" \
  --task /home1/02634/eirrgang/projects/lccf_rp/brer_runner.py \
  --python /work2/02634/eirrgang/frontera/lccf/py37/bin/python \
  --project MCB20024
```

Analysis:

#### rejected options
* `--workdir`: We should probably normalize that the client filesystem tree supporting working files and workflow metadata will be based on the current working directory at start-up, and rely on `scalems` to manage local and remote working directories for individual tasks.

#### client options
These are presumably not core `scalems` options (at least not global runtime options).
* `--ensemble-size`: This is a high level option. For the foreseeable future, we can call this an application-level parsed argument to be implemented in the client script.
* `--input`: Extra client option.
* `--pairs`: Extra client option.
* `--task /home1/02634/eirrgang/projects/lccf_rp/brer_runner.py`:
  This is particular to the client script, which in this case might use one of 
  several task implementations. Users are free to implement such functionality
  how they want. A more canonical choice would probably be to configure a separate
  `venv` for each task implementation, and put `rp-ensemble.py` and `brer_runner.py`
  into separate packages, but that would probably be more work than most
  researchers would be interested in for small projects or prototyping.
* `--threads`: This is related to the requirements of a specific Task.
* `--pre "module ..."`: For RP, `pre_exec` is at the level of the Task description and so must be part of the client expression of the Task. However, see also [RP updates](https://github.com/radical-cybertools/radical.pilot/pull/2312)
* `--pre ". /.../GMXRC"`:
  For RP, `pre_exec` is at the level of the Task description and so must be part of the client expression of the Task. Note, though, that some users prefer to add configuration details like this to the `activate` script for their Python virtual environment (see, for instance, the "Virtual environment" section of the [LAMMPS docs](https://docs.lammps.org/Python_install.html#installing-the-lammps-python-module-and-shared-library))

More discussion on task software dependencies is at [issue 141](https://github.com/SCALE-MS/scale-ms/issues/141)

#### scalems.radical [options](https://scale-ms.readthedocs.io/en/latest/invocation.html#scalems-radical).

* `--resource`: Currently provided by `scalems.radical` with RP resource name semantics. (E.g. `tacc.frontera`)
* `--python /.../python`:
  Probably [`--venv`](https://scale-ms.readthedocs.io/en/latest/invocation.html#cmdoption-scalems.radical-venv), but see [issue #90](https://github.com/SCALE-MS/scale-ms/issues/90) and [scalems.radical configuration](https://scale-ms.readthedocs.io/en/latest/install.html#radical-pilot-rp)
* `--project MCB20024`: [`--pilot-option project=MCB20024`](https://scale-ms.readthedocs.io/en/latest/invocation.html#cmdoption-scalems.radical-pilot-option) to set [PilotDescription.project](https://radicalpilot.readthedocs.io/en/stable/apidoc.html#radical.pilot.PilotDescription.project)

#### Options with less clear disposition
* `--pre "umask 007"`:
  We may want to provide a higher-level facility to help scalems users create files with the file attributes they expect. I am not aware of a RP component above the level of a Task where such a thing might be set, but something might appear with respect to upcoming [RP updates](https://github.com/radical-cybertools/radical.pilot/pull/2312).
* `--walltime`:
  [`--pilot-option runtime=<minutes>`](https://scale-ms.readthedocs.io/en/latest/invocation.html#cmdoption-scalems.radical-pilot-option) will set a run time used by the PilotManager, but it is unclear whether we gain anything over just letting something external kill the processes from the Pilot on down. See https://github.com/SCALE-MS/scale-ms/issues/151 for discussion.
* `--workers`: It is not clear how we could directly support declaring the number of concurrent simulation tasks.
  Such a value would be a function of the number of nodes, the number of CPUs per node (currently the maximum Worker size, but not the minimum), and the number of CPUs per task, which can vary by task.
  [`--pilot-option cores=<num cores>`](https://scale-ms.readthedocs.io/en/latest/invocation.html#cmdoption-scalems.radical-pilot-option) is our only RP control, and needs to be crafted with knowledge of the number of cores per node available. `scalems.radical` could provide a complementary option to request a number of cores per Worker, and then craft the Raptor configuration accordingly.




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
