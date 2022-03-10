## Timers
Create a [Timer](https://n2d.dev/classnovazero_1_1core_1_1_timer.html).

Below shows how to create a looping timer which creates an enemy every 1 second.

```
auto spawnEnemyFunc = auto new ([=](){
    // Create an enemy
});

Timer* timer = new Timer(1000.f, true, *spawnEnemyFunc);

...

// When timer is no longer needed
timer->DestroySelf();
```

Below shows how to create one-time-run timer which changes the game level (Scene).

```
auto startGame = auto new ([=](){
    // Goto level 1
    n2dSceneChange("level1");
});

Timer* timer = new Timer(1000.f, false, *startGame);

...

// This type timer, one-time-run timer, auto-cleans up itself after onComplete function call.
```

**Notice** how the `new` keyword is used on creation of the onComplete function and the timer. This is required if the timer must stay alive out of scope of the current function which is almost always the case