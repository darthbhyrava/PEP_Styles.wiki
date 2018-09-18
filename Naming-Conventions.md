### Overriding Principle
Names that are visible to the user as public parts of the API should follow conventions that reflect usage rather than implementation.

### Descriptive: Naming Styles
The following naming styles are commonly distinguished: 
- b (single lowercase letter) 
- B (single uppercase letter) 
- lowercase 
- lower_case_with_underscores 
- UPPERCASE 
- UPPER_CASE_WITH_UNDERSCORES 
- CapitalizedWords or CapWords, or CamelCase or StudlyCaps. 
- When using acronyms in CapWords, capitalize all the letters of the acronym. `HTTPServerError` over `HttpServerError`. 
- mixedCase (differs from CapitalizedWords by initial lowercase character!) 
- Capitalized_Words_With_Underscores (ugly!) 
- Not popular, but we can use short prefixes to group related names: st_mode, st_size, st_mtime and so on.
    - In Python, this style is generally deemed unnecessary because attribute and method names are prefixed with an object, and function names are prefixed with a module name.
- Some recognized styles:
    - `_single_leading_underscore`: weak "internal use" indicator
    - `single_trailing_underscore_`: used by convention to avoid conflicts with Python keywords
    - `__double_leading_underscore`: when naming a class attribute, invokes name mangling (inside class FooBar, `__boo` becomes `_FooBar__boo`).
    - `__double_leading_and_trailing_underscore__`: "magic" objects or attributes that live in user-controlled namespaces. E.g. `__init__`, `__import__` or `__file__`. Never invent such names; only use them as documented.


