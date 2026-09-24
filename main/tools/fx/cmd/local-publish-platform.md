# fx local-publish-platform

Release platform artifacts to local CIPD instances.

~~~~none
This is used for cross repository validation in emac repository.
This release include:
    - platform AIBs
    - Bazel SDK
usage: fx local-publish-platform -t <target>

 Options:
    -t <target> : Additional target to publish to local CIPD

~~~~

[local-publish-platform source code](https://cs.opensource.google/fuchsia/fuchsia/+/main:tools/devshell/local-publish-platform)
