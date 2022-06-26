## Swapping Quickslot
```Lua
SetCurrentQuickslot(4)
```
Will set your quickslot to the given ID (one of the red numbers). Useful when using Heroism potions at a specific boss.


![](https://user-images.githubusercontent.com/31391271/175799148-2e5dcef8-a493-4c46-9514-b31e2c7cf070.png)


## HideGroup
```Lua
SLASH_COMMANDS["/hidegroup"]("true")
```
Will enable HideGroup. Don't forget to to add
```Lua
SLASH_COMMANDS["/hidegroup"]("false")
```
to the next setup if you want to disable it after a boss.