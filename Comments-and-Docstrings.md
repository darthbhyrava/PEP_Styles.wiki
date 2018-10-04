- Comments should always be up-to date.
- Comments should be complete sentences. 
- The first word should be capitalized, unless it is an identifier that begins with a lower case letter.
- Block comments consist of one or more paragraphs built out of complete sentences, each ending in a period.
- You should use two spaces after a sentence-ending period in multi- sentence comments, except after the final sentence.
- When writing English, follow Strunk and White.
- Block Comments:
    - Block comments generally apply to some (or all) code that follows them, and are indented to the same level as that code. Each line of a block comment starts with a # and a single space (unless it is indented text inside the comment).Paragraphs inside a block comment are separated by a line containing a single #.
- Inline Comments:
    - Use these sparingly, and never to state the obvious. Separated by at least 2 spaces (I prefer 4) and start with a # and a space.
- Documentation Strings (refer to [PEP 257](https://www.python.org/dev/peps/pep-0257/) for more detail)
    - Triple quotes are used even though the string fits on one line. This makes it easy to later expand it.
    - The closing quotes are on the same line as the opening quotes. This looks better for one-liners.
    - There's no blank line either before or after the docstring.
    - The docstring is a phrase ending in a period. It prescribes the function or method's effect as a command ("Do this", "Return that"), not as a description; e.g. don't write "Returns the pathname ...".
    - The one-line docstring should NOT be a "signature" reiterating the function/method parameters (which can be obtained by introspection). Don't do:
    ```
    def function(a, b):
        """function(a, b) -> list"""
    ```
#### Multiline Docstrings
    - Multi-line docstrings consist of a summary line just like a one-line docstring, followed by a blank line, followed by a more elaborate description. The summary line may be used by automatic indexing tools; it is important that it fits on one line and is separated from the rest of the docstring by a blank line. The summary line may be on the same line as the opening quotes or on the next line. The entire docstring is indented the same as the quotes at its first line (see example below). 
    -
    - Write docstrings for all public modules, functions, classes, and methods. Docstrings are not necessary for non-public methods, but you should have a comment that describes what the method does. This comment should appear after the def line.
    -  The """ that ends a multiline docstring should be on a line by itself. One-line """ should be on the same line.