### Commands

Here you can find all EasyDuels commands.
 ***

* Permissions for everything can be found [here](https://github.com/Enzias/EasyDuels/wiki/Permissions).
* \<argument> indicates the argument is required.
* [argument] indicates the argument is optional.
* Aliases: (You can set custom aliases in the settings.yml file) Basic aliases set in the config: easyduels, ed, duels, duel.

Command | Permission | Description
------------ | ------------- | -------------
/ed \<player> [money]| easyduels.money | Send a request to the specified player with money bet or not.
/ed accept \<player> | easyduels.duel | Accept a request from a specified player.
/ed deny \<player> | easyduels.duel | Deny a request from a specified player.
/ed queue | easyduels.queue | Join/Leave the duel queue.
/ed spectate | easyduels.spectate | Start/Stop spectating the current duel.
/ed help | easyduels.help | Send the player help message.
/ed profile | easyduels.myprofile | Show your experience profile.
/ed profile \<player> | easyduels.othersprofile | Show the experience profile of the specified player.
||
/ed admin \<player> \<player> [money]| easyduels.admin.manager | Force players to fight in a duel with money bet or not.
/ed admin queue \<player> | easyduels.admin.manager | Force a player to join the queue.
/ed admin lock | easyduels.admin.manager | Lock or unlock the arena (Lock the queue and request and delete all players in the queue).
/ed admin give <player> <amount> | easyduels.admin.rank | Give an amount of experience points to the specified player.
/ed admin take <player> <amount> | easyduels.admin.rank | Take an amount of experience points to the specified player.
/ed admin set <player> <amount> | easyduels.admin.rank | Set the amount of experience points for a specified player.
/ed admin reset <player> | easyduels.admin.rank | Reset the amount of experience points for a specified player.
/ed admin giveall <amount> | easyduels.admin.rankall | Give an amount of experience points to all connected players.
/ed admin takeall <amount> | easyduels.admin.rankall | Take an amount of experience points to all connected players.
/ed admin setall <amount> | easyduels.admin.rankall | Set the amount of experience points for all connected players.
/ed admin resetall | easyduels.admin.rankall | Reset the amount of experience points for all connected players.
/ed admin help | easyduels.admin.help | Send the admin help message.
/ed admin reload | easyduels.admin.reload | Reload the plugin.
/ed admin spawn<1/2> | easyduels.admin.set | Set the first or the second spawn point to your location.
/ed admin spectate | easyduels.admin.set | Set the spectate location to your location.
/ed admin lobby | easyduels.admin.set | Set the lobby location to your location.