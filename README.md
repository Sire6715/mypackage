# mypackage

A Python package for demonstrating basic package structure and usage.

## Features
- Modular code organization
- Example module: `myModule.py`
- Simple test suite in `tests/test.py`

## Installation

You can install this package locally using pip:

```bash
pip install .
```

Or, for development:

```bash
pip install -e .
```

## Usage

Import the package and use its modules:

```python
from mypackage import myModule

# Example usage
result = myModule.some_function()
print(result)
```

## Project Structure
```
mypackage/
    __init__.py
    myModule.py
tests/
    test.py
setup.py
README.md
```

## Testing

Run tests using:

```bash
python -m unittest discover tests
```

## License

MIT License
