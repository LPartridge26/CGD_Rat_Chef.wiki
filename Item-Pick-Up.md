# How it Works
Using to box colliders in **BP_ThirdPersonCharacter** if the item is in range it will attach it to the players hand.

![image](https://github.com/user-attachments/assets/b7bd64a1-4ea5-437f-b89f-7f58c5b6c871)

The function is split into two segments, checking for items in world space and checking for items in spawners. Picking up an item from world space will disable its physics and collisions whilst picking up from spawners will spawn and attach an item of the spawners type.

Alpha Version:
all pick up items stem from the parent class **BP_PickUP_Item** , including stunning items and ingredients

![image](https://github.com/user-attachments/assets/5de16093-8dc3-4567-ad24-30b8631672b5)

![image](https://github.com/user-attachments/assets/0095732e-f889-4a23-bc6c-a39af70d0ed1)

# How to Create New Items and Application
To create a new pick up item, create a child class of **BP_PickUP_Item** and change the static mesh, if you want to apply it to an **BP_Ingredient_Spawner** , you must create a child class of **BP_Ingredient** instead and in the world outline set spawner type to the ingredient.

![image](https://github.com/user-attachments/assets/15f4008b-2bdc-4acc-aafa-609a74fc50c6)

