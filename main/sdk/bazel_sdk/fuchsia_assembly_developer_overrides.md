
[TOC]

# fuchsia_assembly_developer_overrides

Record information about a set of assembly developer overrides.

## **PARAMETERS**


| Name  | Description | Default |
| :------------- | :------------- | :------------- |
| name | target name. | - |
| developer_overrides_json | A developer overrides json config, as a starlark dictionary.<br>Format of this JSON can be found in this Rust definitions:<br>    //src/lib/assembly/config_schema/src/developer_overrides.rs<br><br>Key values that take file paths or target labels should be<br>declared as a string with the label path wrapped via "LABEL("<br>prefix and ")" suffix. | - |



