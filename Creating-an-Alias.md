There are three types of aliases that can be created.

## ❯ Single Alias
A **single** alias is for only one command. To create an **single** alias type `/sa single <name> <command>`, I.e. if you wanted to create an alias of `/clearinventory` called **clear**, you would type `/sa single clear /clearinventory`. Typing `/clear` would be the same as `/clearinventory`.

If you wanted to create an alias where the user can specify and argument or choice you would type `/sa single <name> <command> <args>`. I.e. If you wanted to create an alias of `/tp` called to, you would type `/sa single to /tp <args>`. The `<args>` part is a dynamic argument, more can be found [here](https://github.com/DarkBlade12/SimpleAlias/wiki/Dynamic-Arguments).

## ❯ Multiple Alias
A multiple alias is for two or more commands and works exactly the same as a single alias (Above). To create a **multiple** alias type `/sa multiple <name> <command1#command2>`. You can use dynamic arguments in multiple aliases too. I.e. If you wanted to create an alias to save you from death called save me, type `/sa multiple saveme /spawn#/gamemode 1 <sender_name>`. '<sender_name>' is another dynamic argument, more can be found [here](https://github.com/DarkBlade12/SimpleAlias/wiki/Dynamic-Arguments).

## ❯ Text Alias
A text alias displays text when a player uses it. To create an **text** alias use `/sa text <name> <line1#line2>`. You can use all [formatting codes](http://minecraft.gamepedia.com/Formatting_codes) in your alias. You can use [dynamic arguments](https://github.com/DarkBlade12/SimpleAlias/wiki/Dynamic-Arguments) but not all of them, only `<world_name>`, `<sender_group>`, `<balance>`, `<faction>` and `<sender_name>`.

***

### Next - [Commands & Permissions](https://github.com/DarkBlade12/SimpleAlias/wiki/Commands-&-Permissions)
### Previous - [Installing the Plugin](https://github.com/DarkBlade12/SimpleAlias/wiki/Installing-the-Plugin)