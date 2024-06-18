
[TOC]

# fuchsia_product_size_check

Create a size summary of an image.

## **ATTRIBUTES**

| Name  | Description | Type | Mandatory | Default |
| :------------- | :------------- | :------------- | :------------- | :------------- |
| name | A unique name for this target. | <a href="https://bazel.build/concepts/labels#target-names">Name</a> | required | - |
| product_image | fuchsia_product_image target to check the size of. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | required | - |
| blobfs_creep_limit | Creep limit for Blobfs, which defines how much blobfs can increase without warning. | <a href="https://bazel.build/rules/lib/toplevel/attr#int">Integer</a> | optional | `0` |
| platform_resources_budget | Space allocated for shared platform resources.<br>These are typically shared libraries provided by the Fuchsia SDK<br>that can be included in many different components. It can be helpful<br>to isolate these resources into a separate budget to enforce a<br>specific number of unique copies, and to have a distinct creep<br>budget. | <a href="https://bazel.build/rules/lib/toplevel/attr#int">Integer</a> | optional | `0` |

