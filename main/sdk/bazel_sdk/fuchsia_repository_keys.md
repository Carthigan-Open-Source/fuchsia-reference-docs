
[TOC]

# fuchsia_repository_keys

Rule for collecting Fuchsia TUF repository keys from the same directory.

## **ATTRIBUTES**

| Name  | Description | Type | Mandatory | Default |
| :------------- | :------------- | :------------- | :------------- | :------------- |
| name | A unique name for this target. | <a href="https://bazel.build/concepts/labels#target-names">Name</a> | required | - |
| keys | A list of JSON files containing private keys, which can optionally contain the following files: root.json, targets.json, snapshot.json, timestamp.json. | <a href="https://bazel.build/rules/lib/toplevel/attr#label_list">Label List</a> | required | - |

