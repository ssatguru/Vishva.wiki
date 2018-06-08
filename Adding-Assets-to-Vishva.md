You can bring any .babylon,.obj, .gltf or .glb  asset into Vishva.
So, for example you can build a 3D asset in blender, export it as a .babylon file and add it as a Vishva's asset.
Once a Vishva's asset, the object can be pulled into any Vishva's world.

The steps to adding objects to Vishva are simple , they just involve adding files and folders in the appropriate places.
The steps though simple are manual.
Remember that Vishva does not have any server component. 
Every thing runs inside the browser. 
Unfortunately the browser has restrictions on accessing local files and folders.
As handling assets involves moving files and folders this, thus, isn't something which can done from within the browser
and thus has to be done manually.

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
                   structures
                   vegetations
                   ....
```
Making an asset avaiable to Vishva consist of the following three steps.

1) Copy or move your assets to under the "assets" folder or a sub folder under it. 
2) Run a small nodejs program to update the "vishaFiles.js " file 
3) refresh Vishva. 














