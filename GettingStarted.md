## Creating modules

The first time you open Icarus, you should see something like this:

![1549841868058](assets/GettingStarted/1549841868058.png)

By default a `Root` module will be created and cannot be deleted.

To create a new module, simply click the button with the name of the module you want to create in the `Creation Panel`. Once added, the module will be added to the module tree and parented to the root module, like so:

![1549841886182](assets/GettingStarted/1549841886182.png)

When you create a module, some nodes will be automatically created: 

* The `deform joints` are created and parented under the `SKELETON` group and will match the hierarchy you have set in the Module Tree.
* A group tucked under the `MODULES`  group. This will later contain all the DAG nodes necessary for the module setup.

![1549841406099](assets/GettingStarted/1549841406099.png)

## Modifying modules

Most modules will have settings that can be changed through the `Module Panel`. Things like the name and side of a module can be set here as well as some custom settings specific to some modules.

Modules can be parented by dragging them under a joint. This will update the joint hierarchy accordingly.

> Changing the joint hierarchy manually isn't a good idea unless you know exactly what you are doing.
> If you do, expect bugs.

![4xqOrOM7Ro](assets/GettingStarted/parent-module.gif)

The deform joints have two roles:

* They compose your deforming skeleton. meaning you should _only_ be skinning to these joints and nothing else.

  > This is the skeleton you will be exporting to your game engine.


* They also act as your placement guides, which will be used to build the module
  > This means that you can skin your model before building the rig if you want to test your joint placement.

  > Some modules (like the legs) have placement locators in addition to the deform joints. This is done to avoid adding unnecessary joints to the skeleton. These locators are parented under the module's group.  

## Building the rig

Once you're happy with your joint placement, you can simply click the `Build rig` button to build the rig.
Your file gets automatically incremented and saved before the build.

If you need to add/modify/delete modules you will need to go back to the unbuild the rig before that. this is done with the `Unbuild Rig` button. This will automatically reset all the controllers to their default state to bring back your rig in its original pose. Just like the build, this increments and saves your file.

> If you get an error during the build or unbuild, you can re-open the last file. You might be able to troubleshoot the error yourself but if you can't, just open an issue and we'll help you out!

## Publishing the rig

Once the rig is done, you can publish it using the `Publish Rig` button. This will make the rig ready for animation by locking, hiding, setting default values, etc.

The file will get incremented/saved before the publish and saved in a `release` folder after the publish is over. This is the file you should use for animation.

## Misc

The Modules Tree can get filled up really quickly, toggling "Show Colors" on can bring some visual clarity.
This simply colors a module and its joints with a random color

![1549839146616](assets/GettingStarted/1549839146616.png)

