
[TOC]

# fuchsia_licenses_notice

Produces a licenses notice text file from the given SPDX file.

## **ATTRIBUTES**

| Name  | Description | Type | Mandatory | Default |
| :------------- | :------------- | :------------- | :------------- | :------------- |
| name | A unique name for this target. | <a href="https://bazel.build/concepts/labels#target-names">Name</a> | required | - |
| spdx_input | The target to aggregate the licenses from. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | required | - |
| classifications | A json file containing the classification output of<br>the `fuchsia_licenses_classification` rule. When present,"<br>post-classification information such as public source mirrors"<br>are added to the generated notice. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |

