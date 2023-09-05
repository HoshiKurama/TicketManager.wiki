NOTE: THIS TUTORIAL IS SERIOUSLY OUT OF DATE. A NEW ONE WILL BE POSTED ON THE ADDON REPO SOON

***

TicketManager 5.2.0+ supports Discord Notifications. When enabled, certain ticket actions will cause the plugin to send a notification to a text channel. Before continuing, there are a few important things to note:
* TicketManager Discord integration is purely meant to be a notification system. As such, interactions with tickets from Discord is not possible.
* The bot is also localized. The language used is linked to the console locale chosen in the config file.
# Setup Instructions
TicketManager's Discord bot is ran on your MC server. As such, you will need to set up the discord bot yourself.

1. Go to [https://discord.com/developers/applications](https://discord.com/developers/applications) and log in. Once you log in, you might be greeted to Discord's web view. If this is the case, go to the website again. You should remain logged in and see the developer applications menu.
2. Click the "New Application" button in the top right corner. You will see a popup asking to name your application. You may name this anything, but my recommendation is to name it "TicketManager". Click continue. You should now see a page looking similar to the image below.
![Example](https://i.gyazo.com/9169cb95d89f19ea18e99cf8bcbb380a.png)
3. On the left navigation menu, click Bot. Then on the upper-right area, click on "Add Bot" and confirm. You should now see a page similar to the image below. This is the associated bot with the application. From here, you can give your bot a name and a profile picture at any time.
![Example](https://i.gyazo.com/989d0115c985ac7df0494b05f21e8709.png)
4. Ensure that "Public Bot" is toggled off. It's the first option beneath "Authorization Flow".
5. Click on "OAuth2" from the left navigation menu, click URL generator, scroll down, and fill out everything as described by the picture below. Copy and paste the generated link into a new tab as we will still need this tab.
![Example](https://i.gyazo.com/5c0871437e613b55feeea8e78f91e774.png)
6. Follow the instructions on the screen to add the bot to your server. Congratulations! You now have the bot added to your server! You're not done yet though. You may exit this tab.
7. Open Discord and go to Settings/Advanced. Turn on Developer mode.
8. Go to the server you invited the discord bot to and create a text channel. Put any restrictions you wish onto the channel. Just make sure the bot has access to it.
9. Right click the channel and select "Copy ID".
10. Open the TicketManager config file and scroll until you reach the Discord settings section. Paste the channel ID number into the place labeled "Discord_Channel_ID".
11. Move back to the original tab we left open and move back to the Bot tab. Just beneath the bot's username, you should see an area labeled "Token". Copy this token.
12. Open the TicketManager config file again, and paste the copied token into the section labeled "Discord_Bot_Token". Your config should look similar to this for the discord section:
![Example](https://i.gyazo.com/09fd29e1881d3d5949ff5bb5f138b870.png)
13. Make sure to enable the discord bot. You're done! On the next reload, TicketManager will enable the bot.