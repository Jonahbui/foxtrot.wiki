# Adding Features
## Configuration Settings
### Audio channels
1. Add constants for dictionary key to Globals.gd script
2. Update the create_config() function to include these new constants
3. Update the SettingsMenu scene and add new elements
4. Update the settings_menu.gd script to use these new elements by adding export variables and assigning them in the inspector, and functions if necessary.
5. Add audio channel to res://Audio/default_bus_layout.tres