## Setup
1. Download the latest release
2. Place it the addons folder in your project (if you don't have one make one)
3. Go to Edit > Project Settings > Plugins and enable the plugin
4. Click the input map and create a new action called "open_debug" (it has to be this exactly)
5. Bind "open_debug" to whatever key you want
6. Run the game and press that key to test if the console opens

## Using the log
CopperDC includes an in-game debug log. Note that Godot's `print()` and `printerr()` functions will not show their output in the in-game log. You must instead use `DebugConsole.log()` or `DebugConsole.log_error()`. These functions will also show their message in the Godot output tab.