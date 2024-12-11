# How It Works
If the rat is in range of the chef and is also being looked at, depending on the item held, the rat can be stunned. During the Alpha Test two stun types have been made.

Stunning the rat when holding a spatula

![image](https://github.com/user-attachments/assets/48b52ef6-a745-4d00-a52a-d5cac90d5dd5)

Stunning the rat when holding a pan

![image](https://github.com/user-attachments/assets/7406bcc0-32d7-43c7-9942-20991280269b)

This is achieved by checking if the rat is in range of two different box colliders in **BP_ThirdPersonCharacter**

# How To Setup New Item

Different item can be made by creating a child class of **BP_PickUp_Item**, and changing the static mesh.

![image](https://github.com/user-attachments/assets/6f821479-4a03-4a57-bb79-2747cef8faa7)

To enable the new item to stun or interact, access **BP_ThirdPersonCharacter**, located in the stunning function and add a new pin to the sequence at the start of individual item effects. A branch should come after the sequence to check the class of **ItemReference** which is a reference the the held item, afterwards specific effects can be added.

![image](https://github.com/user-attachments/assets/6c223a4c-6324-41be-b797-3effa35b647f)

If your simply looking to stun the rat with no special effect, then attach the rat reference from variable , to the **Stunned** and **Stunned Timer** nodes. Make sure to set **Stunned** to true and give it a custom stun length.

![image](https://github.com/user-attachments/assets/75271956-2e9e-4e55-bbb2-05fd55099be7)

# How to Apply a New Effect
If you have created a new Niagara System, then before setting stunned to true, set the **Effect Type** to your new effect. This variable is stored in **BP_RatCharacter** and will automatically set the effect to play when the rat is stunned.

![image](https://github.com/user-attachments/assets/cbf9501d-7f8a-409b-8b32-abfd17cacc13)


