Under the `scripts/lxc` directory are two scripts that can be used on an Ubuntu machine for running tox in a virtualized container.

Note: You'll need to have `lxc` / `lxd` installed on an Ubuntu machine. Check [LinuxContainers](https://linuxcontainers.org/) for how to do this. It's not as complex as it first appears but like most things Linux it is likely to change by the time you read this.

The script `epathermostat_test` creates the container for testing. It's called `epathermostat`. It has all of the instructions (as of this writing) for installing the various flavors of Python needed to test the code. Note that it will delete any previous containers. This is by design. Ideally this script will only be run whenever you need a clean slate to do testing.

The script `run_tox` runs the tox tests for each of the versions of Python. Note that it runs them all at the same time. Unfortunately the NOAA FTP site can get overloaded with this so you might need to tweak it to not run everything at the same time. 

There's also a rsync for the coverage details. Tweak the path to taste, or remove this command entirely. Basically it allowed me to sync the results to my laptop machine without having to review them on my workhorse development desktop machine.

