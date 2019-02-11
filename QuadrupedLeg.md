The Quadruped Leg is very similar to the Biped leg but has a few differences:

- It uses a Spring Ik Solver instead of a Rotate Plane Solver (maya 2018 has some trouble evaluating this properly but other versions seem to handle this fine).
- The IkHandle is located at the ball joint instead of the ankle
- The foot roll setup is simpler and doesn't have the ball locator. Here's how to place the locators
  ![quad-leg-placement](assets/QuadrupedLeg/quad-leg-placement.png)

Here's a gif showing the setup:

![quadruped-leg-demo](assets/QuadrupedLeg/quadruped-leg-demo.gif)

I realize this would make more sense with an actual model. I'll update the gifs in the future.

> Since the leg can work in IK, the joint rotation need to be "baked" in the joint orient.
> If you've used rotation to place your joints, you can simply freeze their transformation and the rotation will be transferred over in the joint orient.

> It's also a good idea to have all the joints sit on the same plane for the IK to work well. Rotating the joints on only one axis will help with that.

