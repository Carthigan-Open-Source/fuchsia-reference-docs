
[TOC]

# fuchsia_bootloader_partition

Define a partition mapping from partition to image.

## **ATTRIBUTES**

| Name  | Description | Type | Mandatory | Default |
| :------------- | :------------- | :------------- | :------------- | :------------- |
| name | A unique name for this target. | <a href="https://bazel.build/concepts/labels#target-names">Name</a> | required | - |
| partition_name | Name of the partition. | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | required | - |
| image | The bootloader image file. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | required | - |
| type | The firmware type provided to the update system.<br>This value is a unique identifier for a partition known by the paver driver. | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | required | - |

