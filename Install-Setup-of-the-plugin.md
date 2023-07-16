# Installing the Plugin

To use the plugin you need to download the plugin at [Spigot](https://www.spigotmc.org/resources/whack-a-mole.106405/).
Once you've downloaded the plugin you drag and drop the plugin into your plugins folder and start your server.


## Dependencies
Depending on how "Vanilla" you keep your server, you may need to add some additional plugins.
The plugin uses two ways of payment when a player finishes a game.
Either you will need to set up a vanilla scoreboard system where players will earn their money.
Or you make use of an economy plugin.
If you use a Scoreboard system, you don't need to download additional plugins. If you use an economy plugin, you will need [Vault](https://www.spigotmc.org/resources/vault.34315/) and an economy plugin compatible with Vault (check the Vault spigot page to see which plugins are compatible).



***

# Setup
once you have installed the plugin and you launch it for the first time, you will have to set up the plugin before you can properly use it.

## Config file
The first thing you will need to do is change some things in the Config file.
The config file is set up in different sections which we will explain section by section.



### Notes
Here you will find two variables. one you can change and one you should never touch.

`Config Version: 1.5`: this is the current version of the config file, please leave this be since we only change this when we make a changement to the config file. When we make a changement to the config file you will receive a message in your console saying your config file is out of date and you should update it (copying your current settings, deleting the file, restarting your server to create the newest version, and then changing the old settings back to your previous settings.


`Language: en_US`: This is the language selector. this doesn't influence the config file, but it will influence every other message in the plugin, including the game save files. Right now you can choose between 'en_US' (English), 'nl_NL' (Dutch), and 'fr_FR' (French). if you speak another language and you wish to translate the plugin to your language then please let us know! 



***

### The Written Code
The written code is about customizable texts.
This section consists of three changeable variables. The first variable is written in Json.
In case you don't know how to use Json format, [here is a tutorial](https://minecraft.fandom.com/wiki/Raw_JSON_text_format).

`Actionbar Message`: This is the message displayed on the action bar (the message bar floating above the experience bar) when you're playing a game.
by default, this "WhackaMole your score is:" and _will_ display your current score, so keep that in mind when replacing this message.

`Hammer item`: WhackaMole is played by using a so-called "Hammer". By default, this is a golden_axe, but you are able to change this into any Minecraft item from Minecraft version 1.19.2.

`Hammer Name`: You can decide what the name is of the hammer item, this format supports hex colors and default Minecraft colors.



***

### The economy side