# fx rbe

check remote build configuration

```none
usage:
 fx rbe auth [options...]
     Verify authentication to RBE services through reclient and bazel.
     Options:
       -f,--force: Always request a fresh authentication token.
       All other unknown options are forwarded to 'gcloud auth login'.
     Testing tips:
       To revoke gcloud credentials: gcloud auth revoke
       To revoke LOAS credentials: loas_destroy

 fx rbe cleanlogs
     Clean up reproxy log dirs (from using fuchsia-reproxy-wrap.sh).

```

[rbe source code](https://cs.opensource.google/fuchsia/fuchsia/+/main:tools/devshell/rbe)
