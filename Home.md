# Welcome to the Articles wiki!
---

### Movement Algorithms - Game AI

* Earliest AI controlled characters like ghosts in Pac-Man had movement algorithms used even today in modern games.
* Many games with decent looking AI rely solely on movement algorithms.
* Each character in the game has a current position and additional physical properties that control its movement - movement algorithm uses these properties to decide where the character should go next.
* Movement algorithms take some geometrical data about their own state and state of the world and come up with geometrical output representing the movement they'd make.
* Some movement algorithms require very less input - just the position of the character and position of enemy to chase, while some require game state and level geometry.
* Kinematic movement - algorithms which output a desired velocity or a direction for character to move towards. This doesn't account the acceleration of character.
* Steering behavior - physical properties are taken into account - takes account of current motion of character (position + velocity). It then outputs forces and accelerations and aims to change velocity of character.
* Dynamic movement is harder to implement since it first needs to accelerate object in right direction and then as it gets near to the target, it needs to accelerate in opposite direction so that spreed decreases precisely at correct rate and character stops at right place.
* Flocking algorithm - used in games to animate flock of birds or animals.

---

### Two Dimensional Movement
* Most of the movement algorithms assume that character can be treated as a single point - two linear coordinates to represent position of an object.
* In 3 dimensions we can use (x, y, z) to represent position of object. Y-axis lies opposite to the direction of gravity while movement takes place along X-Z axis.
* Orientation value - Counter-clockwise angle in radians from +ve z-axis.
* Characters can be made to face in a particular direction using "rotation".
* Algorithms manipulating this data - static - we only care about position.

### 2¹/² Dimension
* Hybrid of 2d and 3d calculations in order to simplify movement in 3 dimensions - 4 degrees of freedom. 
* We represent orientation as a single value - as if we are in 2 dimensions.
* Most of the times when character is under influence of gravity - it's third dimension is constrained since it's pulled to ground.
* The only component of object's orientation we need to worry about is rotation about the up direction.