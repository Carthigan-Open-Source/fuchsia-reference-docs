# fx lint

runs static analysis checks on modified files via SHAC

~~~~none
Usage: fx lint [options] [files...] [-- shac_args...]

Runs static analysis checks registered in SHAC on modified source files
(or on explicit files if specified).

Options:
  --fix              Apply automated fixes emitted by checks (runs 'shac fix').
  --all              Run checks across all tracked files in the repository.
  --only <check>     Run only the specified check(s) (comma-separated or repeated).
  --skip <check>     Skip the specified check(s) (comma-separated or repeated).
  --commit-msg       Lint commit message (alias for --only=commit_msg).
  --files <files>    Comma-separated list of specific files to lint.
  -v, --verbose      Print verbose command execution output.
  --dry-run          Print shac commands without executing.

~~~~

[lint source code](https://cs.opensource.google/fuchsia/fuchsia/+/main:tools/devshell/lint)
