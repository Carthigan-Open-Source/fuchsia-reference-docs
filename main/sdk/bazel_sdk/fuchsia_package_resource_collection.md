
[TOC]

# fuchsia_package_resource_collection

Declares a collection of resources to be included in a Fuchsia package.

## **ATTRIBUTES**

| Name  | Description | Type | Mandatory | Default |
| :------------- | :------------- | :------------- | :------------- | :------------- |
| name | A unique name for this target. | <a href="https://bazel.build/concepts/labels#target-names">Name</a> | required | - |
| resources | The resources to include in the package. | <a href="https://bazel.build/rules/lib/toplevel/attr#label_list">Label List</a> | required | - |

