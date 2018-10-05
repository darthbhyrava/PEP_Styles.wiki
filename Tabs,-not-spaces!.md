The [PEP](https://www.python.org/dev/peps/pep-0008/#id18) guidelines state that _spaces_ are the preferred method of indentation - I __strongly__ disagree.

[This](https://youtu.be/SsoOG6ZeyUI) is how I feel when people use spaces.

Please don't use spaces. I know I'm going against [92%](https://ukupat.github.io/tabs-or-spaces/) of all Python coders here, and against the holy PEP grail. But please don't.

Use tabs. Let's make the world a better place. Thank you. 

***

Now, Python 3 disallows mixing the use of tabs and spaces for indentation. We must keep the code consistent with whatever we choose to use (tabs!). Also, a tab should be equivalent to an indentation of 4 spaces. No more, no less.

When invoking the Python 2 command line interpreter with the -t option, it issues warnings about code that illegally mixes tabs and spaces. When using -tt these warnings become errors. 

***

Standard Linters like [pylint]() will throw up errors when you pass the modules through without converting tabs to spaces. Doesn't mean that you use tabs when you code, but means that you should convert tabs to spaces before pushing code. An extra step of compromise, but worth it if you want to utilize vanilla linters in your project.

