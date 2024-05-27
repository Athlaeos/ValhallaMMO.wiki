Command arguments in <> are required, command arguments in [] are optional

| Command | Permission | Description |
| --- | --- | --- | 
| `/val` | `none` | The base command for ValhallaMMO features |
| `/val help <page>` | `valhalla.help` | Shows you all accessible /val commands |
| `/val exp <skill> <amount> [player]` | `valhalla.exp` | Allows you to give anyone any amount of any skill experience.<br> If no player is given, exp will be given to command sender |
| `/val recipes` | `valhalla.recipes` | Allows access to the recipe manager, allowing the user to create, edit, and delete recipes |
| `/val recipes new <type> <recipename>` | `valhalla.recipes` | Creates a new recipe of the given type with the given name.<br> The name must be unique |
| `/val recipes edit <recipename>` | `valhalla.recipes` | Directly brings up the recipe editor for the given recipe |
| `/val recipes copy <recipename> <recipecopyname>` | `valhalla.recipes` | Copies an existing recipe and gives the copy a new name.<br> Very useful if you need to make a large amount of similar recipes |
| `/val profile <skill> [player] ` | `valhalla.profile` or `valhalla.profile.other` | Shows the sender a full list of skill stats. <br>`valhalla.profile.other` is required if another player is added as target.<br> This command is unfinished, the resulting stat list doesn't look nice yet and cannot be translated |
| `/val reset <type> [player]` | `