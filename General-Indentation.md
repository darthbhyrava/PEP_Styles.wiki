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
- Hanging indents should add a level (__IT'S-__)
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