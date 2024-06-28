
[TOC]

# fuchsia_legacy_bundle

Declares a target to wrap a prebuilt legacy Assembly Input Bundle (AIB).

## **ATTRIBUTES**

| Name  | Description | Type | Mandatory | Default |
| :------------- | :------------- | :------------- | :------------- | :------------- |
| name | A unique name for this target. | <a href="https://bazel.build/concepts/labels#target-names">Name</a> | required | - |
| directory | The directory of the prebuilt legacy bundle. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| files | A filegroup including all files of this prebuilt AIB. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | required | - |

