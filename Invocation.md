See also [[User-Interface#scripting]]

# Execution module

The intended primary use case is to execute SCALE-MS scripts by selecting the execution dispatching module on the command line.

Example:

    python -m scalems.local examples/basic/echo.py hi there

See https://github.com/SCALE-MS/scale-ms/blob/examples/examples/basic/echo.py

This mode of invocation allows scripts to be written without knowledge of how they will be executed, but requires package infrastructure to provide necessary tools to script authors.

Users always have the option of interacting more directly with the framework, and may need to while the package is being further developed.

See https://github.com/SCALE-MS/scale-ms/blob/examples/examples/basic/echo_detail.py
