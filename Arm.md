The arm module is pretty straight forward and offers a simple IK/FK switch:

![arm-ik-fk](assets/Arm/arm-ik-fk.gif)

Just like the Chain, you can add twist joints.

> Since the Arm can work in IK, the joint rotation need to be "baked" in the joint orient.
> If you've used rotation to place your joints, you can simply freeze their transformation and the rotation will be transferred over in the joint orient.

> It's also a good idea to have all the joints sit on the same plane for the IK to work well. Rotating the joints on only one axis will help with that.