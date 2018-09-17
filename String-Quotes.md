- Python doesn't discriminate between single quotes (') and double quotes ("). So choose one and stick to it. 
- Refer to a pretty practical [post](https://stackoverflow.com/a/56190/5070837) on the issue.
    - Double quotes for interpolation and natural language messages.
    ```
    msg = "Good morning to all of you!"
    print "Hi, my message for you is {}.".format(msg)
    ```
    - Single quotes for small strings
    - Triple quotes for docstrings:
      ```
      def new_message(language, message):
          """Return a language-appropriate string reporting the light count."""
          return message, language
      ```