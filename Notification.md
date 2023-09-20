# Notification System

Notification System is my custom renpy notification.

## Enable Notification

To enable the notification you need to add this in your project:

```renpy
call enable_notifyEx
```

## For Disable a game notification

For disable the game notification you need to add this in your project:

```renpy
call disable_notifyEx
```

## Exemple

```renpy
notify_add("This is a text notify")
notify_add("This is a text notify", image)
```
