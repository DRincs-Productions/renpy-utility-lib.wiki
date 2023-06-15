Flags are Boolean values, a good use is for example in quests to know quickly if MC has the possibility to do a certain thing, after unlocking it somehow.  
Has the same alements as flag_keys, all set as False.   
I suggest to leave it empty and add the elements only if it is an initial value and set as True.   

```renpy
default flags = { # You can enhance the falg during the first (it is not recommended)
    "test2": True # it is not recommended
}
define flag_keys = [ # All flags must be defined here
    "test1",
    "test2",
]
```