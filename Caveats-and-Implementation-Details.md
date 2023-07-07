# Caveats and Implementation Details

scalems+RP design notes

## Thread primacy

Any facility that manages process forking or signal traps must operate in the main thread of the process. The asyncio event loop generally MUST run in the main thread. Therefore, nothing that blocks for any noticeable amount of time should run in the main thread.

The asyncio event loop manages a ThreadPoolExecutor with which to dispatch tasks to non-root threads.

RP spawns multiple threads for handling queues and callbacks on the user-facing interpreter instance. On the execution side, multiple processes will be spawned to support the Pilot agent. The launch method varies by component, configuration, and environment, and may include ssh, fork system calls, MPI launchers, or queuing system interfaces.

Generally, we can only manage the thread assignment of asyncio and RP facilities in rp.executable tasks launched in new processes from scripts that we author, such as the raptor scheduler (Master) script or pure CLI executable tasks.

### Contention

A hang can occur if a call in the main thread (the event loop thread) never completes. This has been known to occur as a result of RP bugs, RP usage errors, or various logic errors in which the RP UI waits for a condition that cannot be reached.

A deadlock will occur if a (non-async) call blocks on an asyncio result (without yielding via `await`) in the event loop thread. This could occur, for instance, if a blocking concurrent.futures call (such as wait() or Future.result()) executes in the main thread, but depends on the asyncio event loop (waiting for execution in the main thread).

Note that RP callbacks execute in a non-route thread dedicated to processing queued callbacks for specific hooks. On the other hand, asyncio and concurrent.futures callbacks are generally executed in the thread from which they are registered.

### Beware resource exhaustion for critical tasks at shutdown

A program can hang waiting for even a well-formed and benign task if the task can never be placed. This can happen if the task is submitted to a *PoolExecutor that is exhausted by tasks that will never complete. Since active threads are generally not cleanly cancelable, this is an important caveat for designing shutdown/clean-up mechanisms. Note also that native facilities like the concurrent.futures module stop accepting new tasks and will prevent allocation of new Pools during shutdown.

#### Mitigation

Early in the launch process, we should allocate at least one thread to handle critical shutdown tasks, but be careful not to block on this thread during shutdown. We can use a small ThreadPoolExecutor to help avoid blocking, and we can also have back-up mechanisms that execute as asyncio tasks (accepting that they may generate warnings for blocking for unexpected amounts of time) or as (weakref) finalizers during the final garbage collection.

The asyncio pattern is to wrap resource lifetime management in coroutines that temporarily catch CancelledError to perform (or trigger) essential clean-up.

For other facilities, all we can do is to try to decouple interdependent tasks as best as possible, bail out, and hope that other tasks are able to do the same. Generally, commands are dispatched through queues that have special handling for `None` valued queue items. When bailing out from unexpected failure or early shutdown, `None` can be `put` onto accessible queues to allow clean-up or at least to un-block any task waiting on a `queue.get()`.

To avoid the possibility of blocking on thread.join(), a common strategy employs daemon threads. Daemon threads _cannot_ be joined, creating a different set of caveats for clean shutdown. Historically, RP has varied its use of daemonic versus non-daemonic threads. Note also that availability and behavior of daemon threads varies by operating system.

## Task cancellation

asyncio Tasks can be cancelled at any time. The standard mechanism injects asyncio.CancelledError into the coroutine frame.

concurrent.futures.Future.cancel() returns True if it is able to remove a pending task before it is launched by an Executor. If the task has already launched, the cancel() method returns False and the task proceeds to execute.

RP Tasks can be canceled at any time, but the mechanism may be more aggressive. Due to asynchronous execution and RPC queuing, the final Task state must be checked to determine whether the Task completed or failed before receiving the cancellation.

## Signal handling

RP may issue a SIGINT to force tear-down of daemon threads when the PilotManager detects an error, but this can be suppressed with `exit_on_error=False` in the PilotDescription.

asyncio and Python have well defined behavior in case of SIGINT and SIGTERM, but the default behavior does not allow for sufficiently clean shut down. Signal handlers and `atexit` hooks can be necessary. Python 3.11 adds a runner wrapper to asyncio to provide a useful handler for SIGINT that allows for clean shutdown in terms of asyncio.Cancelled exception semantics.

Generally Python acknowledges SIGTERM as an aggressive and high-priority method of process termination and almost all of the usual protocols are short-circuited when the signal reaches the interpreter. We should avoid SIGTERM as much as possible. Accordingly, `cancel` methods in RP components (which can employ SIGTERM on the agent side, at least) are a "last resort", only.

## Design must assume that blocking calls may never complete

In general, if a blocking call or contended lock is detectable, especially for more than a full cycle of the event loop, we cannot know how long the block will last or whether it will ever be resolved. It is important that blocking calls run in non-root threads, but also that we have accounting or queuing to prevent any such thread pool from becoming exhausted.