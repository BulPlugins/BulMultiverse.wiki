<img id="commands" src="https://img.shields.io/badge/Commands-50C878?style=for-the-badge" alt="Commands" style="pointer-events: none;">

_[] = mandatory parameter_
_() = optional parameter_

| Command                         | Description                                                       |
|---------------------------------|-------------------------------------------------------------------|
| bmv create [World Name] (Flags) | Create a world with the given name and optionals flags            |
| bmv load [World Name]           | Load the target existing world                                    |
| bmv unload [World Name]         | UnLoad the target existing world (This doesn't remove the folder) |
| bmv set [World Name] [Flag]     | Set the flag for the target world                                 |
| bmv tp [World Name] (player)    | Teleport to the target world                                      |
| bmv list                        | List all the worlds managed by BulMultiverse                      |
| bmv infos (World Name)          | Display actual settings for the world                             |
| bmv help                        | Display the in-game help                                          |
| bmv flags                       | Display all the availables flag                                   |

<img id="permissions" src="https://img.shields.io/badge/Permissions-50C878?style=for-the-badge" alt="Permissions" style="pointer-events: none;">

The permission **`bulmultiverse.admin`** grants access to all commands.

However, you can also assign permissions for specific commands using the following syntax: bulmultiverse.COMMAND_NAME. For example, to grant permission only for
_/bmv tp_ command, set the permission **`bulmultiverse.tp`**, for the _/bmv list_ command **`bulmultiverse.list`** and so on..