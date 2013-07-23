***
By default the prefix is ```/```
***
_{ } = Required [ ] = Optional_

```/pm {player} {message}```
* Sends a private message to {player} in the format "Player (PM): message"

```/server ```
* Displays information about the server, including the current cuwo revision and Operating System

```/whereis [player]```
* Shows your position if left blank
* Shows [player]'s position if specified and if player is currently online

```/login {password}```
* Elevates your permissions to enable Admin Commands
* {password} is configurable in /config.py, by default it is 'PASSWORDREPLACEME'

```/players, /who```
* Lists the players online and their connection IDs.

```/whowhere```
* Lists the players online, their connection IDs, and their locations.

## Admin Commands
***
```/say {message}```
* Sends {message} to all players

```/kick {player}```
* Forcibly disconnects {player}

```/setclock {time}```
* Sets the current world time to {time}
* {time} should be in 24hr clock format '13:37'

```/ban {player} [reason]```
* Blacklists a {player} and announces it in chat as '{player} has been banned: [reason]'
* If no reason is specified as [reason], 'No reason specified' is used by default.

```/kill {player}```
* Kills a player and announced it in chat as '{player} was killed'

```/stun {player} [duration]```
* Stun {player}

```/heal {player}```
* Heals a payer for 1000 HP.

## IRC Commands
***
Note that the prefix can be changed in config.py, line 37

By default the prefix is ```.```
***
```.who ```
* List the names of the players connected