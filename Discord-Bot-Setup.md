# Discord Bot Mode
## If you wish to use discord bot mode, you must do a few things first:

* Create/Obtain a Discord Server where you have the permissions to:
    * Invite the bot
    * Create a private text channel for you (and the bot)

       _I made a new server for this purpose_

*  Invite your bot to above Discord Server: 
    * Visit [the discord developer portal](https://discord.com/developers/applications)
    * Create a New Application and add it to your Personal Team
    * Go to the Bot page for your application (sidebar)
    * Add Bot
    * Here you can set the Bot's Username and Icon
        * No other options are necessary, however I recommend disabling the Public Bot switch
    * SAVE
    * Go to the OAuth2 page for your application (sidebar)
    * Copy the `CLIENT ID`
    * Replace your `CLIENT ID` with the one in the URL below:
        * https://discord.com/oauth2/authorize?client_id=123456789123456789&scope=bot
    * Visit the modified URL in your browser and add your Bot to your Discord Server
    
* Properly edit the `DISCORD` section of data/config.json
    * More information about this on the configuration page 

 
 
https://discord.com/oauth2/authorize?client_id=123456789123456789&scope=bot