# Introduction

The majority of IOTO's code base is written in Python. This page provides a Python coding guideline to follow at IOTO. The key concept behind the guideline is consistency. It serves to provide a consistent framework for code to remain readable, understandable, and easily refactorable. Developers should be able to see consistency in different files of code, and easily understand what each line of code is doing. Note that both IOTO and Python have evolved over time. You may see many parts of the legacy codebase that don't follow these rules, and that is okay.

# Auto Formatters

Once upon a time, we lived in a land of war. The earth, water, air, and fire nations could not agree on how to format their Python code. Everything changed when the fire nation attacked, and forced their will onto the other nations. When everyone was forced to use the same code conventions, the world found peace at last.

## Black

Use [black](https://pypi.org/project/black/) to auto-format your Python code. If you use VSCode, use [Black Formatter](https://marketplace.visualstudio.com/items?itemName=ms-python.black-formatter).

## ISort

Use [isort](https://pycqa.github.io/isort/) to automatically sort your imports. If you use VSCode, `Alt`+`Shift`+`O` should do the trick for you.

Don't worry about things you might be used to worrying about, like keeping your lines of code below a certain length or properly formatting multi-line strings. The auto-formatters are designed to refactor your code so you can write in your own style and then click a button. The only things you need worry about are listed in the next section.

# Manual Formatting

Unfortunately, the fire nation did not specify enough conventions. Here are some conventions that you should follow:

## Type Hints

Type hints allow us to specify the types of function parameters and function output. See [typing - Support for type hints](https://docs.python.org/3/library/typing.html) for more information. Use type hints for **all** arguments and outputs on **all** of your functions.

## Naming Style

- **snake_case** for functions and variables (e.g. `foo_bar`).
- **PascalCase** for class names (e.g. `FooBar`).
- **MACRO_CASE** for constants (e.g. `FOO_BAR`).

## Variable and Function Naming

We strongly discourage short variable names, unless the full purpose of the variable can be conveyed without ambiguity in just a few characters. Code should be understandable without having to think too much about it. If you have to look at a line of code and spend time figuring out what variable x does or what function y does, then you need more descriptive names.

Having clearer, descriptive names take precedence over having shorter lines of code. This allows future developers to understand the code with ease and allows the code to be more maintainable. **In almost all cases, readability is preferable to runtime efficiency.**

## Comments

Comment frequently. Comments should be used anywhere anyone may have trouble understanding a line of code, a function, a class, etc. Comments should be placed directly **before** the code that they refer to.

We package our python code into libraries, and then create scripts to run our packages. Use docstring comments and follow the convention of [Google Style Guide Section 3.8: Docstrings](https://google.github.io/styleguide/pyguide.html#38-comments-and-docstrings).

## Functions

### Small Functions

Avoid _large_ functions. The word large here is intentionally ambiguous -- programming style can vary by context.

### Private Functions

Private functions that are not intended to be used outside of their module or class should start with a single underscore.

## Imports

Do not import everything from a module -- import only what is needed. In other words, `from <module_name> import *` should not exist anywhere in your code.

# References

Ideas were gathered from [PEP 8 – Style Guide for Python Code](https://peps.python.org/pep-0008/#id41).