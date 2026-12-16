
[TOC]

# fuchsia_ssh_key_upload_method_inline

Defines an inline SSH key upload method.

## **ATTRIBUTES**

| Name  | Description | Type | Mandatory | Default |
| :------------- | :------------- | :------------- | :------------- | :------------- |
| name | A unique name for this target. | <a href="https://bazel.build/concepts/labels#target-names">Name</a> | required | - |
| command_prefix | OEM command prefix for each data chunk. | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | required | - |
| command_max_length | Maximum command length in bytes. | <a href="https://bazel.build/rules/lib/toplevel/attr#int">Integer</a> | optional | `64` |
| init_command | Optional command to send once before chunks. | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | optional | `""` |
| finalize_command | Optional command to send after all chunks. | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | optional | `""` |

