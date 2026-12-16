
[TOC]

# fuchsia_devicetree_fragment

Defines a devicetree source file that can be included by other
devicetree files.

## **ATTRIBUTES**

| Name  | Description | Type | Mandatory | Default |
| :------------- | :------------- | :------------- | :------------- | :------------- |
| name | A unique name for this target. | <a href="https://bazel.build/concepts/labels#target-names">Name</a> | required | - |
| deps | Other Devicetree fragment targets referenced by this fragment | <a href="https://bazel.build/rules/lib/toplevel/attr#label_list">Label List</a> | optional | `[]` |
| source | Device tree source include file (.dtsi/.dtsi.S). Source<br>files that include C header files should end with the extension<br>`.dtsi.S` and it will be preprocessed by C compiler. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |

