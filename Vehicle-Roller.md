Users rolling weapons on vehicles can have their dice pools built for them based on a selected actor.

# Vanilla:

![](https://leetsaber.com/images/2021-12-07_13-02-36.gif)

# With this module:

![](https://leetsaber.com/images/2021-12-07_13-06-08.gif)

# How it works
The logic for selecting the actor to use for a vehicle weapon roll is as follows:

![](https://leetsaber.com/images/msedge_2021-12-07_13-25-44.png)

## Adding crew to a vehicle

Vehicle crew can be defined by dragging actors onto a vehicle.  Note that this currently provides no feedback and is not shown on the sheet. You can use the following command to view the crew:
```javascript
let vehicle_id = '<vehicle actor ID>';
crew = game.actors.get(vehicle_id).getFlag('ffg-star-wars-enhancements', 'crew');
```

![](https://leetsaber.com/images/2021-12-07_13-07-29.gif)

## Removing crew from a vehicle

There shouldn't be a need to remove crew from a vehicle since the fallback logic is relatively open.  If there is a need for it, there isn't a GUI.  Instead, you can run the following command:
```javascript
let vehicle_id = '<vehicle actor ID>';
await game.actors.get(vehicle_id).setFlag('ffg-star-wars-enhancements', 'crew', null);
```