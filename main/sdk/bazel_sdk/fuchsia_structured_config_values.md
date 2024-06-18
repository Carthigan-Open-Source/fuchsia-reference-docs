
[TOC]

# fuchsia_structured_config_values

Defines a configuration value file for a Fuchsia component.

## **PARAMETERS**


| Name  | Description | Default |
| :------------- | :------------- | :------------- |
| name | Target name. Required. | - |
| cm_label | Target that generates the component manifest. Required. | - |
| values | a starlark dictionary containing literal values for the generated file.<br>This must not be set if using `values_source`. | `None` |
| values_source | The JSON5 file containing the concrete values for the generated file.<br>This must not be set if using `values`. | `None` |
| component_name | The basename of the component manifest within the package's meta/ dir. | `""` |
| cvf_output_name | The name of the cvf file that is being produced. | `""` |



