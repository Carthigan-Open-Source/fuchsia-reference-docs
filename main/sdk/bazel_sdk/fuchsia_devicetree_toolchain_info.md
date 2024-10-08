
[TOC]

# fuchsia_devicetree_toolchain_info

Fuchsia devicetree toolchain info rule, to be passed to the native `toolchain`
rule. It provides information about dtc tools.

## **ATTRIBUTES**

| Name  | Description | Type | Mandatory | Default |
| :------------- | :------------- | :------------- | :------------- | :------------- |
| name | A unique name for this target. | <a href="https://bazel.build/concepts/labels#target-names">Name</a> | required | - |
| dtc | dtc tool executable. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | required | - |

