
[TOC]

# fuchsia_sdk_repository

Loads a particular version of the Fuchsia IDK.

## **ATTRIBUTES**

| Name  | Description | Type | Mandatory | Default |
| :------------- | :------------- | :------------- | :------------- | :------------- |
| name | A unique name for this repository. | <a href="https://bazel.build/concepts/labels#target-names">Name</a> | required | - |
| repo_mapping | In `WORKSPACE` context only: a dictionary from local repository name to global repository name. This allows controls over workspace dependency resolution for dependencies of this repository.<br><br>For example, an entry `"@foo": "@bar"` declares that, for any time this repository depends on `@foo` (such as a dependency on `@foo//some:target`, it should actually resolve that dependency within globally-declared `@bar` (`@bar//some:target`).<br><br>This attribute is _not_ supported in `MODULE.bazel` context (when invoking a repository rule inside a module extension's implementation function). | <a href="https://bazel.build/rules/lib/toplevel/attr#string_dict">String Dict</a> | optional | - |
| parent_sdk | If specified, libraries in current SDK that also exist in the parent SDK will always resolve to the parent. In practice,<br>this means that a library defined in the current SDK that is also defined in parent_sdk will be ignored in the current SDK,<br>and references to it will be replaced with @&lt;parent_sdk&gt;//&lt;library&gt;. This is useful when SDKs are layered, for example an<br>internal SDK and a public SDK. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| parent_sdk_local_paths | If parent_sdk is specified, parent_sdk_local_paths has to contain the same values as the local_paths attribute of the parent SDK.<br>This is required because Bazel does not have a way to evaluate the existance of a Label, so we process the metadata of the parent<br>SDK again when using layered SDKs.<br>TODO: look for a better approach if this is limiting or causing performance issues. | <a href="https://bazel.build/rules/lib/toplevel/attr#string_list">String List</a> | optional | `[]` |
| local_paths | Paths to local SDK directories. | <a href="https://bazel.build/rules/lib/toplevel/attr#string_list">String List</a> | optional | `[]` |
| local_sdk_version_file | An optional file used to mark the version of the SDK pointed to by local_paths. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| use_rules_fuchsia | Use the @rules_fuchsia repository name to load all Fuchsia Bazel SDK rules in the generated<br>repository files. Defaults to @fuchsia_sdk otherwise for compatibility reasons. For details<br>see https://fxbug.dev/381126633. | <a href="https://bazel.build/rules/lib/toplevel/attr#bool">Boolean</a> | optional | `False` |
| buildifier | An optional label to the buildifier tool, used to reformat all generated Bazel files. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |



## **ENVIRONMENT VARIABLES**

This repository rule depends on the following environment variables:

* `LOCAL_FUCHSIA_PLATFORM_BUILD`

