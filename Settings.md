The name/path of a setting can be used for the paramter `<setting>` of the `/alias setting <name> <setting> <value>` command

***

### ❯ `General_Settings.Description`
**Default abbreviation name:** `desc`

**Accepted value:** Description of the alias (**String**)

**Effect:** Changes the description of the alias which is displayed when you type `/alias details <name>` or `/? <name>`.

### ❯ `General_Settings.Executable_As_Console`
**Default abbreviation name:** `exac`

**Accepted value:** `true` or `false` (**Boolean**)

**Effect:** Determines whether the alias can be executed as console.

### ❯ `General_Settings.Enabled_Worlds`
**Default abbreviation name:** `enwo`

**Accepted value:** Valid world names seperated with `,`` ` (**String**)

**Effect:** Determines the worlds in which the alias is enabled.

### ❯ `General_Settings.Execution_Order`
**Default abbreviation name:** `exor`

**Accepted value:** Valid action names seperated with `, ` (**String**)

**Effect:** Determines the order of actions which will be executed.

***

### ❯ `General_Settings.Usage_Check.Enabled`
**Default abbreviation name:** `uscen`

**Accepted value:** `true` or `false` (**Boolean**)

**Effect:** Determines whether the usage check for an alias is enabled.

### ❯ `General_Settings.Usage_Check.Min_Params`
**Default abbreviation name:** `uscminp`

**Accepted value:** Any number higher than **-1** (**Integer**)

**Effect:** Determines the minimum amount of parameters for the alias to execute.

### ❯ `General_Settings.Usage_Check.Max_Params`
**Default abbreviation name:** `uscmaxp`

**Accepted value:** Any number higher than **-1** (**Integer**)

**Effect:** Determines the maximum amount of parameters for the alias to execute.

### ❯ `General_Settings.Usage_Check.Message`
**Default abbreviation name:** `uscme`

**Accepted value:** Message for the sender (**String**)

**Effect:** Determines the message which is displayed when the usage check conditions are not met.

***

### ❯ `General_Settings.Permission.Enabled`
**Default abbreviation name:** `permen`

**Accepted value:** `true` or `false` (**Boolean**)

**Effect:** Determines whether the permission for an alias is enabled.

### ❯ `General_Settings.Permission.Node`
**Default abbreviation name:** `permno`

**Accepted value:** Permission node (**String**)

**Effect:** Determines the permission node of an alias.

### ❯ `General_Settings.Permission.Groups`
**Default abbreviation name:** `permgr`

**Accepted value:** Valid group names seperated with `,`` ` (**String**)

**Effect:** Determines the permission groups of an alias.

### ❯ `General_Settings.Permission.Message`
**Default abbreviation name:** `permme`

**Accepted value:** Message for the sender (**String**)

**Effect:** Determines the message which is displayed when the sender has no permission.

***

### ❯ `General_Settings.Delay.Enabled`
**Default abbreviation name:** `delen`

**Accepted value:** `true` or `false` (**Boolean**)

**Effect:** Determines whether the delay for an alias is enabled.

### ❯ `General_Settings.Delay.Cancel_On_Move`
**Default abbreviation name:** `delcom`

**Accepted value:** `true` or `false` (**Boolean**)

**Effect:** Determines whether the alias execution is cancelled when the sender moves.

### ❯ `General_Settings.Delay.Duration`
**Default abbreviation name:** `deldur`

**Accepted value:** Any number higher than **0** (**Integer**)

**Effect:** Determines the delay duration.

### ❯ `General_Settings.Delay.Message`
**Default abbreviation name:** `delme`

**Accepted value:** Message for the sender (**String**)

**Effect:** Determines the message which is displayed after alias execution when the delay is enabled.

### ❯ `General_Settings.Delay.Cancel_Message`
**Default abbreviation name:** `delcme`

**Accepted value:** Message for the sender (**String**)

**Effect:** Determines the message which is displayed when the alias execution is cancelled.

***

### ❯ `General_Settings.Cooldown.Enabled`
**Default abbreviation name:** `coolen`

**Accepted value:** `true` or `false` (**Boolean**)

**Effect:** Determines whether the cooldown for an alias is enabled.

### ❯ `General_Settings.Cooldown.Duration`
**Default abbreviation name:** `cooldur`

**Accepted value:** Any number higher than **0** (**Integer**)

**Effect:** Determines the cooldown duration.

### ❯ `General_Settings.Cooldown.Message`
**Default abbreviation name:** `coolme`

**Accepted value:** Message for the sender (**String**)

**Effect:** Determines the message which is displayed when the alias is still on cooldown.

***

### ❯ `General_Settings.Cost.Enabled`
**Default abbreviation name:** `costen`

**Accepted value:** `true` or `false` (**Boolean**)

**Effect:** Determines whether the cost for an alias is enabled.

### ❯ `General_Settings.Cost.Amount`
**Default abbreviation name:** `costam`

**Accepted value:** Any point number higher than **0** (**Double**)

**Effect:** Determines the cost amount.

### ❯ `General_Settings.Cost.Message`
**Default abbreviation name:** `costme`

**Accepted value:** Message for the sender (**String**)

**Effect:** Determines the message which is displayed when the sender does not have enough money.

***

### ❯ `General_Settings.Logging.Enabled`
**Default abbreviation name:** `logen`

**Accepted value:** `true` or `false` (**Boolean**)

**Effect:** Determines whether the logging of an alias is enabled.

### ❯ `General_Settings.Logging.Message`
**Default abbreviation name:** `costme`

**Accepted value:** Message for the console (**String**)

**Effect:** Determines the message which is displayed in the console when an alias is executed.

***

### Next - [FAQ](https://github.com/DarkBlade12/SimpleAlias/wiki/FAQ)
### Previous - [Dynamic Variables](https://github.com/DarkBlade12/SimpleAlias/wiki/Dynamic-Variables)