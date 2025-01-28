
[TOC]

# fuchsia_hybrid_product_configuration

Combine in-tree packages with a prebuilt product config from out of tree for hybrid assembly

## **ATTRIBUTES**

| Name  | Description | Type | Mandatory | Default |
| :------------- | :------------- | :------------- | :------------- | :------------- |
| name | A unique name for this target. | <a href="https://bazel.build/concepts/labels#target-names">Name</a> | required | - |
| product_configuration | Prebuilt product config | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | required | - |
| packages | List of packages to replace. The packages are replace by their name. | <a href="https://bazel.build/rules/lib/toplevel/attr#label_list">Label List</a> | optional | `[]` |
| replace_packages | List of directories and packages to replace them with | <a href="https://bazel.build/rules/lib/toplevel/attr#label_keyed_string_dict">Label String Dict</a> | optional | `{}` |

