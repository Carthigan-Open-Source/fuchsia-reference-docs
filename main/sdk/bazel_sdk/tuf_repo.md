
[TOC]

# tuf_repo

Defines the TUF repo for a realm.

## **PARAMETERS**


| Name  | Description | Default |
| :------------- | :------------- | :------------- |
| hostnames | The hostname(s) the TUF repo can be found at. | - |
| root | The root key for the repo. | - |
| mirror_url | The mirror that contains the blobs for the repo. | - |



**RETURNS**

A struct defining the TUF repo for use with `realm()`

