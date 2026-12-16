
[TOC]

# fuchsia_licenses_collection

Collects all licenses in the transitive closure of `root_target`,
while making sure that all prebuilts and third-party dependencies
have associated licenses. Tool dependencies are ignored.

## **ATTRIBUTES**

| Name  | Description | Type | Mandatory | Default |
| :------------- | :------------- | :------------- | :------------- | :------------- |
| name | A unique name for this target. | <a href="https://bazel.build/concepts/labels#target-names">Name</a> | required | - |
| root_target | The target to collect the licenses from, including its transitive dependencies. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | required | - |

