Welcome to the Visibilis wiki!

Here I will try to explain to the everyday player how this visual programming language works. If you are a modder and want to use this, check out the README.

# Prerequesites

## General introduction
Visibilis is a mod API that comes with a visual programming language. Said language is similar to Unreal's Blueprint or Cinema4D's Xpresso. Generally you connect different things which craft their inputs into outputs; these are then reused as inputs to create new outputs etc..
Having had any experience in coding probably makes it easier to learn Visibilis, but generally speaking it really is not hard to learn it. I am sure that any hardcore coder will be surprised about the advantages of a visual programming language and all the concepts which I have crafted to make it more powerful.

## Terminology
The thing you write your code in is called "**code print**" (sometimes just "print"). The rectangles inside said code prints are called **nodes**. Nodes usually do only a single thing, like add two numbers together, place a block, send a chat message, etc.. Nodes consist of **node fields**, or to be more specific, **inputs** and **outputs**. Eg. the numbers you add together would be your inputs, the result would be your output. Node fields are **connected**; you connect inputs to outputs to paint the big picture. These are usually called "**node connections**" (or just "connections"). Connections can only be established between node fields that have compatible **data types**. Different data types are **marked** by different **colors**. Data types are eg. numbers, text, players, positions etc..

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

## Data types
I have aready briefly mentioned data types. These are the equivalent of types in Java. They describe what an object of data is. It could be a number, it could be a player. It could be a vector which you can split into three numbers. Said vector could be the position of said player. And so on. Data types are marked by color. Similar colors usually mean similar types. Eg. different number types (integers: whole numbers; floats: decimal numbers) are all yellow-ish.

### Exec data type
There is one exception however and that is the exec (aka. execution) data type. This data type actually does not pass any data around. Instead is just decides the order of execution.

## Order of execution
WIP
TODO
