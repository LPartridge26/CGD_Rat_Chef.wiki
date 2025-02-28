If you wish to create a new map element that has transparency (like the ones on the tables), you must follow this process.

1.
Within the LevelComponents folder, there as a BP called BP_Base_Level_Asset. Create a child of this asset, and name it after the map component you are creating. For this example I will make the cupboards
![image](https://github.com/user-attachments/assets/da64f26d-072d-4b15-a720-5dcf82a15e38)
![image](https://github.com/user-attachments/assets/04425c2f-5898-47f6-9959-4df085c04a1b)

2.
Within the viewport of the asset, set the static mesh
![image](https://github.com/user-attachments/assets/6845b5ec-8db6-4709-b304-453039f5e019)
And then set the CollisionBox so it completely covers the static mesh. Additionally the the box needs to be increased so that the rat can overlap it. In this example. the cupboards go high up so the box has to be expanded dramatically. 
![image](https://github.com/user-attachments/assets/22cedbcc-3b36-48ee-b0ca-b32cecf52045)

3.
Place the object within the world.
![image](https://github.com/user-attachments/assets/58b1474d-2ae1-480a-9325-3df94e65d3c6)

4.
Add an actor tag called "DontDelete" to the object in the outliner. This stops the original object from being deleted when round reset is called.
![image](https://github.com/user-attachments/assets/4f2c9352-5a3f-4284-a4e2-98dac62b0f05)

5.
Set object to HiddenInGame in the outliner. This hides the original object.
![image](https://github.com/user-attachments/assets/b6d157b1-4a6d-43dc-99e4-49f66a07a3f2)

6 (Optional).
If the object is a wall, then add an additional tag called wall
![image](https://github.com/user-attachments/assets/4f9c6c29-43f5-423f-8fde-32633d4d513b)

This is necessary as the walls do not check for collision, and are just permenantly tranpsarent for the rat.

7.
Test!

Common Issues:

No logic at all/ Object is invisible -> Object was probably made as a duplicate and not a child

Object is always solid -> Hidden in game not checked

I can move the object in the editor but the rotation/ position is off within the game -> check that the static mesh is set to moveable

![image](https://github.com/user-attachments/assets/7ddfbf5b-8866-4570-a77d-66f44a57a158)




