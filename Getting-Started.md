# Installing and enabling it

**Needs Godot 2.0 or newer**

On your project's root, create an "addons" folder
Copy the contents of `/addons` to your project's `/addons` folder

Open your project in Godot go to `Project Settings`, click on the `Plugins` tab and enable SMRT

# Insert the node SMRT-Dialog

It must be a direct child of a node2D
[[insert add_node.png image]]

# Configure things

Really simple step, having the SMRT-Dialog node selected(it extends from a Path9frame)

[[insert configure_it.png image]]

1. Set a language file for the dialog system to read from
2. Select or create a `SpriteFrames` that will be used by SMRT for displaying a cool image of the character speaking
3. Select a texture for the visual signal that SMRT is waiting for the player input to continue
4. Change anything you wish

SMRT is SMRT, it doesn't care where you put it, it will always stay on the screen, in three possible positions:
* Top of the screen
* Middle of the screen
* Bottom of the screen

This parameter is read from the language file you should have loaded before.