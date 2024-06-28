
[TOC]

# fuchsia_prebuilt_partitions_configuration

Instantiates a prebuilt partitions configuration.

## **ATTRIBUTES**

| Name  | Description | Type | Mandatory | Default |
| :------------- | :------------- | :------------- | :------------- | :------------- |
| name | A unique name for this target. | <a href="https://bazel.build/concepts/labels#target-names">Name</a> | required | - |
| files | A filegroup target capturing all prebuilt partition config artifacts. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | required | - |
| partitions_config | For manually specifying the prebuilt partition config file.<br>This file must be present within `files` as well. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |

