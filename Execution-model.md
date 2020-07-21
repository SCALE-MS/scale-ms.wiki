# SCALE-MS work flow execution model

## work flow state

## work load life cycle

See https://github.com/SCALE-MS/scale-ms/issues/11 for extensive early discussions.

### Key points from #11

#### Task representation depends on API layer

A Task is represented at several layers of the software stack with progressive degrees of specificity to the execution environment and run time implementation. The high level user-facing task must be sufficient to (uniquely) tag the desired results without representing details that are deemed irrelevant to the scientifically interesting data. Lower level task representations require details of the software to call, and run time arguments or environment.

In various documentation and conversations, Peter and Eric have referred to "serializable work". In principle, this is the same concept as the RP task descriptions that can be represented in JSON format and communicated via MongoDB. In practice, we need at least one serialization scheme that can describe tasks with (a) fewer run time details and (b) more sophisticated data flow semantics in order to represent and check point work flows independently of execution dispatching schemes.

#### Data representations

Data representations are an extension that we have not explored much, but we need to distinguish between the abstract flow between tasks and the concrete artifacts that are provided to or retrieved from executed tasks. We also have a strong interest in allowing for data staging and/or task scheduling to be optimized in terms of data locality, and to avoid blocking on unnecessary data flow over slow site-site connections.

There may be RCT features that Peter and Eric are not well acquainted with that already support such implementations. The hierarchical task management in the TaskOverlay extension may be a step in the direction of supporting "scoped" data references that can (a) persist between tasks, and (b) avoid blocking on staging back to the client.

#### Encapsulation of run time parallelism details

The user-facing Python interpreter is assumed to be single-process and single-threaded. HPC job submission, MPI context initialization, or process spawning are explicitly deferred beyond the dispatching layer.

In the execution environment, the RADICAL Pilot agent runs in a process that is separate from any run time process of executed tasks. (There is not a preexisting abstraction of a Worker distinct from a running task, prior to the TaskOverlay RP extension.) The Pilot agent runs within an HPC job allocation, but MPI context management is handled between the agent and the task execution, as necessary. This means that MPI_COMM_WORLD is isolated between tasks, but that the RP framework needs to be directed with a launch method and command line arguments / environment variables / pre_exec scripts / bootstrapping procedures for each task and execution environment through a network of Mapping[str, str] records.

There is the possibility that ZMQ channels or other communication resources can be subdivided or lent to the launched tasks. It is unspecified whether the same communications channels could/would/should also allow participation at the client site.

If we do not find a good way to provide large MPI communicators (e.g. 1000s of ranks) repeatedly while executing a work flow (interspersed with uncoupled tasks), we need to refine the interface for tool developers to acquire and use ZMQ or other communication channels through a ScaleMS runtime interface.

Open question: Many sorts of tasks should be launched with parameters that depend on the computing environment (e.g. use a full node, or use nprocs/ngpus per task), but it is not clear how the framework can/should negotiate this run time knowledge (portably, between script invocations) in terms of the Pilot allocation(s), especially if there are Pilot jobs with very different computing resources.

#### Work load uniformity

RP has recently acquired some abilities to optimize task dispatching in terms of work load uniformity. The TaskOverlay extension allows a task to add and manage additional tasks to act as Workers, with an additional ability to manage a communication channel for coordination. This allows dynamic task management from within a task. I believe it reduces bootstrapping costs, too, but I'm not sure of the details.

We cannot generally rely on work load uniformity for task management optimizations, but there are many important use cases in which we can identify work load uniformity amongst many tasks (especially in ensemble-based workflows), and this is an important avenue of optimization to continue to pursue.

#### Core runtime features

Some core graph operations can and should be optimized in terms of the run time framework. We need to specify things like *scalems.reduce*, `scatter`, `map`, and `gather` to be implemented specifically in terms of RP, and possibly multiple ways, such as inside vs. outside the context of the TaskOverlay Master.

### Bootstrapping

See discussion at https://github.com/SCALE-MS/scale-ms/issues/43

## resource dispatching and management

Execution environment bootstrapping and provisioning:

* https://github.com/SCALE-MS/scale-ms/issues/43
*

# Run time scenarios

Not all scenarios will be supported, but it is useful to enumerate the capabilities and assumptions of third-party tools that will be executed in work loads. For simplicity, we are currently assuming that we will manage computing resources in integer quantities of nodes.

*See also:* discussion on [adaptive ensemble execution use cases](https://github.com/SCALE-MS/scale-ms/pull/22)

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