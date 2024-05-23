
[TOC]

# fuchsia_elf_sizes

Create a ELF sizes summary file for a Fuchsia product.

## **ATTRIBUTES**

| Name  | Description | Type | Mandatory | Default |
| :------------- | :------------- | :------------- | :------------- | :------------- |
| name | A unique name for this target. | <a href="https://bazel.build/concepts/labels#target-names">Name</a> | required | - |
| product | The fuchsia product to check the size of. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |

