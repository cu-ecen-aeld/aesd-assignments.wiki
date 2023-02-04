# Overview

The host machine you use for this course must be configured as follows:

1. You must use Ubuntu 20.04 amd64 (x86_64).  Other versions are not tested and are not guaranteed to work properly for all assignments with the instructions as written.  See instructions at [this link](https://github.com/cu-ecen-aeld/aesd-assignments/wiki/Virtualbox-Environment-Setup) to assist with setting up a Virtual Machine as a development host if you don't have a machine to dedicate to this version of Ubuntu.
2. You must configure your host as shown below:
 * Install build-essential or equivalent on non-ubuntu platforms (gcc, g++, make).
 * Install ruby on your host. This is used to [run unity helper scripts](https://github.com/ThrowTheSwitch/Unity/blob/master/docs/UnityHelperScriptsGuide.md) used to generate test runner files.
 * Install cmake on your host.
On Ubuntu the above steps can be completed with `sudo apt-get install -y build-essential ruby cmake`.
3. Any host you plan to use as an automated test runner must be configured as described on [this page](https://github.com/cu-ecen-aeld/aesd-assignments/wiki/Setting-up-Github-Actions).