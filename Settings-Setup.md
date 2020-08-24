### Settings Setup

This page will give you all the information you need to change the settings part of your configuration file(settings.yml). Note that most settings are contained in the timer. Check [Countdown Setup](https://github.com/Enzias/EasyDuels/wiki/Countdown-Setup) to find more information about the settings part.

***
* **check-for-updates**: If set to true, enable updates checker. If the version you are using on your server is not the latest version available, a message will be displayed in the console.

* **blocked-commands**: This part concerns commands that are blocked while a player is in a duel.
  * **all**: If set to true, every command will be blocked. If a set to false, no command will be blocked.
  * **blacklisted-commands**: If all is set to false, only those commands will be blocked. Tips: You can only put the start of the command (i.g: if you want to block the commands /tp <player> and /tp accept, you can only put 'tp' and the plugin will block every command that starts with 'tp').
  * **whitelisted-commands**: If all commands are blocked, those commands will no longer be blocked. Tips: You can only put the start of the command (i.g: if you want to unlock the commands /tp <player> and /tp accept, you can only put 'tp' and the plugin will unlock every command that starts with 'tp').

* **timer**: Please check [Countdown Setup](https://github.com/Enzias/EasyDuels/wiki/Countdown-Setup) to find more information about the settings part.
