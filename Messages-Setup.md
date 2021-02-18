# Messages Setup

This page will give you all the information you need to change the messages part of your configuration file(messages.yml).
At the moment, you can modify these messages only via the configuration file. 
All messages support HEX colors for 1.16 versions and basic Minecraft colors. 

***

## Config explanation

* **prefix**: This is the message related to the %prefix% placeholder. This placeholder is accessible in every configuration file - everywhere except commands.

* **player**: All these messages can be sent to players without any admin permission.
  * **no-permission**: If a player doesn't have enough permission to do a command.

  * **unknown-command**: If a player tries to use an unknown command or use a command with an incorrect number of arguments.

  * **help-message**: If a player does "/easyduels help". This message supports multiple lines.

  * **offline-player**: If a player tries to send a duel request to an offline player (or to a player who does not exist).
    * Available placeholders: `%player%` - The offline player name.
  * **duel-yourself**: If a player tries to send a duel request to himself.

  * **no-duel-request**: If a player tries to accept a request without receiving one.
    * Available placeholders: `%player%` - The player who didn't send a request.

  * **already-a-request**: If a player tries to send a duel request before their previous request has expired or been accepted or refused.

  * **request-accept-1**: If a player accepts your duel request.
    * Available placeholders: `%player%` - The player who accepts your duel request.

  * **request-accept-2**: If you accept a duel request from a player.
    * Available placeholders: `%player%` - The player who sent you the duel request.

  * **request-deny-1**: If a player denies your duel request.
    * Available placeholders: `%player%` - The player who denies your duel request.

  * **request-deny-2**: If you deny a duel request from a player.
    * Available placeholders: `%player%` - The player who sent you the duel request.

  * **arena-not-empty**: If the arena is not empty when a player accepts a duel request.

  * **player-in-duel**: If a player tries to send a request to someone that is in a duel.

  * **request-sent**: When a player sends a duel request.
    * Available placeholders: `%player%` - The player you sent a duel request to.

  * **duel-request**: Will be sent if a player receives a duel request.
    * **message**: The first message of the duel request.
      * Available placeholders: `%player%` - The player who sent you the duel request.
    * **bet-message**: The second message of the duel request (only if the player wants to bet some money).
      * Available placeholders: `%amount%` - The amount of money the player wants to bet.
    * **before-button-message**: Message before the accept button and the deny button.
      * /!\ For some reason, if you are using colors in this message, you will have to put the color code in front of every word(after every space).
    * **accept.button**: The clickable accept message showed after the duel request message.
    * **accept.hover**: The hover message of the accept button.
    Clicking on this button will send the command /easyduels accept <the player who sent you the duel request>.
    * **deny.button**: The clickable deny message showed after the duel request message and the accept button.
    * **deny.hover**: The hover message of the deny button.
    Clicking on this button will send the command /easyduels deny <the player who sent you the duel request>.
    
  * **expired-request**: When a duel request has expired.
  * **no-command**: If a player uses a blocked command in a duel fight.

