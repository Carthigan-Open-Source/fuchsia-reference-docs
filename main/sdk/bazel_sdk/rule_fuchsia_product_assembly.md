
[TOC]

# fuchsia_product_assembly

Declares a target to product a fully-configured list of artifacts that make up a product.

## **ATTRIBUTES**

| Name  | Description | Type | Mandatory | Default |
| :------------- | :------------- | :------------- | :------------- | :------------- |
| name | A unique name for this target. | <a href="https://bazel.build/concepts/labels#target-names">Name</a> | required | - |
| product_config | Product configuration used to assemble this product. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | required | - |
| board_config | Board configuration used to assemble this product. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | required | - |
| package_mode | Mode indicating where to place packages. | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | optional | `""` |
| legacy_bundle | Legacy AIB for this product. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| platform_artifacts | Platform artifacts to use for this product. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | required | - |
| package_validation | Whether package validation errors should be treated as<br>errors or warnings. Ignoring validation errors may lead to a buggy<br>or nonfunctional product! | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | optional | `"error"` |

