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

## Tweens

[Tweens](https://n2d.dev/structnovazero_1_1utils_1_1_tween.html) are nice because they allow you to animate a value from a starting value to an ending value along a function within a certain amount of time instead of the usual way (using a rate/speed to animate). Check out these cool [Easing Functions](https://www.easings.net). All of these have been implemented and can be used to, say, fade the alpha of a Sprite in, making the Sprite appear out of no where and become visible. Or imagine tweening an enemy to walk from X = 0 to X = 200 and then back again. Sound like a simple Mario character AI? Tweens are great for Cut Scenes as well and have such a flexible range of use that in UDRLController.cpp tweens are used for acceleration and deacceleration. Odd ey? Anyway, here's how you use them.

To simply tween a value from 0 to 100 in 1 second:

```
// First declare the value
int x = 0;

// Secondly, define and auto start the tween
// The function to add is this: n2dTweenAdd(isFloat, ref, start, end, durationMS, loop, del, type)
//
unsigned int cleanUpID = n2dTweenAdd(false, &x, 0, 100, 1000, false, true, TweenTypes::EaseInCubic);
//
//
// Above will do what we want and on completion, clean and delete itself since we set 
// del = true, if del was = false then we need to do the following to clean up the tween:
// 
// n2dTweenRemove(cleanUpID);
```
**Notice** how you have to pass a reference to x (&x) instead of just x. This allows the Tween Manager to properly change the linked value in the background. Also, it's important to note you must define whether you are using a FLOAT or INT data type. That may be fixed later but as of now, it is required.
