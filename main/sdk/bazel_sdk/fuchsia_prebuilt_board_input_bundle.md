
[TOC]

# fuchsia_prebuilt_board_input_bundle

Defines a Board Input Bundle based on preexisting BIB files.

## **ATTRIBUTES**

| Name  | Description | Type | Mandatory | Default |
| :------------- | :------------- | :------------- | :------------- | :------------- |
| name | A unique name for this target. | <a href="https://bazel.build/concepts/labels#target-names">Name</a> | required | - |
| config | For manually specifying the Board Input Bundle config file.<br>This file must be present within `files` as well. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| files | All files belonging to the Board Input Bundles | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | required | - |

