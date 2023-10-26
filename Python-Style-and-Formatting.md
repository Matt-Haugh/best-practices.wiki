Introduction
------------

Python is an incredibly forgiving programming language, making it accessible for beginners but also all too easy to overlook some bad habits. The consequences of these bad habits can range from code that is difficult to read, to errors and unexpected outputs. As a busy data scientist it may seem tempting to think that it’s sufficient for your code to run correctly and leave it at that. However, in most cases there will be other people reading and possibly using your code for a number of reasons:

*   You are working on a team
    
*   Your project will be deployed
    
*   Someone wants to reuse/adapt your code for another project
    
*   Your code will be reviewed (i.e. a merge request)
    

Fortunately there are several tools ([isort](https://github.com/PyCQA/isort), [flake8](https://flake8.pycqa.org/en/latest/index.html), [mypy](https://mypy.readthedocs.io/en/stable/index.html) and [black](https://black.readthedocs.io/en/stable/index.html)) we can use that make following best practices trivial. In this guide, we’ll provide an overview of good python styling and explain how to use the above tools to format code and highlight errors. **Note**, this topic only covers formatting, best practice relating to the quality of python code (including principles like Single-Responsibility) will be covered in a separate guide.

#### Contents:
* [Guide](#guide)
    * [Python Style and Formatting Conventions](#python-style-and-formatting-conventions)
        * [PEP 8](#pep-8)
        * [Import Statements](#import-statements)
        * [Type Hints](#type-hints)
    * [Linting and Error Detection](#linting-and-error-detection)
        * [Overview](#overview)
        * [Configuration](#configuration)
        * [Git Hooks and Pre-commit](#git-hooks-and-pre-commit)
* [When and How to Overrule the Guidelines](#when-and-how-to-overrule-the-guidelines)
* [Useful Links](#useful-links)
* [Recommendations](#recommendations)
* [Additional Tips](#additional-tips)

Guide
-----

### Python Style and Formatting Conventions

#### PEP 8

[PEP 8](https://peps.python.org/pep-0008/) is the official style guide for python. It provides guidance on the formatting conventions to be used in order to increase the readability and consistency of python. The conventions cover topics such as line length, spacing, operators and line breaks, naming conventions, etc. As Kenneth Reitz has made an excellent [guide](https://pep8.org), we won't list the individual conventions here. A nice tenet to keep in mind is that "Foolish Consistency is the Hobgoblin of Little Minds", in other words use your own judgement and [break](#when-and-how-to-overrule-the-guidelines) the guidelines when they aren't practically applicable.

When going through the conventions you'll notice that there are several instances where two or more options are valid, in these cases it best to make a decision on which option is the default for your codebase. A good example of this is breaking lines before or after operators:

```py
# breaking after operators
income = (gross_wages +
          taxable_interest +
          (dividends - qualified_dividends) -
          ira_deduction -
          student_loan_interest)

# breaking before operators, more readable in my opinion
# and changes to the code are less likely to involve multiple lines
income = (gross_wages
          + taxable_interest
          + (dividends - qualified_dividends)
          - ira_deduction
          - student_loan_interest)
```

The tools used to flag style issues or automatically apply styling, are typically configured with sensible defaults to cover these cases. However, it's pretty straightforward to change these if your preferences differ from the defaults. For example, the [configuration](#flake8-config) for flake8 shown later in this guide is setup to ignore W503 (line break before binary operator) but will flag W504 (line break after binary operator) as a style warning.

#### Import Statements

For readability and functionality, import statements should always be at the top of a script or in the first cell of a notebook. Additionally, import statements should be ordered alphabetically, and broken into 3 different categories separated by a blank line:

1.  Imports from the python standard library
    
2.  Imports from 3rd party packages
    
3.  Imports from the local application/package (i.e. your project source code)
    

Additionally, within each of the above categories, import statements should be listed before from statements. In the case where we are writing our data science project as a package (let’s call it my_module for this example) the import statements at the top of a script might look like the following:

```py
import os
import re
import sys
from random import randint

import pandas as pd

from my_module.models import BinaryClassifier
```

If you’re not sure if a package is part of the python standard library or a 3rd party, you can check the list on the [python standard library website](https://docs.python.org/3/library/).

One notable exception to this is [future-imports](https://docs.python.org/3/library/__future__.html) which must appear in the module/script before any other code except docstrings.

Wildcard imports (`from <module> import *`) should be avoided, as they make it unclear which names are present in the namespace, confusing both readers and many automated tools.

#### Type Hints

Programming languages can be either dynamically or statically typed. With dynamically typed languages the type of a variable (i.e. string, int etc.) is known/determined at run-time and not at compile-time. Statically typed languages on the other hand, require specification of variable type at compile-time (thus variable types need to be specified when writing code). Dynamic typing can allow a faster and more flexible programming experience relative to statically typed languages, however with this comes the considerable downside of potentially making bugs more difficult to detect and trace. Python is dynamically typed, but does facilitate static typing through type hints. In a data science workflow, it's typically fine to leverage dynamic typing when exploring potential solutions, but as soon as you start to package up your code in a module it's best to use type hints to reduce the likelihood of bugs and errors. Additionally, type hints serve as a form of documentation, enhancing the readability of your code.

To leverage static typing in python there are two essentials tools, 1 the [typing](https://docs.python.org/3/library/typing.html) module in the standard library which provides extended type annotations, and 2 a program to perform static type checking (we'll use [mypy](https://mypy.readthedocs.io/en/stable/index.html) for this but there are other options). I've included some examples of type hints below that I've taken from the mypy [documentation](https://mypy.readthedocs.io/en/stable/index.html) and [cheat sheet](https://mypy.readthedocs.io/en/stable/cheat_sheet_py3.html), which are both excellent resources. **Note** while typing was introduced in python 3.5, some of these features require python 3.9+. Once your code contains type hints, type checkers like mypy will leverage this information to highlight errors in your IDE (integrated development environment e.g. VSCode) which would otherwise only be detected at runtime. The setup for mypy is detailed in the next section.

```py
from typing import Any, Optional, Union

import pandas as pd

# For most types, just use the name of the type in the annotation
age: int = 30
name: str = "Steve"
test_score: float = 72.5
test_pass: bool = True

# For collections the type of the collection item is in brackets
x: list[int] = [1, 5]

# For mappings, we need the types of both keys and values
x: dict[str, float] = {"field": 2.0}

# This is how you annotate a function definition
def stringify(num: int) -> str:
    return str(num)

# You can use types specified by imported packages
def generate_test_df() -> pd.DataFrame:
    test_data = {"col1": [0, 1, 2, 3], "col2": ["a", "b", "c", "d"]}
    df = pd.DataFrame(data=test_data)
    return df

# Use Any if you don't know the type of something or it's too
# dynamic to write a type for
x: Any = mystery_function()

# On Python 3.10+, use the | operator when something could be one of a few types
x: list[int | str] = [3, 5, "test", "fun"]  # Python 3.10+
# On earlier versions, use Union
x: list[Union[int, str]] = [3, 5, "test", "fun"]

# On Python 3.10+, use X | None for a value that could be None
x: str | None = "something" if some_condition() else None
# On earlier versions, use Optional[X] for a value that could be None
x: Optional[str] = "something" if some_condition() else None
```

Type hints for `*args` and `**kwargs` are a little unintuitive. Type checkers know that these arguments are unpacked tuples and dictionaries respectively, and understand that the arguments will be of the type `tuple[_, ...]` and `dict[str, _]`. Therefore the only type hints you need to define are the types of the contained arguments, i.e. `def foo(*args: str, **kwds: int):`. [Adam Johnson](https://adamj.eu/tech/2021/05/11/python-type-hints-args-and-kwargs/) has written a short blog on this topic.

### Linting and Error Detection

#### Overview

In the previous section we mention mypy as a tool that can be used to highlight errors relating to variable type in an IDE. In a similar fashion, isort highlights issues with import statements and flake8 can be used to highlight general errors and formatting issues. These tools can be used to highlight issues within an IDE but can also be used to automatically flag issues when used as part of CI pipelines that are triggered on commit or merge request. Additionally, the configuration of the tools can be included in the root of a repository, making it trivial to ensure that everyone working on a codebase is using the same setup and conventions.

Black is different, in that it is a tool that can be used to automatically format code to comply with style guidelines rather than flag errors. Again this can be run when code is being written (it can be configured to run automatically when a file is saved) or be automatically applied as part of a CI pipeline. The use of black is a personal preference, I prefer to see issues highlighted and address them myself so I can both be aware of the mistakes I commonly make and choose the best solution in edge cases where breaking the guidelines may result in more readable code (see [below](#when-and-how-to-overrule-the-guidelines)). However, in instances such as being tasked with refactoring a whole repository, black massively speeds things up.

In the next section we’ll cover setting up a common configuration for the following tools:

*   black - a strict automated code formatter
    
*   isort - a tool that automates sorting of imports
    
*   flake8 - a tool that checks for code style and programming errors

*   mypy - a tool that provides static type checking for python

#### Configuration

Configuration files can be added to the project root and version controlled to ensure that both contributors and CI pipelines are using the same setup to constentantly format code. Black, isort and mypy use a common configuration file, `pyproject.toml`, which is specified by [PEP 518](https://www.python.org/dev/peps/pep-0518/) and contains the build system requirements and settings for Python projects. Flake8 doesn’t use this file and instead a `.flake8` file must be placed in the project root (there are good alternatives to flake8 if you'd like to avoid this). The settings below will ensure that isort and flake8 work in manner that is compatible with the formatting conventions used by black (as far as I'm aware, mypy shouldn't need to be configured to align with black).

black, isort and mypy config in the pyproject.toml file placed in the project root

```java
[tool.black]
line-length = 88
exclude = '''
/(
  \.toml
  |\.sh
  |\.git
  |\.ini
  |Dockerfile
  |Jenkinfile
)/
'''

[tool.isort]
multi_line_output = 3
include_trailing_comma = true
force_grid_wrap = 0
line_length = 88
profile = "black"
skip_gitignore = true

[tool.mypy]
[[tool.mypy.overrides]]
module = [
    "package_that_is_not_typed", # This is a placeholder, if you're using a third party package that isn't typed include it here
]
ignore_missing_imports = true
```

flake8 configuration in the .flake8 file placed in the project root
<a name="flake8-config"></a>
```java
[flake8]
max-line-length = 88
select = C, E, F, W, B, B950
ignore = E121, E126, E203, E226, E24, E704, W503
exclude = path_to/excluded_file.py
```

**Note 1:** In the above example, no configuration is required for mypy but we've provided an example of how to specify packages which shouldn't be type checked by mypy. This is typically done if the package itself doesn't have type hints. A better option however is to install a [stub files](https://mypy.readthedocs.io/en/stable/stubs.html) for the package if available. Stub files contain the type information for packages([e.g. pandas stub](https://pypi.org/project/pandas-stubs/)) and can be installed to enable type checking.

**Note 2:** When using VSCode, to enable linting ensure that the interpreter path is set to the project environment. Errors and style warnings will then be displayed whenever a file is saved, using the rules specified by flake8 configuration file in the project root.

#### Git Hooks and Pre-commit 

Git hooks are scripts that run when you run git commands, typically these are used to run code quality checks to ensure that code with basic errors are caught before they are committed to a repository. [Pre-commit](https://pre-commit.com/) is a tool that is used to simplify configuration and management of git hooks, allowing a setup to be packaged with a code repository. Using pre-commit is as simple as installing the package in your project environment and creating a configuration file (`.pre-commit-config.yaml` see below for example contents) in the project root directory. Then in the terminal run the following command `pre-commit install` and the setup should be complete and the checks will run next time you make a commit. Pre-commit is very flexible and can be configured to run only on specific commands and with multiple different checks. The example configuration below will run isort, flake8 and mypy every time a commit is made and highlight errors in the code. It is also possible to disable specific checks (i.e. `SKIP=flake8 git commit -m "foo"`) or all pre-commit checks (i.e. `git commit -m "foo" --no-verify`) if required.

Sample pre-commit configuration .pre-commit-config.yaml
```
repos:
  - repo: https://github.com/PyCQA/isort
    rev: 5.10.1  # Change this to reflect the version of isort that you have installed
    hooks:
      - id: isort
  - repo: https://github.com/PyCQA/flake8
    rev: 5.0.4  # Change this to reflect the version of flake8 that you have installed
    hooks:
      - id: flake8
  - repo: https://github.com/pre-commit/mirrors-mypy
    rev: 'v0.971'  # Change this to reflect the version of mypy that you have installed, note the string format
    hooks:
    -   id: mypy
        args: [--ignore-missing-imports, --follow-imports=silent]
        additional_dependencies: [types-python-dateutil, types-pyyaml, types-requests]. # Update this to reflect any type-stubs you have installed

```
Note: the type dependencies for mypy must be included in the `additional_dependencies` argument and `--follow-imports=silent` prevents mypy from reporting errors in files which have not changed when working with a local package.

### When and How to Overrule the Guidelines

As with most things, there are exceptions to the rule. From time to time, strict adherence to the PEP8 guidelines can make your code less readable, in these instances we can add an inline comment instructing flake8 and black to ignore a specific guidelines. For example, if you have written a line that strays over the recommended line length and breaking it up makes the code harder to read you can add the following comment to the end of the line which will prevent flake8 and black from flagging or correcting specific violations: `# noqa : E501`. Note that the E501 is specified, so that only a line length violation is ignored.

If there are multiple violations that you wish to ignore, you can list all of the codes separated by commas: `# noqa: E731,E123`. Finally, if you have a particularly bad line of code, you can ignore every error using simply `# noqa` with nothing after it. Some other useful variations from the flake8 and [mypy](https://mypy.readthedocs.io/en/stable/type_inference_and_annotations.html?highlight=type%3A%20ignore#silencing-type-errors) documentation examples are included below.

```python
# mypy requires `# type: ignore` to appear first
except ExceptionToCheck as e:  # type: ignore  # exceptions should not be type checked.

# can use to add useful user information to a noqa comment
y = 6  # noqa: ABC456  # TODO: will fix this later
```

Lastly, you may want to ignore violations in a whole file. A good example of this would be while committing some work in progress where non-complete sketches of desired functions and classes had been added. This can be done in two different ways:

1. By explicitly adding it to our list of excluded paths (in the flake8 configuration file, see above)
2. By adding `# flake8: noqa` to the file (ideally at the start of the file)

Useful Links
------------

[black Documentation](https://black.readthedocs.io/en/stable/index.html)

[flake8 Documentation](https://flake8.pycqa.org/en/latest/index.html)

[isort Documentation](https://pycqa.github.io/isort/index.html)

[mypy Documentation](https://mypy.readthedocs.io/en/stable/index.html)

[PEP8 - Style Guide for Python](https://peps.python.org/pep-0008/)

[Pre-commit](https://pre-commit.com/)

[typing Documentation](https://typing.readthedocs.io/en/latest/index.html)

Recommendations
---------------

*   All projects should use black, isort, mypy and flake8 to ensure that code quality is consistently high
    
    *   The CI/CD pipeline should be setup to run checks on merge requests
        
    *   Pre-commit hooks are advised to ensure that code will pass these checks and streamline the workflow