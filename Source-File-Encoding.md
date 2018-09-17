- Code in the core Python distribution should always use UTF-8 (or ASCII in Python 2).
- Files using ASCII (in Python 2) or UTF-8 (in Python 3) should not have an encoding declaration.
- Non-default encodings should be used only for test purposes or when a comment or docstring needs to mention an author name that contains non-ASCII characters; otherwise, using `\x`, `\u`, `\U`, or `\N` escapes is the preferred way to include non-ASCII data in string literals.
- For Python 3.0 and beyond, we refer to [PEP 3131](https://www.python.org/dev/peps/pep-3131/):
    - All identifiers in the Python standard library MUST use ASCII-only identifiers
    - SHOULD use English words wherever feasible (abbreviations/technical terms can be used which aren't English). In addition, string literals and comments must also be in ASCII.
    - The only exceptions are (a) test cases testing the non-ASCII features, and (b) names of authors.
- Imports should usually be on separate lines:
    ```
    import os
    import sys
    ```
    Not:
    ```
    import os, sys
    ```
    But this is okay:
    ```
    from subprocess import Popen, PIPE
    ```
- Python mandates that future-imports must appear in the module before any other code except docstrings:
`from __future__ import absolute_import`.
- Imports are always put at the top of the file, just after any module comments and docstrings, and before module globals and constants. 
- Imports should be grouped in the following order:
    - Standard library imports
    - Related third party imports
    - Local application/library specific imports
    There should be blank line between each group of imports.
- Absolute imports are better than relative imports. Go for this:
    ```
    import mypkg.sibling
    from mypkg import sibling
    from mypkg.sibling import example
    ```
    Over this:
    ```
    import  .sibling
    from . import sibling
    ```
 - When importing a class from a class-containing module, use this:
    ```
    from myclass import MyClass
    from foo.bar.yourclass import YourClass
    ```
    If there are name clashes, import explicitly:
    ```
    import myclass
    import foo.bar.yourclass
    ```
    and then use `myclass.MyClass` and `foo.bar.yourclass.YourClass`.
 - Avoid wildcard imports (`from module import *`) at all costs. They mess up as they make it unclear which names are present in the namespace, confusing both readers and many automated tools. 
    