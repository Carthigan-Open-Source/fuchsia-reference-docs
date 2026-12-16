
[TOC]

# fuchsia_licenses_spdx

Produces a licenses spdx file for the given target.

This rule generates a licenses SPDX json file for all
@rules_license://rules:license declarations that the given
target depends on.

The SPDX json conforms with:
https://github.com/spdx/spdx-spec/blob/master/schemas/spdx-schema.json

## **ATTRIBUTES**

| Name  | Description | Type | Mandatory | Default |
| :------------- | :------------- | :------------- | :------------- | :------------- |
| name | A unique name for this target. | <a href="https://bazel.build/concepts/labels#target-names">Name</a> | required | - |
| target | The target to aggregate the licenses from. DEPRECATED: Use `licenses` instead | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| licenses | The licenses information. Point to a fuchsia_licenses_collection rule. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| root_package_name | The name of the SPDX root package.<br>If absent, the target's name is used instead. | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | optional | `""` |
| root_package_homepage | The homepage of the SPDX root package. | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | optional | `""` |
| document_namespace | A unique namespace url for the SPDX references in the doc | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | required | - |
| licenses_cross_refs_base_url | Base URL for license paths that are local files | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | required | - |

