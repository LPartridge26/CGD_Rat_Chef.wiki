# Overview

## Hunger bar

![image](https://github.com/user-attachments/assets/f4410d57-dfc8-4a54-8caf-741db330afa7)

The Rat has a hunger bar that decreases as time goes on.

If the hunger bar reaches 0, the rat's walk speed is decreased

## Food 

There are currently two types of food: Big food and Small food.

### Big food

- Higher food quality value 
- Spawns at random + less often (see **big food spawning system**)
- Rat has **one food slot** that can only hold **one big food object**

### Small food

- Lower food quality value
- Spawns more often 
- Rat eats this straight away


## Big food spawning system

Big food pieces spawn at various points in the map, but only a specific number are "active" at one time. This changes every couple of seconds (**interval time value** can be changed in script)