Now that we have a red cube, we can do something with it!

Escape Room uses Unity’s powerful event system to send and receive messages between objects.\
Almost all of the Escape Room’s components have events that fire at certain times on them.\
Using these events allows a creator to chain objects together.\
\
Make a button open a door? Easy.  Play a sound when picking up an object? No problem!

## Setup an Event

Let’s start with an interactable.\
Take our cube from earlier and remove it’s components, replacing it with an Interactable Component.

![image](uploads/d2f70bd901119a28efd1227b2190e572/image.png)

![image](uploads/2c4f02433d9c8cdcb0672af707ec428a/image.png)

The On Interacted() event sends it’s message when the object is being held and the user presses the Left Mouse Button ![image](uploads/7512c9922890a8ef5eb0cb3a7ff62a79/image.png)

Click the + button to add a listener. This is the object that will do something when our interactable sends it’s event!![image](uploads/d56bbb7d04845ff27ef872526869590a/image.png)

## Settings

Drag our second cube from the hierarchy into the reference slot for our new On Interacted () Listener.

Now click the “No Function” dropdown and Select GameObject, then SetActive (bool).

Leave the box unchecked. This will tell the bool to be false when the event is received.

Now play the game and try interacting with our gray cube! ![image](uploads/0c8e4b9d2e620019971ec58a7f0a7084/image.png)

# Next: [Making a Useable Item](Making%20a%20Useable%20Item)