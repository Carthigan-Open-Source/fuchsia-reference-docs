
[TOC]

# fuchsia_gen_android_starnix_container

Construct a starnix container that can include an Android system and HALs.

## **ATTRIBUTES**

| Name  | Description | Type | Mandatory | Default |
| :------------- | :------------- | :------------- | :------------- | :------------- |
| name | A unique name for this target. | <a href="https://bazel.build/concepts/labels#target-names">Name</a> | required | - |
| base | Path to package containing base resources to include | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | required | - |
| base_files | Files referenced by base package manifest | <a href="https://bazel.build/rules/lib/toplevel/attr#label_list">Label List</a> | optional | `[]` |
| package_name | Name of the starnix container package | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | optional | `""` |
| system | The Android system image | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | required | - |
| vendor | The Android vendor image | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| ramdisk | The ramdisk image | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| ramdisks | The set of ramdisk images | <a href="https://bazel.build/rules/lib/toplevel/attr#label_list">Label List</a> | optional | `[]` |
| hals | HALs to include in this container. List of fuchsia_prebuilt_package labels or far files | <a href="https://bazel.build/rules/lib/toplevel/attr#label_list">Label List</a> | optional | `[]` |
| skip_subpackages | Skip including HALs as subpackages. | <a href="https://bazel.build/rules/lib/toplevel/attr#bool">Boolean</a> | optional | `False` |

