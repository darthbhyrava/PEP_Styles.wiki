### Overriding Principle
Names that are visible to the user as public parts of the API should follow conventions that reflect usage rather than implementation.

### Descriptive: Naming Styles
The following naming styles are commonly distinguished: 
- `b` (single lowercase letter) 
- `B` (single uppercase letter) 
- `cat` (lowercase)
- `cat_on_the_floor` (lower_case_with_underscores)
- `CAT` (UPPERCASE)
- `CAT_ON_THE_FLOOR` (UPPER_CASE_WITH_UNDERSCORES)
- `CatOnTheFloor` (CapitalizedWords or CapWords, or CamelCase or StudlyCaps. )
- When using acronyms in CapWords, capitalize all the letters of the acronym. `HTTPServerError` over `HttpServerError`. 
- `mixedCase` (differs from CapitalizedWords by initial lowercase character!) 
- `CAT_ON_THE_FLOOR` Capitalized_Words_With_Underscores (ugly!) 
- Not popular, but we can use short prefixes to group related names: `st_mode`, `st_size`, `st_mtime` and so on.
    - In Python, this style is generally deemed unnecessary because attribute and method names are prefixed with an object, and function names are prefixed with a module name.
- Some recognized styles:
    - `_single_leading_underscore`: weak "internal use" indicator
    - `single_trailing_underscore_`: used by convention to avoid conflicts with Python keywords
    - `__double_leading_underscore`: when naming a class attribute, invokes name mangling (inside class FooBar, `__boo` becomes `_FooBar__boo`).
    - `__double_leading_and_trailing_underscore__`: "magic" objects or attributes that live in user-controlled namespaces. E.g. `__init__`, `__import__` or `__file__`. Never invent such names; only use them as documented.

### Prescriptive: Naming Conventions
#### Names To Avoid
 - Never use `l`, `O`, `o` or `I` - they can be confused with one and zero.
 - Identifiers used in the standard library must be ASCII compatible.
#### Module and Package Names
 - Modules should have short, all-lowercase names. 
 - Underscores can be used in the module name if it improves readability. 
 - Python packages should also have short, all-lowercase names. The use of underscores is discouraged. 
#### Class Names
 - Class names should normally use the CamelCase convention.
 - The naming convention for functions may be used instead in cases where the interface is documented and used primarily as a callable.
 -  Most builtin names are single words (or two words run together), with the CapWords convention used only for exception names and builtin constants.
#### Type Variable Names
 - Names of [type variables](https://www.python.org/dev/peps/pep-0484/) should normally use CamelCase preferring short names: T, AnyStr, Num. It is recommended to add suffixes _co or _contra to the variables used to declare covariant or contravariant behavior correspondingly:
    ```
    from typing import TypeVar
    
    VT_co = TypeVar('VT_co', covariant=True)
    KT_contra = TypeVar('KT_contra', contravariant=True)
    ```
#### Exception Names
- Because exceptions should be classes, the class naming convention applies here. However, you should use the suffix "Error" on your exception names (if the exception actually is an error).
#### Global Variable Names
- 


