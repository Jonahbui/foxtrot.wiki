# Adding Features
## Configuration Settings
### Adding Audio channels
1. Add constants for dictionary key to Globals.gd script
2. Update the create_config() function to include these new constants
3. Update the SettingsMenu scene and add new elements
4. Update the settings_menu.gd script to use these new elements by adding export variables and assigning them in the inspector, and functions if necessary.
5. Add audio channel to res://Audio/default_bus_layout.tres
6. In the Base.tscn and MainMenu.tscn update the audio sources to correspond to each new channel.

## Gameplay
### Adding levels
1. Create a scene.
2. As a root node, create a Node2D and name it 'Level' (case sensitive).
3. Add a Node2D called 'Items' (case sensitive)
4. Add a Node2D called 'Spawnpoint' (case sensitive)
    - For every entrance/exit/spawnpoint, add another Node2D with and name the Node2D to identify the position that the player can move to when entering a scene.
5. Attach the 'level.gd' script to the root node, Level, or any inherited script.