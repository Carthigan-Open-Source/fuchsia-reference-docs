
[TOC]

# fuchsia_board_input_bundle_set

Generates a board input bundle set.

## **ATTRIBUTES**

| Name  | Description | Type | Mandatory | Default |
| :------------- | :------------- | :------------- | :------------- | :------------- |
| name | A unique name for this target. | <a href="https://bazel.build/concepts/labels#target-names">Name</a> | required | - |
| board_input_bundles | The board input bundles to include in the set. | <a href="https://bazel.build/rules/lib/toplevel/attr#label_list">Label List</a> | optional | `[]` |
| version | Release version string | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | optional | `"__unset"` |
| version_file | Path to a file containing the current release version. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| repo | Name of the release repository. Overrides _release_repository_flag when set. | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | optional | `""` |

