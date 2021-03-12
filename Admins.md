# Admins
This page is meant to be a guide for admins installing and using this plugin.
## Installation
Go [**here**](https://www.spigotmc.org/resources/compressed-cobblestone.82112/) to download the jar file for the plugin.
Once the server has been started at least once and the plugins folder has been created, simply add the jar file into the folder, restart the server, and let all the files generate. As simple as that!
## Configuration
### If you are updating from plugin version 1.4.3 and below, please update your config.yml file even though the plugin doesn't alert you.
There are several plugin settings that can be configured for this plugin, most of which are explained in the config.yml file. Head into the plugins folder of your server, go into CompressedCobblestone, and you should find the file in there. To update the config file, simply delete the existing file and reboot the server to generate a new file. **If the console suggests an update for the config.yml file, please update to ensure compatibility and functionality.** If something happens to the config file, just go through the updating process.

Certain texts that the plugin uses can also be customized using language files. Add your own translations or alterations to the `CompressedCobble/languages` folder and set the `locale` accordingly in the config file. Note that leaving an empty string in the language file will disable the display of that text. It's advised to not change the default file for your own version control and traceability reasons. To update the default language file, simply delete the existing file and perform an action that would require pulling text from a language file. **If the console suggests an update to the language files, please update to ensure compatibility and functionality.**
## Commands and Permissions
Commands in this plugin begin with /cc. There are 5 commands in this plugin, three of which require permissions.

**/cc materials**<br>
Requires `cc.materials.use` permission. Gives the player one of every compressed cobblestone as well as several other necessary materials for crafting custom items. Mostly used for developing the plugin but may be helpful to admins, so I left it in there.

**/cc cobble**<br>
Also requires `cc.materials.use` permission. Gives the player one of every compressed cobblestone. Mostly used for developing the plugin but may be helpful to admins, so I left it in there.

**/cc tools [tier]**<br>
Requires `cc.tools.use` permission. Gives the player a full set of gear from a certain tier. A second argument is required which dictates what tier of gear the player will be given. Possible tiers include "t0" through "t10", "not", and "anti". Mostly used for developing the plugin but may be helpful to admins, so I left it in there.

**/cc craft**<br>
No permissions needed. Converts cobblestone in inventory excluding off-hand from low tier to high tier. A quick way to compress cobblestone without endless trips and clicks in the crafting inventory. Alerts the player when no cobblestone resources are available to craft.

**/cc help**<br>
No permissions needed. Redirects the player to this wiki for help.
