# Code Explanation
#### for those too dum to understand what it all means..
---
---
## Heres Some Code Explanations (ik there is some in the readme just deal with it)
---
---
##### Importing Modules And Config Files
```javascript
//So importing modules is a basic thing to know in nodejs so if you didnt already know this i suggest learning nodejs.
const Discord = require('discord.js'); //DiscordJS is required for making discord bots in nodejs and is imported this way.

const config = require('./config.json'); //The config file is made to keep some data objects organized. an example of 
// something in a config file is the bot token.
```
##### Start Discord Client
```javascript
const client = new Discord.Client(); //This literaly creates the client for the bot idk how to explain.
```
##### Let Urself Know The Bot Is Runnin Ok
```javascript
client.once('ready', () => { //This declares what happens when the client is started.
//"client.once" (once the client is [__]) "ready" (uhhhh started?).

    console.log('bot is up') //This just logs in the console that the bot is ready.
});
```
##### Client Login 
```javascript
client.login(config.client.token); //Logs into the client with your bot token (NOTE: DO NOT SHARE YOUR BOT TOKEN TO ANYONE THAT YOU DONT WANT CONTROLING YOUR BOT! IT IS A SUPER SECRET GLOBALY UNIQUE KEY THAT DEFINES YOUR DEVELOPER APP!)
//If you chose to not use a config file, you can just use "client.login('[token]')" 
```
##### Join VC
```javascript
client.on('message', async message => { //Defines what happens when a message is sent
//In this case it doesnt matter what the message is and the function is run no matter the content of the message.
//Client.on and all that is explained in the DiscordJS docs so go peep that out.

	if (message.member.voice.channel){ //If statement that checks if the sender of a message is in a VC.
		message.member.voice.channel.join(); //Joins whatever VC the sender of the message is in (If they are in one).
	}
});
```
##### Send DM To STFU When Person Talks
```javascript
client.on('guildMemberSpeaking', function(member, speaking){ //Defines what happens when user is speaking in VC.

	if (member.speaking = true){ //Checks if member is speaking.

		member.send('STFU') //DMs user to STFU
	}
})
```
