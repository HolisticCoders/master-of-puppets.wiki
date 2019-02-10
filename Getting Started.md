# Getting started

## Creating modules

The first time you open Icarus, you should see something like this:

![1549841868058](assets/Getting Started/1549841868058.png)

By default a `Root` module will be created and cannot be deleted.

To create a new module, simply click the button with the name of the module you want to create in the `Creation Panel`. Once added, the module will be added to the module tree and parented to the root module, like so:

![1549841886182](assets/Getting Started/1549841886182.png)

When you create a module, some nodes will be automatically created: 

* The `deform joints` are created and parented under the `SKELETON` group and will match the hierarchy you have set in the Module Tree.
* A group tucked under the `MODULES`  group. This will later contain all the DAG nodes necessary for the module setup.

![1549841406099](assets/Getting Started/1549841406099.png)

Modules can be parented by dragging them under a joint:

![4xqOrOM7Ro](assets/Getting Started/4xqOrOM7Ro.gif)

The Modules Tree can get filled up really quickly, toggling "Show Colors" on can bring some visual clarity.
This simply colors a module and its joints with a random color

![1549839146616](assets/Getting Started/1549839146616.png)

Most modules will have settings that can be changed through the `Module Panel`. Things like the name and side of a module can be set here as well as some custom settings specific to some modules.