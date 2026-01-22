
[TOC]

# fuchsia_starnix_container

Declare a starnix container configuration.

## **ATTRIBUTES**

| Name  | Description | Type | Mandatory | Default |
| :------------- | :------------- | :------------- | :------------- | :------------- |
| name | A unique name for this target. | <a href="https://bazel.build/concepts/labels#target-names">Name</a> | required | - |
| package_name | Name of the starnix container package | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | optional | `""` |
| hals | List of HAL packages | <a href="https://bazel.build/rules/lib/toplevel/attr#label_list">Label List</a> | optional | `[]` |
| skip_subpackages | Whether to skip including HALs as subpackages | <a href="https://bazel.build/rules/lib/toplevel/attr#bool">Boolean</a> | optional | `False` |
| system | Path to system image | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | required | - |
| vendor | Path to vendor image | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| ramdisk | Path to ramdisk image | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| fstab | Path to fstab | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| init | List of paths to extra init scripts | <a href="https://bazel.build/rules/lib/toplevel/attr#label_list">Label List</a> | optional | `[]` |

