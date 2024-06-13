Automatic animations and sounds can be played when an attack roll is detected. This requires the attacker have their own token selected (if they control more than one in the current scene) and their target targeted (players can double right click to target). The sounds and animations are configurable per skill via the settings, and a warning is flashed if the conditions are not met.

This feature can be turned off via the settings.

# Configuration

You can set animations in three different ways:
- Globally
- By weapon name
- Per instance of weapon

More specific options will overwrite less specific options.

## Global Configuration
The module settings allows you to configure the animation, times to play the animation, and sound based on the skill of the weapon in use. These settings are under the module, then "attack animation" sub window. These settings are overwritten by the two options below.

![image](https://github.com/wrycu/StarWarsFFG-Enhancements/assets/4709746/c70d3e73-e66c-42be-8094-475f8ea11783)

## By Weapon Name
You can also set animations for any weapon matching a specific name. Once any match is found, no further matches are checked. Be careful with the order you define!

These are configurable from the scene controls.

To set a new entry:
- Select `new item`
- Enter a weapon name (e.g. `blaster`)
- Select animation file and count, select audio (the count should be lower_limit-upper_limit, e.g. `2-3`)
- Click `update selected entry`
- Click `commit changes`

To update an existing entry:
- Select the item
- Make desired changes
- Click `update selected entry`
- Click `commit changes`

![NVIDIA_Overlay_2024-06-12_21-56-40](https://github.com/wrycu/StarWarsFFG-Enhancements/assets/4709746/f7996a4b-e617-4116-981c-4f3508aec5aa)

## Per Instance of Weapon
You can also set the animations for a specific instance of a weapon on a specific actor.

These are configurable from the scene controls.

To do so,
- Select the actor
- Select the item 
- Select animation file and count, select audio (the count should be lower_limit-upper_limit, e.g. `2-3`)
- Click `set custom data` to save it or `reset` to use the global settings.

![NVIDIA_Overlay_2024-06-12_22-01-58](https://github.com/wrycu/StarWarsFFG-Enhancements/assets/4709746/f22a78a5-7d6e-46ba-b3fc-e84cbabe5e88)

