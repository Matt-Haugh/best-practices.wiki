DRAFT

Introduction
------------

Code documentation is text you write alongside your code to explain what the code does, why it was written the way it is, and how to use it. We typically document code in two different locations, within the code itself and in supporting documentation.

Good documentation is very important during both development and deployment, as it provides mental context for both your future self, your collaborators and other stakeholders. Additionally, well documented code enhances the on-boarding experience of new users. You won't always be available to everyone who might use your code, so good documentation effectively scales the longevity and impact of your work. Finally, alongside automated testing, documentation can guard against future changes to the code base having unintended consequences.

In the following guide we’ll cover the topics below:

*   Docstrings
    
*   Comments
    
*   ReadMe files
    
*   Automated documentation publishing using Sphinx
    

Guide
-----

### Documentation within code

#### Docstrings

Docstrings are text providing information about a function written as the first statement in the body of a function or class, but they can also be used to document methods, modules and packages. The text typically describes the codes’s purpose, the arguments it takes, what it returns, and any other useful information such as examples of exceptions that can be raised, function calls and the expected return values. Function and class docstrings are particularly useful as most IDE’s have functionality that allows the display of docstrings in the editor, allowing a user to check parameters etc. without changing to a new tab/window to search for documentation.

In general every class and function should have full docstrings unless **all** of the following criteria are true:

*   the function/class is not externally visible (i.e. it’s not intended to be called outside the module)
    
*   it’s very short
    
*   it’s obvious
    

Even in the above instances, we recommend including a simple one line summary as a minimum.

Package docstrings should be placed at the top of the package’s `__init__.py` file. This docstring should list the modules and sub-packages that are exported by the package. Module docstrings are similar to class docstrings. Instead of classes and class methods being documented, it’s now the module and any functions found within. Module docstrings are placed at the top of the file even before any imports. Module docstrings should include the following:

*   A brief description of the module and its purpose
    
*   A list of any classes, exception, functions, and any other objects exported by the module
    

