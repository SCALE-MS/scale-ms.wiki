## Client environment requirements

The `scalems` package requires Python 3.8.

RADICAL Pilot requires that a virtual environment be explicitly "activate"d.

We are using brand new RP features that require the `project/scalems` branch.
I.e. `pip install 'radical.pilot@git+https://github.com/radical-cybertools/radical.pilot.git@project/scalems'`

The `RADICAL_PILOT_DBURL` environment variable must be defined, this dependency is being phased out.

Some additional Python packages are needed for the test suite. A requirements file in the scalems repository can be used.
From the root of the repo:
```
pip install -r ./requirements-testing.txt
```

## Target environment requirements

RP expects various scripts to be found on `$PATH`, and relies on explicit activation of virtual environments to help with this.

For bootstrapping, a Python interpreter must be discoverable on `$PATH` even before activating a virtual environment.
(There may be cases where `python` is assumed to resolve to the `python3` even when a virtual environment is not active, but these cases are considered bugs and are being repaired.)

The `RADICAL_PILOT_DBURL` environment variable must be defined, and must point to the same *mongodb* instance as in the client environment. This dependency is being phased out.

**TODO:** For RP, how should the user indicate to the SCALE-MS/RP dispatcher which computational resource to target? I.e. How does `scalems.radical` know what `PilotDescription` to use?

## Connection requirements

RADICAL Pilot establishes ssh connections to execution *resources* to operate. The resources are named in JSON files embedded in the RP package or discovered in `$HOME/.radical/pilot/configs/resource_<base>.json` files. Resource names look like `<base>.<name>`, where `<base>` is the filename component and `<name>` is one of the keys in the JSON file. The `<name>['ssh']` member of the dictionary loaded from such a file defines a `job_manager_endpoint`, which must be reachable by ssh without interaction. This means either a key with an empty passphrase or an active ssh-agent with an appropriate key added before launching the script. 

## Next

See [[Invocation]]
