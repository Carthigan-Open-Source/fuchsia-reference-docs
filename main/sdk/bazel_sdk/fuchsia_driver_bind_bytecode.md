
[TOC]

# fuchsia_driver_bind_bytecode



## **ATTRIBUTES**

| Name  | Description | Type | Mandatory | Default |
| :------------- | :------------- | :------------- | :------------- | :------------- |
| name | A unique name for this target. | <a href="https://bazel.build/concepts/labels#target-names">Name</a> | required | - |
| output | - | <a href="https://bazel.build/rules/lib/toplevel/attr#output">Output</a> | required | - |
| rules | Path to the bind rules source file | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | required | - |
| deps | The list of libraries this library depends on | <a href="https://bazel.build/rules/lib/toplevel/attr#label_list">Label List</a> | optional | `[]` |

