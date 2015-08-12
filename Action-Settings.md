The name/path of a setting can be used for the paramter `<setting>` of the commands:
* `/alias setaction <name> <action> <setting> <value>`
* `/alias addaction <name> <action> <setting> <value>`

***

### ❯ `Type`
**Name:** `Type`

**Accepted value:** `COMMAND` or `MESSAGE` (**Type**)

**Effect:** Determines the type of an action.

**Note:** This setting can only be changed manually and not via commands!

### ❯ `Enabled_Worlds`
**Name:** `Enabled_Worlds` or `EnabledWorlds`

**Default abbreviation name:** `enwo`

**Accepted value:** Valid world names seperated with `,`` ` (**String**)

**Effect:** Determines the worlds in which the action is enabled.

### ❯ `Enabled_Permission_Nodes`
**Name:** `Enabled_Permission_Nodes` or `EnabledPermissionNodes`

**Default abbreviation name:** `enpermno`

**Accepted value:** Permission nodes seperated with `,`` ` (**String**)

**Effect:** Determines the list of permission nodes of which the sender has to have at least one to enable the action.

### ❯ `Enabled_Permission_Groups`
**Name:** `Enabled_Permission_Groups` or `EnabledPermissionGroups`

**Default abbreviation name:** `enpermgr`

**Accepted value:** Valid group names seperated with `,`` ` (**String**)

**Effect:** Determines the list of permission group of which the sender has to be in at least one to enable the action.


### ❯ `Enabled_Params`
**Name:** `Enabled_Params` or `EnabledParams`

**Default abbreviation name:** `enpa`

**Accepted value:** Parameter matchers `<PARAM@INDEX>` seperated with `,`` ` (**String**)

**Effect:** Determines the list of parameters which have to match in order to enable the action.

### ❯ `Priority`
**Name:** `Priority`

**Default abbreviation name:** `prio`

**Accepted value:** Any number (**Integer**)

**Effect:** Determines priority of an action.

### ❯ `Translate_Color_Codes`
**Name:** `Translate_Color_Codes` or `TranslateColorCodes`

**Default abbreviation name:** `trcc`

**Accepted value:** `true` or `false` (**Boolean**)

**Effect:** Determines whether the color codes in the parameters will be translated for the action.

***

### ❯ `Command`
**Name:** `Command`

**Default abbreviation name:** `comm`

**Accepted value:** Command (**String**)

**Effect:** Determines the command of the action.

**Note:** This setting is only available for actions of the type `COMMAND`

### ❯ `Executor`
**Name:** `Executor`

**Default abbreviation name:** `exec`

**Accepted value:** `SENDER` or `CONSOLE` (**Executor**)

**Effect:** Determines the command executor of the action.

**Note:** This setting is only available for actions of the type `COMMAND`

### ❯ `Grant_Permission`
**Name:** `Grant_Permission` or `GrantPermission`

**Default abbreviation name:** `gperm`

**Accepted value:** `true` or `false` (**Boolean**)

**Effect:** Determines whether the sender gets the permission for the command granted.

**Note:** This setting is only available for actions of the type `COMMAND`

***

### ❯ `Text`
**Name:** `Text`

**Default abbreviation name:** `txt`

**Accepted value:** Single message or multiple lines (**String** or **List<String>**)

**Effect:** Determines the text of the action.

**Note:** This setting is only available for actions of the type `MESSAGE`

### ❯ `Broadcast`
**Name:** `Broadcast`

**Default abbreviation name:** `bcast`

**Accepted value:** `true` or `false` (**Boolean**)

**Effect:** Determines whether the message is broadcasted.

**Note:** This setting is only available for actions of the type `MESSAGE`

***

### Next - [FAQ](https://github.com/DarkBlade12/SimpleAlias/wiki/FAQ)
### Previous - [Settings](https://github.com/DarkBlade12/SimpleAlias/wiki/Settings)