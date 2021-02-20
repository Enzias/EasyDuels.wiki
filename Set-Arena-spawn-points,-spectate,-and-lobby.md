### Set Arena spawn points, spectate, and lobby

Here is a quick tutorial on how to set different location points.

To set spawn points you will only need few commands.
The command to modify spawn points is : `/easyduels admin <type_of_location>`. To use it, you will need to have the `easyduels.admin.set` permission.
Note: If you want to modify more precisely these locations, go in the `arena.yml` file and modify it as you want. When it's done, save the file and start your server.

1. Go to the duel world, where your arena is located. Choose a location for a player. One of both dueling players will be teleported here when the match starts. When you have a location choose the angle of view. Indeed, the player will have the same orientation (pitch and yaw) as you, so choose it carefully (in order to see the other opponent for example). Then you just need to use the command `/easyduels admin spawn1` or `/easyduels admin spawn2` depending on if the location you are setting is the first of the duel or the second one.
Then you need to save your modifications. So use the command `/easyduels admin reload`. To use it, you will need to have the `easyduels.admin.reload` permission. You can also reload your server (not recommended) or restart your server.

![](https://i.imgur.com/SCOfZ5f.gif) ![](https://i.imgur.com/Vg5eUGe.gif)

2. Stay on the duel world. Choose a location for your players to spectate the duel. This location should not be in the arena but in a place when they can fully watch the duel. Players that want to spectate a duel will be teleported there. When you have a location choose the angle of view. Indeed, players will have the same orientation (pitch and yaw) as you, so choose it carefully (in order to see the arena for example). Then you just need to use the command `/easyduels admin spectate`.
Then you need to save your modifications. So use the command `/easyduels admin reload`. To use it, you will need to have the `easyduels.admin.reload` permission. You can also reload your server (not recommended) or restart your server.

![](https://i.imgur.com/xr6FcA6.gif)

3. Stay in the duel world or in another world. Choose a location for your players when they leave a duel or when they finish spectating. This location should not be in the arena or in the spectate area (completely depending on the maps you're using). When you have a location choose the angle of view. Indeed, players will have the same orientation (pitch and yaw) as you, so choose it carefully. Then you just need to use the command `/easyduels admin lobby`.
Then you need to save your modifications. So use the command `/easyduels admin reload`. To use it, you will need to have the `easyduels.admin.reload` permission. You can also reload your server (not recommended) or restart your server.

![](https://i.imgur.com/1vBzNVj.gif)