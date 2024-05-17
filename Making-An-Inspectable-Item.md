Inspectables are one of the more simple objects you can make. They are great for when you want your players to be able to look at an object, but not take it with them. Inspectables will always go back to the spot the player picked them up from.

![image](uploads/42fa506edc4a17e871e260907a48bd4e/image.png)

## Add Inspectable Component

Select the cube, click on the Add Component Button. Search for “Pickupable” and then click on it to add the component to your object.\
\
Make sure your object also has some kind of collider on it so you can interact with it.\
You can click on the **Add Component** button in the inspector while your object is selected, and search for Collider. For our case, a Box Collider will do.

![image](uploads/86a3e18c83defd8f627226a8dab66c3d/image.png)

Unity works off of these components. Each objects components executes it's own code, so adding components to objects also adds functionality.

## Settings

The settings allow you to setup it’s name as well as it’s orientation when picking it up to inspect it!

![image](uploads/fbed197b4c9030cfa6ee8e47d67d2824/image.png)Now press play at the top of Unity's screen, and go test out your fancy new inspectable cube!

# Next: [Making a Pickupable Item](Making%20a%20Pickupable%20Item)