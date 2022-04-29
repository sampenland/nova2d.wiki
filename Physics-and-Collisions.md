## Intro
Physics in nova2 is a bit different than other game engines. At this point in time, the collision and contact system from Box2D hasn't been load tested and it is likely that when there are many collisions pooled up to be checked that nova2d slows down. This aspect will be monitored and adjusted as the engine matures. BUT, the reason nova2d does collisions in the ways described below, is for simplicity: to make handling collisions simple and easy. Even though the concept is simple, there are a few oddities which will be described here.

## Overview on a Collision
The general steps for creating a collision are:
* Create a PhyBase derived object (PhySprite, PhySensor, PhySimpleWeakAI, PhySimpleFollower)
* Create another PhyBase derived object
* Add a new collision that passes those two PhyBase objects into a Collision Manager along with two functions, an OnEnter and OnExit function. OnEnter for when the collision begins and an OnExit for when the collision is done.

## Referencing
When it comes to collisions, you may have object A that collides with object B. The syntax for adding such a collision is:
```
PhyCollision* n2dAddCollision(PhyBase* self, PhyBase* other,
	std::function<void(PhyBase* a, PhyBase* b)> onEnter, 
	std::function<void(PhyBase* a, PhyBase* b)> onExit);
```
This means you MUST know the object A and object B at the time of 

## Single, two-way Collisions


## Group Collisions

n2dAddCollision("mini-aliens", "rockets", n2dMakeFuncArgs2(Play::RocketHitMiniAlien, this), nullptr);