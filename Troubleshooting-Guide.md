# Troubleshooting Guide

This page provides guidance about troubleshooting the common problems encountered when developing.

## Table of Contents
1. [Using `__init__.py` for clean Imports](#using-__init__py-for-clean-imports)
2. [Fixing Circular Dependencies with TYPE_CHECKING](#fixing-circular-dependencies-with-type_checking)

##  Using `__init__.py` for clean Imports
Why should we add our files to the `__init__.py` file?
-   **Centralized**: All exports defined in one place
-   **Clean imports**: Routes import from top-level package
-   **Refactoring**: Move models between files without breaking imports

## Fixing Circular Dependencies with TYPE_CHECKING

Circular dependencies occur when two modules import from each other, causing import errors. In Python, you can resolve this elegantly using `TYPE_CHECKING` from the `typing` module.
The problem:
```python
# module_a.py
from module_b import ClassB

class ClassA:
    def method(self, obj: ClassB) -> None:
        pass

# module_b.py
from module_a import ClassA

class ClassB:
    def method(self, obj: ClassA) -> None:
        pass
```
This creates a circular import that fails at runtime.
The solution is using `TYPE_CHECKING` to import types only during static type checking, not at runtime:
```python
# module_a.py
from typing import TYPE_CHECKING

if TYPE_CHECKING:
    from module_b import ClassB

class ClassA:
    def method(self, obj: "ClassB") -> None:
        pass

# module_b.py
from typing import TYPE_CHECKING

if TYPE_CHECKING:
    from module_a import ClassA

class ClassB:
    def method(self, obj: "ClassA") -> None:
        pass
```

How It Works:
-   `TYPE_CHECKING` is a constant that's `False` at runtime but `True` during type checking
-   Imports inside the `if TYPE_CHECKING:` block are skipped at runtime, avoiding circular imports
-   Type hints are wrapped in quotes (forward references) so they're evaluated lazily
-   Type checkers still see the full type information

This approach maintains full type safety while eliminating runtime import errors.