The following messages are the result's message. (Check Countdown Setup)
  * **no-winner**: If there is no winner at the end of a duel.
    * Available placeholders: `%player1%/%player2%` - Players that were fighting in a duel.

  * **duel-win**: Message to the winner of a duel.
    * Available placeholders: `%winner%/%loser%` - The winner and the loser of a duel.

  * **duel-lost**: Message to the loser of a duel.
    * Available placeholders: `%winner%/%loser%` - The winner and the loser of a duel.

  * **join-queue-in-duel**: If a player tries to join the queue while in a duel.

  * **request-duel-in-duel**: If a player tries to request a duel while in a duel.

  * **accept-duel-in-duel**: If a player tries to accept a request while in a duel.

  * **queue-is-full**: If a player tries to join the queue while the queue is full.

  * **arena-is-locked**: If a player tries to join the queue or to request/accept a duel while the queue is locked by an admin.

  * **you-not-enough-money**: If a player tries to send a request with money bet without having the necessary money.

  * **player-not-enough-money**: If a player tries to send a request with money bet without the player to whom he is sending the request having the necessary money.
      * Available placeholders: `%player%` - The player you sent a duel request to.

  * **below-minimum**: If a player tries to send a request with money bet with an amount below the minimum amount.
      * Available placeholders: `%amount%` - The minimum amount the player must bet.

  * **greater-maximum**: If a player tries to send a request with money bet with an amount greater than the maximum amount.
      * Available placeholders: `%amount%` - The maximum amount the player can bet.

  * **invalid-amount**: If a player tries to send a request with money bet but with an invalid amount (below or equals to 0 or not a number).

  * **no-command-spectate**: If a player uses a blocked command while spectating a duel.

  * **now-spectating**: When a player starts spectating a duel.

  * **no-spectating**: When a player stops spectating a duel(because the duel is over or he stops watching by himself).

  * **spectate-in-duel**: If a player tries to spectate a duel while he is in a duel.

  * **no-duel**: If a player tries to spectate a duel while there are none in progress.

  * **exp-now**: When the experience of a player is modified, the player will receive this message.
      * Available placeholders: `%experience%` - Amount of experience points the player has. `%level%` - The level of the player.

  * **exp-gain**: When a player gains experience points from a duel, the player will receive this message.
      * Available placeholders: `%reward%` - The reward the player got from the duel.

  * **profile**: Experience profile. This message will be used for both personal profiles and others' profiles.
      * Available placeholders: `%player%` - The Player (The command sender or the targeted player). `%rank%` - Rank name of the player's rank. `%level%` - The level of the player. `%max_level%` - The maximum level set in the config. `%experience%` - The player's experience. `%needed%` - The amount of experience points the player needs to level up. `%cooldown%` - The number of seconds the player has left before being allowed to gain points in a duel.

***
* **admin**: All these messages are intended for administrators.
  * **unknown-command**: If an admin tries to use an unknown command or use a command with an incorrect number of arguments.

  * **help-message**: If an admin does "/easyduels admin help". This message supports multiple lines.

  * **arena-locked**: When an admin locks the arena.

  * **arena-unlocked**: When an admin unlocks the arena.

  * **join-in-duel**: If an admin tries to send a player in a duel while the player is already in a duel.
    * Available placeholders: `%player%` - The player already in a duel.

  * **duel-himself**: If an admin tries to send a player in a duel against himself.

  * **already-in-queue**: If an admin tries to send a player in the queue while the player is already in.
    * Available placeholders: `%player%` - The player already in the queue.

  * **forced-duel-start**: If a forced duel starts instantly.
    * Available placeholders: `%player1%/%player2%` - Both dueling players.

  * **forced-duel-queue**: If an admin forces 2 players to join the queue to fight each other.
    * Available placeholders: `%player1%/%player2%` - Both queued players.

  * **forced-queue**: If an admin forces a player to join the queue.
    * Available placeholders: `%player%` - Queued player.

  * **invalid-amount**: If the amount of experience points to give/take/set is not valid (upper 0).

  * **give-exp**: When you give an amount of experience to a player.
    * Available placeholders: `%player%` - The player you gave experience to. `%amount%` - The amount you gave.

  * **take-exp**: When you take an amount of experience to a player.
    * Available placeholders: `%player%` - The player you take the experience to. `%amount%` - The amount you took.

  * **set-exp**: When you set the amount of experience of a player.
    * Available placeholders: `%player%` - The player you set the experience. `%amount%` - The amount you set the experience.

  * **reset-exp**: When you reset the experience of a player.
    * Available placeholders: `%player%` - The player you reset the experience.

  * **give-all-exp**: When you give an amount of experience to all connected players.
    * Available placeholders: `%amount%` - The amount you gave.

  * **take-all-exp**: When you take an amount of experience to all connected players.
    * Available placeholders: `%amount%` - The amount you took.

  * **set-all-exp**: When you set the amount of experience of all connected players.
    * Available placeholders: `%amount%` - The amount you set the experience.

  * **reset-all-exp**: When you reset the experience of a player.
    * Available placeholders: `%player%` - The player you reset the experience.

  * **now-player-exp**: When you modify the amount of experience of a player.
    * Available placeholders: `%player%` - The player you modify the experience. `%amount%` - The amount of experience points the player now has.  

  * **set-spawn-1**: When an admin sets the first spawn point.
  
  * **set-spawn-2**: When an admin sets the second spawn point.

  * **set-lobby**: When an admin sets the lobby location.

  * **set-spectate**: When an admin sets the spectate location.

  * **reloaded**: When an admin reloads the plugin.