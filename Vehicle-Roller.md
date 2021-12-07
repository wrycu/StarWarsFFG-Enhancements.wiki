Users rolling weapons on vehicles can have their dice pools built for them based on another actor.
* This can be disabled via settings by disabling `vehicle_roller`
* The default setting is `enabled`

# Vanilla

By default, no ability or proficiency dice are added to a vehicle weapon pool

![](https://leetsaber.com/images/2021-12-07_13-02-36.gif)

# Module

In this image, we've defined `baddie` as a crewmember of the vehicle, so the roller opens with the pool of `baddie`.

![](https://leetsaber.com/images/2021-12-07_13-06-08.gif)

# How it works
The logic for selecting the actor to use for a vehicle weapon roll is as follows:

![](https://leetsaber.com/images/msedge_2021-12-07_13-25-44.png)

## Crew

The logic for selecting actors is pretty sound for players, as it checks for owned actors.  For GMs, this can be a pain.  The fallback logic of checking owned actors is also not very useful for GMs, as they are likely to own every actor in the world.  To solve this problem, vehicle crews have been introduced.  Because a vehicle crew takes priority over owned actors, GMs can pre-define gunners for their vehicles without having to look through a giant scroll list each time.

## Adding crew to a vehicle

Vehicle crew can be defined by dragging actors onto a vehicle (anyone can do this).  Note that this currently provides no feedback and is not shown on the sheet. You can use the following command to view the crew:
```javascript
let vehicle_id = '<vehicle actor ID>';
game.actors.get(vehicle_id).getFlag('ffg-star-wars-enhancements', 'crew');
```

![](https://leetsaber.com/images/2021-12-07_13-07-29.gif)

## Removing crew from a vehicle

There shouldn't be a need to remove crew from a vehicle since the fallback logic is relatively open.  If there is a need for it, there isn't a GUI.  Instead, you can run the following command:
```javascript
let vehicle_id = '<vehicle actor ID>';
// clear the crew
await game.actors.get(vehicle_id).setFlag('ffg-star-wars-enhancements', 'crew', null);
// check that clearing worked
game.actors.get(vehicle_id).getFlag('ffg-star-wars-enhancements', 'crew');
```