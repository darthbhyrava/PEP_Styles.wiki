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
 - However, in a slice the colon acts like a binary operator, and should have equal amounts on either side (treating it as the operator with the lowest priority). In an extended slice, both colons must have the same amount of spacing applied. Exception: when a slice parameter is omitted, the space is omitted.
    ```
    ham[1:9], ham[1:9:3], ham[:9:3], ham[1::3], ham[1:9:]
    ham[lower:upper], ham[lower:upper:], ham[lower::step]
    ham[lower+offset : upper+offset]
    ```
 - Immediately before the open parenthesis that starts the argument list of a function call.
    ```
    Yes: spam(1)

    No:  spam (1)
    ```
 - Immediately before the open parenthesis that starts an indexing or slicing.
    ```
    Yes: dct['key'] = lst[index]

    No:  dct ['key'] = lst [index]
    ```
 - More than one space around an assignment (or other) operator to align it with another.
    ```
    Yes:
    x = 1
    y = 2
    long_variable = 3

    No:
    x             = 1
    y             = 2
    long_variable = 3
    ```
 - Avoid trailing whitespace anywhere.
 - Always surround binary operators with a single space on either side: assignment (=), augmented assignment (+=, -= etc.), comparisons (==, <, >, !=, <>, <=, >=, in, not in, is, is not), Booleans (and, or, not).
 - If operators with different priorities are used, consider adding whitespace around the operators with the lowest priority(ies). Use your own judgment; however, never use more than one space, and always have the same amount of whitespace on both sides of a binary operator.
    ```
    Yes:
    i = i + 1
    submitted += 1
    x = x*2 - 1
    hypot2 = x*x + y*y
    c = (a+b) * (a-b)
    
    No:
    i=i+1
    submitted +=1
    x = x * 2 - 1
    hypot2 = x * x + y * y
    c = (a + b) * (a - b)
    ```
 - Don't use spaces around the = sign when used to indicate a keyword argument or a default parameter value.
    ```
    Yes:
    def complex(real, imag=0.0):
        return magic(r=real, i=imag)

    No:
    def complex(real, imag = 0.0):
        return magic(r = real, i = imag)
    ```
 - Function annotations should use the normal rules for colons and always have spaces around the -> arrow if present.
    ```
    Yes:
    def munge(input: AnyStr): ...
    def munge() -> AnyStr: ...

    No:
    def munge(input:AnyStr): ...
    def munge()->PosInt: ...
    ```
- When combining an argument annotation with a default value, use spaces around the = sign (but only for those arguments that have both an annotation and a default)
    ```
    Yes:
    def munge(sep: AnyStr = None): ...
    def munge(input: AnyStr, sep: AnyStr = None, limit=1000): ...

    No:
    def munge(input: AnyStr=None): ...
    def munge(input: AnyStr, limit = 1000): ...
    ```
- Do not use compound statements:
    ```
    Yes:
    if foo == 'blah':
        do_blah_thing()
    do_one()
    do_two()
    do_three()

    No:
    if foo == 'blah': do_blah_thing()
    do_one(); do_two(); do_three()
    ``` 
- While sometimes it's okay to put an if/for/while with a small body on the same line, never do this for multi-clause statements. Also avoid folding such long lines!
    ```
    Yes:
    if foo == 'blah':
         fo_blah_thing()
    for x in lst:
        total += x
    while t < 10:
        t = delay()

    Rather not:
    if foo == 'blah': do_blah_thing()
    for x in lst: total += x
    while t < 10: t = delay()

    Definitely not:
    if foo == 'blah': do_blah_thing()
    else: do_non_blah_thing()
    try: something()
    finally: cleanup()
    do_one(); do_two(); do_three(long, argument,
                             list, like, this)
    if foo == 'blah': one(); two(); three()
    ```

