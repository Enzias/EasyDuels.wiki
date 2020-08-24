# Messages Setup

This page will give you all the information you need to change the messages part of your configuration file(messages.yml).
At the moment, you can modify these messages only via the configuration file. 
All messages support HEX colors for 1.16 versions and basic Minecraft colors. 

***

## Config explanation

* **player**: All these messages can be sent to players without any admin permission.
  * **no-permission**: If a player doesn't have enough permission to do a command.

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

  * **request-sent**: When a player sends a duel request.
    * Available placeholders: `%player%` - The player you sent a duel request to.

  * **duel-request**: Will be sent if a player receives a duel request.
    * **message**: The first message of the duel request.
      * Available placeholders: `%player%` - The player who sent you the duel request.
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
***
* **admin**: All these messages are intended for administrators.
  * **help-message**: If an admin does "/easyduels admin help". This message supports multiple lines.

  * **set-spawn-1**: When an admin set the first spawn point.
  
  * **set-spawn-2**: When an admin set the second spawn point.

  * **reloaded**: When an admin reloads the plugin.