
[TOC]

# fuchsia_starnix_container

Declare a starnix container configuration.

## **ATTRIBUTES**

| Name  | Description | Type | Mandatory | Default |
| :------------- | :------------- | :------------- | :------------- | :------------- |
| name | A unique name for this target. | <a href="https://bazel.build/concepts/labels#target-names">Name</a> | required | - |
| package_name | Name of the starnix container package | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | optional | `""` |
| hals | Package names of HALs to include | <a href="https://bazel.build/rules/lib/toplevel/attr#string_list">String List</a> | optional | `[]` |
| base | Name of package containing base resources to include | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | required | - |
| skip_subpackages | Whether to skip including HALs as subpackages | <a href="https://bazel.build/rules/lib/toplevel/attr#bool">Boolean</a> | optional | `False` |
| system | Path to system image | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | required | - |
| vendor | Path to vendor image | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| product | Path to product image | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| system_ext | Path to system_ext image | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| ramdisk | Paths to ramdisk images | <a href="https://bazel.build/rules/lib/toplevel/attr#label_list">Label List</a> | optional | `[]` |
| system_file_overrides | List of file overrides | <a href="https://bazel.build/rules/lib/toplevel/attr#label_list">Label List</a> | optional | `[]` |
| fstab | Path to fstab | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| init | List of paths to extra init scripts | <a href="https://bazel.build/rules/lib/toplevel/attr#label_list">Label List</a> | optional | `[]` |

