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

As you will recollect from "Saving your world" section all the worlds are saved under "vishva/worlds" folder.


### default world and disabling edit

You can specify a default world and also prevent users from editing a world.
The default world is loaded when no "?world=" parm is given in the url.
```
http://localhost:8080/index.html
```
This world is specified in the __"config.js"__ which is also located under "public_html" folder.

Here is how it looks

```
var defaultWorld = "demo";
var noEditWorlds = ["demo3","demo4"];
```

To prevent users from editing a world add the name of the world to the "noEditWorlds" list.
So in the above example, worlds demo3.js and demo4.js will be uneditable.

### creating an empty new world

If you do not specify a world and your "config.js" does not provide a default world then Visha will create an empty new world.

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




