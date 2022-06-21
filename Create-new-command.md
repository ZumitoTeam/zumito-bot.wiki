# Example
For creation of new command you just need to create a new js file under any subfolder of <project-path>/commands and start with this template:
```javascript
module.exports = {
	name : "", 
	aliases : [], 
	examples: [], 
	permissions: [],
	botPermissions: [], 
	hidden : true,  
	admin : false,  
	nsfw : false,  
	cooldown: 0, 
        slashCommand: true,
        dm: true,
        args: [{
		name: "Arg name displayed to users",
		description: "Description displayed to users",
		optional: true,
                type: "string",
	}],

	async execute(client, message, args){
        	// Command logic
		
    	}
}
```

# Explaination
## Attributes
Here is a little explanation of each attribute a command can have:
- **name**: Required parameter, lowercase, no spaces, the name of the command. That name will be used after the prefix.
- **aliases**: Array of strings, required but can be empty array, useful for shorter shortcut for the command.
- **examples**: Array of string, optional, example of command usage for users,
- **permissions**: Array of permissions user needs to be able to run that command.
- **botPermissions**: Array of permissions bot need for correct function of the command.
- **hidden**: indicates whether this command will be visible to users. It hides the command from help command. 
- **admin**: indicates if the command can only be executed by guild admins.
- **dm**: Indicates if the command can be executed in bot DM chat too.
- **nsfw**: If true, the command only can be executed in nsfw channels.
- **cooldown**: min time in ms before each run. This prevents users to spam the command.
- **slashCommand**: Boolean, It indicates if this command can be triggered by slash command.
- **Args**: Array of args declaration, mainly used for slash commands, but is good to have it on all commands.
  - name: Name of the argument. Shown to user.
  - description: Little description of that argument. shown to user.
  - optional: indicates if the argument is optional or mandatory
  - type: Indicates the type of the arg. if no type is defined, default type will be "string". it can be one of followings:
    - string: Text
    - boolean: true or false
    - channel: channel mention
    - integer: number without decimal values
    - mentionable: mention?
    - number: Number, accepts decimal values
    - role: role mention
    - user: user mention

## Methods
- **execute**: The function that the bot will execute when the command is called.
- **executeSlashCommand**: If this function is present, when command is called by slash command this function will be executed, if not, normal execute method will be executed. This is useful if the slash command requires different behaviour to work or to use extra features.
- **selectMenu**: Executed when interaction happens where the interaction custom id starts with the command name and is from select menu.

## Useful imports
There is a list of useful things you can import.
- localization: it allows translate string into multiple languages
  - import: ```require("@modules/localization.js");```
  - ussage: Documentation work in progress.
- Embed footer template: It allows you to set footer of an embed to the main bot footer template
  - Import: ```const { getFooter } = require("@modules/utils/data.js");```
  - Ussage: 
    ```js
      const embed = new Discord.MessageEmbed()
      .setFooter({ text: getFooter((message.author || message.member.user).tag), iconURL: (message.author || message.user).avatarURL({ dynamic: true }) })
    ```
- Custom emojis: It contains a list of emoji definitions of custom emojis.
  - Import: ```const emojis = require('@config/emojis.js');```
  - Ussage: ```emojis.channel```
  - Emoji definitions: https://github.com/fernandomema/Zumito/blob/main/config/emojis.js

## Notes
* If you have the bot in debug mode, the bot will reload the command every time you save the file, you will not need to restart the bot. Errors reloading command will appear in the console.