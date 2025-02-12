
[TOC]

# fuchsia_toolchain_info

Fuchsia toolchain info rule, to be passed to the native `toolchain` rule.

It provides information about tools in the Fuchsia toolchain, primarily those
included in the Fuchsia IDK.

## **ATTRIBUTES**

| Name  | Description | Type | Mandatory | Default |
| :------------- | :------------- | :------------- | :------------- | :------------- |
| name | A unique name for this target. | <a href="https://bazel.build/concepts/labels#target-names">Name</a> | required | - |
| aemu_runfiles | emulator runfiles | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | required | - |
| assembly_generate_config | assembly_generate_config tool executable. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | required | - |
| bootserver | bootserver executable | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | required | - |
| blobfs | blobfs tool executable. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | required | - |
| blobfs_manifest | blobfs tool's manifest, required by ffx. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | required | - |
| bindc | bindc tool executable. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| configc | configc tool executable. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | required | - |
| cmc | cmc tool executable. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | required | - |
| cmc_manifest | cmc tool's manifest, required by ffx. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | required | - |
| cmc_includes | The collection of cml files to include in the cmc invocation | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| elf_test_runner_shard | The path to the elf test runner's cml shard. | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | required | - |
| far | far tool executable. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | required | - |
| ffx | ffx tool executable. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | required | - |
| ffx_assembly | ffx-assembly tool executable. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| ffx_assembly_fho_meta | ffx-assembly tool metadata. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| ffx_assembly_manifest | ffx-assembly tool metadata. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| ffx_driver | ffx-driver tool executable. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| ffx_driver_fho_meta | ffx-driver tool metadata. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| ffx_driver_manifest | ffx-driver tool metadata. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| ffx_package | ffx-package tool executable. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| ffx_package_fho_meta | ffx-package tool metadata. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| ffx_package_manifest | ffx-package tool metadata. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| ffx_product | ffx-product tool executable. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| ffx_product_fho_meta | ffx-product tool metadata. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| ffx_product_manifest | ffx-product tool metadata. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| ffx_scrutiny | ffx-scrutiny tool executable. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| ffx_scrutiny_fho_meta | ffx-scrutiny tool metadata. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| ffx_scrutiny_manifest | ffx-scrutiny tool metadata. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| ffx_test | ffx-test tool executable. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| ffx_test_fho_meta | ffx-test tool metadata. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| ffx_test_manifest | ffx-test tool metadata. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| fssh | fssh tool executable. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | required | - |
| fidlc | fidlc tool executable. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | required | - |
| fidl_format | fidl-format tool executable. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | required | - |
| fidlgen_hlcpp | fidlgen_hlcpp tool executable. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | required | - |
| fidlgen_cpp | fidlgen_cpp tool executable. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | optional | `None` |
| funnel | funnel tool executable. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | required | - |
| fvm | fvm tool executable. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | required | - |
| fvm_manifest | fvm tool's manifest, required by ffx. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | required | - |
| gen_android_starnix_container | gen_android_starnix_container tool executable. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | required | - |
| gtest_runner_shard | The path to the gtest runner's cml shard. | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | required | - |
| merkleroot | merkleroot tool executable. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | required | - |
| minfs | minfs tool executable. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | required | - |
| minfs_manifest | minfs tool's manifest, required by ffx. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | required | - |
| symbolizer | symbolizer tool executable. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | required | - |
| symbolizer_manifest | symbolizer tool's manifest, required by ffx. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | required | - |
| symbol_index_config | symbol-index config files, required by symbolizer. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | required | - |
| zbi | zbi tool executable. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | required | - |
| zbi_manifest | zbi tool's manifest, required by ffx. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | required | - |
| exec_cpu | The exec cpu configuration. | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | required | - |
| sdk_id | The identifier for this sdk toolchain. | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | required | - |
| sdk_manifest | Top-level SDK manifest location. | <a href="https://bazel.build/rules/lib/toplevel/attr#label">Label</a> | required | - |

