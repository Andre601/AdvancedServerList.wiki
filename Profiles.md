## About

AdvancedServerList allows you to create multiple "profiles".  
A Profile is simply a YAML file that contains a priority, conditions, motd, player list and/or player count.

With the exception of priority are all other settings optional, tho at least one of motd, players or playerCount needs to be set to have a valid profile configuration.

## Options

- [Priority](#priority)
- [Conditions](#conditions)
- [MOTD](#motd)
- [Players](#players)
- [PlayerCount](#playercount)

----

### Priority
> **Type:** Integer  
> **Required:** Yes

Sets the priority for this profile. When checking available profiles will AdvancedServerList go through each in order of priority, starting with the highest number.  
It will go through each file until it finds one that has `conditions` returning true (Default when no conditions are set).

This means if you have a file with priority 0 and a condition that checks if a player uses 758 (MC 1.18) or older and another file with priority 1 and no condition will AdvancedServerList use the second file, even when the said player uses MC 1.18.

### Conditions
> **Type:** String List  
> **Required:** No

Allows you to define a collection of conditions that need to be met in order to have the profile displayed.  
This setting works best with a [higher priority](#priority) to make sure it is checked first before any other file.

Only when **all** conditions return true will the profile be shown.

#### Operants
The following operands are supported:

| Operant | Description |
| ------- | ---------------------------------- |
| `<`     | Checks if X is less than Y. In the case of non-integers will it simply compare the lengths of each string.               |
| `<=`    | Checks if X is less than OR equal to Y. In the case of non-integers will it simply compare the lengths of each string.   |
| `>`     | Checks if X is larger than Y. In the case of non-integers will it simply compare the lengths of each string.             |
| `>=`    | Checks if X is larger than OR equal to Y. In the case of non-integers will it simply compare the lengths of each string. |
| `=`     | Checks if X and Y are equal.                                                                                             |
| `!=`    | Checks if X and Y are NOT equal.                                                                                         |

**Important!**  
Due to how expressions are currently parsed can you only use one operant per entry!

#### Placeholders

Currently supported Placeholders:

| Placeholder       | Description                                                                  |
| ----------------- | ---------------------------------------------------------------------------- |
| `{playerVersion}` | Gets replaced with the protocol version the player uses (i.e. 759 for 1.19). |

Feel free to suggest more placeholders, but keep in mind that they may not work on all platforms.

### MOTD
> **Type:** String List  
> **Required:** No[^1]

Allows you to set the MOTD to display in the server list.  
The plugin will only use the first two lines provided. Any extra ones will be ignored.

Remove this option or set it to `motd: []` to not change the MOTD.

Basic colours such as `<aqua>` but also HEX colours (1.16+ only) and Gradients are supported through the MiniMessage format.

### Players
> **Type:** String List
> **Required:** No[^1]

Allows you to override the hover text that usually shows the players online.

Remove this option or set it to `players: []` to not change the player list.

Only basic colours through the MiniMessage format (i.e. `<aqua>`) are supported.

### PlayerCount
> **Type:** String  
> **Required:** No[^1]

Allows you to override the text that usually displays the current and total amount of players for the server.

Remove this option or set it to `playerCount: ''` to not change the player count text.

Only basic colours through the MiniMessage format (i.e. `<aqua>`) are supported.

[^1]: At least one of the options is required to have a valid profile!