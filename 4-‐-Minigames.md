## Minigame Overview
Minigames are placed around the map and have two types:
- Chef only minigames
- Chef/Rat minigames

## Creating Minigames

1. Create a interactable minigame by creating a child class of `BP_MiniGameBase` and name.
***
![image](https://github.com/user-attachments/assets/eda717a4-360d-49d9-b940-9ef96a821cf5)

2. Create minigame UI widget as child class of `UI_MiniGameBase`.
***
![image](https://github.com/user-attachments/assets/9fc1a0b7-8c70-4a1f-b40a-f45ff37ca910)
![image](https://github.com/user-attachments/assets/55b146bd-494c-477b-8ef9-02684a5e2164)

3. In the class defaults of your new interactable minigame (created in step 1), make sure you select your minigame UI widget (created in step 2). You can also configure your max score here.
***
![image](https://github.com/user-attachments/assets/e0f38d2b-eb24-4573-8134-e33e03d74832)

4. In your minigame UI widget graph, you have access to Tap and Hold for receiving input from player. You also have access to variable `BaseMinigameRef` which you can use to call `AddScore`
***
![image](https://github.com/user-attachments/assets/eea22b36-1d25-4fef-9c9d-3560bc515a28)
![image](https://github.com/user-attachments/assets/05f91e85-ac40-4dd9-a79a-f8f8ef92a3fd)
![image](https://github.com/user-attachments/assets/ce7d4300-fc9e-441d-aefd-a1481721d69e)
![image](https://github.com/user-attachments/assets/b624101c-72b3-446b-ac5f-08929909dd0a)

Notes:
- Minigames will automatically close and return the player to roaming when `MaxScore` (configured in Step 3) has been reached.


