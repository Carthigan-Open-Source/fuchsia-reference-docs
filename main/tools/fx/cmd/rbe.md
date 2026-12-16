# fx rbe

check remote build configuration

~~~~none
usage:
 fx rbe auth [options...]
     Verify RBE connectivity, worker pools, and authentication (when enabled)
     end-to-end through bazel and reclient.
     Options:
       -f,--force: Always request a fresh authentication token.
       -p,--profile <name>: Force-load specific profile for testing.
       --no-rs,--no-resultstore: Test Bazel RBE without uploading build events to ResultStore.
       All other unknown options are forwarded to 'gcloud auth application-default login'.
     Testing tips:
       To revoke gcloud credentials: gcloud auth revoke
       To revoke ADC credentials: rm ~/.config/gcloud/application_default_credentials.json
       To revoke LOAS credentials: loas_destroy

 fx rbe check_loas [options...]
     For Google FTEs only.
     Reports the type of LOAS certificate as "restricted" or "unrestricted".
     Options:
       -f,--force: re-evaluate LOAS certificate type and update the
         cache file, instead of just taking the cached result.
     Use `fx-command-run rbe _check_loas_type` inside other fx scripts.

 fx rbe cleanlogs
     Clean up reproxy log dirs (from using fuchsia-reproxy-wrap.sh).

 fx rbe ensure_loas
     Checks for valid LOAS credentials, and runs gcert if needed.

 fx rbe ensure_oauth
     Checks for valid OAuth token, and runs gcloud auth if needed.

 fx rbe last_logdir
     Prints the path to the most recent RBE log dir corresponding to the
     current build output dir.  If none exists, print nothing.

 fx rbe preflight
     Ensure credentials for using remote build services is valid,
     and prompt the user to re-auth if deemed necessary.

 fx rbe diagnose [options...]
     Diagnose connection and latency issues with RBE/BES services.
     Options:
       -p,--profile <name>: Diagnose endpoints and auth for a specific RBE profile.

 fx rbe version
     Reports re-client version.

 fx rbe profile [subcommand]
     Manage the active RBE configuration profile.
     If no subcommand is given, prints the currently active profile name.
     Subcommands:
       list [-v|--verbose]: Lists all available RBE profiles.
       select <name>: Activates the profile named `<name>`.
       active [-v|--verbose]: Prints the active RBE profile name/details.

~~~~

[rbe source code](https://cs.opensource.google/fuchsia/fuchsia/+/main:tools/devshell/rbe)
