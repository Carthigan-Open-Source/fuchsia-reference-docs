# fx host-tool

run a host tool produced by the build

~~~~none
usage: fx host-tool [--no-build] [--print] TOOLNAME [TOOL_ARGS...]

This looks for a tool named TOOLNAME in fx_host_tools.json first, then falls
back to tool_paths.json, and executes it with the provided TOOL_ARGS.
   --no-build       does not attempt to build the tool if it does not exist
   --print          print the tool path instead of executing it. TOOL_ARGS
                    is ignored, but build behaves the same.

If the tool is not registered in fx_host_tools.json or known to the GN build
graph, a proper message will be printed and the script fails.
This script is specially useful for other scripts, via fx-command-run,
although it can also be used directly by final users.

The tool will be built if host-tool is being run interactively or invoked by
an agent, otherwise an error will be produced if the tool is missing.

~~~~

[host-tool source code](https://cs.opensource.google/fuchsia/fuchsia/+/main:tools/devshell/host-tool)
