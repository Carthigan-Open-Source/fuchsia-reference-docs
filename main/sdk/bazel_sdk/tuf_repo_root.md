
[TOC]

# tuf_repo_root

Defines the root key of a TUF repo.

## **PARAMETERS**


| Name  | Description | Default |
| :------------- | :------------- | :------------- |
| version | The key's version. | - |
| type | The key's type. | - |
| value | The value of the public key. | - |
| signing_threshold | The signing threshold for the key. | - |



**RETURNS**

A struct defining the root key of the repo, for use with `tuf_repo()`.

