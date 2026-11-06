
[TOC]

# fuchsia_component

Creates a Fuchsia component that can be added to a package.

## **PARAMETERS**


| Name  | Description | Default |
| :------------- | :------------- | :------------- |
| name | The target name. | - |
| manifest | The component manifest file.<br>This attribute can be a `fuchsia_component_manifest` target or a `.cml`<br>file. If a `.cml` file is provided it will be compiled into a `.cm` file.<br>If `component_name` is provided, the generated `.cm` file will<br>inherit that name. Otherwise, it will keep the same basename.<br><br>If you need to have more control over the compilation of the `.cm` file<br>we suggest you create a `fuchsia_component_manifest` target and pass<br>it to this rule. | - |
| moniker | The moniker to run the component under.<br>Defaults to "/core/ffx-laboratory:{COMPONENT_NAME}". | `"/core/ffx-laboratory:{COMPONENT_NAME}"` |
| component_name | The name of the component when `manifest` is a `.cml` file.<br>Defaults to the component manifest file's basename. Must not be set<br>when `manifest` is a `fuchsia_component_manifest` target. | `None` |
| deps | A list of targets that this component depends on. | `[]` |
| tags | Standard meaning. Defaults to `["manual"]`. | `["manual"]` |
| kwargs | Extra attributes to forward to the build rule. | - |