There are several different approaches to formatting of docstrings, which are for the most part equally suitable for use. Typically, a good approach is to pick one of the common styles at the start of a project and be consistent, we’d also recommend choosing a style which is compatible with documentation tools such as [sphinx](https://www.sphinx-doc.org/en/master/) (sphinx automatically generates html, pdf etc. documentation from your code). Good choices include [Numpy/Scipy](https://numpydoc.readthedocs.io/en/latest/format.html) or [Google](https://github.com/google/styleguide/blob/gh-pages/pyguide.md#38-comments-and-docstrings) styles. Additionally, since python 3.0, [type hints](https://docs.python.org/3/library/typing.html) can be provided in the function definition and we recommend that this practice is followed as it enables enforcement of type-checking as well as providing clear documentation. The examples below use the Numpy/Scipy style combined with type hints.

Function docstring example

```py
def add(num1: int, num2: int) -> int:
    """
    Add up two integer numbers.
    
    This function simply wraps the `+` operator, and does not
    do anything interesting, except for illustrating what is
    the docstring of a very simple function.
    
    Parameters
    ----------
    num1
        First number to add
    num2
        Second number to add
    
    Returns
    -------
    int
        The sum of `num1` and `num2`
    
    See Also
    --------
    subtract : Subtract one integer from another
    
    Examples
    --------
    >>> add(2, 2)
    4
    >>> add(25, 0)
    25
    >>> add(10, -10)
    0
    """
    return num1 + num2
```

Module docstring example

```py
"""
A one line summary of the module or program, terminated by a period.

Leave one blank line.  The rest of this docstring should contain an
overall description of the module or program.  Optionally, it may also
contain a brief description of exported classes and functions and/or usage
examples.

  Typical usage example:

  foo = ClassFoo()
  bar = foo.FunctionBar()
"""
```

#### Block and Inline Comments

The most granular level of code documentation are block and inline comments. These are used to explain particularly tricky or non-obvious code which can’t be simplified. A good rule of thumb is that if it’s something you’d need to explain or highlight in a code review, then it should have a comment. Block comments are several lines of comments before the operations commence whereas inline comments are placed at the end of a line of code. Choosing one over the other depends on both the length of the comment and the number of lines of code that the comment refers to. Long comments and multiple lines of code require block comments, whereas short comments for one line of code can be handled by an inline comment. Comments can also be used to label or tag specific sections of code where known issues or areas of improvement are located. Some examples are: `BUG`, `FIXME`, and `TODO`. These tags should only be used as temporary documentation as they’re used to mark sections of code with issues that need to be addressed.

Guidelines for comments (from [Jeff Atwood](https://blog.codinghorror.com/when-good-comments-go-bad/)):

1.  Keep comments as close to the code being described as possible. Comments that aren’t near their describing code are frustrating to the reader and easily missed when updates are made.
    
2.  Don’t use complex formatting (such as tables or ASCII figures). Complex formatting leads to distracting content and can be difficult to maintain over time.
    
3.  Don’t include redundant information. Assume the reader of the code has a basic understanding of programming principles and language syntax.
    
4.  Design your code to comment itself. The easiest way to understand code is by reading it. When you design your code using clear, easy-to-understand concepts, the reader will be able to quickly conceptualize your intent.
    

Inline comments can be included in regex if you use the [verbose](https://docs.python.org/3/library/re.html#re.VERBOSE) flag. These are particularly as regular expressions can be difficult to follow for infrequent users.

Comment examples:

```py
# This is a block comment which is used to explain how multiple
# lines of code work or provide space for a longer description.

# Below we use inline comments to indicate colours.
colors = [
    [213/255,94/255,0],         # vermillion
    [86/255,180/255,233/255],   # sky blue
    [230/255,159/255,0],        # orange
    [204/255,121/255,167/255]   # reddish purple
]

# TODO: Add condition for when val is None
if val > 0:
    print(val)

# regex documentation using the verbose flag and inline comments
a = re.compile(
    r"""\d +  # the integral part
    \.    # the decimal point
    \d *  # some fractional digits""",
    re.X
)
```

**Note:** Typically, inline comments should start at least 2 spaces away from the code with the comment character `#`, followed by at least one space before the text of the comment itself. However, as you can see in the colors example above it is sometimes useful to align comments to improve readability (your linter may disagree however 🙂 ).

#### README Files

Every repository should contain a README.md file in it’s root (or docs) directory. A README file is a markdown document explaining in brief what a project does, how to install it and who to contact if you’ve further questions. Code repository hosting platforms, such as github and gitlab, often render the README file on the repository landing page. Therefore, they are an important aspect of project documentation as they’re often the first item a user looks at when encountering your code.

The README should provide the following pieces of information:

*   What the project does
    
*   Why the project is useful
    
*   How users can get started with the project
    
*   How the source code is structured
    
*   Where users can get help with your project
    
*   Who maintains and contributes to the project
    

We will create a [cookiecutter](https://drivendata.github.io/cookiecutter-data-science/) repository template will contain a README.md file which is already formatted to have headings for the suggested content and a layout for the default repository structure.

A README file should only provide the information necessary for engineers and data scientists to get started using and contributing to your project. Longer documentation is best suited for wikis as described in [Feature: Project Documentation](https://novartisdevelop.atlassian.net/wiki/spaces/AIM/pages/207127675542/Feature%3A+Project+Documentation).

### Publishing Documentation:

Many of you will be familiar with the documentation hosted on the websites of most widely used python libraries (i.e. [pandas](https://pandas.pydata.org/pandas-docs/stable/) or [numpy](https://numpy.org/doc/stable/)). What you may not be aware of is that much of this content has been built automatically from the docstrings using a tool called [sphinx](https://www.sphinx-doc.org/en/master/index.html). Sphinx is a python documentation generator that was created to build the python documentation (although it has been expanded to other languages). Sphinx uses [reStructuredText](https://docutils.sourceforge.io/rst.html) as its markup language (these are .rst files) and has a very active community with multiple extensions to facilitate project documentation. Documentation can be built as HTML files and viewed locally using a browser or hosted online. The best practice we recommend is to set up your CI/CD pipeline to build the project documentation any time the main branch of the project changes and to host the documentation as close to the code as possible (i.e. on a wiki on repository platform that hosts the code or a confluence that is linked to in the README.md).

General steps to setup and use Sphinx:

1.  Install Sphinx to the project environment using conda or venv
    
2.  cd to the project root dir and run the following command `sphinx-quickstart`, this will create the basic files and directories that sphinx needs to build your docs
    
3.  Setup the Sphinx conf.py and pip install the packages that are required to handle numpy style docstrings with type hints (`numpydoc` & `sphinx-autodoc-typehints`)
    
4.  Create the api.rst, usage.rst and index.rst files
    
5.  Add a custom-module-template.rst to enable auto compiling of package docstrings ([template here](https://github.com/JamesALeedham/Sphinx-Autosummary-Recursion/blob/master/docs/_templates/custom-module-template.rst))
    
6.  Ensure that the docs/build dir is in your .gitignore file
    
7.  You can now build your docs locally by running the `make html` in the terminal, however a better way of doing this is to setup your project CI/CD pipeline to build the docs and host them on your code repository platform every time you push to the main branch
    

The steps above will be made easier by providing templates as part of a project cookiecutter template, however we recommend that the usage.rst and index.rst files are customised to best suit the project you’re working on.

#### Using Sphinx to Deploy to **GitLab** Pages

After you have setup a GitLab repository and pushed your code to GitLab, create a file named `.gitlab-ci.yml` in the root of your repository with the following contents:

```java
stages:
  - deploy

pages:
  stage: deploy
  image: continuumio/miniconda3
  before_script:
    - apt-get update && apt-get install make --no-install-recommends -y
    - conda env create -f environment.yml
    - source activate <name of your conda env>
  script:
    - python -m pip install .
    - cd docs && make html
  after_script:
    - mv docs/build/html/ ./public/
  artifacts:
    paths:
    - public
  rules:
    - if: $CI_COMMIT_REF_NAME == $CI_DEFAULT_BRANCH
```

**Note** your GitLab repository will need to have CI/CD runners enabled for this to work.

**TODO:** Describe how to setup sphinx to deploy to Azure DevOps
**TODO:** Describe how to setup sphinx to deploy to GitHub

Useful Links
------------

[Documenting Python Code: A complete guide - Real Python](https://realpython.com/documenting-python-code)

[Writing Comments in Python - Real Python](https://realpython.com/python-comments-guide/#python-commenting-basics)

[Typing - Python 3 Documentation](https://docs.python.org/3/library/typing.html)

[Style Guide - numpy](https://numpydoc.readthedocs.io/en/latest/format.html)

[Google Python Style Guide](https://github.com/google/styleguide/blob/gh-pages/pyguide.md#38-comments-and-docstrings)

[GitHub README guide](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes)

[Sphinx Documentation](https://www.sphinx-doc.org/en/master/)

[Eugene Yan's ML Design Doc Template](https://github.com/eugeneyan/ml-design-docs)

Best Practice Suggestions
--------------------------

*   Every module should have a docstring
    
*   Every function and class should have full docstrings unless **all** of the following are true:
    
    *   The function/class is not externally visible (i.e. it’s not intended to be called outside the module)
        
    *   It’s very short
        
    *   It’s obvious
        
*   Where the above is true, a one line summary should be used as a docstring
    
*   Type metadata should be documented using [type hints](https://docs.python.org/3/library/typing.html) rather than docstrings
    
*   Block and inline comments should be used to explain non-obvious code such as:
    
    *   Regular expressions
        
    *   Complex/non-obvious code
        
*   All docstrings are compiled and hosted alongside your code code (i.e. Gitlab pages, Confluence etc.)
    

Additional Tips
---------------

[Code spell checker](https://marketplace.visualstudio.com/items?itemName=streetsidesoftware.code-spell-checker) can be used with the following settings to enable spell checking of strings in VSCode

```java
"cSpell.languageSettings": [
    // This one works with Python
    {
        "languageId": "python",
        "includeRegExpList": [
            "/#.*/",
            "/('''|\"\"\")[^\\1]+?\\1/g",
            "strings"
        ]
    },
],
```

Type hints for `*args` and `**kwargs` are a little unintuitive. Type checkers know that these arguments are unpacked tuples and dictionaries respectively, and understand that the arguments will be of the type `tuple[_, ...]` and `dict[str, _]`. Therefore the only type hints you to define are the types of the contained arguments, i.e. `def foo(*args: str, **kwds: int):`. [Adam Johnson](https://adamj.eu/tech/2021/05/11/python-type-hints-args-and-kwargs/) has written a short blog on this topic.