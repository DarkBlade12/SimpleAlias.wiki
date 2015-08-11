The name/path of a setting can be used for the paramter `<setting>` of the `/alias setaction <name> <action> <setting> <value>` or `/alias addaction <name> <action> <setting> <value>` command.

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

**Accepted value:** Parameter matchers (`<PARAM@INDEX>` seperated with `,`` ` (**String**)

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

### Next - [FAQ](https://github.com/DarkBlade12/SimpleAlias/wiki/FAQ)
### Previous - [Settings](https://github.com/DarkBlade12/SimpleAlias/wiki/Settings)