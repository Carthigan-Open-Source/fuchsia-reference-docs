
[TOC]

# fuchsia_package_size_check

Create a size report for a set of fuchsia packages.

## **ATTRIBUTES**

| Name  | Description | Type | Mandatory | Default |
| :------------- | :------------- | :------------- | :------------- | :------------- |
| name | A unique name for this target. | <a href="https://bazel.build/concepts/labels#target-names">Name</a> | required | - |
| size_report_name | The name to add to the size report for viewing in Gerrit. | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | required | - |
| packages | fuchsia_package targets to cover in the report. | <a href="https://bazel.build/rules/lib/toplevel/attr#label_list">Label List</a> | optional | `[]` |
| budget | Maximum number of bytes the packages can consume. | <a href="https://bazel.build/rules/lib/toplevel/attr#int">Integer</a> | required | - |
| creep_budget | Maximum number of bytes the packages can grow without a warning. | <a href="https://bazel.build/rules/lib/toplevel/attr#int">Integer</a> | required | - |

