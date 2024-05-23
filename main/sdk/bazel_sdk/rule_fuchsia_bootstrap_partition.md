
[TOC]

# fuchsia_bootstrap_partition

Define a partition mapping from partition to image.

## **ATTRIBUTES**

| Name  | Description | Type | Mandatory | Default |
| :------------- | :------------- | :------------- | :------------- | :------------- |
| name | A unique name for this target. | <a href="https://bazel.build/concepts/labels#target-names">Name</a> | required | - |
| partition_name | Name of the partition. | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | required | - |
| image | The bootstrap image file. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | required | - |
| condition_variable | Variable part of the condition that needs to be met before flash. | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | optional | `""` |
| condition_value | Value part of the condition that needs to be met before flash. | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | optional | `""` |

