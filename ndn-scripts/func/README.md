# Function definitions

Python functions define `main(input_bytes, args)`:

```python
def main(input_bytes, args):
    return str(int(args[0]) * 10)
```

- `input_bytes`: Binary input (`bytes`), or `None` when absent.
- `args`: A list of strings. Convert numeric arguments as needed.
- Return value: `bytes`, `str`, or `None`.

Functions that do not use inputs can define `main()` without parameters.

Put execution logic inside `main`. Use its arguments and return value instead of `sys.stdin`, `sys.argv`, or standard output. See [compress_image.py](compress_image.py) for an image example.

Existing `execute(input_bytes, args)` functions are also supported. `main` takes
precedence when both are defined. Using `main` requires the updated Python function runtime image.

Modules are loaded once and reused, so global state persists between calls.

`.ndn` functions remain NDN scripts and do not require a Python entry point.
