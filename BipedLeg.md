The Biped Leg offers a similar setup than the Arm: An IK/FK switch and some twist joints.

In addition to that, there is a foot roll setup and for it to work, you need to place the placement locators in a similar fashion to this:

![leg-placement](assets/BipedLeg/leg-placement.png)

Here's a gif of how the foot roll works:

![leg-foot-roll](assets/BipedLeg/leg-foot-roll.gif)

I realize this would make more sense with an actual model. I'll update the gifs in the future.

> Since the leg can work in IK, the joint rotation need to be "baked" in the joint orient.
> If you've used rotation to place your joints, you can simply freeze their transformation and the rotation will be transferred over in the joint orient.

> It's also a good idea to have all the joints sit on the same plane for the IK to work well. Rotating the joints on only one axis will help with that.