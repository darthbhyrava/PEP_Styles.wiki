- Avoid extraneous whitespace in the following situations:
    - Immediately inside parentheses, brackets or braces.
    ```
    Yes: spam(ham[1], {eggs: 2})
    No: spam( ham[ 1 ], { eggs: 2 } )
    ```
    - Between a trailing comma and a following close parenthesis.
    ```
    Yes: foo = (0,)
    No:  bar = (0, )
    ```
    - Immediately before a comma, semicolon, or colon:
    ```    
    Yes: if x == 4: print x, y; x, y = y, x
    No:  if x == 4 : print x , y ; x , y = y , x
    ```