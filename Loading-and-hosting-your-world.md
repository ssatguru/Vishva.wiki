### loading your world
Your world is loaded by the "index.html" file located under the root "webapp" folder.

You specify the name of the world using http query parm called "world".

Lets say you have a world called "myWorld". 

To load it you would specify "/index.html?world=myWorld"

Example

```
http://localhost:8080/index.html?world=myWorld
```

Vishav would load the file "myWorld.js" from the worlds foder.

As you will recollect from "Saving your world" section all the worlds are located under 

"vishva/worlds" folder.

So this config file just says there is a world called "demo" which is located at 

vishva/worlds/demos/demo1/demo.js"

The __"editEnabled"__ property tells Vishva if it should allow users to edit the world or download from the world.

If set to false the user will not see the UI and nor will he be able to select any item for edit.

The sensors and actuators  attached to objects will ofcourse continue to work

### default world and disabling edit
You can also specify a default world.This is the world which is loaded when no "?world=" parm is given in the url.
This world is specified in the __"config.js"__ which is also located under "webapp" folder.

Here is how it looks

```
var defaultWorld = "demo";
var noEditWorlds = ["demo3","demo4"];
```

This tells the Vishva that it should load  the "demo" world if no world was specified in the url.

### creating an empty new world

If you specify a world and Visvha is unable to locate the world in the "worlds.js" file then it will create an empty new world.

If you do not specify a world and your "config.js" does not provide a default world then  too, Visha will create an empty new world.

You can explicitly ask Vishva to create an empty new world by specifying "world=empty" in the URL.

An empty world just contains an ArcRotate camera, an avatar, a flat ground, a sun and a skybox.

You can then start to flesh out this world .

### use an existing scene as your world.

If you already have a BabylonJS scene file, may be created using some other software, you can use that too, to create your world. 

Change the filetype from ".babylon" to ".js" and save it in a new or existing world folder.

Load it like any other Vishva world.

Vishva will add an ArcRotate camera, an avatar, sun  and a skybox to it.

You can now start editing it.

You can also load it as an asset into an existing or empty world. See the page on adding assets

### hosting your world

Lets say you have developed a world and want to show it on the internet.

Just upload your "webapp" folder, with all the files and folder under it, to your web site and then provide a link to the "webapp/index.html" file.




