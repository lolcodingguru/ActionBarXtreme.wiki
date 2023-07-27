# ActionBarXtreme

## Overview

ActionBarXtreme is a lightweight and easy-to-use plugin for Minecraft servers that allows you to create a permanent action bar that can be fully customized to display your server IP, announce events, or promote your server in any content creator's videos. In addition, the plugin includes an announce command that lets you broadcast messages to your members through the action bar, making it a great tool for communicating with your community.

## Installation

To install ActionBarXtreme, follow these steps:

* Download the latest jar file from the [resource page](https://www.spigotmc.org/resources/111234/) on the plugin's SpigotMC page.
* Upload the jar file to your plugins folder on your Minecraft server.
* Restart your server to load the plugin.

To update the plugin, simply replace the old jar file with the new one and make sure to save your configuration settings to avoid any resetting of the settings.

## Commands and Permissions

ActionBarXtreme provides the following commands:

* `/abx reload` - Reloads the plugin configuration. Requires the `abx.reload` permission.
* `/abx announce [duration] <message>` - Announces a message to the server through the action bar. The `duration` parameter is optional and specifies how long the message should be displayed, in seconds. The default duration can be set in the plugin configuration. Requires the `abx.announce` permission.

The plugin also provides the following permission nodes:

* `abx.reload` - Allows the use of the `/abx reload` command.
* `abx.announce` - Allows the use of the `/abx announce` command.

## Configuration

The plugin configuration file is located at `plugins/ActionBarXtreme/config.yml`. Here is an overview of the available settings:

### Global Settings

* `prefix` - The prefix that will appear before every announcement. For no prefix, leave as an empty string.

### Permanent Action Bar

* `PermanentActionBar.Enable` - Whether the permanent action bar is enabled.
* `PermanentActionBar.actionBarMessage` - The message to display in the permanent action bar. Supports color codes and alternating colors.
* `PermanentActionBar.duration` - The duration, in ticks, between alternating colors in the permanent action bar.
* `PermanentActionBar.MessageStyles` - The message styles to apply to the text in the permanent action bar.
* `PermanentActionBar.ChatColor` - The colors to use for alternating colors in the permanent action bar.

### Actionbar Announcements

* `Announcements.Enable` - Whether action bar announcements are enabled.
* `Announcements.defaultDuration` - The default duration, in seconds, for action bar announcements.

## Support

If you have any questions, encounter any issues, or would like to provide feedback or feature requests, I'm here to help. There are several ways you can get in touch with me:

* **SpigotMC:** You can contact me privately through SpigotMC, and you may also post a message or question on the discussion page of the resource page.
* **GitHub:** You can contact me privately through GitHub, or you may open an issue on the GitHub repository.
* **Discord:** You can contact me through Discord by adding me as a friend and sending me a message. My Discord username is @codingguru.

When you contact me, please provide as much information as possible about the issue you're experiencing, including any relevant error messages or logs. This will help me to quickly diagnose and resolve the issue. 

Don't hesitate to reach out to me if you have any feature requests, questions, or need help.

## METRICS NOTICE:

ActionBarXtreme uses bStats (https://bStats.org) to collect anonymous usage data. You can opt out of this by disabling metrics in the `config.yml` file in the `bStats` folder.


