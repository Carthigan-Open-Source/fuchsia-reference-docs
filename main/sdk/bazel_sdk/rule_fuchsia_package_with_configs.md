
[TOC]

# fuchsia_package_with_configs

Declares a target to attach configs to package for assembly.

## **ATTRIBUTES**

| Name  | Description | Type | Mandatory | Default |
| :------------- | :------------- | :------------- | :------------- | :------------- |
| name | A unique name for this target. | <a href="https://bazel.build/concepts/labels#target-names">Name</a> | required | - |
| package | The package to attach configs to. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | required | - |
| configs | Config-datas that are attached to the package. It's a dictionary of source files to destination string. | <a href="https://bazel.build/rules/lib/toplevel/attr#label_keyed_string_dict">Label String Dict</a> | optional | `{}` |

