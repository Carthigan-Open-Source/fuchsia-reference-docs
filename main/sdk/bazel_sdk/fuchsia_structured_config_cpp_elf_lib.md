
[TOC]

# fuchsia_structured_config_cpp_elf_lib

Defines a C++ configuration client library for a Fuchsia ELF component.

## **PARAMETERS**


| Name  | Description | Default |
| :------------- | :------------- | :------------- |
| name | Target name. Required. | - |
| cm_label | Target that generates the component manifest. Required. | - |
| namespace | Namespace used by the generated C++ library.<br>If not specified, the target name is used. | `""` |
| fidl_library_name | Name of the generated FIDL library.<br>If not specified, the default (cf.sc.internal) is used. | `"cf.sc.internal"` |
| target_compatible_with | Typical bazel semantic. | `[]` |
| tags | Typical bazel semantic. | `["manual"]` |
| kwargs | Additional common bazel kwargs to forward to all rules. | - |



