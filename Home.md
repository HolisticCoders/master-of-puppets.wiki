Before anything, Icarus is still a really young project and is _not_ ready for production.
That being said, apart from it missing a GUI and some feature, it already works.

To get started simply download the `dev` branch in your maya scripts folder.

Then, in your script editor enter this:
```python
from icarus.core.rig import Rig

rig = Rig()
```
This will initialize the rig and you'll now be able to add modules like so:
```python
chain = rig.add_module('Chain', name='chain', side='M', parent_joint='root_M_000_deform')
```
* The first argument is the type of the module you want to create. Here's a list of the currently available modules
  * Chain
  * Arm
  * Corrective
  * Rivet
  * Root (automatically created when the rig is initialized)
* `name` is the name of your new module, it can be anything as long as it doesn't include underscores
* `side` is the side of your new module. Recommended values are `L, R, M` but it can be anything as long as there's only one character.
* `parent_joint` is the joint under which your new module's joints will be parented. The module's group will also be positioned like its `parent_joint` and follow it.

You can now modify some `Fields` for the modules you've created:
```python
chain.joint_count.set(3)
chain.update()
```
If you've followed this exactly, you should have a few joints that popped in your viewport.
This are both your deform joints AND your placement nodes. 
Place them however you want and then run this to build the entire rig
```python
rig.build()
```
If you want to add a new module or change the placement of some joints you'll need to unbuild the rig:
```python
rig.unbuild()
```
Since the deform joints and the placement nodes are the same thing, all the skinning you'll have done will still be available.  
You can also skin your mesh before building the rig to test the placement of your joints. This helps avoiding a lot of back and forth between the placement and built stages.  

The autorig also supports custom scripts that can automatically be run at different stages.  
The scripts go there `mayaScenePath/SCRIPTS/stage_name`  
here are the different stages names:  
* pre_build
* post_build
* pre_unbuild
* post_unbuild

More will stages will be added as necessary in the future (like pre/post rig initialization, pre/post publish, etc)