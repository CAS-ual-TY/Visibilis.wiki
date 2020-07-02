Welcome to the Visibilis wiki!

Here I will try to explain to the everyday player how this visual programming language works. If you are a modder and want to use this, check out the README.

# Universal Example
I will use the following example (picture) for most of the topics here. If I refer to a letter like so: [A] then I refer to a node that is marked on said example.


![Universal example](https://i.imgur.com/CGHhoni.png)

# Prerequesites

## General introduction
Visibilis is a mod API that comes with a visual programming language. Said language is similar to Unreal's Blueprint or Cinema4D's Xpresso. Generally you connect different things which craft their inputs into outputs; these are then reused as inputs to create new outputs etc..
Having had any experience in coding probably makes it easier to learn Visibilis, but generally speaking it really is not hard to learn. I am sure that any hardcore coder will be surprised about the advantages of a visual programming language and all the concepts which I have crafted to make it more powerful.

## Terminology
The thing you write your code in is called "**code print**" (sometimes just "print"). The rectangles inside said code prints are called **nodes**. Nodes usually do only a single thing, like add two numbers together, place a block, send a chat message, etc.. Nodes consist of **node fields**, or to be more specific, **inputs** and **outputs**. Eg. the numbers you add together would be your inputs, the result would be your output. Node fields are **connected**; you connect inputs to outputs to paint the big picture. These are usually called "**node connections**" (or just "connections"). Connections can only be established between node fields that have compatible **data types**. Different data types are **marked** by different **colors**. Data types are eg. numbers, text, players, positions etc..


![Terminology](https://i.imgur.com/sW7ExZ5.png)

## GUI
The GUI usually (depending on the mod) consists of three different parts:

### Header
The header is the bar at the top. It contains the **undo** and **redo** buttons and may contain more things (depending on mod).

### Node list
This is the list of nodes on the right that are stacked on top of each other. You click on one of these and they will appear in the actual code print. At the top you have a search bar; all nodes have different search tags which usually contain their name and the name of the mod that added them.

### Code print
The big window with the grey background is the actual coding part. It contains all your nodes and displays all your connections. You can modify everything in here.

## Controls

### General controls
While hovering over the code print, use **W**, **A**, **S**, **D** or the **arrow keys** to **move** around and either click **+** or **-** (keypad) or use your mouse wheel to **zoom in** and **zoom out**. Click **spacebar** to **center** your view (return to the initial position) again.
If you hover over the node list, you **scroll** **up** and **down** by clicking the (previously mentioned) zoom keys.

### Code-modifying controls
* To **move** a node, hover over the header (the name of the node) and hold your left mouse button. Moving around your mouse now also moves the node.
* To **connect** two node fields, click on the output first, then on the input you want to connect to. If it does not work then most likely the two data are not compatible (eg. player -> position is not compatible; you would have to extract the position of the player first, then connect the result to the position input you want to connect to).
* To **disconnect** two node fields or set an **immediate value** into an input, simply click on the input. Not all data types allow you to write an immediate value into an input (eg. numbers and text allow it, positions and players do not).
* To **delete** a node or see **more options**, right click on the header.

# How it works

## Introduction
Here I will explain everything about how this language works so you understand the language and can predict what code prints are going to do. Just like with a more typical coding language (like Java) you can make mistakes easily here, as well.

## Inputs and Outputs
You generally connect outputs to inputs. Their data type has to be the same or atleast compatible in order to be able to do that. An input can only have a single connection. An output can be connected to infinitely many inputs.

## Data types
I have aready briefly mentioned data types. These are the equivalent of types in Java. They describe what an object of data is. It could be a number, it could be a player. It could be a vector which you can split into three numbers. Said vector could be the position of said player. And so on. Data types are marked by color. Similar colors usually mean similar types. Eg. different number types (integers: whole numbers; floats: decimal numbers) are all yellow-ish.

### Exec data type
There is one exception however and that is the exec (aka. execution) data type. This data type actually does not pass any data around. Instead is just decides the order of execution.

## Order of execution
Your code execution has to start somewhere. From "outside" (the actual Minecraft code) your first node will be triggered. This node is called an **event** (node). There are a lot of different events which are triggered by different things eg. when you right click the item, when you take damage, when redstone comes in, every tick etc.. An event node typically only has 1 exec output (= output of the exec data type).
Whatever that exec output is connected to will be executed next. Same for that node. Etc.. Nodes which have atleast 1 exec input or 1 exec output are also referred to as **exec nodes**.
Of course, there are also nodes which are not exec nodes. These also need to be calculated somehow and it needs to be clear when that will happen. This is what is referred to as **order of calculation**.


![Order of execution](https://i.imgur.com/ZUYiVv2.png)

### Multiple exec outputs
Some nodes have multiple exec outputs. Now the obvious question is: which one will actually be chosen? And the answer to that question is that, literally, anything is possible. Every exec output might be chosen, only one might be chosen, one might even be repeated multiple times followed by another one only chosen once. It really depends on the node.

#### Branches
Branches are nodes with **multiple exec outputs** of which only **1** will be **chosen** exactly **once**. The best example is the obvious "Branch" node. It has 2 exec outputs. Depending on whether the 2nd input (boolean data type) is true or false, the 1st or 2nd exec output will be chosen.

#### Loops
Some exec outputs might be **chosen multiple times**. A node which has the potential to do that is referred to as a loop node. Any exec output with the potential to be run multiple times **automatically sets** every exec node that follows to be **dynamic**.

## Order of calculation
Not to mistake with order of execution. This is the actual order of your code. When will which nodes be executed. Warning: the following will sound a little confusing, but you will grasp it, I am sure.
We have already talked about how everything starts at the event nodes. The next node will always be the node this is connected to. This node is now not only executed, but also calculated. Execution states the order of exec nodes. Calculation states the order of all nodes. Typically with exec nodes their order of execution matters; swap 2 and the result will differ. With calculation nodes that is typically not the case; here they are more dependent on which exec nodes requires their data in their inputs.
So again, exec nodes are also **calculated** when they are executed. A calculation now tries to get all data of **all inputs** from **top to bottom** (with the exception of exec inputs, these are ignored). So the magic now follows the connection of said inputs and looks at that node. If that node has not been calculated yet, it will also be calculated, so repeating the process of looking at all inputs from top to bottom etc.. Once all inputs (nodes connected to the inputs) are calculated, our actual node can (and will) be calculated.


![Order of calculation](https://i.imgur.com/BzFJZvU.png)

### Static
Lets say a node (the output of that node) is connected to multiple other nodes (inputs of those nodes). It would mean that multiple inputs require the data of a single output. Now, that output will by default give all of them the same data and that data will only be calculated once. So it will not calculate that data every time it is needed. Only once. This is really important. One exec node at the beginning of your code might have a node connected to its input and another exec nodes at the very end of your code might have that same node connected to its input. Even if the data of said node should change by the code between those two exec nodes, the data will still be the one calculated at the time of the first exec node.
An example of this would be the player position. You use that in the beginning of your code, then you modify it, then you try to do something with it again but use the same node as the first time. The position you would get would still be the old, unmodified position. Recheck nodes of which you use the outputs multiple times to make sure you do not do this mistake.
This behavior of only **calculating** something **once** is referred to as **static** calculation.

### Dynamic
We have already talked about loops. Obviously you want those nodes to be executed and calculated multiple times. Subsequent exec nodes of loops are automatically set to be dynamic, but their (non-exec) inputs (the nodes connected to those) are not. So depending on situation you would want to set these to be dynamic as well. **Right click** to **switch** between dynamic and static. This is only possible if neither of them is forced (some nodes eg. loops may force a specific behavior). Dynamic nodes are **marked** by a **light-red outline** (default).


![Static vs. dynamic](https://i.imgur.com/Mn3tLq4.png)
