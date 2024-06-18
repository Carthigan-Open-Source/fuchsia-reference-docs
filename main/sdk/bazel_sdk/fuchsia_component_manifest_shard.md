
[TOC]

# fuchsia_component_manifest_shard

Encapsulates a component manifest shard from a input file.

## **ATTRIBUTES**

| Name  | Description | Type | Mandatory | Default |
| :------------- | :------------- | :------------- | :------------- | :------------- |
| name | A unique name for this target. | <a href="https://bazel.build/concepts/labels#target-names">Name</a> | required | - |
| include_path | Base path of the shard, used in includepath argument of cmc compile | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | required | - |
| src | The component manifest shard | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |

