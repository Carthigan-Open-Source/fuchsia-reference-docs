
[TOC]

# fuchsia_platform_artifacts

Wraps a directory of prebuilt platform artifacts.

## **ATTRIBUTES**

| Name  | Description | Type | Mandatory | Default |
| :------------- | :------------- | :------------- | :------------- | :------------- |
| name | A unique name for this target. | <a href="https://bazel.build/concepts/labels#target-names">Name</a> | required | - |
| directory | The directory of prebuilt platform artifacts. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| files | A filegroup including all files of this prebuilt AIB. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | required | - |

