Welcome to the RPG-MAKER-MV-PLUGINS wiki!


Plugins I'd want to make (somewhat of a roadmap):
 - _**Greenworks/Steam SDK Wrapper**_ for RPG Maker MV with the **Default NWjs runtime 0.29.4**
 - _**Greenworks / Steam SDK Wrapper**_ for RPG Maker MV with the **latest NWjs Runtime** supported by Greenworks. (Other plugins might need updating to support that) so it's lower on the priority list.
 - _**Threaded state monitoring**_ to launch events during certain callback triggers, e.g. in the middle of battle, we can have a common event that would occur for the first or every time a certain threshold is met, such as in battle dialogue but we aren't able to determine what troop it's gonna be when we're trying to activate (saving us a headache of copy paste events in troops per map or doing a hacky variable and switch monitor)
 - Itch.io SDK wrapper - integration with their game launcher/achievement system
 - Some sort of twitch/youtube/tiktok api integration
 - some others that I'll add here over time when I come up with an idea.

Created Plugins:
GamepadInputRemapper - Allows reassignment of RPG Maker Actions to Buttons on Gamepad via the Plugin Manager (see comments in code on how to format the csv inside the plugin manager)

KeyboardInputRemapper - Exactly the same as Gamepad Input Remapper, but only for keyboard inputs. (both overwrite the default hash table in rpg_core.js at runtime, so if you muck up it's not permanent.)

AnalogueStickMovement - Allows the ability to use the analogue stick on a gamepad to control 4dir movement, assignable in the plugin manager (no code)

DynamicGamepadDetect - Dynamically checks for connection and disconnection of gamepads, and forces RPG Maker MV to initilise gamepad input when connected
a "plug and play" plugin

InBattleCheck ["BattleCheck"] (Very likely only helpful for programming, as events get blocked as soon as battle starts so it won't ever get updated in a parallel or autorun event)

Tracks battle state via a global switch, allowing you to check if the player is in battle using a conditional branch in events.

    Setup: Minimal; assign a global switch and use the plugin command BattleCheck.
    Use case: Sometimes you want a global event to trigger instead of creating multiple troop events.

AnalogueStickMovement

Enables use of one analogue stick (left or right) on a gamepad for:

    Four-directional movement
    UI controls

    Note: Only handles analogue stick input. Other controls are unaffected.

RunCommonEventOnce ["RunCommonEventOnce", "ResetOneTimeEvents", "RunCommonEventOnBattleStart", "RunCommonEventOnBattleEnd"]

A versatile plugin for running a global common event once.

    Supports generic parallel or autorun events.
    Allows triggering events at the start and end of battles.
    Setup: Please read the guide to configure correctly.

DefaultOptions

Exposes built-in RPG Maker MV options in the plugin manager:

    Allows setting default options for first-time players.
    Applies only when config.rpgsave does not exist.
    Makes deployment easier and improves the player’s first-time experience.

DefaultOptionsExtension

An extension for DefaultOptions:

    Adds an API to set custom default plugin options.
    Works dynamically for any additional options you want to define.
