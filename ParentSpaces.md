For now, Parent space can only be done through a `post_build` custom script.

Here's an example:

```python
import collections
import maya.cmds as cmds
import icarus.dag


def run():
    child_controls = ['arm_R_IK_wrist_ctl', 'arm_L_IK_wrist_ctl']
    for ctl in child_controls:
        parents = collections.OrderedDict() # make sure the parents stay ordered.
        parents['World'] = 'root_M_000_deform'
        parents['Weapon'] = 'gun_M_000_ctl'
        icarus.dag.create_parent_space(ctl, parents)
```

There are three different functions available to create parent spaces:

* `icarus.dag.create_parent_space`: the child inherits the translation AND rotation of its parents
* `icarus.dag.create_point_space`: the child inherits only the translation of its parents
* `icarus.dag.create_orient_space`: the child inherits only the rotation of its parents

Each function expects the child as its first argument and a `dict` of its parent that looks like this:

```python
{
    'nice name 1': 'node1_name',
    'nice name 2': 'node2_name',
    'nice name 3': 'node3_name',
}
```

The nice name will be the one that is displayed in the channel box.

In v0.1.1 there will be a dedicated panel to add parent spaces, making this much more user friendly.