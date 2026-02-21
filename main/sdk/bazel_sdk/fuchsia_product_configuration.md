
[TOC]

# fuchsia_product_configuration

A new implementation of fuchsia_product_configuration that takes raw a json config.

## **PARAMETERS**


| Name  | Description | Default |
| :------------- | :------------- | :------------- |
| name | Name of the rule. | - |
| product_config_json | product assembly json config, as a starlark dictionary.<br>Format of this JSON config can be found in this Rust definitions:<br>   //src/lib/assembly/config_schema/src/assembly_config.rs<br><br>Key values that take file paths should be declared as a string with<br>the label path wrapped via "LABEL(" prefix and ")" suffix. For<br>example:<br>```<br>{<br>    "platform": {<br>        "some_file": "LABEL(//path/to/file)",<br>    },<br>},<br>```<br><br>All assembly json inputs are supported, except for product.packages<br>and product.base_drivers, which must be<br>specified through the following args.<br><br>TODO(https://fxbug.dev/42073826): Point to document instead of Rust definition | `None` |
| bootfs_packages | Fuchsia packages to be included in bootfs. | `None` |
| base_packages | Fuchsia packages to be included in base. | `None` |
| cache_packages | Fuchsia packages to be included in cache. | `None` |
| base_driver_packages | Base driver packages to include in product. | `None` |
| ota_configuration | OTA configuration to use with the product. | `None` |
| starnix_containers | List of Starnix containers. | `[]` |
| relative_paths | Whether to generate an Assembly product configuration<br>with relative path, so it can be relocated. | `False` |
| kwargs | Common bazel rule args passed through to the implementation rule. | - |



