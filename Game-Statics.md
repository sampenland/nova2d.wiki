Some key static variables:



    Renderer* Game::s_Renderer;

    ColorManager* Game::s_ColorManager;

    InputHandler* Game::s_InputHandler;

    AssetManager* Game::s_AssetManager;

    ReferenceManager* Game::s_ReferenceManager;

    CollisionManager* Game::s_CollisionManager;



s_Renderer :: simply is the renderering engine and as of this time of writing this, does very little other than render.

s_ColorManager :: is a place to store colors by a string to refer to them such as:

`
game.s_ColorManager->AddColor("background", "201533", 1); // adds a color called background with vale of #201533 and alpha of 1
`

s_InputManager :: is a back-end input handler

s_AssetManager :: allows for easy asset storing. You can add an asset by name like:

`
game.s_AssetManager->LoadAndAddTexture("player", "res/ship_01_anim.png"); // Adds an asset called "player" with the image of "res/ship_01_anim.png"
`

and to get an asset:

`
Game::s_AssetManager->GetTexture("player"); // will get the stored asset, in this case a texture/image.
`

s_ReferenceManager :: allows storing a reference to a 'Referenceable' object. You can Add and Get wherever you'd like since it's static.

s_CollisionManager :: back-end collision handler
