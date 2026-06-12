
[TOC]

# fuchsia_ssh_key_upload_method_staged

Defines an OEM-staged SSH key upload method.

## **ATTRIBUTES**

| Name  | Description | Type | Mandatory | Default |
| :------------- | :------------- | :------------- | :------------- | :------------- |
| name | A unique name for this target. | <a href="https://bazel.build/concepts/labels#target-names">Name</a> | required | - |
| command | OEM command to execute after staging the SSH key. | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | required | - |

