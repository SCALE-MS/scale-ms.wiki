See also [[User-Interface#scripting]]

The intended supported syntax for a chain of dependent commands looks like

    itemA = command1(...)
    itemB = command2(itemA.some_output)

This is not yet supported for the `scalems.radical` backend, and is in flux for `scalems.local`.
It is not yet obvious how to author new Commands to provide or depend on particular data references,
and the filesystem abstraction is not sufficient.

As the infrastructure evolves, example code appears overly complicated and is not normative.

`examples/basic_gmxapi/single_sim.py` makes trivial use of the `src/scalems/wrappers/gromacs.py` module,
which provides a quick-and-dirty mock-up of the updated `scalems.executable` layout
and a prototype of how a module will provide support to the scalems framework for
dispatching a task description to its implementation. However, the actual interface
for this is evolving separately, so the wrapper example doesn't actually add workflow
items directly. Instead, it relies on some overloaded behavior in `scalems.wait()` to
unpack the dictionary representation of the workflow item and add it to the managed workflow.
