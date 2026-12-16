
[TOC]

# fuchsia_unstripped_binary

A rule that provides FuchsiaUnstrippedBinaryInfo wrapping the given files.

## **ATTRIBUTES**

| Name  | Description | Type | Mandatory | Default |
| :------------- | :------------- | :------------- | :------------- | :------------- |
| name | A unique name for this target. | <a href="https://bazel.build/concepts/labels#target-names">Name</a> | required | - |
| dest | Installation location in Fuchsia package for the stripped binary. | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | required | - |
| unstripped_file | Unstripped ELF binary file | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | required | - |
| stripped_file | Optional stripped ELF binary file, if available as prebuilt. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| source_search_root | Optional label to source directory or file inside source directory. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |

