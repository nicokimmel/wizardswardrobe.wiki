## Swapping Quickslot
```Lua
SetCurrentQuickslot(10)
```
Will set your quickslot to the given ID (one of the red numbers). Useful when using Heroism potions at a specific boss.

![](https://media.discordapp.net/attachments/944091606829637642/946482784627736696/slots.jpg)


## HideGroup
```Lua
SLASH_COMMANDS["/hidegroup"]("true")
```
Will enable HideGroup. Don't forget to to add
```Lua
SLASH_COMMANDS["/hidegroup"]("false")
```
to the next setup if you want to disable it after a boss.