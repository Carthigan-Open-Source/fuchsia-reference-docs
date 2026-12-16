
[TOC]

# fuchsia_partition

Define a partition mapping from partition to image.

## **ATTRIBUTES**

| Name  | Description | Type | Mandatory | Default |
| :------------- | :------------- | :------------- | :------------- | :------------- |
| name | A unique name for this target. | <a href="https://bazel.build/concepts/labels#target-names">Name</a> | required | - |
| partition_name | Name of the partition | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | required | - |
| slot | The slot of the partition | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | optional | `""` |
| size_kib | The size of the partition in kibibytes | <a href="https://bazel.build/rules/lib/toplevel/attr#int">Integer</a> | optional | `0` |
| type | Type of this partition | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | required | - |

