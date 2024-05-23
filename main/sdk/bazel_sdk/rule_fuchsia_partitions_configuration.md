
[TOC]

# fuchsia_partitions_configuration

Creates a partitions configuration.

## **ATTRIBUTES**

| Name  | Description | Type | Mandatory | Default |
| :------------- | :------------- | :------------- | :------------- | :------------- |
| name | A unique name for this target. | <a href="https://bazel.build/concepts/labels#target-names">Name</a> | required | - |
| partition_config | Relative path of built partition config file. If this file isprovided we will skip building it. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| bootstrap_partitions | Partitions that are only flashed in the "fuchsia" configuration. | <a href="https://bazel.build/rules/lib/toplevel/attr#label_list">Label List</a> | optional | `[]` |
| bootloader_partitions | List of bootloader partitions. | <a href="https://bazel.build/rules/lib/toplevel/attr#label_list">Label List</a> | optional | `[]` |
| partitions | List of non-bootloader partitions. | <a href="https://bazel.build/rules/lib/toplevel/attr#label_list">Label List</a> | optional | `[]` |
| hardware_revision | Name of the hardware that needs to assert before flashing images. | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | optional | `""` |
| unlock_credentials | List of zip files containing the fastboot unlock credentials. | <a href="https://bazel.build/rules/lib/toplevel/attr#label_list">Label List</a> | optional | `[]` |

