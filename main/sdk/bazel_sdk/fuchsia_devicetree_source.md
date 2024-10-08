
[TOC]

# fuchsia_devicetree_source

Defines a devicetree blob decompiler. This is mostly used for
devicetree binary validation.

## **ATTRIBUTES**

| Name  | Description | Type | Mandatory | Default |
| :------------- | :------------- | :------------- | :------------- | :------------- |
| name | A unique name for this target. | <a href="https://bazel.build/concepts/labels#target-names">Name</a> | required | - |
| source | Device tree blob file to be decompiled. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| dtcflags | Flags to be passed to dtc compiler | <a href="https://bazel.build/rules/lib/toplevel/attr#string_list">String List</a> | optional | `[]` |

