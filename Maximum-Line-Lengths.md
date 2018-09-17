- Limit non comment/docstring lines to a maximum of 79 characters.
- For flowing long blocks of text with fewer structural restrictions (docstrings/comments), 72 characters.
- Nominal line length can be increased from 80 to 100 characters (docstrings/comments still at 72)
- Wrap long lines using Python's implied line continuation inside parentheses, brackets and braces. 
- Long lines can also be broken over multiple lines by wrapping expressions in parentheses. 
- Try __NOT__ to use a backslash for line continuation, except in the case of:
    - Long, multiple with-statements which cannot use implicit continuation.
    ```
    with open('/path/to/some/file/you/want/to/read') as file_1, \
     open('/path/to/some/file/being/written', 'w') as file_2:
    file_2.write(file_1.read())
    ```
    - Same for assert statements. For multiple line indentation, refer to multiline-if statements.