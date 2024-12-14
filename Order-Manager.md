**BP_OrderManager handles all the orders with creating and destroying them. It also sets the position of the orders when they spawn on the order manager. It will also send an event to create the gui.**

<img width="1112" alt="image" src="https://github.com/user-attachments/assets/461f773d-e58c-400c-8caa-4c47afb1aed5">

**The UI_OrderGui will set up the gui of the orders randomly and it gets the images and names from the variables**
<img width="1303" alt="image" src="https://github.com/user-attachments/assets/1cf0cc94-a810-435a-9271-d018f7fe1a92">
<img width="301" alt="image" src="https://github.com/user-attachments/assets/cebbfbb3-bcb2-442f-bc72-56d50e864ea5">

**The orders will lerp when an order is completed or the order timer has ran out.**
<img width="977" alt="image" src="https://github.com/user-attachments/assets/dd5c7389-3604-4722-a98d-53bdcf05a1ca">
<img width="835" alt="image" src="https://github.com/user-attachments/assets/bda5c0b6-9400-4451-852d-ffcfda3476ca">

**When the final order is attempted to be served - the code will check to make sure that the order for that is present. Assuming it is it will delete the lowest order that is present and will lerp any orders behind it.**
![image](https://github.com/user-attachments/assets/c7a9df74-b75f-4c10-80fa-d46535a4b66d)

