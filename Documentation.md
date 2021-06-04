Complete documentation with all methods

___

## Content of the documentation

* TAGA.java
> [.getGameManager()](#getgamemanager)<br />
> [.getVersion()](#getversion)<br />
* GameManager.java
> [.createGame(World world, String gameName, long timer)](#creategameworld-world-string-gamename-long-timer)<br />
> [.createGame(World world, String gameName)](#creategameworld-world-string-gamename)<br />
> [.getGame(String gameName)](#getgamestring-gamename)<br />
> [.addGame(String name, Game game)](#addgamestring-name-game-game)<br />
> [.addGame(Game game)](#addgamegame-game-deprecated)<br />
> [.getGames()](#getgames)<br />
* Game.java
> [Game(Plugin plugin, World world, String gameName, long time)](#gameplugin-plugin-world-world-string-gamename-long-time-constructor)<br />
> [.start()](#start)<br />
> [.stop(boolean saveWorld)](#stopboolean-saveworld)<br />
> [.stop(Player winner, Player loser, boolean saveWorld)](#stopplayer-winner-player-loser-boolean-saveworld)<br />
> [.stop(Player[] winners, Player[] losers, boolean saveWorld)](#stopplayer-winners-player-losers-boolean-saveworld)<br />
> [.stop(HashSet<Player> winners, HashSet<Player> losers, boolean saveWorld)](#stophashsetplayer-winners-hashsetplayer-losers-boolean-saveworld)<br />
> [.shutdown(boolean saveWorld)](#shutdownboolean-saveworld)<br />
> [.runGameTask(@NotNull Runnable task, long delay, long period)](#rungametasknotnull-runnable-task-long-delay-long-period)<br />
> [.connectPlayer(Player player)](#connectplayerplayer-player)<br />
> [.disconnectPlayer(Player player)](#disconnectplayerplayer-player)<br />
> [.getWhenStarted()](#getwhenstarted)<br />
> [.getPlayers()](#getplayers)<br />
> [.getTime()](#gettime)<br />
> [.getGameName()](#getgamename)<br />
> [.getWorld()](#getworld)<br />
> [.isLeaveOnKick()](#isleaveonkick)<br />
> [.setTime(long time)](#settimelong-time)<br />
> [.setKickOnLeave(boolean kickOnLeave)](#setkickonleaveboolean-kickonleave)<br />
___

## TAGA.java

> #### .getGameManager()
> Return: [`GameManager`](#gamemanagerjava)

> #### .getVersion() `static`
> Return: `String - Api version`

## GameManager.java

> #### .createGame(World world, String gameName, long timer)
> Return: `void`<br />
> Parameters: <br />
> > `World world` - The world where the game will be<br />
> > `String gameName` - Name of the game<br />
> > `long timer` - Game time

> #### .createGame(World world, String gameName)
> Return: `void`<br />
> Parameters: <br />
> > `World world` - The world where the game will be<br />
> > `String gameName` - Name of the game<br />

> #### .getGame(String gameName)
> Return: [`Game`](#gamejava)<br />
> Parameters: <br />
> > `String gameName` - Name of the game<br />

> #### .addGame(String name, Game game)
> Return: `void`<br />
> Parameters: <br />
> > `String name` - Name of the game<br />
> > `Game game` - The game itself<br />

> #### .addGame(Game game) `@Deprecated`
> Return: `void`<br />
> Parameters: <br />
> > `Game game` - The game itself<br />

> #### getGames()
> Return: `HashMap<String, Game>`<br />

## Game.java

> #### Game(Plugin plugin, World world, String gameName, long time) `Constructor`
> Return: [`Game`](#gamejava)<br />
> Parameters: <br />
> > `Plugin plugin` - A plugin that uses api<br />
> > `World world` - The world where the game will be<br />
> > `String gameName` - Name of the game<br />
> > `long time` - Game time<br />

> #### .start()
> Return: `void`<br />

> #### .stop(boolean saveWorld)
> Return: `void`<br />
> Parameters: <br />
> > `boolean saveWorld` - Whether to keep the world after stopping the game<br />

> #### .stop(Player winner, Player loser, boolean saveWorld)
> Return: `void`<br />
> Parameters: <br />
> > `Player winner` - Whoever won the game<br />
> > `Player loser` - The one who lost the game<br />
> > `boolean saveWorld` - Whether to keep the world after stopping the game<br />

> #### .stop(Player[] winners, Player[] losers, boolean saveWorld)
> Return: `void`<br />
> Parameters: <br />
> > `Player[] winners` - Those who won the game<br />
> > `Player[] losers` - Those who lost the game<br />
> > `boolean saveWorld` - Whether to keep the world after stopping the game<br />

> #### .stop(HashSet\<Player\> winners, HashSet\<Player\> losers, boolean saveWorld)
> Return: `void`<br />
> Parameters: <br />
> > `HashSet<Player> winners` - Those who won the game<br />
> > `HashSet<Player> losers` - Those who lost the game<br />
> > `boolean saveWorld` - Whether to keep the world after stopping the game<br />

> #### .shutdown(boolean saveWorld)
> Return: `void`<br />
> Parameters: <br />
> > `boolean saveWorld` - Whether to keep the world after stopping the game<br />

> #### .runGameTask(@NotNull Runnable task, long delay, long period)
> Return: `void`<br />
> Parameters: <br />
> > `@NotNull Runnable task` - What you need to do each period<br />
> > `long delay` - Delay before starting Runnable (In milliseconds)<br />
> > `long period` - Period, how often the code will be executed (In milliseconds)<br />

> #### .connectPlayer(Player player)
> Return: `void`<br />
> Parameters: <br />
> > `Player player` - The player you want to join the game<br />

> #### .disconnectPlayer(Player player)
> Return: `void`<br />
> Parameters: <br />
> > `Player player` - The player you want to disconnect from the game<br />

> #### .getWhenStarted()
> Return: `long`<br />

> #### .getPlayers()
> Return: `HashSet<Player>`<br />

> #### .getTime()
> Return: `long`<br />

> #### .getGameName()
> Return: `String`<br />

> #### .getWorld()
> Return: `World`<br />

> #### .isLeaveOnKick()
> Return: `boolean`<br />

> #### .setTime(long time)
> Return: `void`<br />
> Parameters: <br />
> > `long time` - Time of the whole game<br />

> #### .setKickOnLeave(boolean kickOnLeave)
> Return: `void`<br />
> Parameters: <br />
> > `boolean kickOnLeave` - Whether to kick the player out of the game when he leaves the server<br />