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

### Python virtual environments.

If the resource config has `virtenv_mode=create` then
RP bootstraps a `$HOME/radical.pilot.sandbox/ve.local.docker.1.x.y` virtual environment that it will use for the Pilot, which is supplemented by packages installed in `$HOME/radical.pilot.sandbox/rp.session.`_uid_`/pilot.0000/rp_install`. *Note: MEI still having trouble getting the venv to be activated during RP execution over ssh. There may be further assumptions about the `ssh_config`? See also https://github.com/radical-cybertools/radical.pilot/issues/2347*

Alternatively, a resource config with `virtenv_mode=use` causes the Pilot to run in the venv at the path given by the `virtenv` parameter, and `rp_version=installed` causes an assumption that RP is already installed there. For `access_schema=local`, `ve_mode=local` causes the Pilot to run in the same venv as the client.

Resource configs can be (re)defined before Session creation with json files in $HOME/.radical/pilot/configs/

RP Tasks can generally be run in a specific venv (prepared statically before launch) by including a `. path/to/venv/bin/activate` line in the Task `pre_exec` list. (Note that the Task itself is bootstrapped by RP scripts running in the environment of the agent process.)

`rp.Pilot.prepare_env()` will be used to create the venv for Raptor Worker tasks, but as of 22 March it is still being debugged.

## Connection requirements

RADICAL Pilot establishes ssh connections to execution *resources* to operate. The resources are named in JSON files embedded in the RP package or discovered in `$HOME/.radical/pilot/configs/resource_<base>.json` files. Resource names look like `<base>.<name>`, where `<base>` is the filename component and `<name>` is one of the keys in the JSON file. The `<name>['ssh']` member of the dictionary loaded from such a file defines a `job_manager_endpoint`, which must be reachable by ssh without interaction. This means either a key with an empty passphrase or an active ssh-agent with an appropriate key added before launching the script. 

## Next

See [[Invocation]]
