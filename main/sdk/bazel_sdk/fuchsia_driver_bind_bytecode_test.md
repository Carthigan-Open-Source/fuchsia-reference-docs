
[TOC]

# fuchsia_driver_bind_bytecode_test



## **ATTRIBUTES**

| Name  | Description | Type | Mandatory | Default |
| :------------- | :------------- | :------------- | :------------- | :------------- |
| name | A unique name for this target. | <a href="https://bazel.build/concepts/labels#target-names">Name</a> | required | - |
| tests | Path to the test_spec file | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | required | - |
| rules | Path to the bind rules source file | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | required | - |
| deps | The list of libraries this library depends on | <a href="https://bazel.build/rules/lib/toplevel/attr#label_list">Label List</a> | optional | `[]` |

