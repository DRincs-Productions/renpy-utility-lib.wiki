# Character Disct

The Character Disct is a dictionary that contains all the characters in the game.
This is useful for get a value corresponding to a character, from olther libraries.
This Dictionary must contain the key and the value, the value must be a DRCharacter().

Example:

```renpy
define character_dict = {
    "mc": DRCharacter(character = mc, icon = mc_icon),
    "a": DRCharacter(character = a, icon = a_icon, info_screen = "a_info_screen"),
}
```

## DRCharacter

DRCharacter() is a class that contains following parameters:

* character: is required, this is the [Ren'Py Character](https://www.renpy.org/doc/html/dialogue.html#Character)
* icon: is required, this a icon of the character.
* info_screen: is optional, this is a screen that contains the information of the character. This is used from [DS-toolkit](https://github.com/DRincs-Productions/DS-toolkit).
