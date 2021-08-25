For creation of new command you just need to create a new js file under any subfolder of <project-path>/commands and start with this template:
```javascript
module.exports = {
	name : "", // Main command, without prefix, lowercase
	description : "", // Command description, english
	aliases : [], // Command alias array, without prefix
	ussage : '', // Optional
	examples: [], // Optional
	permissions: [], // Array of required user permissions on guild to execute the command, Optional
	botPermissions: [], // Array of required bot permissions on guild to execute the command, Optional
	hidden : true,  // Show command on command list
	admin : false,  // Requires user to be admin to run this command
	nsfw : false,  // Allow command everywhere or nsfw channels only
	cooldown: 0,  // seconds the user needs to wait to be able to rerun this command

    async execute(client, message, args){
        // Command logic
		
    }
}
```

Notes:
* If you have the bot in debug mode, the bot will reload command everytime you save the file, you will not need to restart the bot. Errors reloading command will appear in the console.