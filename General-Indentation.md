### Indentation guidelines for general cases.
- Aligned with opening delimiter
```
foo = long_function_name(var_one, var_two,
			 var_three, var_four)
```
- More indentation to distinguish
```
def long_function_name(
		var_one, var_two, var_three,
		var_four):
	print(var_one)
```
- __Hanging indents should add a level__
``` 
foo = long_function_name(
	var_one, var_two,
	var_three, var_four)
```
- Hanging indents have spaces optional for the 'hanging' part
```
foo = long_function_name(
  var_one, var_two,
  var_three, var_four)
```
__DO NOT:__
- Put arguments on first line forbidden when not using vertical alignment
```
foo = long_function_name(var_one, var_two,
	var_three, var_four)
```
- Forget to use extra indentation when not evident
```
def long_function_name(
	var_one, var_two, var_three,
	var_four):
	print(var_one)
```
***
### If statements
The `if (` is 4 spaces long, hence visual confusion with 
the next line. Multiple ways to deal with this are: 
- __No extra indentation__
```
if (this is one line
    and this another):
    do_nothing()
```
- Add a comment, which will provide some distinction in editors supporting 
syntax highlighting.
```
if (this_is_one_thing and
    that_is_another_thing):
    # Since both conditions are true, we can proceed.
    do_something()
```
- Add some extra indentation on the conditional continuation line.
```
if (this_is_one_thing
        and that_is_another_thing):
    do_something()
```
***
### Closing Lines
The closing brace/bracket/parenthesis on multi line constructs may either line up under the first non-whitespace character of the last line of list (__my preference__):
```
my_list = [
    1, 2, 3,
    4, 5, 6,
    ]
result = some_function_that_takes_arguments(
    'a', 'b', 'c',
    'd', 'e', 'f',
    )
```
or it may be lined up under the first character of the line that starts the multiline construct, as in:
```
my_list = [
    1, 2, 3,
    4, 5, 6,
]
result = some_function_that_takes_arguments(
    'a', 'b', 'c',
    'd', 'e', 'f',
)
```