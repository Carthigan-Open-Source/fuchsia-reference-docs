
[TOC]

# fuchsia_product

Assembles a Fuchsia product and creates its system images.

## **PARAMETERS**


| Name  | Description | Default |
| :------------- | :------------- | :------------- |
| name | Name of the product target. | - |
| board_config | Board configuration used to assemble this product. | - |
| product_config | Product configuration used to assemble this product. | - |
| platform_artifacts | Platform artifacts to use for this product.<br>Required. | `None` |
| package_validation | Whether package validation errors are treated as<br>"error" (the default) or "warning". | `None` |
| visibility | Visibility of the `name` target. The internal<br>`&lt;name&gt;_product_assembly` target is always private. | `None` |
| kwargs | Common Bazel rule attributes (e.g. `testonly`, `tags`,<br>`target_compatible_with`), applied to both the `name` target and<br>the internal `&lt;name&gt;_product_assembly` target. | - |



