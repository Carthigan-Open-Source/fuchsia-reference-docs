
[TOC]

# fuchsia_licenses_classification

Produces a json file with license classification output.

The [name].json has the following schema:

```
{
    // Dictionary of license_ids : lists of classifcations
    "[license_id]":
        [
            // list of named classsifications
            {
                "name": str,
                "confidence": float,
                "start_line": int,
                "end_line": int,
            },
            ...
        ],
    ,
    ...
}
```

## **ATTRIBUTES**

| Name  | Description | Type | Mandatory | Default |
| :------------- | :------------- | :------------- | :------------- | :------------- |
| name | A unique name for this target. | <a href="https://bazel.build/concepts/labels#target-names">Name</a> | required | - |
| spdx_input | The target to aggregate the licenses from. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | required | - |
| identify_license | The location of the 'identify_license' tool from<br>https://github.com/google/licenseclassifier/tree/main/tools/identify_license<br>or a program with a similar I/O. Different organizations should configure<br>and build identify_license to match their organization OSS compliance policies. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | required | - |
| policy_override_rules | Condition override rule files | <a href="https://bazel.build/rules/lib/toplevel/attr#label_list">Label List</a> | optional | `[]` |
| default_condition | The default condition for unmapped or unidentified licenses | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | optional | `""` |
| default_is_project_shipped | Whether by default OSS projects are shipped | <a href="https://bazel.build/rules/lib/toplevel/attr#bool">Boolean</a> | optional | `True` |
| default_is_notice_shipped | Whether by default OSS notices are shipped | <a href="https://bazel.build/rules/lib/toplevel/attr#bool">Boolean</a> | optional | `True` |
| default_is_source_code_shipped | Whether by default OSS source code is shipped | <a href="https://bazel.build/rules/lib/toplevel/attr#bool">Boolean</a> | optional | `False` |
| allowed_conditions | List of allowed conditions. | <a href="https://bazel.build/rules/lib/toplevel/attr#string_list">String List</a> | optional | `[]` |
| conditions_requiring_shipped_notice | Only licenses with the any of the given condition will be shipped as notices. | <a href="https://bazel.build/rules/lib/toplevel/attr#string_list">String List</a> | optional | `[]` |
| fail_on_disallowed_conditions | The rule will fail if identified licenses map to disallowed conditions. | <a href="https://bazel.build/rules/lib/toplevel/attr#bool">Boolean</a> | optional | `True` |
| failure_message_preamble | A text file that contains a failure message preamble.<br>The message will be pre-pended to the standard generated failure message,<br>allowing downstream customers to provide project specific instructions, such<br>as documentation or persons of contact. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |

