
[TOC]

# fuchsia_sdk_repository

Loads a particular version of the Fuchsia IDK.

## **ATTRIBUTES**

| Name  | Description | Type | Mandatory | Default |
| :------------- | :------------- | :------------- | :------------- | :------------- |
| name | A unique name for this repository. | <a href="https://bazel.build/concepts/labels#target-names">Name</a> | required | - |
| repo_mapping | In `WORKSPACE` context only: a dictionary from local repository name to global repository name. This allows controls over workspace dependency resolution for dependencies of this repository.<br><br>For example, an entry `"@foo": "@bar"` declares that, for any time this repository depends on `@foo` (such as a dependency on `@foo//some:target`, it should actually resolve that dependency within globally-declared `@bar` (`@bar//some:target`).<br><br>This attribute is _not_ supported in `MODULE.bazel` context (when invoking a repository rule inside a module extension's implementation function). | <a href="https://bazel.build/rules/lib/toplevel/attr#string_dict">String Dict</a> | optional | - |
| parent_sdk | If specified, libraries in current SDK that also exist in the parent SDK will always resolve to the parent. In practice,<br>this means that a library defined in the current SDK that is also defined in parent_sdk will be ignored in the current SDK,<br>and references to it will be replaced with @&lt;parent_sdk&gt;//&lt;library&gt;. This is useful when SDKs are layered, for example an<br>internal SDK and a public SDK. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| parent_sdk_local_paths | If parent_sdk is specified, parent_sdk_local_paths has to contain the same values as the local_paths attribute of the parent SDK.<br>This is required because Bazel does not have a way to evaluate the existence of a Label, so we process the metadata of the parent<br>SDK again when using layered SDKs.<br>TODO: look for a better approach if this is limiting or causing performance issues. | <a href="https://bazel.build/rules/lib/toplevel/attr#string_list">String List</a> | optional | `[]` |
| local_paths | Paths to local IDK directories. | <a href="https://bazel.build/rules/lib/toplevel/attr#string_list">String List</a> | optional | `[]` |
| local_idk_repos | Repositories containing local IDK directories.<br><br>Each label must be in the root package of the repository, e.g.<br>`@fuchsia_idk` (shorthand for `@fuchsia_idk//:fuchsia_idk`); the<br>repository's root directory is used as the IDK. Unlike<br>`@repo`-prefixed entries in `local_paths`, these are resolved with<br>the caller's repo mapping, so apparent repository names work. | <a href="https://bazel.build/rules/lib/toplevel/attr#label_list">Label List</a> | optional | `[]` |
| local_idk_version_file | An optional file used to mark the version of the IDK pointed to by local_paths or local_idk_repos. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| local_sdk_version_file | Deprecated alias for local_idk_version_file. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| buildifier | An optional label to the buildifier tool, used to reformat all generated Bazel files. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| visibility_templates | Allows for the addition of additional visibility lists.<br><br>This attribute lets the caller specify a set of additional visibility<br>parameters to be passed into the templates when we generate the repositry.<br>For a list of keys refer to the generate_sdk_build_rules.bzl file.<br><br>When you pass in the labels you must specify the fully qualified name of<br>the label to ensure that we reference the correct labels. For example,<br>if you are wanting to refer to a target within the root repository you should<br>use a path like @@//foo:__pkg__. If you were to pass in this value as<br>//foo:__pkg__ then it will be passed into the template in a way that makes<br>bazel think it belongs to the repository you are generating.<br><br>The values in this list can contain a wildcard ("*") expanded out to include<br>all of the directories at that location but there are restrictions to the<br>usage.<br>  - The expansion will only work on repos that are name "@@".<br>  - The expansion only supports a single "*"<br>  - The expansion will check that a BUILD.bazel file exists at the location<br>      that is being expanded and will add it if true but will not check that<br>      the BUILD.bazel file contains the target that is being expanded.<br><br>Examples of the wildcard expansion are:<br>  - @@//src/*/foo:bar<br>  - @@//src/*:bar<br>  - @@//src/*/foo | <a href="https://bazel.build/rules/lib/toplevel/attr#string_list_dict">String List Dict</a> | optional | `{}` |



## **ENVIRONMENT VARIABLES**

This repository rule depends on the following environment variables:

* `LOCAL_FUCHSIA_SDK_DIRECTORY`

