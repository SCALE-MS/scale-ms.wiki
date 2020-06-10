# SCALE-MS work flow execution model

## work flow state

## work load life cycle

## resource dispatching and management

Execution environment bootstrapping and provisioning:

* https://github.com/SCALE-MS/scale-ms/issues/43
*

# Run time scenarios

Not all scenarios will be supported, but it is useful to enumerate the capabilities and assumptions of third-party tools that will be executed in work loads. For simplicity, we are currently assuming that we will manage computing resources in integer quantities of nodes.

*To do: merge with* [[RunTime]]

## Multi-processing

* The compute unit consists of multiple processes cooperating via MPI, running in isolated environments.
* The compute unit consists of multiple processes (e.g. MPI ranks) running in the same directory of a shared filesystem.
* The compute unit consists of multiple processes cooperating via some technology other than MPI.
* The compute unit forks its own subprocesses for parallelism, rather than inheriting a multiprocessing environment from an external launcher.

## Hierarchical CPU resource division

* A process uses OS threads to make use of an entire compute node.
* A process uses OS threads to make use of an allocated fraction of a compute node.
* A task uses multiple multi-threaded MPI ranks per compute node (number of processes equals neither 1 nor node size).

## Resource negotiation

* A tool accepts parameters defining available hardware resources.
* A tool inspects its run time environment to self-configure and does not allow full user control of parallelism / hardware resources.