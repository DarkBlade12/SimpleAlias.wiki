There are three types of aliases that can be created.

## Single Alias
A **single** alias is for only one command. To create an **single** alias type `/sa single <name> <command>`, I.e. if you wanted to create an alias of `/clearinventory` called **clear**, you would type `/sa single clear /clearinventory`. Typing `/clear` would be the same as `/clearinventory`.

If you wanted to create an alias where the user can specify and argument or choice you would type `/sa single <name> <command> <args>`. I.e. If you wanted to create an alias of `/tp` called to, you would type `/sa single to /tp <args>`. The `<args>` part is a dynamic argument, more can be found here.

##Multiple Alias
A multiple alias is for two or more commands and works exactly the same as a single alias (Above). To create a multiple alias type `/sa multiple <name> <command1#command2>`. You can use dynamic arguments in multiple aliases too. I.e. If you wanted to create an alias to save you from death called save me, type `/sa multiple saveme /spawn#/gamemode 1 <sender_name>`. <sender_name> is another dynamic argument, more can be found here.