
[TOC]

# fuchsia_product_ota_config

Produce the configuration files needed by a product which is using the omaha-client for updates.

Produce the omaha-client channel configuration and TUf repo configuration
from the product name and set of realms.


## **PARAMETERS**


| Name  | Description | Default |
| :------------- | :------------- | :------------- |
| realms | list of realms created by realm(). | - |
| default_channel | A default channel, or None. | `None` |
| kwarg | The usual. | - |



