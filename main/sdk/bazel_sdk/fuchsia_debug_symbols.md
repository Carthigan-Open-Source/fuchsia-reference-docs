
[TOC]

# fuchsia_debug_symbols

Rule-based constructor for FuchsiaDebugSymbolInfo.

## **ATTRIBUTES**

| Name  | Description | Type | Mandatory | Default |
| :------------- | :------------- | :------------- | :------------- | :------------- |
| name | A unique name for this target. | <a href="https://bazel.build/concepts/labels#target-names">Name</a> | required | - |
| build_id_dirs | A list of build-id directory files. | <a href="https://bazel.build/rules/lib/toplevel/attr#label_list">Label List</a> | required | - |
| source_search_root | A label to a file in the directory where sources can be found. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | required | - |

