
[TOC]

# fuchsia_prebuilt_product_configuration

Use a prebuilt product configuration directory for hybrid assembly.

## **PARAMETERS**


| Name  | Description | Default |
| :------------- | :------------- | :------------- |
| name | Name of the target. | - |
| product_config_dir | Optional directory containing the prebuilt product<br>configuration files. Mutually exclusive with `files`. | `None` |
| build_type | Build type of the product config (`eng`, `userdebug`, or<br>`user`). Must match the prebuilts. | `None` |
| files | Optional label or list of labels containing the prebuilt product<br>configuration files. Mutually exclusive with `product_config_dir`. | `None` |
| allow_empty | Whether `glob()` over `product_config_dir` allows empty<br>results. | `True` |
| kwargs | Additional keyword arguments forwarded to the underlying rule. | - |



