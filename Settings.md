You would replace the `<setting>` part of `/sa setting <name> <setting> <args>` with one of these abbreviations.

## ❯ Settings

### Description:
Abbreviation name: `desc`

Args: Description of the alias (Unset by default)

Changes the description of the command.

### Executor:
Abbreviation name: `exec`

Args: `Sender` or `Console` (`Sender` by default)

Changes weather the command is sent from console or as Sender.

### Executable as Console:
Abbreviation name: `exac`

Args: `True` or `False` (`False` by default)

Changes weather the alias can be run from the console.

### Message:
Abbreviation name: `msg`

Args: Message (Unset by default)

This is shown to the Sender when the alias is used (Perhaps to tell them an action is complete)

### Cooldown Enabled:
Abbreviation name: `cdwne`

Args: `True` or `False` (`False` by default)

Changes weather the alias has a cool down.

### Cooldown:
Abbreviation name: `cdwn`

Args: Cooldown to be in seconds (Unset by default)

How long the delay before you can use the alias again.

### Permission Enabled:
Abbreviation name: `perme`

Args: `True` or `False` (`True` by default)

Changes weather a player is required to have a permission node to use the alias.

### Permission:
Abbreviation name: `perm`

Args: Permission node (`SimpleAlias.alias.<name>` by default)

Sets the permission node that is required for the user to use the alias.

### Permitted Groups Enabled:
Abbreviation name: `pgre`

Args: `True` or `False` (`False` by default)

Changes if the player is required to be in a certain group to use alias.

### Permitted Groups:
Abbreviation name: `pgr`

Args: Group (Unset by default)

Groups you want to permit to use the alias.

### Command:
Abbreviation name: `cmd`

Args: Command (Set on alias creation)

The command that is run when the alias is used.

### Disable Command:
Abbreviation name: `dcmd`

Args: `True` or `False` (`False` by default)

Weather the command is enabled or disabled.

### Disable Message:
Abbreviation name: `dmsg`

Args: Disabled Message (Default unknown command message by default)

What is show to a player when they try and use a disabled alias.

### Commands:
Abbreviation name: `cmds`

Args: <command1#command2...> (Set on alias creation)

The commands a multiple alias uses. This only works on multiple alias.

### Lines:
Abbreviation name: `lns`

Args: <line1#line2...> (Set on alias creation)

The lines of a text alias. This only works on a text alias.

***

### Next - 
### Previous - [Dynamic Arguments](https://github.com/DarkBlade12/SimpleAlias/wiki/Dynamic-Arguments)