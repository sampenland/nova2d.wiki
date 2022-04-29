## Intro
Physics in nova2 is a bit different than other game engines. At this point in time, the collision and contact system from Box2D hasn't been load tested and it is likely that when there are many collisions pooled up to be checked that nova2d slows down. This aspect will be monitored and adjusted as the engine matures. BUT, the reason nova2d does collisions in the way described below, is for simplicity: to make handling collisions simple and easy. Even though the concept is simple, there are a few oddities which will be described here.

## Overview on a Collision
The general steps for creating a collision are:
* Create a PhyBase derived object (PhySprite, PhySensor, PhySimpleWeakAI, PhySimpleFollower) and attach UserData
* Create another PhyBase derived object and attach UserData
* Add a new collision that passes those two PhyBase objects into a Collision Manager along with two functions, an OnEnter and OnExit function. OnEnter for when the collision begins and an OnExit for when the collision is done.

## User Data
Any PhyBase derived object has the ability to store a ```void*``` to some data. In most cases it will be a class. Use ```SetUserData(data);``` as shown below to keep track of things. Below the Player class and the Enemy class are tracked so that we can call functions during a collision. This is important as those functions aren't accessible in a casted (PhyBase*) class which happens during a collision. It's fairly simple, in a lot of cases your code will simply be: ```SetUserData(this);```. Read on for examples. 

## Referencing and Single, two-way Collisions
When it comes to collisions, you will have object A that collides with object B. The syntax for adding such a collision is:
```
PhyCollision* n2dAddCollision(PhyBase* self, PhyBase* other,
	std::function<void(PhyBase* a, PhyBase* b)> onEnter, 
	std::function<void(PhyBase* a, PhyBase* b)> onExit);
```
This means you MUST know the object A and object B at the time of creating the collision. This may not always be the case, though. Read on into Single, two-way Collisions for example on how to setup a Collision for two PhyBase derived objects. 

Take this for example:
```
You make a Player object on the creation of a Scene/Level.
You make a class for Enemy and inside that class you make your physical object (A PhyBase derived object) but do not create the Enemy yet.
```
Now you want a controller to create new Enemies every so often. How do you make the Player collide with an Enemy? Here is an example on how to create that collision:

``` 
class Player
{
private:
public:
    Player()
    {
        m_Collider = new PhySensor(...);
        m_Collider->SetUserData(this);

        // Add the collider to global Reference Manager so it can
        // be seen by Enemy
        n2dReferenceAdd("player-collider", m_Collider);
    }
};

class Enemy 
{
private:
public:
    Enemy()
    {
         PhySensor* m_Collider = new PhySensor(...);
         m_Collider->SetUserData(this);
             
         // MUST be called after the reference was added
         PhySensor* m_PlayerCollider = (PhySensor*)n2dReferenceGet("player-collider"); // gets collider

         // Create collision
         // Refer to CHEATSHEET for info on n2dMakeFunc
         // We use n2dMakeFuncArgs2 because we will be calling a function with the arguments: (PhyBase* a, PhyBase* b).
         n2dAddCollision(m_Collider, m_PlayerCollider, n2dMakeFuncArgs2(Enemy::PlayerCollide, this), n2dMakeFuncArgs2(Enemy::PlayerEndCollide, this));
    }

    void PlayerCollide(PhyBase* aSelf, PhyBase* bPlayer) // order (aSelf, bPlayer) from n2dAddCollision order
    {
        Enemy* self = (Enemy*)aSelf->GetUserData(); // Get back full Enemy class
        Player* player = (Player*)bPlayer->GetUserData(); // Get back full Player class

        self->ExplodeAndDie();
        player->Damage(10);

    }

    void PlayerEndCollide(PhyBase* aSelf, PhyBase* bPlayer) // order (aSelf, bPlayer) from n2dAddCollision order
    {
        // If you need to do anything at the end of collision
        // keep in mind that (in this example) the Enemy and Player may no longer exist
    }
};
```
## Group Collisions
Coming Soon...

## Important Notes
You WILL NOT be able to call some functions during the Box2D physics world step, but there is a simple solution to this in nova2d. Simply make a short timer to delay the call of the function to the next frame, like so:
```
// Taken from a test-project
void Play::RocketHitMiniAlien(PhyBase* a, PhyBase* b)
{
	MiniAlien* mini = (MiniAlien*)a->GetUserData();
	Rocket* rocket = (Rocket*)b->GetUserData();

	Vec2 explosionPosition = mini->GetPosition();
	mini->DestroySelf();
	rocket->DestroySelf();

        // Timer with a lambda, as long as the second (loop) argument is false, the Timer will clean
        // up automatically after the function is called. This 10 millisecond delay waits until 
        // the next frame to call the function.
	Timer* t = new Timer(10, false, [=]() {
		m_Exploder->BurstParticles(20, explosionPosition , 20, false);
	});
}
```