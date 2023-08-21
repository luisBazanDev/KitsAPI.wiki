# Allow sender commands

Removes the player's inventory and replaces it with the mentioned kit.<br>
/kitsapi set <kit-name> <player/all> - Permission `kitsapi.commands.kitsapi`

Unlike 'set', what it does is try to place the items in the configured slots, if the slot is occupied it will add it to another empty slot. If the inventory is full, the items are not given to you.<br>
/kitsapi add <kit-name> <player/all> - Permission `kitsapi.commands.kitsapi`

Permanently remove a kit from the configuration.<br>
/kitsapi delete <kit-name> <player/all> - Permission `kitsapi.commands.kitsapi`

Set permanent Kit to player or players.<br>
/kitsapi set-permanent <kit-name> <player/all> - Permission `kitsapi.commands.kitsapi`

Clear permanent Kit of player or players.<br>
/kitsapi clear-permanent <player/all> - Permission `kitsapi.commands.kitsapi`

# Allow player sender commands

Does exactly the same as the 'set' command.<br>
/kitsapi edit <kit-name> - Permission `kitsapi.commands.kitsapi`

Saves the player's inventory as a kit, if a kit with the same name already exists, it is replaced.<br>
/kitsapi save <kit-name> - Permission `kitsapi.commands.kitsapi`