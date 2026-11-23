
[TOC]

# fuchsia_hybrid_board_configuration

Combine in-tree board input bundles with a board from out-of-tree for hybrid assembly

## **ATTRIBUTES**

| Name  | Description | Type | Mandatory | Default |
| :------------- | :------------- | :------------- | :------------- | :------------- |
| name | A unique name for this target. | <a href="https://bazel.build/concepts/labels#target-names">Name</a> | required | - |
| board_configuration | Prebuilt board config | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | required | - |
| replacement_board_input_bundles | In-tree board containing input bundles to replace those in `board_configuration` | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| replacement_board_input_bundle_sets | Board input bundle sets to replace inside the board | <a href="https://bazel.build/rules/lib/toplevel/attr#label_list">Label List</a> | optional | `[]` |
| replacement_devicetree | Devicetree binary (.dtb) file | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| skip_zbi_size_check | Whether to skip checking that ZBI images fit within their partition size budgets for product bundles using this board. | <a href="https://bazel.build/rules/lib/toplevel/attr#bool">Boolean</a> | optional | `False` |

