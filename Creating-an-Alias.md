There are four ways of creating an alias.

## ❯ /alias create <name>
This command creates a new alias with default settings, which are taken from the **template.yml**. After creating an alias with this command, head over to your **plugins/SimpleAlias/aliases** directory and customise the file named **<alias_name>.yml**.

## ❯ /alias single <name> <command>
This command creates an alias for a **single** command. It actually uses the default settings from the **template.yml**, but only adds an action which executes your command and adds it to the **Excecution_Order**. For example if you wanted to create an alias of `/clearinventory` called **ci**, you would type `/alias single ci clearinventory`. Typing `/ci` would execute the command `/clearinventory`.

## ❯ /alias multiple <name> <command#command...>
This command creates an alias for a **multiple** commands. It actually uses the default settings from the **template.yml**, but only adds the actions which execute your commands and adds them to the **Excecution_Order**. You can use dynamic arguments in multiple aliases too. I.e. If you wanted to create an alias to save you from death called save me, type `/sa multiple saveme /spawn#/gamemode 1 <sender_name>`. `<sender_name>` is another dynamic argument, more can be found [here](https://github.com/DarkBlade12/SimpleAlias/wiki/Dynamic-Arguments).

## ❯ Text Alias
A text alias displays text when a player uses it. To create an **text** alias use `/sa text <name> <line1#line2>`. You can use all [formatting codes](http://minecraft.gamepedia.com/Formatting_codes) in your alias. You can use [dynamic arguments](https://github.com/DarkBlade12/SimpleAlias/wiki/Dynamic-Arguments) but not all of them, only `<world_name>`, `<sender_group>`, `<balance>`, `<faction>` and `<sender_name>`.

***

### Next - [Commands & Permissions](https://github.com/DarkBlade12/SimpleAlias/wiki/Commands-&-Permissions)
### Previous - [Installing the Plugin](https://github.com/DarkBlade12/SimpleAlias/wiki/Installing-the-Plugin)