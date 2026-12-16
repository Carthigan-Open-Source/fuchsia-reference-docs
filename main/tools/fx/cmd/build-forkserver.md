# fx build-forkserver

turn the Python build forkserver on or off

~~~~none
usage: fx build-forkserver <enable|disable|status>

  enable   Run Python build actions on a per-build forkserver.
  disable  Run each Python build action in its own interpreter (default).
  status   Show whether the forkserver is on for this checkout.

The setting applies to every build directory of the checkout. enable and
disable regenerate the current build directory (fx gen), so the next build
uses the new setting. Another build directory picks it up when it next
regenerates; run `fx --dir DIR gen` to apply it there right away.

See //build/scripts/python_forkserver/README.md.

~~~~

[build-forkserver source code](https://cs.opensource.google/fuchsia/fuchsia/+/main:tools/devshell/build-forkserver)
