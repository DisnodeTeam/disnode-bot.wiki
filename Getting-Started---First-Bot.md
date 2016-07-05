This tutorial will get on started on making a bot using all the available features of the Disnode Library. This will get updated as more features get added!

# Installing Disnode
`npm install disnode --save`
That simple! Note you will most likly have to compile many of the C Files used by 3rd party packages. Heres a great tutorial on how to set this up, but if its already setup on your machine, it should just build automatically.

# Getting API Keys
## Discord
1. Go to: [https://discordapp.com/](https://discordapp.com/) and create an account/login (Normal Discord user account is fine)
2. Then Navigate to More->Developers->MyApplications or go to https://discordapp.com/developers/applications/me
3. Click new application and fill out the info for your bot. (REDIRECT NOT NECESSARY FOR BOTS)
4. Then click Create Bot User.
5. Congrats you created your bot. Now bookmark this page as its info will be useful later on.


# Base Bot Code
Now you have the required packages and API Keys. Lets begin the code! We're going section by section here, but full source code will provided.

First things first lets require disnode at the top of our code.  
`var Disnode = require("disnode")`

Then we are going to create our bot using the Disnode constructor. We pass in our Discord Bot User Token. Now keep this private and our of your git commits (trust me).   
`var mybot = new DisnodeBot("DISCORD_BOTUSER_TOKEN")`

Now we are going to create an empty object for storing custom commands we right inside this bot class. More in this coming in a later tutorial.
`var myCommands = {}`

Now we have the base of our code and can start the bot by calling  
`mybot.startBot();`   
Nothing will happen. Sorry to get you hyped but we havn't assigned it to do anything. So shall we make it do something?

First things lets set our events. For ease of use I'm just going to paste all the events here and explain them.
`    mybot.on("Bot_Init", function () {      `
     `});  `
   
     `mybot.on("Bot_Ready", function(){      `
     `});     `

     `mybot.on("Bot_RawMessage", function(msg){     `
     `});    `

* `Bot_Init` Called when we start our bot.     
* `Bot_Ready` Called when the bot as successfully logged into Discord. (usually takes 1-2s)       
* `Bot_RawMessage` Called when Any Message is sent in any channel or server. Good for logging but for running commands we       have our own system you might enjoy ;)     

```
TO BE CONTINUED