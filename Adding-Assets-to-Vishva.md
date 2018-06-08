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














