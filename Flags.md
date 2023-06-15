[Flags](https://github.com/DRincs-Productions/renpy-utility-lib/blob/master/game/renpy_utility_tool/flags.rpy) are Boolean values. Designed to have no problems with incompatibility of saves.

A good use is for example in quests to know quickly if MC has the possibility to do a certain thing, after unlocking it somehow.  

By default, values are false.

```renpy
default flags = { # You can enhance the falg during the first (it is not recommended)
    "test2": True # it is not recommended
}
define flag_keys = [ # All flags must be defined here
    "test1", # false
    "test2", # true
]
```