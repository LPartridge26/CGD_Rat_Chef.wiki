# How to make an ingredient work with the existing system.
**To add an ingredient to a spawner you must change the Spawner Type to the correct ingredient**

![image](https://github.com/user-attachments/assets/4b268352-4e30-4254-99e9-3d5fd7663842)

**To work with a minigame you must give that ingredient a specific tag and check for it in the minigame can start function.**

![image](https://github.com/user-attachments/assets/904eebfe-4c5a-4462-a895-cd398f1ae564)

**You must also add the final dish variant and minigame to the FinalDishes variable within Bp_ThirdPersonCharacter - The final dish variant is the one that will be spawned when the minigame is completed and the final dish should have the tag 'FinalDish'.**

![image](https://github.com/user-attachments/assets/7d62f236-6db3-49e9-87ca-9783abcc2ed3)

**That should be it.**




