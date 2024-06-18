
[TOC]

# fuchsia_prebuilt_partitions_configuration

Instantiates a prebuilt partitions configuration.

## **ATTRIBUTES**

| Name  | Description | Type | Mandatory | Default |
| :------------- | :------------- | :------------- | :------------- | :------------- |
| name | A unique name for this target. | <a href="https://bazel.build/concepts/labels#target-names">Name</a> | required | - |
| srcs | A filegroup target capturing all prebuilt partition config artifacts. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | required | - |
| partitions_config | Relative path of prebuilt partition config file. Must be present within `srcs` as well. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | required | - |

