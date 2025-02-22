
[TOC]

# fuchsia_licenses_preprocess

Preprocess a license SPDX file.

## **ATTRIBUTES**

| Name  | Description | Type | Mandatory | Default |
| :------------- | :------------- | :------------- | :------------- | :------------- |
| name | A unique name for this target. | <a href="https://bazel.build/concepts/labels#target-names">Name</a> | required | - |
| input | The input licenses.spdx.json file | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | required | - |
| output | The output licenses.spdx.json file | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | required | - |
| license_id | The name of the license ID in the SPDX file. | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | optional | `""` |
| spdx_id | The ID of the SPDX package in the SPDX file. | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | optional | `""` |
| project_name | The name of the SPDX package in the SPDX file. | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | optional | `""` |
| cut_after | The string pattern where the license text should be cut. | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | optional | `""` |
| cut_entirely | Flag instructing whether the entire license with ID 'license_id' should be removed. | <a href="https://bazel.build/rules/lib/toplevel/attr#bool">Boolean</a> | optional | `False` |
| exit_on_failure | Whether or not to fail the build if the given<br>license_id or pattern is not found in the given SPDX file. | <a href="https://bazel.build/rules/lib/toplevel/attr#bool">Boolean</a> | optional | `False` |

