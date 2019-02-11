The chain module is you basic FK chain.
Here are its settings:

![chain-settings](assets/Chain/chain-settings.png)

* Joint Count: Changes the length of the chain

* Twist Joint Count: The number of twist joint _per_ joint of the FK chain.
  Here's how it works once built with a `Joint Count` of 3 and a `Twist Joint Count` of 2:
  ![chain-twist](assets/Chain/chain-twist.gif)

Note that the twist joints fill flip when the controller's rotation exceeds 180 degrees.