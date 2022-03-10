## Drawables
There are a few types of [Drawables](https://n2d.dev/classnovazero_1_1graphics_1_1_drawable.html) as of now:
* Tile (lowest processing cost but mostly integrated with Tilemaps)
* [Image](https://n2d.dev/classnovazero_1_1graphics_1_1_image.html)(low processing cost but not able to be animated)
* Sprite (highest processing cost but still quite low - can have multiple animations)

### Tile
Tiles should be handled by Tilemaps at this time.

### Image
Images are something static on your screen. They are [Positionals](https://n2d.dev/classnovazero_1_1core_1_1_positional.html) so they can be placed and moved, tweened, or even player controlled but they lack the ability to be animated.

To create a [Image](https://n2d.dev/classnovazero_1_1graphics_1_1_image.html) is pretty simple. Below creates an [Image](https://n2d.dev/classnovazero_1_1graphics_1_1_image.html) with the preloaded Image Texture with the name "alienShip", adds it to the renderer's second lowest Draw Layer: 0 (Tilemaps have their own lowest Draw Layer) at position x = 100, y = 200.

```
//                        assetName      position        size         layer
Image* image = new Image("alienShip", Vec2(100, 200), Vec2Int(16, 16), 0);

```

### Sprite
Sprites are