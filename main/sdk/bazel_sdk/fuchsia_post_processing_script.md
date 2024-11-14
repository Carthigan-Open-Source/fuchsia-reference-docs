
[TOC]

# fuchsia_post_processing_script

Generates post processing script target.

## **ATTRIBUTES**

| Name  | Description | Type | Mandatory | Default |
| :------------- | :------------- | :------------- | :------------- | :------------- |
| name | A unique name for this target. | <a href="https://bazel.build/concepts/labels#target-names">Name</a> | required | - |
| post_processing_script_path | Path to post processing script. Note: resultant zbi probably can't<br>be used with tools like scrutiny, because we won't know how to unpack the zbi<br>out of whatever the post-processing script has done to it. | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | optional | `""` |
| post_processing_script_args | Post processing script arguments | <a href="https://bazel.build/rules/lib/toplevel/attr#string_list">String List</a> | optional | `[]` |
| post_processing_script_inputs | Dictionary for artifacts used by post processing script.<br>It will be a source -&gt; destination map | <a href="https://bazel.build/rules/lib/toplevel/attr#label_keyed_string_dict">Label String Dict</a> | optional | `{}` |
| use_python | Some post processing script requires python binary to execute the python script. Instead of making customer pass in their own python binary and runfiles, python can be provided through python toolchain. | <a href="https://bazel.build/rules/lib/toplevel/attr#bool">Boolean</a> | optional | `False` |

