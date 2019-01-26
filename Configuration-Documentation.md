## If you do not intend to change the default values, there's no need to include any of theese in your config
***
### General Server Settings
Server Config Option | Value Type | Default Value | Description
--- | :---: | :---: | ---
admintoolbox_enable | Boolean | True | `Enable / Disable` AdminToolbox from loading on server start
admintoolbox_colors | Boolean | False | `Enable/Disable` admintoolbox colors in server console (currently bugged)
***
### Damage Settings
Damage Config Option | Value Type | Default Value | Description
--- | :--- | :--- | ---:
admintoolbox_tutorial_dmg_allowed | List | -1 | What damage types the TUTORIAL role is allowed to take. -1 means no damagetypes allowed
admintoolbox_Round_damageMultiplier | Float | 1 | Multiplies all damage by this number
admintoolbox_endedRound_damageMultiplier | Float | 1 | Multiplies all damage by this number after round ends. For maximum chaos enter high number (10 or something) To turn off dmg on round end, enter `0`.
admintoolbox_decontamination_damagemultiplier | Float | 1 | Multiplies LCZ decontaimnent damage with the specified number
admintoolbox_block_role_damage | roleX:role1 |  |  Blocks damage between specified roles.
***
```yaml
#Examle. Chaos cannot damage Dboys, scientists cannot harm any MTF. (But opposite is fine for both)
admintoolbox_block_role_damage: 8:1,6:12:13:15
```
***
### Info Settings
Config Option | Value Type | Default Value | Description
--- | :---: | :---: | ---
admintoolbox_info_player_join | Boolean | True | Writes Playername in server console when player joins (Currently only works for players joining, not leaving)
***
### Intercom Settings
Intercom Config Option | Value Type | Default Value | Description
--- | :---: | :---: | ---
admintoolbox_intercom_whitelist | ServerRole:SpeakTime:CooldownTime | | Whitelist of server roles (roles from `config_remoteadmin.txt` with specific time settings
admintoolbox_intercom_steamid_blacklist | SteamID64 |  | List of people who cannot use the intercom
admintoolbox_intercomlock | Boolean | False | If true locks the intercom for non-whitelisted players
admintoolbox_block_role_damage | Dictionary | 2:2 | What roles cannot damage other roles. See example under
admintoolbox_round_info | Boolean | True | Displays round-count and dudation on start/end of round
***
### Logfile Settings 
Logfile Config Option | Value Type | Default Value | Description
--- | :---: | :---: | ---
admintoolbox_log_teamkills | Boolean | False | Writes teamkills to the AT logfile
admintoolbox_log_kills | Boolean | False | Writes non-team kills to the AT logfile
admintoolbox_log_commands | Boolean | False | Writes command usage to the AT logfile

>(file will be created in the `%AppData%\Roaming\SCP Secret Laboratory\ATServerLogs` folder
***
### Debug Settings
Config Option | Value Type | Default Value | Description
--- | :---: | :---: | ---
admintoolbox_debug_damagetypes | List | All human player damage ID's | What damage types to detect. 
admintoolbox_debug_player_damage | Boolean | False | Displays all non-friendly kills in server console.
admintoolbox_debug_friendly_damage | Boolean | False | Displays team damage in server console.
admintoolbox_debug_player_kill | Boolean | False | Displays all non-friendly kills in server console.
admintoolbox_debug_scp_and_self_killed  | Boolean | False | Displays suicides, granade kills and SCP kills in server console.
admintoolbox_debug_friendly_kill | Boolean | True | Displays teamkills in server console.
***
>Find a complete list of DamageID's, RoleID's and more [HERE](https://github.com/Rnen/AdminToolbox/blob/master/.github/RESOURCES.md)