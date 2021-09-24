
D. Main Game States

• LoadingState: Shows the Math Sockets logo while the
game is loading.

• MainMenuState: Is the state where the player can change
their avatar, change the settings and decide when to start
the game.

• GameState: The MathSockets game, with a Board and
some player information. The players can see the current
status of the game and it will be updated when a change
is made by sending a request using a JSON file.

• ChallengeState: Whenever the players get over a ChallengeTile, an action is triggered and they are led to a
ChallengeState where they must solve a simple mathematic challenge.

• WinState: The first player that reaches the last tile (Win
Tile) in the game board will be considered the winner,
and so their name will be shown on the screen.