# Wires Minigame

### Overview
The wires minigame can be played by both the chef and the rat.

Currently it is set up in a very basic way where the chef interacts with the wires to fix them, and the rat interacts with the wires to break them. 

### How it works
![image](https://github.com/user-attachments/assets/941e75f5-cb38-4537-8f3c-cf0b54299d82)
When either the chef or rat completes the minigame, the functions **FixWires** or **BreakWires** will be called. 

These functions set a boolean called isBroken in **BP_MiniGame_Wires** to be true or false. 

isBroken then determines what the mesh of the wires looks like in game, and will either be displayed as broken or fixed. 
![image](https://github.com/user-attachments/assets/6b24f6aa-58d7-4850-b7d1-1d936d2cc45e)

### How it looks in game
![image](https://github.com/user-attachments/assets/5d6c9879-9acf-4e1a-aa53-a95d55c614a1)
![image](https://github.com/user-attachments/assets/df3c13aa-4217-41d9-ae37-2e3ca39546e5)
![image](https://github.com/user-attachments/assets/2b220d6a-4f61-4218-a700-b68bf08b98eb)

### Linking this to the rest of the project
Currently breaking the wires doesn't do anything other than changing the visuals of the wire. 

Post alpha, the isBroken bool can be used to prevent the chef from doing stuff in their round:
E.g: broken wires means the chef can't use the cooker.

