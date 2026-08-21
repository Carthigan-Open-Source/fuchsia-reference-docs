
[TOC]

# fuchsia_bootstrap_partition

Define a partition mapping from partition to image.

## **ATTRIBUTES**

| Name  | Description | Type | Mandatory | Default |
| :------------- | :------------- | :------------- | :------------- | :------------- |
| name | A unique name for this target. | <a href="https://bazel.build/concepts/labels#target-names">Name</a> | required | - |
| partition_name | Name of the partition. | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | required | - |
| image | The bootstrap image file. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | required | - |
| condition_variable | Variable part of the condition that needs to be met before flash. | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | optional | `""` |
| condition_value | Value part of the condition that needs to be met before flash. | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | optional | `""` |
| condition_json | JSON condition string for conditional flashing.<br>Typically constructed via `json.encode({...})`.<br><br>The JSON condition tree supports:<br>- Logical operators:<br>  - `{"and": [condition1, condition2, ...]}`: True if all sub-conditions<br>    evaluate to true.<br>  - `{"or": [condition1, condition2, ...]}`: True if any sub-condition<br>    evaluates to true.<br>  - `{"not": condition}`: True if the sub-condition evaluates to false.<br>- Base command condition:<br>  - `cmd` (string, required): Fastboot command to execute (`"getvar &lt;var&gt;"`<br>    or `"oem &lt;cmd&gt;"`).<br>  - `match_result_regex` (string, optional, defaults to `"OKAY.*"`): Regex<br>    matched against the final response (`"OKAY&lt;msg&gt;"` or `"FAIL&lt;msg&gt;"`).<br>    Automatically anchored to match the full response string (wrapped with<br>    `^(?:...)$`). Partial/prefix matching can be done using `.*` (e.g.<br>    `"OKAYsbdp-.*"`).<br>  - `match_info` (string or object, optional): Condition evaluated against<br>    the multiline concatenation (joined with `\n`) of all `INFO` lines<br>    returned by the command. Can be a regex string or a nested<br>    `{"and": [...]}`, `{"or": [...]}`, or `{"not": ...}` condition.<br><br>Example:<br>```starlark<br>condition_json = json.encode({<br>    "and": [<br>        {<br>            "cmd": "getvar dpm",<br>            "match_result_regex": "OKAYsbdp-.*",<br>        },<br>        {<br>            "cmd": "oem dpm dump-sbdp",<br>            "match_result_regex": "OKAY",<br>            "match_info": {<br>                "and": [<br>                    "gdmc = 1",<br>                    "cpm = 1",<br>                ],<br>            },<br>        },<br>    ],<br>})<br>``` | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | optional | `""` |

