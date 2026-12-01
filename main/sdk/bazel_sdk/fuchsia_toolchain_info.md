
[TOC]

# fuchsia_toolchain_info

Defines a Fuchsia toolchain info target.

## **PARAMETERS**


| Name  | Description | Default |
| :------------- | :------------- | :------------- |
| name | The target name. | - |
| exec_cpu | The exec cpu configuration (for example, `"x64"` or `"arm64"`). | - |
| ffx_tools | Available `ffx_tools` target labels from `sdk_constants.ffx_tools`.<br>For each supported subtool present in `ffx_tools`, populates the<br>corresponding `ffx_&lt;tool&gt;`, `ffx_&lt;tool&gt;_fho_meta`, and<br>`ffx_&lt;tool&gt;_manifest` attributes unless explicitly provided. | `[]` |
| kwargs | Additional attributes passed to `_fuchsia_toolchain_info`. | - |



