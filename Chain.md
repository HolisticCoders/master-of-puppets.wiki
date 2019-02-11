The chain module is you basic FK chain. 

Here are its settings:

![1549897169059](/home/muream/Projects/icarus.wiki/images/1549897169059.png)

* Joint Count: Changes the length of the chain

* Twist Joint Count: The number of twist joint _per_ joint of the FK chain.
  Here's how it works once built with a `Joint Count` of 3 and a `Twist Joint Count` of 2:

  ![chain_twist](/home/muream/Projects/icarus.wiki/images/chain_twist.gif)

Note that the twist joints fill flip when the controller's rotation exceeds 180 degrees.