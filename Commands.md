### Commands

Here you can find all EasyDuels commands.
 ***

* Permissions for everything can be found [here](https://github.com/Enzias/EasyDuels/wiki/Permissions).
* \<argument> indicates the argument is required.
* [argument] indicates the argument is optional.
* Aliases: (You can set custom aliases in the settings.yml file) Basic aliases set in the config: easyduels, ed, duels, duel.

Command | Permission | Description
------------ | ------------- | -------------
/ed \<player> | easyduels.duel | Send a request to the specified player.
/ed \<player> [money]| easyduels.money | Send a request to the specified player with money bet.
/ed accept \<player> | easyduels.duel | Accept a request from a specified player.
/ed deny \<player> | easyduels.duel | Deny a request from a specified player.
/ed queue join | easyduels.queue | Join the duel queue.
/ed queue leave | easyduels.queue | Leave the duel queue.
/ed spectate join | easyduels.spectate | Start spectating the current duel.
/ed spectate leave | easyduels.spectate | Stop spectating the current duel.
/ed help | easyduels.help | Send the player help message.
||
/ed admin \<player> \<player> | easyduels.admin | Force players to fight in a duel.
/ed admin \<player> \<player> [money]| easyduels.admin | Force players to fight in a duel with money bet.
/ed admin queue \<player> | easyduels.admin | Force a player to join the queue.
/ed admin lock | easyduels.admin | Lock or unlock the arena (Lock the queue and request and delete all players in the queue).
/ed admin help | easyduels.admin | Send the admin help message.
/ed admin reload | easyduels.admin | Reload the plugin.
/ed admin spawn<1/2> | easyduels.admin | Set the first or the second spawn point to your location.
/ed admin spectate | easyduels.admin | Set the spectate location to your location.
/ed admin lobby | easyduels.admin | Set the lobby location to your location.