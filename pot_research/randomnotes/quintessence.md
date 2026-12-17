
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
```bash
# Custom tree command
tree() {
    if [[ "$1" == "--clean" ]]; then
        shift
        command tree --gitignore -I '.git|.venv|__pycache__|.pytest_cache|.ruff_cache|*.egg-info|build|dist' "$@"
    else
        command tree "$@"
    fi
}

# Custom Ruff command
ruff() {
    if [[ "$1" == "--sort-import" ]]; then
        shift
        command ruff check --select I --fix "$@"
    else
        command ruff "$@"
    fi
}
```