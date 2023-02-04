# Overview

The host machine you use for this course must be configured as follows:

1. You must use Ubuntu 20.04 amd64 (x86_64).  Other versions are not tested and are not guaranteed to work properly for all assignments with the instructions as written.  See instructions at [this link](https://github.com/cu-ecen-aeld/aesd-assignments/wiki/Virtualbox-Environment-Setup) to assist with setting up a Virtual Machine as a development host if you don't have a machine to dedicate to this version of Ubuntu.
  * Windows Subsystem for Linux is not currently supported for the 2nd part of the course, Linux Kernel Programming and Introduction to Yocto Project, so if you plan to continue to this portion of the course you may want to prepare for another build host.
2. You must configure your host as shown below.  On Ubuntu these steps may be completed with the command `sudo apt-get install -y build-essential ruby cmake`
 * Install `build-essential` (or equivalent on non-ubuntu platforms (gcc, g++, make)).
 * Install `ruby` on your host. This is used to [run unity helper scripts](https://github.com/ThrowTheSwitch/Unity/blob/master/docs/UnityHelperScriptsGuide.md) used to generate test runner files.
 * Install `cmake` on your host.
3. Any host you plan to use as an automated test runner must be configured as described on [this page](https://github.com/cu-ecen-aeld/aesd-assignments/wiki/Setting-up-Github-Actions).