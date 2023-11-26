## Basic commands
First, create a script that will run on game startup. For example, this could be done by attaching the script to a node on the main menu.
Then, in that scripts ready function, you can instantiate your commands. Commands are created like this: <br>
`DebugConsole.add_command(id: String, function: Callable, functionInstance: Object, parameters: Array = [], getFunction: Callable = null)`<br>
- **id**: The name of the command. This will be the first word of the command.
- **function**: The function your command will run. Lambda functions do not work.
- **functionInstance**: The instance your function will be called on. Almost always set to `self`.
- **parameters** *(optional)*: The parameters of your command. More details in the next section.
- **getFunction** *(optional)*: A function that returns a value. The value will be displayed in the command hints. This is good if your command modifies a single value, so you can see what it's currently set to.

## Command parameters
Parameters are created like this:<br>
`DebugCommand.Parameter.new(name: String, type: DebugCommand.ParameterType, options: Array = [])`<br><br>
The parameter types available are:
- **Int**: A whole number
- **Float**: Any number, including decimals
- **String**: Text. Can be a single word, or multiple words wrapped in double quotes.
- **Bool**: A condition. Can be `true` or `false` (not case sensitive).
- **Options**: Allows the user to select from a list. For this you must put an array in the `options` parameter. If you fill in the `options` parameter on other parameter types, it will show up in the hints section, but will not restrict the options, more acting like suggestions.

## Setvar commands
Setvar commands are a quicker way of making simple commands. They are created like this:<br>
`DebugConsole.add_command_setvar(id:String, function:Callable, functionInstance:Object, type:DebugCommand.ParameterType, getFunction: Callable =null)`<br><br>
The `id`, `function`, `functionInstance`, and `getFunction` parameters are the same as creating a regular command. The function will automatically add a single parameter called "value", with the type given to the function. This is good for functions that just modify a single value. It is also recommended you set a get function for setvar commands.