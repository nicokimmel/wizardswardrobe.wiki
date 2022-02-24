## Swapping Quickslot
```Lua
SetCurrentQuickslot(10)
```
Will set your quickslot to the given ID (one of the red numbers). Useful when using Heroism potions at a specific boss.

![](https://media.discordapp.net/attachments/937471521943855155/937473715623587890/unknown.png?width=377&height=266)


## HideGroup
```Lua
SLASH_COMMANDS["/hidegroup"]("true")
```
Will enable HideGroup. Don't forget to to add
```Lua
SLASH_COMMANDS["/hidegroup"]("false")
```
to the next setup if you want to disable it after a boss.