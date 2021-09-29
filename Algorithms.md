The algorithms we development the MathSockets game are the following:

```
public void render(SpriteBatch batch) {

    int currentNode = 0;

    int i = 1; // x pos

    int j = 1; // y pos

    for (Tile tile: boardNodes) {

    // in-line

        if (boardNodes.size() % i == 0 && i != 1) {

            batch.draw(tile.getTileTexture(),

            (i * tile.getWidth()) - 80,

            (Gdx.graphics.getHeight()

            (j * tile.getHeight()))

            tile.getHeight() / 2,

            tile.getWidth(), tile.getHeight());

            currentNode++;

            j++;

            i = 1;

        } else {

            batch.draw(tile.getTileTexture(),

            (i * tile.getHeight()) - 80,

            (Gdx.graphics.getHeight()

            (j * tile.getHeight()))

            tile.getHeight() / 2,

            tile.getWidth(), tile.getHeight());

            currentNode++;

            i++;

        }

    }

}
```

Depending on the entered board size the algorithm will iterate over the nodes of the DLL, get their texture and this will be drawn onto the screen, once the condition boardNodes.size() % i == 0 i != 1 is met, the position of X and Y of the tile will change to the next row.