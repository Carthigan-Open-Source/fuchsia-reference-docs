
[TOC]

# fuchsia_bind_library



## **ATTRIBUTES**

| Name  | Description | Type | Mandatory | Default |
| :------------- | :------------- | :------------- | :------------- | :------------- |
| name | A unique name for this target. | <a href="https://bazel.build/concepts/labels#target-names">Name</a> | required | - |
| srcs | The list of bind library source files | <a href="https://bazel.build/rules/lib/toplevel/attr#label_list">Label List</a> | required | - |
| deps | The list of bind libraries this library depends on | <a href="https://bazel.build/rules/lib/toplevel/attr#label_list">Label List</a> | optional | `[]` |

