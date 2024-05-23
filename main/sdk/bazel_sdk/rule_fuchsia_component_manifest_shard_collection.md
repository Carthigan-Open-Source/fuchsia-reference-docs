
[TOC]

# fuchsia_component_manifest_shard_collection

Encapsulates a collection of component manifests and their include paths.

This rule is not intended to be used directly. Rather, it should be added to the
fuchsia sdk toolchain to be added as implicity dependencies for all manifests.

## **ATTRIBUTES**

| Name  | Description | Type | Mandatory | Default |
| :------------- | :------------- | :------------- | :------------- | :------------- |
| name | A unique name for this target. | <a href="https://bazel.build/concepts/labels#target-names">Name</a> | required | - |
| deps | A list of component manifest shard targets to collect. | <a href="https://bazel.build/rules/lib/toplevel/attr#label_list">Label List</a> | optional | `[]` |

