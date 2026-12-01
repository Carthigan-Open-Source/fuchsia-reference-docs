# fx readme_fuchsia

parse, format, and validate README.fuchsia files

~~~~none

USAGE:
    fx readme_fuchsia <command> [args...]

Commands:
    validate [--project-root <dir>] [--allow-missing-license] [--findings-file <path>] <path/to/README.fuchsia>
    format [--stdout] [path/to/README.fuchsia]
    get [--block <index|name>] <field> [path/to/README.fuchsia]
    set [--block <index|name>] <field> <value> [path/to/README.fuchsia]
    add [--block <index|name>] <field> <value> [path/to/README.fuchsia]
    help

** Check //tools/readme_fuchsia/README.md for more information

~~~~

[readme_fuchsia source code](https://cs.opensource.google/fuchsia/fuchsia/+/main:tools/devshell/contrib/readme_fuchsia)
