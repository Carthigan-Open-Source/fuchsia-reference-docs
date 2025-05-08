
[TOC]

# fuchsia_prebuilt_product_configuration_extract_package

Extract a package from a prebuilt product config

## **ATTRIBUTES**

| Name  | Description | Type | Mandatory | Default |
| :------------- | :------------- | :------------- | :------------- | :------------- |
| name | A unique name for this target. | <a href="https://bazel.build/concepts/labels#target-names">Name</a> | required | - |
| product_configuration | Prebuilt product config | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | required | - |
| package_name | Name of the package to extract | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | required | - |

