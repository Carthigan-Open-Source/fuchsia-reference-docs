
[TOC]

# fuchsia_driver_component

Creates a Fuchsia component that can be registered as a driver.

See `fuchsia_component` for more information.


## **PARAMETERS**


| Name  | Description | Default |
| :------------- | :------------- | :------------- |
| name | The target name. | - |
| manifest | The component manifest file. | - |
| driver_lib | The shared library that will be registered with the driver manager.<br>This file will end up in /driver/&lt;lib_name&gt; and should match what is listed<br>in the manifest. See https://fuchsia.dev/fuchsia-src/concepts/components/v2/driver_runner<br>for more details. | - |
| bind_bytecode | The driver bind bytecode needed for binding the driver. | - |
| component_name | The name of the component. | `None` |
| deps | A list of targets that this component depends on. | `[]` |
| tags | Typical meaning in Bazel. By default this target is manual. | `["manual"]` |
| kwargs | Extra attributes to forward to the build rule. | - |



