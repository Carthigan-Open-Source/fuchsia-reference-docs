
[TOC]

# fuchsia_board_input_bundle

Generates a board input bundle.

## **ATTRIBUTES**

| Name  | Description | Type | Mandatory | Default |
| :------------- | :------------- | :------------- | :------------- | :------------- |
| name | A unique name for this target. | <a href="https://bazel.build/concepts/labels#target-names">Name</a> | required | - |
| base_driver_packages | Base-driver packages to include in board. | <a href="https://bazel.build/rules/lib/toplevel/attr#label_list">Label List</a> | optional | `[]` |
| bootfs_driver_packages | Bootfs-driver packages to include in board. | <a href="https://bazel.build/rules/lib/toplevel/attr#label_list">Label List</a> | optional | `[]` |
| bootfs_or_base_driver_packages | Driver packages to include in board which are placed in boot or base package set based on product. | <a href="https://bazel.build/rules/lib/toplevel/attr#label_list">Label List</a> | optional | `[]` |
| base_packages | Base packages to include in board. | <a href="https://bazel.build/rules/lib/toplevel/attr#label_list">Label List</a> | optional | `[]` |
| bootfs_packages | Bootfs packages to include in board. | <a href="https://bazel.build/rules/lib/toplevel/attr#label_list">Label List</a> | optional | `[]` |
| bootfs_or_base_packages | Bootfs-or-base packages to include in board. | <a href="https://bazel.build/rules/lib/toplevel/attr#label_list">Label List</a> | optional | `[]` |
| energy_model_config | Path to energy model configuration | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| battery_manager_config | Path to battery_manager configuration | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| cpu_manager_config | Path to cpu_manager configuration | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| power_manager_config | Path to power_manager configuration | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| power_metrics_recorder_config | Path to power_metrics_recorder configuration | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| system_power_mode_config | Path to system power mode configuration | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| thermal_config | Path to thermal configuration | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| thread_roles | Path to thread role configuration files | <a href="https://bazel.build/rules/lib/toplevel/attr#label_list">Label List</a> | optional | `[]` |
| triage_detect_configs | Paths to triage-detect configuration files for board-specific drivers | <a href="https://bazel.build/rules/lib/toplevel/attr#label_list">Label List</a> | optional | `[]` |
| sysmem_format_costs_config | Path to sysmem format costs files | <a href="https://bazel.build/rules/lib/toplevel/attr#label_list">Label List</a> | optional | `[]` |
| tee_realm_url | Absolute component URL of the board-provided proprietary TEE realm. | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | optional | `""` |
| include_in | Which build types to include this BIB | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | optional | `"all"` |
| version | Release version string | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | optional | `"__unset"` |
| version_file | Path to a file containing the current release version. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| repo | Name of the release repository. | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | optional | `""` |

