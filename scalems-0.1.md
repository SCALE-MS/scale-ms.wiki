## Key differences from 0.0.1

Additions
- [ ] Introduce `scalems.radical.manager.RuntimeManager`, an asyncio (event loop based) resource management tool for RP Pilots and subsets of Pilot resources. Owns a `rp.Session`. *TODO: manage a ThreadPoolExecutor for queued RP UI offloading to an isolated thread (pool).*
- [ ] Introduce `scalems.radical.executor.RPExecutor`, a `concurrent.futures.Executor`
- [ ] `scalems.submit()` wraps `RPExecutor.submit()` for `asyncio.Future`s with additional attributes.

Subtractions
- [ ] `scalems.invocation.run()` and `@scalems.app` need updates. (`scalems.execution.dispatch()` is being re-worked in terms of the new Executor.)
- [ ] Remove `scalems.call`. (Replace with `scalems.submit()`)
- [ ] Remove `scalems.local`. (A restriction to single-core tasks prevents utility and it clutters migration from the previous)


## Different modes of `scalems.Future`

* Future is directly fulfilled by completion of a rp.Task.
* Future is fulfilled indirectly by a result reported from raptor master.
* Future is for a rp.Task instance (such as a running Raptor Master) and is fulfilled when the Task is submitted or reaches a certain state.
* Future is a Task representing a call to the RP user interface.

## (Provisional) CPI operations

The following is a semantic summary. (Typing / data model in need of clarification.)

| operation      | version | operands              | result              | postcondition                                                                                                                                                                              |
| -------------- | ------- | --------------------- | ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| HELLO          | 0.0.1   |                       | unspecified         | the servicer is known to be ready to accept work                                                                                                                                           |
| STOP           | 0.0.1   |                       | acknowledgement     | no new work will be accepted from the client, though channel is still open; idempotent                                                                                                     |
| ADD_ITEM       | 0.0.1   | workflow_item         | reference           | servicer is now tracking the item                                                                                                                                                          |
| CANCEL         |     | reference             | cancellation_status | prevent or stop execution in support of the referenced item, if possible                                                                                                                   |
| GET / TRANSFER |     | reference             | ?                   | see below                                                                                                                                                                                  |
| QUERY          |     | reference             | status? message?    | none                                                                                                                                                                                       |
| START_SCOPE    | **0.1**     | requirements | scope_id   | allocate Worker(s) and evaluate subsequent operations in the scope                                                                                                                         |
| EXIT_SCOPE     | **0.1**     | scope_id     | ?                   | resources will be deallocated when scope has no more queued work                                                                                                                           |
| **RUN**        | **0.1**     | serialized_work       | serialized_result   | work has completed or failed                                                                                                                                                               |
| END            |      |                       | report?             | servicer shuts down as quickly as possible, but cleanly. No additional operations will be processed. Some reporting is returned, such as a URI for a final workflow status or work summary |

Regarding `GET` / `TRANSFER`:
Especially in the case of long-running operations or large data transfers, we may want to schedule retrieval of data from the execution site without embedding the data in the response message or blocking on receipt of the data. But we probably also want a brute-force way to "atomically" pull data through a CPI command. What do these cases look like?

We don't have a clear idea of how error conditions will be represented.
Options:
* Results could be some sort of Variant with an error reprentation, or simply null.
* Part of the Result protocol could be to include a reference identifier for each call to support future status checks (for asynchronous / long-running-operations (LROs)) or follow-up queries (such as errors or artifacts), or for use in other CPI commands
* Instead of making it the CPI servicer's job to generate identifiers, the caller could provide the identifier. This would allow us to borrow/re-use the UID of a rp.Task wrapping the CPI command. However, if we move away from wrapping CPI commands in `rp.Task`s, we have to add an extra operand to every CPI call and either trust or confirm that the caller is providing appropriate and unique identifiers. For precedence, consider the X-Request-ID http header field

I suspect the cleanest and potentially most useful thing to do would be to generate an identifier (a serial number) for each CPI call received and make that a core part of the response protocol. At writing, I'm trying to think of an application-layer protocol that tags messages in such a way, but I am drawing a blank. A quick review of some LRO schemes ought to reveal some common patterns and sample data models.

Note that we can equate a CPI servicer with a `raptor_id`, the `Task.uid` of the Master task. In the near term, we expect to use this logical unit to identify a distinct configuration of allocated resources (though it is not a _necessary_ constraint to have a single Worker type per Master lifetime).


## work status

Introduce  `scalems.radical.executor.RPExecutor`, a SCALEMS concurrent.futures.Executor, and some context manager utilities. Prepare to use RuntimeManager to coordinate potentially competing Raptor sessions. Reorganize resource management scoping.

* Decouple RP Session from Raptor task. Remove `RuntimeSession.raptor`.
* Let RPDispatchingExecutor manager the Raptor task separately.
* Begin to use some of the new Raptor API.

Split get_scheduler into an asyncio version and a threaded version.
The coroutine version will go away as we migrate to the new RP
management protocol.

Minor updates to the worker description. Needs further revision to allow
expression of multiple workers and to be completely removed from the
Master configuration.

Establish a more complete framework for RPExecutor. Use one thread
to manage the Raptor session and process the sequence of `submit()`
calls and additional control messages. `submit()` is not yet fully
implemented.

Expand the RuntimeManager acquire()/release() machinery. Add *timeout*
support.

We diverge between the abstract `scalems.execution.RuntimeManager.cpi()`
and the new CPI servicer based on whether/where the Raptor task lives.
Note that only something with access to a Raptor session is able to
fully service CPI calls for the foreseeable future.

TODO(#335):
- [ ] Migrate or remove old code to new stack.
- [ ] Resource acquisition and release should be moved closer to (or into) the manage_raptor thread.
- [ ] Implement work-load aware Worker provisioning. Master should not directly start Worker(s) in its main script or include Worker requirements in its config file.

TODO(#345):
- [ ] implement submit()
- [ ] rigorously support Future.cancel()

TODO(#23):
- [ ] Define the Compute Provider Interface and identify the participants.

TODO(#277, #299, #338):
- [ ] Better tools for access task results.
- [ ] Agent-side task chaining.

TODO(#229, #340):
- [ ] make sure RuntimeManager shuts down Executors
- [ ] support variously aggressive Raptor shut down.

`None` on the queue should only be a last resort. All controlled shut
down should use an explicit stop command task, but we either need at
least two levels of urgency in the stop command or we need to separately
send control messages to cancel unresolved tasks.
