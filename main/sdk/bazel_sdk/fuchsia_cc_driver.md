
[TOC]

# fuchsia_cc_driver

Creates a binary driver which targets Fuchsia.

Wraps a cc_binary rule and provides appropriate defaults.

This method currently just simply ensures that libc++ is statically linked.
In the future it will ensure drivers are correctly versioned and carry the
appropriate package resources.


## **PARAMETERS**


| Name  | Description | Default |
| :------------- | :------------- | :------------- |
| name | the target name | - |
| srcs | the sources to include in the driver. | `[]` |
| output_name | (optional) the name of the .so to build. If excluded will default to lib&lt;name&gt;.so | `None` |
| deps | The deps for the driver | `[]` |
| kwargs | The arguments to forward to cc_binary | - |



