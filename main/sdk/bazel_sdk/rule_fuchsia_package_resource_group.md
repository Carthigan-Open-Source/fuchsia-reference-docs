
[TOC]

# fuchsia_package_resource_group

Declares a group of resources to be included in a Fuchsia package.

## **ATTRIBUTES**

| Name  | Description | Type | Mandatory | Default |
| :------------- | :------------- | :------------- | :------------- | :------------- |
| name | A unique name for this target. | <a href="https://bazel.build/concepts/labels#target-names">Name</a> | required | - |
| srcs | The resource to include in the package. | <a href="https://bazel.build/rules/lib/toplevel/attr#label_list">Label List</a> | required | - |
| dest | The path where this will be installed in the package. | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | required | - |
| strip_prefix | A path to remove from the srcs | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | optional | `""` |
| basename_only | The dir will be removed from srcs attribute, and installed in dest + basename | <a href="https://bazel.build/rules/lib/toplevel/attr#bool">Boolean</a> | optional | `False` |

