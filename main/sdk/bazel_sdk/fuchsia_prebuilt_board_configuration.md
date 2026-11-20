
[TOC]

# fuchsia_prebuilt_board_configuration

A board configuration that has been prebuilt and exists in a specific folder.

## **PARAMETERS**


| Name  | Description | Default |
| :------------- | :------------- | :------------- |
| directory | Deprecated alias for `files`. | `None` |
| arch | Optional CPU architecture of the board ("x64", "arm64" or<br>"riscv64"). When set, the board is only compatible with that CPU,<br>and so are all targets that depend on it. | `None` |
| target_compatible_with | The usual Bazel meaning. Combined with the<br>restriction from `arch`, if set. | `None` |
| kwargs | Other attributes of the underlying rule, such as `name`<br>and `files`. | - |



