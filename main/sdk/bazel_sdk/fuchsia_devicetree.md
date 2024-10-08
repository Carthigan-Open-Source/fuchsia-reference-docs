
[TOC]

# fuchsia_devicetree

Defines a devicetree to be built into a devicetree blob.

## **ATTRIBUTES**

| Name  | Description | Type | Mandatory | Default |
| :------------- | :------------- | :------------- | :------------- | :------------- |
| name | A unique name for this target. | <a href="https://bazel.build/concepts/labels#target-names">Name</a> | required | - |
| deps | Other Devicetree fragment targets referenced by this fragment | <a href="https://bazel.build/rules/lib/toplevel/attr#label_list">Label List</a> | optional | `[]` |
| source | Device tree source file (.dts/.dts.S). Source file that<br>include C header files should end with the extension `.dts.S` and it<br>will be preprocessed by C compiler before invoking the devicetree<br>compiler. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| dtcflags | Flags to be passed to dtc compiler | <a href="https://bazel.build/rules/lib/toplevel/attr#string_list">String List</a> | optional | `[]` |

