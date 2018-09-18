 - Trailing commas are usually optional except:
    - They are mandatory when making a tuple of one element
    ```
    Yes:
    FILES = ('setup.cfg',)
    OK, but confusing:
    FILES = 'setup.cfg',
    ```
    - In Python2, we have semantics for the print statement.  
    ``` print message, ```
 - When trailing commas are redundant, they are often helpful when a version control system is used, when a list of values, arguments or imported items is expected to be extended over time. Keep them over new lines.
    ```
    Yes:
    FILES = [
        'setup.cfg',
        'tox.ini',
        ]
    initialize(FILES,
               error=True,
               )

    No:
    FILES = ['setup.cfg', 'tox.ini',]
    initialize(FILES, error=True,)
    ```
