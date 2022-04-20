# Timelines
Timelines can be used to sequence a large amount of events together in different modes:
* Timed Events: an event happens N seconds after the previous event
* Triggered Events: an event triggered based on a conditional statement
	
## Example usage of each mode:
* Timed Events:
	* Arcade like game where you want to spawn Waves of attackers in different time frames. Exampe: Wave 1 spawns 6 enemies a half a second apart then after 20 seconds Wave 2 spawns 12 enemies a second apart.
		
* Triggered Events:

	Have a Trigger Event with a conditional function pointing to something like:
        ```
	bool Player::HealthIsLow()
	{
	    	return m_Health < 20;
	}
        ```
        And a delay of 2 seconds. This would mean that if the health goes low, wait 2 seconds then spawn a health pack. 
		
### *Note: Timers should be used if possible, as they are simplier. Timelines are for specfically timing the intervals between events.*
	
## Code Examples
In order to setup a Timeline you need to create a Timeline Instance (or extend the class), create some events and add them to the timeline. There are a few types of events:

* TimelineExecuteEvent
* TimelineTriggerEvent

### TimelineExecuteEvent
First, you must setup your 'TimelineInstance' which is what catches all the trigged function calls of events. You can setup a TimelineInstance as an entire class dedicated to only called functions from Timeline Events, or you can just extend whatever class you're building your timeline on and place your call functions in there. Here is a simple exampe:

#### PawnController.cpp:
```
	#include "utils/timeline/TimelineInstance.h"

	using namespace novazero::timeline;

	class PawnController : public TimelineInstance
	{

	public:

		PawnController() {};
			
		CreatePawn(int wave, int count) 
		{
			// Code which is called on timeline event below
		}
	};
```
Once your TimelineInstance is created you can then add events to a timeline as shown below using this syntax.
```TimelineExecuteEvent(TimelineInstance* instance, std::function<bool()> nextEventTrigger, float timeTillNextEventSeconds = 1.f)```

#### PlayScene.cpp
```

...

	// Create 12 pawns with a 1/4 second delay between creation
	for (int pawnCount = 0; pawnCount < 12; pawnCount++)
	{
		TimelineExecuteEvent* pawnCreate = new TimelineExecuteEvent(m_PawnController, nullptr, 0.25f);

                // makes slot for two args in call function which are passed into CreatePawn above
		std::function<void(int, int)> func = n2dMakeFuncArgs2(PawnController::CreatePawn, m_PawnController);

                // Sets the function to be called when the event happens 
		pawnCreate->SetFunction(func, 1, pawnCount);
		
                // Add event to the timeline
		n2dAddTimeline("main", pawnCreate);
				
	}
...

```
After creating the TimelineInstance and adding events, you will need to start the timeline. Using:
```
	n2dStartTimeline("main");
```

### TimelineTriggerEvent
Trigger events work a little bit differently than the TimelineExecute events. Using the syntax:
```
TimelineTrggerEvent(TimelineInstance* instance, std::string nameOfTrigger,
					std::function<void()> onFunc,
					std::function<void()> offFunc,
					std::function<bool()> conditionToWatch,
					float timeBetweenOnOff)
```
...Trigger events can be used with any function with a return type as a boolean. Above shows the arguments, firstly the TimelineInstance which will catch the events, next the onFunc which is the function called when the conditionToWatch function goes true, next the offFunc which is called when the conditionToWatch goes false. After that you have the conditional function and a timeBetweenOnOff. The timeBetweenOnOff is the delay amount before resetting the trigger event to start watching the conditionToWatch function again.

Below is a simple example on how to send a player fuel if they're running low. Now this all can be set up pretty easy without Timelines but if you wish to chain several conditional functions together, using Trigger Timelines could be a solution.

#### PlayScene.cpp
```
	
	void PlayScene::LowFuel()
	{
		return player->GetFuel() < 20.f;
	}

	void PlayScene::Start()
	{
		TimelineTrggerEvent* needFuelTrigger = new TimelineTrggerEvent(nullptr, "need-fuel",
		n2dMakeFunc(PlayScene::SendFuel, this), nullptr, n2dMakeFunc(PlayScene::LowFuel, this), 0.f);

		n2dAddTimeline("fuel-watcher", needFuelTrigger);

		n2dStartTimeline("fuel-watcher");
	}

	void PlayScene::SendFuel()
	{
		LOGS("Fuel sent!!!");
	}

```