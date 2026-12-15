# fx format-code

runs source formatters on modified files via SHAC

~~~~none
Usage: fx format-code [options] [files...] [-- shac_args...]

Runs source formatters registered in SHAC on modified source files
(or on explicit files if specified).

Options:
  --emit             Emit formatted output for a single file to stdout
                     instead of modifying files (reads the file from disk
                     when stdin is a TTY; otherwise reads stdin).
  --all              Format all tracked files in the repository.
  --all-repositories Run in every active repository in the checkout, not
                     only the one enclosing the current directory.
  --include-untracked
                     Include untracked files in git repositories.
  --only <check>     Run only the specified formatter(s) (comma-separated or repeated).
  --skip <check>     Skip the specified formatter(s) (comma-separated or repeated).
  --files <files>    Comma-separated list of specific files to format.
  -v, --verbose      Print verbose command execution output.
  --dry-run          Print shac commands without executing.

~~~~

[format-code source code](https://cs.opensource.google/fuchsia/fuchsia/+/main:tools/devshell/format-code)
