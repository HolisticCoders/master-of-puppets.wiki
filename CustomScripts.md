Custom Scripts are a way to customize the behavior of Icarus at various steps.

For now Custom Scripts only work at an asset level but the concept will be expanded to a production and "studio" level. Production meaning that the scripts will be run for _every_ asset of a said production and "studio" scripts will be run for every asset, no matter the production.

For the asset scripts, you need a `SCRIPTS` folder next to your maya file. In that folder you can create one folder per step and put your scripts in these.

The current available step are:

* pre_build
* post_build
* pre_unbuild
* post_unbuild
* pre_publish
* post_publish

There will probably be more in the future.

A valid custom script _needs_ to implement the function `run` , something like this:

```python
def run():
    print "I'm a custom script!"
```

You can of course add any function or import anything you want in there, as long as the `run` function is present. This is the entry point of the custom script.