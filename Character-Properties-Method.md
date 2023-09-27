# Character Properties Method

Since Ren'Py games are created to interact with characters, is very useful 'link' the varaibles of the game with the characters.

Into [Ren'Py Character](https://www.renpy.org/doc/html/dialogue.html#Character) yuo can add parameters with a name and a value that you like. This is very useful, but if you need these values to create a library you need users to respect a certain methodology when adding these variables.

So I want created a costant name for the variables of the characters, used into the my library.

This is a list of the variables ( **all variables are optional** ):

* `icon`: is a string with the name of the icon or path of the character icon. I used into the [NQTR-System](https://github.com/DRincs-Productions/NQTR-System) for the character icon.
* `info_screen`: is a string, this is a screen that contains the information of the character. This is used for example in the [DS-toolkit](https://github.com/DRincs-Productions/DS-toolkit).

Also to avoid problems in "what must be instantiated first" all [Ren'Py Character](https://www.renpy.org/doc/html/dialogue.html#Character) must istantiate into `init -1`.

example:

```renpy
init -1:
    define mc = Character("Player")
    define a = Character("Alice", icon = "icon/Alice.webp", info_screen = "a_info_screen")
    define an = Character("Ann", icon = "icon/Ann.webp")
```

