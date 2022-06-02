# Python Programming Notes

## Development environment

### Windows

## Tricks & tips

### Virtual environments

*References*

- [Poetry – Python packaging and dependency management made easy](https://python-poetry.org/)

### Type hints

#### Postponed annotations

When defining a method that returns a new instance, we'd expect to be able to annotate the
return type the method with the class name, just like in basically every other OO programming language.
Unfortunately it isn't *that* simple by default unless you're using Python 3.11. We can't use the class name
because we weren't done defining the class yet, thus the name wont be visible to the type checker yet.

```python
class Foo:
    def new() -> Foo:  # <-- ERROR: "Foo" is not defined
                       #     ERROR: Declared return type, "Unknown | str", is partially unknown
        ...
```

But it's not exactly hard to solve either.
There are *two primary solutions to this problem*:

1. Making the class name a string

    ```python
    class Foo:
        def new() -> "Foo":
            ...
    ```

2. or, Using `__future__.annotations`

    ```python
    from __future__ import annotations

    class Foo:
        def new() -> Foo:
            ...
    ```

Both solutions use what's known as *postponed evaluation of annotation*; essentially the types are annotated in a way
that promises to the type checker that the types will be fully evaluated sometime in the future, but for now are represented as a string (or use special markers throughout all definitions). This `__futures__.annotations` functionality was supposed to become the default in 3.10, but has been postponed to 3.11 (hence the name `__futures__`, as we can
use future functionality today).

*References*

- [PEP 483 – Type hints](https://www.python.org/dev/peps/pep-0483/)
- [PEP 563 – Postponed Evaluation of Annotations](https://peps.python.org/pep-0563/)### ## # 

### Design patterns & OOP

#### Data classes

#### Enumerations