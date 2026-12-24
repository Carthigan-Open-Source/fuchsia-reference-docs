
[TOC]

# fuchsia_package_resource_group

Declares a group of resources to be included in a Fuchsia package.

Compiled binaries and libraries cannot be packaged as resources; use
`fx_packaged_binary()` instead.

Installing directly into `bin/` is disallowed unless
`allow_binary_output_dir = True` (intended only for non-ELF files like shell
scripts).

## **ATTRIBUTES**

| Name  | Description | Type | Mandatory | Default |
| :------------- | :------------- | :------------- | :------------- | :------------- |
| name | A unique name for this target. | <a href="https://bazel.build/concepts/labels#target-names">Name</a> | required | - |
| srcs | The resource to include in the package. | <a href="https://bazel.build/rules/lib/toplevel/attr#label_list">Label List</a> | required | - |
| dest | The path where this will be installed in the package. Cannot start with `bin/` unless `allow_binary_output_dir` is True. | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | required | - |
| strip_prefix | A path to remove from the srcs | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | optional | `""` |
| basename_only | The dir will be removed from srcs attribute, and installed in dest + basename | <a href="https://bazel.build/rules/lib/toplevel/attr#bool">Boolean</a> | optional | `False` |
| allow_binary_output_dir | Whether to allow installing non-ELF files (such as shell scripts) into `bin/`. | <a href="https://bazel.build/rules/lib/toplevel/attr#bool">Boolean</a> | optional | `False` |
| data_deps | Additional resource targets to include in the package when this resource group is included. | <a href="https://bazel.build/rules/lib/toplevel/attr#label_list">Label List</a> | optional | `[]` |
| validations | Validation targets whose actions run whenever this resource group is built.<br><br>Default outputs (`DefaultInfo.files`) and any `_validation` output group<br>from each listed target are attached to this target's `_validation` output<br>group, so Bazel executes them whenever this resource group or a package<br>containing it is built without packaging their outputs. | <a href="https://bazel.build/rules/lib/toplevel/attr#label_list">Label List</a> | optional | `[]` |

