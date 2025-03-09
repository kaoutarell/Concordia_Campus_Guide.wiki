## Introduction
This here is a guide to explain how the indoor floor system works and how to create new floors. Read it completely if you're creating a graph and plan enough time for it. This is a process that can easily take over an hour depending on the floor's complexity.

## Requirements
In order to create the graphs you'll need:
- A text editor
- A 1024 by 1024 image of the floor map
- A drawing software or similar to get coordinates on the map (explained in details later)
- An official plan of the floor (can be found at fire exits)
- Lots and lots of patience

## How it works
There are two components to a map, the image which is used in the frontend and the graph which is used for the logic in the backend. This here will mostly cover how to create the graphs and how they work. All coordinates mentioned here are coordinates on the image of the map itself.

A graph, in short is just a `.json` file containing a dictionary with components ids as keys. Each components has attributes that are also stored in a dictionary format. The possible component types are as follows:
### Rooms: 
Rooms can be a classroom or a lab or any other room for that matter. They may be more specialized in the future when adding the points of interest feature but for now the default it a room. Each room has the following attributes: 
- `id` for the room id
- `type` for showing what type of node it is in the graph
- `pin` for the coordinate of the pin identifying the room (should be the center of said room)
- `coords` for the coordinates of the room's door
- `connections` for the nodes that room is connected to. Connections will be further explained later
Here is an example of what a room entry looks like:
```
"H867":{
	"id": "H867",
	"type": "room",
	"pin":{
		"x":75,
		"y":105
	},
	"coords": {
		"x": 160,
		"y": 200
	},
	"connections":[
		"C1",
		"C4"
	]
	},
```

### Corners:
Corners represent the corners of hallways (obviously). These are its attributes:
- `id` is a unique identification in that floor that follows the convention "C#" with # as a number
- `type` would be set to "corner"
- `coords` for the position of that corner on the map
- `connections` for the the nodes its connected to
Here is an example of a corner:
```
"C1":{
        "id": "C1",
	"type": "corner",
	"coords":{
		"x":180,
		"y":220
	},
	"connections":[
			"C2",
			"C4",
			"H867",
			"H865",
			"H863",
			"H861",
			"H859",
			"H857",
			"H855",
			"H853",
			"H851.01",
			"H851.02",
			"H851.03",
			"H849",
			"H801",
			"H803",
			"H805.01",
			"H805.02",
			"H805.03",
			"H807"
		]
	},
```
### Stairs and Elevators:
Stairs and elevators function the exact same as rooms with only two key differences:
- The `type` is set to "stairs" and "elevator" respectively
- The `id` follows the convention of "S#" or "E#"
- The `id` is the same across floors. For example if a stairwell is set to "S1" in Hall's 8th floor, that same stairwell in Hall's 9th floor will also be set to "S1".
### Connections explained:
The way connections work is rather simple. Each room, stair, or elevator is only connected to two corners forming the hallway in which it is while corners connect to each other and to the rooms on the hallway they form. Here is a graph to better illustrate it:
![image](https://github.com/user-attachments/assets/ec7eff66-9e99-4d6a-b854-cc406a41c1ed)
## How to create the graph
Now that the way the graph works is understood, creating your own one shouldn't be complicated. First, get the image that will be used in the app and open it in a drawing software or any other one that shows the coordinate of your cursor on the screen.

![image](https://github.com/user-attachments/assets/154e412c-e266-4ae3-bcd2-67bfcdae3099)

This shows and x coordinate of 272 and a y coordinate of 215 in a 1024 by 1024 image (the dimensions of the image must be this size for frontend shenanigans).

Now using the official map from the fire exits, go from room to room and enter them in the `.json` file. Use the cursor location to get the coordinates of the `pin` and `coords` attributes. Remember to properly enter stairs and elevators. Next, identify corners in the graph and label them. Fill out the attributes. When all the nodes have been entered, go over the graph again and enter the connections.

During this process remember to respect the format shown in the examples in order to have your graph be compatible with the existing system.

If all the steps have been followed properly, you should now have a complete graph. The naming convention for the files is the building code in capital and the number of the floor. An example would be `H8.json`.

That's it.