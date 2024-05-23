
[TOC]

# fuchsia_size_report_aggregator

Declares a target for creating an aggregated size report.

## **ATTRIBUTES**

| Name  | Description | Type | Mandatory | Default |
| :------------- | :------------- | :------------- | :------------- | :------------- |
| name | A unique name for this target. | <a href="https://bazel.build/concepts/labels#target-names">Name</a> | required | - |
| size_reports | size reports that needs to be aggregated. | <a href="https://bazel.build/rules/lib/toplevel/attr#label_list">Label List</a> | required | - |

