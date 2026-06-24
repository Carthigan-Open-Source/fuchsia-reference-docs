
[TOC]

# fuchsia_update_package

Declares a Fuchsia update package.

## **ATTRIBUTES**

| Name  | Description | Type | Mandatory | Default |
| :------------- | :------------- | :------------- | :------------- | :------------- |
| name | A unique name for this target. | <a href="https://bazel.build/concepts/labels#target-names">Name</a> | required | - |
| main | fuchsia product to put in slot A. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| recovery | fuchsia product to put in slot R. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| board_name | Name of the board this update package runs on. E.g. x64.<br>This attribute is currently unused but is kept for a soft transition. | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | optional | `""` |
| partitions_config | Partitions config to use. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | required | - |
| update_version_file | Version file needed to create update package. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | required | - |
| update_epoch | Epoch needed to create update package. | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | required | - |

