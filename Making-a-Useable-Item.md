Useable Items are items that respond to the players left mouse button inputs. Meaning click while holding the object will send an event.\
\
This event can do all kinds of things. For example, on the watering can, it plays a particle FX, but it also animates the trigger going up and down!

![image](uploads/9b84b139fd8d225e87069e024771b42f/image.png)

## Add the Useable Component

The Usable component can also be picked up and inspected, but this component comes with some extra features.\
The ability to ‘use’ the object with the left mouse button is the main feature.

![image](uploads/2d9da1fb46c51d399c84c4e63a0a8683/image.png)

## Setup an Event

Just like before, we can make an event, but this time, let’s make an event on the Useable component labeled “On Used”.

Drag the Red Cube in again, and put the same event on it as before.

This time, the event should fire when you pick the cube up, hold it in your hand, and “Use” it with the left mouse button. ![image](uploads/b81612aa19d8da29326b820aa56462a9/image.png)

When you use your handheld cube, you should see the other cube disappear!