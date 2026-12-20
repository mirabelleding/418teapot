## Python Execution Timing

Use `timeit` to measure execution time over repeated runs.

- `timeit()` returns the total elapsed time for `number` executions.
- `repeat()` returns elapsed times for multiple timing trials.

```python
from timeit import repeat

times = repeat(
    lambda: sum(range(1000)),
    repeat=5,
    number=10000,
)

print(times)


from timeit import timeit

elapsed = timeit(
    lambda: sum(range(1000)),
    number=10000,
)

print(elapsed)
```
## Bash Custom Functions

Extend existing CLI commands with custom shortcuts while preserving their native functionality.

Add the functions to `~/.bashrc` and reload the shell configuration:

```bash
source ~/.bashrc
```

### Tree

`tree --clean` displays a directory tree respecting `.gitignore` and excluding common development artifacts.

```bash
tree() {
    if [[ "$1" == "--clean" ]]; then
        shift
        command tree --gitignore -I '.git|.venv|__pycache__|.pytest_cache|.ruff_cache|*.egg-info|build|dist' "$@"
    else
        command tree "$@"
    fi
}
```

### Ruff

`ruff --sort-import` sorts and fixes Python imports without applying unrelated linting rules.

```bash
ruff() {
    if [[ "$1" == "--sort-import" ]]; then
        shift
        command ruff check --select I --fix "$@"
    else
        command ruff "$@"
    fi
}
```

## Markdown Preview Export

Export the rendered Markdown preview as HTML, preserving the styling configured in VS Code.

```bash
code --install-extension jonlester.markdown-preview-export
```

Command Palette → `Markdown: Export Preview`

By default, the exported HTML is saved to a temporary directory. Save a permanent copy if needed, or open it in a browser to print or export as PDF.