
[TOC]

# fuchsia_debug_symbols

Rule-based constructor for FuchsiaDebugSymbolInfo.

## **ATTRIBUTES**

| Name  | Description | Type | Mandatory | Default |
| :------------- | :------------- | :------------- | :------------- | :------------- |
| name | A unique name for this target. | <a href="https://bazel.build/concepts/labels#target-names">Name</a> | required | - |
| source_search_root | A search root file or directory, used by zxdb to locate source files. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | required | - |
| build_id_dirs | The build_id directories with symbols to be registered. | <a href="https://bazel.build/rules/lib/toplevel/attr#label_list">Label List</a> | required | - |

