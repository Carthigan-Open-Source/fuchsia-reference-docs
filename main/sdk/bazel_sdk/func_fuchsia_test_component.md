
[TOC]

# fuchsia_test_component

Creates a Fuchsia component that can be added to a test package.

## **PARAMETERS**


| Name  | Description | Default |
| :------------- | :------------- | :------------- |
| name | The target name. | - |
| manifest | The component manifest file. | - |
| deps | A list of targets that this component depends on. | `[]` |
| tags | Typical meaning in Bazel. By default this target is manual. | `["manual"]` |
| kwargs | Extra attributes to forward to the build rule. | - |



