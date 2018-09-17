- Code in the core Python distribution should always use UTF-8 (or ASCII in Python 2).
- Files using ASCII (in Python 2) or UTF-8 (in Python 3) should not have an encoding declaration.
- Non-default encodings should be used only for test purposes or when a comment or docstring needs to mention an author name that contains non-ASCII characters; otherwise, using \x, \u, \U, or \N escapes is the preferred way to include non-ASCII data in string literals.
- For Python 3.0 and beyond, we refer to [PEP 3131](https://www.python.org/dev/peps/pep-3131/)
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
    