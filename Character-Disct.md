# Character Disct

The Character Disct is a dictionary that contains all the characters in the game.
This is useful for get a value corresponding to a character, from olther libraries.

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

## Development possibilities

### Matching an character icon to a dictionary key

In renpy the use of dictionaries is very useful especially for linking renpy-managed values to our own values.

Since Ren'Py games are created to interact with characters, something similar is often used to link of one's values to a character:

```renpy
define character_values = {
    "mc" : {
        "icon" : "mc icon",
    },
    "alice" : {
        "icon" : "alice icon",
        "love" : 0,
    },
}
```

#### Problem

But how to pass my additional values to multiple libraries?

One solution would be to pass each class I am creating parameters to either a class or Ren'Py Character.

#### Solution

```renpy
# ✅ I can enable the button.
# ✅ However, since it is a constant I can not worry about saving different versions. I can change the value of id as I want.

define flag_keys = [
    "disabled_1"
]

define button = Button(id = "1", disabled = "disabled_1")

$ set_flags("disabled_1", True)

$ value = button.is_disabled(flags)
```
