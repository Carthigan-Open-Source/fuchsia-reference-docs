
[TOC]

# fuchsia_cc_test

A fuchsia-specific cc_test drop-in replacement.

The resulting target can be used as a dep in fuchsia_component.

If both transitive_features and features are defined, transitive_features
is applied first to change the build configuration used to build the native
target, then features will be applied to the cc_test() itself (overriding
any transitive_features values), but not to its dependencies.


## **PARAMETERS**


| Name  | Description | Default |
| :------------- | :------------- | :------------- |
| name | The target name. | - |
| death_unittest | Whether this test is a gtest unittest that uses ASSERT_DEATH. | `False` |
| tags | Standard meaning. Defaults to `["manual"]`. | `["manual"]` |
| visibility | Standard meaning. | `None` |
| deps | Standard meaning. | `[]` |
| features | Standard meaning. | `[]` |
| transitive_features | A list of feature flag names that apply to this target and all<br>its transitive dependencies. Non-configurable. Each name can be prefixed with "-"<br>to disable the feature instead of enabling it. If both `features` and<br>`transitive_features` are used, the `features` list will override the<br>`transitive_features` values for this target, but not for its dependencies. | `[]` |
| cc_test_kwargs | Arguments to forward to `cc_test`. | - |



