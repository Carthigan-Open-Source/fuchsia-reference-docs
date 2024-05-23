
[TOC]

# FuchsiaScrutinyConfigInfo

A set of scrutiny configs.

## **FIELDS**


| Name  | Description |
| :------------- | :------------- |
| bootfs_files | Set of files expected in bootfs |
| bootfs_packages | Set of packages expected in bootfs |
| kernel_cmdline | Set of cmdline args expected to be passed to the kernel |
| component_tree_config | Tree of expected component routes |
| routes_config_golden | Config file for route resources validation |
| component_resolver_allowlist | Allowlist of components that can be resolved using privileged component resolvers |
| component_route_exceptions | Allowlist of all capability routes that are exempt from route checking |
| static_packages | Set of base and cache packages expected in the fvm |
| structured_config_policy | File describing the policy of structured config |
| pre_signing_policy | File describing the policy of checks required before signing |
| pre_signing_goldens_dir | Path to directory containing golden files for pre-signing checks |
| pre_signing_goldens | List of golden files for pre-signing checks to be used as build inputs |

