
[TOC]

# fuchsia_scrutiny_config

Generates a set of scrutiny configs.

## **ATTRIBUTES**

| Name  | Description | Type | Mandatory | Default |
| :------------- | :------------- | :------------- | :------------- | :------------- |
| name | A unique name for this target. | <a href="https://bazel.build/concepts/labels#target-names">Name</a> | required | - |
| bootfs_files | Set of files expected in bootfs. | <a href="https://bazel.build/rules/lib/toplevel/attr#label_list">Label List</a> | optional | `[]` |
| bootfs_packages | Set of packages expected in bootfs. | <a href="https://bazel.build/rules/lib/toplevel/attr#label_list">Label List</a> | optional | `[]` |
| kernel_cmdline | Set of cmdline args expected to be passed to the kernel. | <a href="https://bazel.build/rules/lib/toplevel/attr#label_list">Label List</a> | optional | `[]` |
| routes_config_golden | Config file for route resources validation. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| component_resolver_allowlist | Allowlist of components that can be resolved using privileged component resolvers. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| component_route_exceptions | Allowlist of all capability routes that are exempt from route checking. | <a href="https://bazel.build/rules/lib/toplevel/attr#label_list">Label List</a> | optional | `[]` |
| component_tree_config | Tree of expected component routes. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| component_tree_configs | List of files of tree of expected component routes. | <a href="https://bazel.build/rules/lib/toplevel/attr#label_list">Label List</a> | optional | `[]` |
| base_packages | Set of base packages expected in the fvm. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| static_packages | Set of base and cache packages expected in the fvm. | <a href="https://bazel.build/rules/lib/toplevel/attr#label_list">Label List</a> | optional | `[]` |
| structured_config_policy | File describing the policy of structured config. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| pre_signing_policy | File describing the policy of checks required before signing. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| pre_signing_goldens_dir | Directory containing golden files for pre-signing checks. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| pre_signing_goldens | List of golden files for pre-signing checks to be used as build inputs. | <a href="https://bazel.build/rules/lib/toplevel/attr#label_list">Label List</a> | optional | `[]` |
| excluded_verifiers | List of scrutiny verifiers to temporarily disable during product bringup. | <a href="https://bazel.build/rules/lib/toplevel/attr#string_list">String List</a> | optional | `[]` |

