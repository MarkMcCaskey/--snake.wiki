# Plan
To implement a flexible Snake game that is loosely coupled enough to encourage new feature additions to an existing Snake game base.

## Board Class
* Will manage all interfaces to a game canvas.
   * Interfaces confirmed: **SDL**
* Will have Snakes register to player slots. The reason for this is:
   * All draw methods for entities can be drawn in a for loop, since every entity will contain an interface
     method for how it is drawn.
   * All input methods for entities can be processed in a for loop, since every entity will contain an
     interface for how its input is processed.

### SDL
* Will call initialize SDL resources in constructor and deallocate any resources in destructor.

## Snake Class
* All operations will be attempted to be implemented in O(c), constant time.
* Will have a draw interface that will be called by the board as quickly as the game loop processes.
* Logic will be implemented by move and its helper function rotate.

#### Snake Methods
* **move** 
  * Takes the time and determines how many rotations should occur per block.
  * Delegates actually state change of Snake to the rotate method.
* **rotate**
  * Handles popping off the last block of the snake's tail and making it the new head of the snake.
  * Handles collision. For the basic game of snake there are three collisions, **Snake head collides with**:
     * the board edges
     * its body
     * an apple
* **set_score**
  * Allows adding or subtracting to a Snake entities score.

## Thoughts on Code Structure
Potentially a player should be a new class containing score related information, the Snake entity, and
other game related material for future game expansion.

## Potential Difficulties
* Decoupling drawing from logic for efficiency. Specifically how to reduce draw operations.
  For example, it is more efficient to draw the board background after popping the tail block and drawing
  that popped tail block at the head of the snake than it is to redraw the canvas and then redraw the entire
  snake.
* Getting the timestep right for optimal animated smoothness.

## Resources
* http://mirkokiefer.com/blog/2013/03/cmake-by-example/  -  For CMake
* http://gafferongames.com/game-physics/fix-your-timestep/   -   Ultimate reference on getting a timestep right
* http://lazyfoo.net/tutorials/SDL/ - For SDL tutorials
* http://wiki.libsdl.org/APIByCategory - SDL API by relevant topic

## Code Style
- Variable names separate words by underscores.
- Constant names use kCamelCase with the k in front of the identifier as shown.