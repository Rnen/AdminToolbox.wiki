## GhostMode 
All bools but the first "Enabled" is optional
>Note that the SMod `sm_enable_ghostmode` config needs to be set to true to use GHOSTMODE

### Command usage:
`GHOSTMODE (Player) (Enabled/Disabled) <Boolean: Visible to Spectator> <Boolean: Visible when speaking>`

List of Aliases for the word `GHOSTMODE`
:--
GH
GHOST
GHOSTM

### Examples:
Command | Player | Bool: Enabled | Bool: Visible to Spectators | Bool: Visible when speaking | Description
--- | :---: | :---: | :---: | :---: | ---
GHOST | Evan | true | | | This would enable ghostmode with `visible to spectator` & `visible when speaking` to true
GHOSTMODE | Hubert | true | false | | This would enable ghostmode without beeing visible to spectators
GH | * | true | | | Would enable ghostmode for all players
GHOSTM | LIST / GET | | | | Would list all players with GHOSTMODE active