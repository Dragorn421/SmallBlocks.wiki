Welcome to the SmallBlocks help!
# About
SmallBlocks is a Minecraft Bukkit Plugin that provides tools to convert a selection of blocks to a structure composed of armor stands, and to manipulate these armor stands.  
This plugin has been tested and will continue to be tested for now under Minecraft 1.8.9.  
This plugin is still under development and is not intended to be used on a public server.  
Code source of this plugin is available under the [MIT License](https://github.com/Dragorn421/SmallBlocks/blob/master/LICENSE).
# Author
I, Dragorn421, am the creator and only developer of SmallBlocks.
# Dependency
SmallBlocks relies on [WorldEdit](http://wiki.sk89q.com/wiki/WorldEdit) for its selection system.
# Commands
SmallBlocks adds only one command: `/smallblocks` and its alias `/sb`.
### Create a structure
`/smallblocks convert [hollow?] [rotation]`  
`hollow?` - Set to true to create a hollow structure, set to anything else otherwise. Defaults to false.  
`rotation` - Initial rotation of the structure around the y axis. Defaults to 0.  
This command requires you to make a WorldEdit selection. The structure will spawn at the lowest coordinates of the selection. If a structure is successfully created, its struct id will be sent to you in chat.
### Minimify your selection
`/smallblocks minimify`  
This command shows the smallest WorldEdit selection you could do that would include all the non-air blocks in your current selection. Selection would be shown in bricks and unnecessary selection in glass blocks. The current selection won't be changed.
### Move a structure
`/smallblocks move [struct id]`  
`struct id` : The id of the structure that should be moved.  
If the struct id is valid, the structure will move the same way as the player that ran this command, relatively to its previous position. If no struct id is provided, it will stop moving the struct being currently moved. Only one structure can be moved by a player at the same time.
### Remove a structure
`/smallblocks remove <struct id>`  
`struct id` : The id of the structure that should be removed.  
This will remove the structure, removing all the armor stands composing it.
### Rotate a structure
`/smallblocks rotate <struct id> <rotation>`  
`struct id` : The id of the structure that should be rotated.  
`rotation` : The rotation in degrees that should be applied.  
This will rotate the structure by the specified amount in degrees, around the y axis.
### Make a structure spin
`/smallblocks spin <struct id> <rotation> <interval>`  
`struct id` : The id of the structure that should be spinned.  
`rotation` : The rotation in degrees that should be applied.  
`interval` : The interval in ticks that should be between each rotation.  
This will spin the structure, making it rotate by the specified amount in degrees, around the y axis, every specified amount of ticks.
# Permissions
Anybody may use any command.
# Translations
The plugin and all the messages are written in english, there is no simple way to translate it currently. Maybe later when the plugin will be in a more polished version.
# Video
[SmallBlocks demonstration video - YouTube  
English subtitles available  
![SmallBlocks demonstration video](http://img.youtube.com/vi/1OkYgJRRjwg/0.jpg)](http://www.youtube.com/watch?v=1OkYgJRRjwg "Small Blocks - Minecraft Bukkit Plugin ")