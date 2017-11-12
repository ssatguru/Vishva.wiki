You can bring any Babylon asset into Vishva.
So, for example you can build a 3D asset in blender, export it as a Babylon file and add it as a Vishva's asset.
Once a Vishva's asset, the object can be pulled into any Vishva's world.

The steps to adding objects to Vishva are simple , they just involve adding files and folders in the appropriate places.
The steps though simple are manual.
Remember that Vishva does not have any server component. 
Every thing runs inside the browser. 
Unfortunately the browser has restrictions on accessing local files and folders.
As handling assets involves moving files and folders this, thus, isn't something which can done from within the browser
and thus has to be done manually.

The system has been kept simple to reduce the manual effort involved.

Let review Vishva's folder structure

```
webapp
	js
	lib
	vishva
             assets
             internal
             worlds 
```

All your assets will go under the "assets" folder.

```
             assets
                   primitives
                   skyboxes
                   structures
                   vegetations
                   ....
```
For simplicity the assets folder is just two level deep. 

The first level folder are category folders

The second level are asset folders. Each asset folder contains that asset's files (model,texture etc)

```
             assets
                   primitives
                       box
                       sphere
                       ...
                   skyboxes
                   ....
```
You can add more category folders and name them whatever you want.

Five category folder are special and treated differently
```
           assets
                   primitives
                   skyboxes
                   textures
                   sound
                   terrain (TODO)
```
Do not delete any of these folder
Do not add or delete anything under the "primitives" folder.
You can add suitable files and folders under any of the other category folders

We will cover these in a separate section (TODO)

Lets consider an example of adding an asset.

Let say you have a 3D model of a tree in a Babylon file called "tree.babylon" and a diffuse texture file called
 "tree-diffuse.jpeg"

* Create a small image file 64px by 64px for use as your asset icon. Name it "tree.jpeg". This is optional but recommended. This image will help you identify and select your asset under Vishva.
* Create a new folder under "vegetation" folder. Name it "tree" - same name as your Babylon file.
Instead of "vegetation" you can use any other existing category folder  or create a new one.
* Add all your asset files under this new asset folder "tree".
```
             assets
                   primitives
                   skyboxes
                   structures
                   vegetations
                             tree
                                  tree.babylon
                                  tree.jpeg
                                  tree-diffuse.jpeg
                   ....
```
* Now open and edit the file "webapp/assets.js".
this file describe all the assets which Vishva will make available to the user.
this is how it looks
```
assets={
	primitives:["plane","box","sphere","disc","cylinder","cone","torus"],
	skyboxes:["desert","dusk","hilly","rain","TropicalSunnyDay"],
	structures:["farm_barn_01","farm_silo_01","tipi","huts","coffin"],
	vegetations:["farm_tree_01","farm_stump_01","farm_rocks_01","tree1"],
	characters:["Joan","Vincent"],
	vehicles:["farm_tractor_01"],
	sounds:["door.mp3","forest-ambient.ogg","nature-ambiance.ogg","soft-forest-music.ogg","tractor.wav","hello.mp3"]
}
```
Its basically a list of category and asset folders.

Because you added your "tree" folder under the "vegetation" folder, add an entry in "vegetations" so it looks like this

```
          vegetations:["farm_tree_01","farm_stump_01","farm_rocks_01","tree1","tree"],
```

if instead of "vegetations" you created another category then just add the new category

```
         myCategory:["tree"]
```
Mind the commas :). All categories except the last one ends with a comma.

Save this file and your are done!

Next time when you start Vishva, click "add" button in the menu and then click "vegetation". Your asset will show up in a dialog named "vegetation". If you added a asset icon it will show up too. 
if instead of "vegetation" you had created another category then that category will show up under "add".

clicking your asset icon will add the asset to the scene.

Assets are added 2m in front of you avatar.

If your Babylon file had multiple assets, then all these assets will be added to the scene.

Bounding boxes of the assets are taken into consideration to ensure that the assets do not lay on top of the avatar.

If multiple "adds" are done with the avatar standing in one place then the assets might overlap each other and thus hide each other. So either move your avatar or move the assets after pulling them into the scene,

The way assets are placed in the scene might change in the future, to allow the user to indicate where an asset should be placed.













