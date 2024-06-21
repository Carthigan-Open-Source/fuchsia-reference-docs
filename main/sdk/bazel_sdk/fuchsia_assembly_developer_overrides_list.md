
[TOC]

# fuchsia_assembly_developer_overrides_list

Record information about a list of assembly developer overrides and the assembly product labels they apply to.

Example usage:

    ```
    fuchsia_assembly_developer_overrides_list(
        name = "my_project_overrides",
        maps = [
            {
                "assembly": "//products/foo:*",
                "overrides": ":foo_assembly_overrides",
            },
        ]
    )

    fuchsia_assembly_developer_overrides(
        name = "foo_assembly_overrides",
        developer_overrides_json = {
            "developer_only_options": {
                "all_packages_in_base": True,
            },
            "base_packages": [
               "LABEL(//packages/extras:bar)",
            ],
        },
    )
    ```


## **PARAMETERS**


| Name  | Description | Default |
| :------------- | :------------- | :------------- |
| name | target name. | - |
| maps | A list of dictionaries with this schema:<br><br>assembly: A label pattern string that will be used<br>   to filter which fuchsia_product() targets the "overrides"<br>   value applies to.<br><br>overrides: A label to a fuchsia_assembly_developer_overrides() target. | `[]` |



