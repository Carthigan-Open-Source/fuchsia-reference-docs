
[TOC]

# fuchsia_board_configuration

A board configuration that takes a dict for the filesystems config.

## **PARAMETERS**


| Name  | Description | Default |
| :------------- | :------------- | :------------- |
| name | The target name. | - |
| filesystems | A dict for the filesystems config. | `{}` |
| platform | A dict for the platform config. | `{}` |
| kernel | A dict for the kernel config. | `{}` |
| hardware_info | A dict for the hardware info. | `{}` |
| arch | Optional CPU architecture of the board ("x64", "arm64" or<br>"riscv64"). When set, the board is only compatible with that CPU,<br>and so are all targets that depend on it. When unset, the<br>architecture is taken from the target platform. | `None` |
| target_compatible_with | The usual Bazel meaning. Combined with the<br>restriction from `arch`, if set. | `None` |
| kwargs | Other attributes of the underlying rule. | - |



