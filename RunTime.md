# SCALE-MS run time software stack

Notes and references for informal discussions on the run time software stack.

This is a discussion of the software a few layers below the discussion at [[Invocation]],
but is related to the execution dispatching mechanisms and functional requirements discussed there.

## gmxapi and RADICAL

Compare the abstractions and control flow of computing resource management and
utilization for work loads under gmxapi and RADICAL Pilot.

The default `gmxapi.Context` instance for a given working directory is analogous
to creating a `rp.Session` instance. The client of such an instance (in either
framework) is referred to as an "application instance" in Radical code.

The combination of `rp.ComputePilotDescription` and `rp.PilotManager` fulfils
the roles of the gmxapi Session launch scheme (pre-0.1) and Context dispatching
(not yet well refined in gmxapi)

The `rp.ComputeUnitDescription` and `rp.UnitManager` map to the (legacy) gmxapi
work specification infrastructure (work load representation and dispatching support).

## Component interactions

The base class for compute units `radical.pilot.utils.component.Component`
provides a publisher-subscriber mechanism.
Publishers bind to named channels coordinated with config files and the zmq
framework.
Subscribers similarly register call-backs to handle messages on the channels.

Messages are serialized to/from byte sequences with `msgpack.packb`.

RP Components also have input and output channels (usage?) and a *work* method,
which takes ownership of the object passed as its argument,
may change the object's state, and must release ownership with
*Component.advance(self, ...)*.

The protocol implemented in *advance* is used by `task_overlay.Master` to insert
tasks into the task queue.

## Questions about RADICAL (Pilot / Utils / etc)

### Modular functionality and configuration
`ru.Config` uses a scheme based on Python module names/locations to find
interoperability details (using JSON config files, not `pkg_resources` groups).

##### Are there mechanisms to provision or confirm the Python environment?
##### What is the specification and scope of the APIs represented by these file names
  and contents?
  
### How are compute units based on command line tools constructed and dispatched?

A ComputeUnitDescription specifies an *executable* and *arguments* list.
The description is used to submit a unit to a UnitManager, which can dispatch
the work once a ComputePilot is bound.
Note that the ComputeUnitDescription includes all additional details for resource
requirements and data staging, as well as hooks for pre_exec and post_exec shell
commands (executed how?), environment variables, and both internally relevant and
user-defined metadata.
All information is string-encoded.

Question: how does the *kernel* alternative to *executable* work?

### How are compute units based on Python functions constructed and dispatched?

### How does the client or a compute unit negotiate the placement of required input or output data?

The ComputeUnitDescription includes staging directives.

### What is the scope of the pubsub channels?

### What is the difference between a "task" and a "compute unit"?

### Partial execution

Compute Units may exist in several states. The description includes a property
asserting whether it is okay to attempt to reexecute a failed unit (expecting
it to handle its restart).

What additional statuses or hooks come into play in such a case? 

What provisions exist to reexecute the unit on the same system or in the same
environment?

### What is an "agent"?

### What differences should be emphasized between component.Worker and task_overlay.Worker?

### Are the Component queues synchronized via zmq or MongoDB?

## Toy CPI

radical.pilot.task_overlay defines behavior for messages with *cmd* values of
"worker_register", "worker_unregister", and "worker_terminate".