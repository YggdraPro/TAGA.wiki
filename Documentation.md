Complete documentation with all methods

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

# Coming soon....