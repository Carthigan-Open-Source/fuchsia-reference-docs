
[TOC]

# fuchsia_partitions_configuration

Creates a partitions configuration.

## **ATTRIBUTES**

| Name  | Description | Type | Mandatory | Default |
| :------------- | :------------- | :------------- | :------------- | :------------- |
| name | A unique name for this target. | <a href="https://bazel.build/concepts/labels#target-names">Name</a> | required | - |
| bootstrap_partitions | Partitions that are only flashed in the "fuchsia" configuration. | <a href="https://bazel.build/rules/lib/toplevel/attr#label_list">Label List</a> | optional | `[]` |
| bootloader_partitions | List of bootloader partitions. | <a href="https://bazel.build/rules/lib/toplevel/attr#label_list">Label List</a> | optional | `[]` |
| partitions | List of non-bootloader partitions. | <a href="https://bazel.build/rules/lib/toplevel/attr#label_list">Label List</a> | optional | `[]` |
| hardware_revision | Name of the hardware that needs to assert before flashing images. | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | optional | `""` |
| product_matches | List of product names to match for flashing. | <a href="https://bazel.build/rules/lib/toplevel/attr#string_list">String List</a> | optional | `[]` |
| unlock_credentials | List of zip files containing the fastboot unlock credentials. | <a href="https://bazel.build/rules/lib/toplevel/attr#label_list">Label List</a> | optional | `[]` |
| ssh_key_upload_method | Optional configuration for uploading SSH keys during flash. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |

