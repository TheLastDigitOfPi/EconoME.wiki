# Welcome to the EconoME wiki!
Have a look around and see the ongoing features of EconoMe!
Feel free to message me with any questions or inquiries.

## Game Features
### Procedural Tile Generation
The game features a procedural world generation system that enables tiles to be randomly generated. This is done generating Perlin noise and placing resource nodes and pieces of land at certain values.
![Procedural Tile Generation](https://user-images.githubusercontent.com/105528234/235047015-45a24521-d078-4208-96c7-4d824a9dd570.gif)

### Resource nodes
Resource nodes are the heart of the game. Resource nodes include many breakable objects such as trees or rocks that can give resources to the player.
The player has a simple harvesting animation, and the nodes display their remaining resources with an indicator above them.
Once a resource node runs out of resources, it breaks!
![Resource Nodes](https://user-images.githubusercontent.com/105528234/235051969-db1d4750-a1fc-45d6-a331-102b65b2f96c.gif)

### Item Stacking
Items will stack together when close by in order to reduce the number of objects in the scene at a time.
![Item Stacks](https://user-images.githubusercontent.com/105528234/235052700-d71d79f7-1920-40db-aa4e-7fa0e04c52aa.gif)

### An Extensive Inventory System
The game has a nice inventory system where players can toggle between different pages. Each page contains a different inventory or feature that a player may want to interact with. For example, the player has a backpack for normal items, and a resource bag to store resources in.
![Inventory Book](https://user-images.githubusercontent.com/105528234/235052738-8d170ec2-847b-4b0b-bd73-706339f184b3.gif)


### Interior housing
The game features a housing system where players can go between scenes in. These houses contain shops as well as homes for where NPCs live.
![House Interiors](https://user-images.githubusercontent.com/105528234/235052892-59f8bb4e-a69c-48fc-9a77-e9abc296dbad.gif)

### Day Night Cycle
The game utilizes a day and night cycle to keep track of time passed. The game runs on a tick based system and ties all time related actions to it. This means that pausing the game can be as simple as turning the tick system off.
![Day Night Cycle](https://user-images.githubusercontent.com/105528234/235053024-652d948a-b4c5-43d2-bc11-5af27ae1a133.gif)

### Start Screen
The game features a simple start screen with little Easter eggs sprinkled throughout.
Some of the Easter eggs include:
* Breakable trees
* A wandering dragon
* Hidden carrot monsters that pop up when clicked

![Start Screen](https://user-images.githubusercontent.com/105528234/235052286-1f3f0e26-79b5-4b91-97b4-26cb8882fe06.gif)

## Coding Features
I learned of lot of coding practices throughout development. Here are a few that I believe show off some clean coding techniques.

### XML Summaries
XML Summaries are a documentation feature that gives clarity on how and what the code should be doing.
![XML Summary](https://user-images.githubusercontent.com/105528234/235053470-3878c759-0ef2-4b3c-a857-bbf9cb419ff0.png)
These summaries help limit the use of random functions as well as creates a sort of contract for whoever wants to call the function. It also pairs great with Visual Studio with function highlighting.
![XML Summary highlight](https://user-images.githubusercontent.com/105528234/235053488-b8c07fae-5e74-4fe1-b103-b1e51c636a91.png)

### Guard Clauses and Try-Out Functions
Guard clauses can quickly stop the execution of a function when prerequisites are not met, which pair greatly with Try-Out functions. Try-Out functions are functions that will return a Boolean value for whether its execution was successful, as well as "Out" the data that will be used if the function was successful.
![image](https://user-images.githubusercontent.com/105528234/235054236-af77aa93-5cfc-4559-a031-3289e6db6d87.png)

