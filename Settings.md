You would replace the `<setting>` part of `/sa setting <name> <setting> <args>` with one of these abbreviations.

## ❯ Settings

### ❯❯❯ Setting `Description`
**Abbreviation name:** `desc`

`<args>` = Description of the alias (Unset by default)

Changes the description of the alias which is displayed when you type `/sa details <name>`.

### ❯❯❯ Setting `Executor`
**Abbreviation name:** `exec`

`<args>` = `Sender` or `Console` (`Sender` by default)

Determines whether the command is always sent from console or from the executor itself.

### ❯❯❯ Setting `Executable as Console`
**Abbreviation name:** `exac`

`<args>` = `true` or `false` (`false` by default)

Determines whether the alias can be run from console.

### ❯❯❯ Setting `Message`
**Abbreviation name:** `msg`

`<args>` = Message (Unset by default)

This message will be sent to the Sender after the alias is executed (Perhaps to tell them an action is complete)

### ❯❯❯ Setting `Cooldown Enabled`
**Abbreviation name:** `cdwne`

`<args>` = `true` or `false` (`false` by default)

Determines whether the cooldown of the alias is enabled.

### ❯❯❯ Setting `Cooldown`
**Abbreviation name:** `cdwn`

`<args>` = Cooldown time in seconds (Unset by default)

This is the delay before you can use the alias again. (You can bypass the cooldown with the permission `SimpleAlias.bypass.cooldown`)

### ❯❯❯ Setting `Permission Enabled`
**Abbreviation name:** `perme`

`<args>` = `true` or `false` (`true` by default)

Changes whether a player is required to have a permission node to use the alias.

### ❯❯❯ Setting `Permission`
**Abbreviation name:** `perm`

`<args>` = Permission node (`SimpleAlias.alias.<name>` by default)

Sets the permission node that is required for a player to use the alias.

### ❯❯❯ Setting `Permitted Groups Enabled`
**Abbreviation name:** `pgre`

`<args>` = `true` or `false` (`false` by default)

Determines whether the permitted groups setting is enabled. (If this and the permission setting is enabled the plugin will allow the usage of the alias if a player has the permission or is in one of the permitted groups)

### ❯❯❯ Setting `Permitted Groups`
**Abbreviation name:** `pgr`

`<args>` = Group names, which have to be seperated with a space (Unset by default)

Groups you want to permit to use the alias.

### ❯❯❯ Setting `Command`
**Abbreviation name:** `cmd`

`<args>` = Command (Set on alias creation)

The command that is run when the alias is executed.

### ❯❯❯ Setting `Disable Command`
**Abbreviation name:** `dcmd`

`<args>` = `true` or `false` (`false` by default)

Determines whether the original command is disabled.

### ❯❯❯ Setting `Disable Message`
**Abbreviation name:** `dmsg`

`<args>` = Disable Message (Default unknown command message by default)

Message that is sent to a player if he tries to use a disabled command.

### ❯❯❯ Setting `Command`
**Abbreviation name:** `cmds`

`<args>` = `<command1#command2...>` (Set on alias creation)

The commands a multiple alias uses. (**Only works for multiple type aliases**)

### ❯❯❯ Setting `Lines`
**Abbreviation name:** `lns`

`<args>` = `<line1#line2...>` (Set on alias creation)

The lines of a text alias. (**Only works for text type aliases**)

***

### Next - [FAQ](https://github.com/DarkBlade12/SimpleAlias/wiki/FAQ)
### Previous - [Dynamic Variables](https://github.com/DarkBlade12/SimpleAlias/wiki/Dynamic-Variables)