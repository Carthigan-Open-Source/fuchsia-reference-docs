
[TOC]

# fuchsia_shell_task

Creates a shell task.

## **PARAMETERS**


| Name  | Description | Default |
| :------------- | :------------- | :------------- |
| command | The command to execute. May be a string or list of strings.<br>Mutually exclusive with `target` and `arguments`. | `None` |
| target | Optionally specify a bazel target as the executable.<br>Mutually exclusive with `command`. | `None` |
| arguments | A list of command line arguments to pass to `command`.<br>Not allowed if `command` is a list. | `[]` |
| kwargs | Additional arguments to forward to the base task rule. | - |



