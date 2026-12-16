
[TOC]

# fuchsia_product_input_bundle

Generates a product input bundle.

## **ATTRIBUTES**

| Name  | Description | Type | Mandatory | Default |
| :------------- | :------------- | :------------- | :------------- | :------------- |
| name | A unique name for this target. | <a href="https://bazel.build/concepts/labels#target-names">Name</a> | required | - |
| base_packages | Base packages to include in the product. | <a href="https://bazel.build/rules/lib/toplevel/attr#label_list">Label List</a> | optional | `[]` |
| cache_packages | Cache packages to include in the product. | <a href="https://bazel.build/rules/lib/toplevel/attr#label_list">Label List</a> | optional | `[]` |
| flexible_packages | Flexible packages to include in the product. | <a href="https://bazel.build/rules/lib/toplevel/attr#label_list">Label List</a> | optional | `[]` |
| packages_for_product_config | Packages that will only be included if they are referenced by the product config. | <a href="https://bazel.build/rules/lib/toplevel/attr#label_list">Label List</a> | optional | `[]` |
| version | Release version string | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | optional | `"__unset"` |
| version_file | Path to a file containing the current release version. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| repo | Name of the release repository. Overrides _release_repository_flag when set. | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | optional | `""` |

