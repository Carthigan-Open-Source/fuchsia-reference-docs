
[TOC]

# ota_realm

Defines an OTA Realm.

## **PARAMETERS**


| Name  | Description | Default |
| :------------- | :------------- | :------------- |
| name | the realm name. | - |
| app_id | The omaha app_id of the realm. | - |
| tuf | The TUF repo configuration for the realm (created by `tuf_repo()`). | - |
| channels | A list of the channels in the realm. | - |
| check_interval | The rate to poll for updates (optional) | `None` |



**RETURNS**

A struct defining the realm for use with `fuchsia_product_ota_config()`

