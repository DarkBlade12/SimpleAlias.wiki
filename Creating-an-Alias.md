There are four ways of creating an alias.

## ❯ `/alias create <name>`
This command creates a new alias with default settings, which are taken from the **template.yml**. After creating an alias with this command, head over to your **plugins/SimpleAlias/aliases** directory and customise the file named **<alias_name>.yml**.

## ❯ `/alias single <name> <command>`
This command creates an alias for a **single** command. It actually uses the default settings from the **template.yml**, but only adds an action which executes your command and adds it to the **Excecution_Order**. For example if you wanted to create an alias of `/clearinventory` called **ci**, you would type `/alias single ci clearinventory`. Typing `/ci` would execute the command `/clearinventory`.

## ❯ `/alias multiple <name> <command#command...>`
This command creates an alias for a **multiple** commands. It actually uses the default settings from the **template.yml**, but only adds the actions which execute your commands and adds them to the **Excecution_Order**. For example if you wanted to create an alias to save you from death called **saveme**, type `/alias multiple saveme /spawn#/gamemode 1 <sender_name>`. `<sender_name>` is a dynamic variable and will be replaced with the name of the player who executes the alias. (More information about dynamic variables can be found [here](https://github.com/DarkBlade12/SimpleAlias/wiki/Dynamic-Arguments)) Typing `/saveme` would execute the command `/spawn` and `/gamemode 1 <sender_name>`.

## ❯ `/alias message <name> <message>`
This command creates an alias for a **message**. It actually uses the default settings from the **template.yml**, but only adds an action which displays your message and adds it to the **Excecution_Order**. [Formatting codes](http://minecraft.gamepedia.com/Formatting_codes) starting with `&` instead of `§` and unicode starting with `\u` will be translated in the text. You can also use the [dynamic variables](https://github.com/DarkBlade12/SimpleAlias/wiki/Dynamic-Arguments) here.

***

### Next - [Commands & Permissions](https://github.com/DarkBlade12/SimpleAlias/wiki/Commands-&-Permissions)
### Previous - [Installing the Plugin](https://github.com/DarkBlade12/SimpleAlias/wiki/Installing-the-Plugin)