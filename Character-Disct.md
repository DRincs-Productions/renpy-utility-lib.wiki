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

```py
class Button:
    def __init__(
        self,
        id: #.....
        disabled: Union[bool, str] = False,
    ):
        self.disabled= disabled
        # ... 


    def is_disabled(self, flags: dict[str, bool] = {}) -> bool:
        """"If disabled is a string: get the value of the flags system"""
        if (isinstance(self.disabled, str)):
            return get_flags(self.disabled, flags)
        else:
            return self.disabled
```

#### Problem

```renpy
# ❌ Since it is defined with define this variable will not be able to be changed during execution. I cannot enable the button.
# ✅ However, since it is a constant I can not worry about saving different versions. I can change the value of id as I want.
define button = Button(id = "1", disabled = true)
```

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
