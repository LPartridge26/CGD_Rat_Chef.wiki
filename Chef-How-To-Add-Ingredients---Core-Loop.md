# How to make an ingredient work with the existing system.

**### This is old as any ingredient should now work with any minigame.**







**To add an ingredient to a spawner you must change the Spawner Type to the correct ingredient**

![image](https://github.com/user-attachments/assets/4b268352-4e30-4254-99e9-3d5fd7663842)

**To work with a minigame you must give that ingredient a specific tag and check for it in the minigame can start function.**

![image](https://github.com/user-attachments/assets/904eebfe-4c5a-4462-a895-cd398f1ae564)

**You must also add the final dish variant and minigame to the FinalDishes variable within Bp_ThirdPersonCharacter - The final dish variant is the one that will be spawned when the minigame is completed and the final dish should have the tag 'FinalDish'.**

![image](https://github.com/user-attachments/assets/7d62f236-6db3-49e9-87ca-9783abcc2ed3)

**When taken to the serving place - it will check for the tag 'FinalDish' if its found then it will send a signal to the order manager.**

![image](https://github.com/user-attachments/assets/414598db-afb7-4eb6-8e1b-4bb0cf6834ec)

**The OrderManger will check to make sure that the item is a current order by comparing the tags, then will find the order that has the lowest time. That order will then be destroyed along with the FinalDish item. If an order is not found then nothing happens. Score will also be added to the chef.**

![image](https://github.com/user-attachments/assets/d14740e4-670d-4da5-bf78-8f0530490d13)
![image](https://github.com/user-attachments/assets/e1887708-c0ef-46f2-9dd3-12c8b43b9ccc)
![image](https://github.com/user-attachments/assets/7e7e61d9-84b4-467b-aa94-bd8ff17a81e0)







