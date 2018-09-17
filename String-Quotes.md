- Python doesn't discriminate between single quotes (') and double quotes ("). So choose one and stick to it. 
- Refer to a pretty practical [post](https://stackoverflow.com/a/56190/5070837) on the issue.
    - Double quotes for interpolation and natural language messages.
    ```
    msg = "Good morning to all of you!"
    print "Hi, my message for you is {}.".format(msg)
    ```
    - Single quotes for small/symbol-like strings
    ```
    letter = 'a'
    ```
    - Triple quotes for docstrings:
    ```
    def new_message(language, message):
        """Return a language-appropriate string reporting the light count."""
        return message, language
    ```
    - Raw string literals for regular expressions even if they aren't needed.
    ```
     return re.search(r"(?i)(arr|avast|yohoho)!", message)
    ```
    - For quoting quotes, here's my preference:
    ```
    mystringliteral1="this is a string with 'quotes'"
    mystringliteral2="""this is a string with "quotes" and more 'quotes'"""
    ```