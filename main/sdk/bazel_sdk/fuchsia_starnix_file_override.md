
[TOC]

# fuchsia_starnix_file_override

Define a file override in a starnix container.

## **ATTRIBUTES**

| Name  | Description | Type | Mandatory | Default |
| :------------- | :------------- | :------------- | :------------- | :------------- |
| name | A unique name for this target. | <a href="https://bazel.build/concepts/labels#target-names">Name</a> | required | - |
| src | Source file to use as override | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | required | - |
| dst | Destination path in system image | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | required | - |

