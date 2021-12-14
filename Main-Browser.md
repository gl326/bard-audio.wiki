[[/images/browser.png|the editor]]

This is the main panel for locating assets in your project. There are 3 main tabs for CONTAINERS, PARAMS and BUSSES which let your browse each of those assets. There’s a search bar that will let you find a specific container or sound by name.

**ABC** is a toggle to sort the containers alphabetically, which is useful for searching, but by default they display in the same order they appear in your project. 

**NewContainer** creates a new container and adds it to the list. 

Reload Project Deletes cached project info and reloads the folder structure and names from your GameMaker project. Generally this should happen automatically if it detects any changes, but this is here just in case.

LOAD Lets you load in named audio groups. Audio groups are defined in code, and I’ll talk about them in the engine section. This is to keep memory usage low and tidy.

Containers can be dragged and dropped to reorganize them. 

DELETE+CLICK can delete an item from the list of container contents on the right.
ALT+CLICK and drag to copy attributes from one container to another. Be careful with this. But it’s useful if you need to make a bunch of containers with identical logic.
CONTROL+CLICK to cut and paste a container from one location to another. Usually when you click and drag a container to somewhere it kinda “copies” the reference, so it appears in an additional place, but if you move it with control+click it’ll remove it from wherever you moved it from. 
DOUBLE-CLICK one to open it. 

Fundamentally, the editor is divided into 3 major tabs, located at the top left: containers, params and busses.