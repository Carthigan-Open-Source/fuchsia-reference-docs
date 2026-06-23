
[TOC]

# fuchsia_test_component

Creates a Fuchsia component that can be added to a test package.

See `fuchsia_component` for more information.


## **PARAMETERS**


| Name  | Description | Default |
| :------------- | :------------- | :------------- |
| name | The target name. | - |
| manifest | The component manifest file. | - |
| component_name | The name of the component. | `None` |
| deps | A list of targets that this component depends on. | `[]` |
| tags | Typical meaning in Bazel. By default this target is manual. | `["manual"]` |
| kwargs | Extra attributes to forward to the build rule. | - |



