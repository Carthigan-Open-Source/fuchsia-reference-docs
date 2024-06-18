
[TOC]

# fuchsia_archivist_pipeline_test_manifest

Constructs a component manifest for a archive pipeline test.

## **ATTRIBUTES**

| Name  | Description | Type | Mandatory | Default |
| :------------- | :------------- | :------------- | :------------- | :------------- |
| name | A unique name for this target. | <a href="https://bazel.build/concepts/labels#target-names">Name</a> | required | - |
| pipeline_name | Name of the pipeline | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | required | - |
| component_name | Name of the component | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | required | - |
| inspect | List of inspect files to test | <a href="https://bazel.build/rules/lib/toplevel/attr#label_list">Label List</a> | required | - |
| expect_disabled | If set, expect the pipeline to be disabled | <a href="https://bazel.build/rules/lib/toplevel/attr#bool">Boolean</a> | optional | `False` |

