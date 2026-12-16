# fx build-profile

manage build profile configuration

~~~~none
usage:
 fx build-profile status
      Show if system profiling during fx build is enabled or disabled.

 fx build-profile enable
      Enable system profiling during fx build.

 fx build-profile disable
      Disable system profiling during fx build.

Build profiles contain information about the state of your system
resources such as CPU, memory, disk I/O, and network usage.
The 'system_profiler' utility (located at //build/profile/system_profiler.py)
collects this data natively on Linux.
Build profile data contains no PII.

~~~~

[build-profile source code](https://cs.opensource.google/fuchsia/fuchsia/+/main:tools/devshell/build-profile)
