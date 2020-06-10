# Subprocess tasks

Described in RCT as "executables" and in gmxapi as "commandline_operations",
these are tasks performed by executing a process in a new process environment, passing standard C/POSIX process environment (e.g. an `argv` array, stdin/stout/stderr file handles, environment variables...).
Generally, this is equivalent to a shell command line invocation of an executable binary.

## Questions

#### To what degree can we / should we handle tools requiring shell interpretation versus those that don't?

Proposal: Since the distinction may not be obvious to users, we may want to default to shell handling, but we need to allow shell handling to be disabled. However, this is the opposite of the behavior that users of Python `subprocess` will be accustomed to.

It may be illustrative to consider that the appropriate shell handler may not be obvious, and that other "script" command handlers may be appropriately provided. Maybe the base tool is `scalems.exec`, with *shell=False*, and that `scalems.bash`, `scalems.csh`, `scalems.python2`, `scalems.ruby`, etc, can be provided as simple helpers to provide the equivalent of shell interpretation of a "shebang" line in an executable text file.

## Reference

* https://github.com/SCALE-MS/scale-ms/issues/38
* https://github.com/SCALE-MS/scale-ms/issues/29
