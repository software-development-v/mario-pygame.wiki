Requirements
------------

### Functional Requirements

#### Menu 

* The system shall display a splash screen with options to start the game, load a saved game, and exit.
* The system must allow the user to start a new game by pressing  “start the game”.
* The system shall allow the user to start a new game by selecting “Player Game N”.
* The system shall include a loading screen before a level specifying the current map and the number of lives the player has left.

#### Character 

* The system must allow Mario to move left and right using the corresponding keys or buttons.
* The system must allow Mario to jump using the corresponding key.
* The system must apply gravity physics to Mario, making him fall when he is not on a solid surface.

#### Interaction with the environment 

* The system must allow Mario to collide with platforms and solid blocks, stopping his movement on contact.
* The system must allow Mario to break special blocks by jumping and hitting them from below.
* The system must allow Mario to steal coins by touching them, increasing the coin counter.
* The system must include enemies that move within the level, and have their own behavior, attacks, and ways to die.
* The system must allow Mario to eliminate enemies by jumping on them or attacking them.
* The system should subtract one life from Mario if he comes in contact with an enemy.

#### Power Ups and Weapons 

* The system should allow Mario to collect items that give the character power-ups, which can be:
* Extra life
* Size change
* Change of speed
* Gravity alteration
* Weapon change
* Invulnerability

#### Lives and score 

* The system must display the player's current score based on coins collected and enemies defeated.
* The system should display the player's number of lives remaining.
* The system must restart the level if Mario loses all his life, showing a “Game Over” screen.

#### Progressing and ending a game

* The system should automatically move the screen as Mario progresses, showing new sections of the level.
* The system should display the time remaining to complete the level.
* The system must include secondary levels accessible by shortcuts such as:
* Tunnels
* Plants
* The system must include a goal point at the end of the level Mario must reach to complete.
* The system must indicate that the level has been completed upon reaching the goal.
* The system should move to the next level automatically after completing a level.

#### Sound and Music 

* The system should play background music during the game.
* The system should change the background music when there is little time left.
* The system must play effects when an event happens:
* Mario acts:
* Jump
* Shoot
* Attack
* Take an item
* An event happens in the environment:
* Destroy a block
* Enemies:
* The characteristic sounds of each enemy
* When they perform an attack
* When Mario kills them

### Non Functional Requirements

* The game must maintain a constant frames per second (FPS) rate of at least 60 FPS on standard hardware.
* The initial loading time of the game must not exceed 5 seconds.
* All player data (scores, progress, lives) must be stored and be able to be loaded later.
* The game interface should be intuitive and allow a new user to start playing without an extensive tutorial.
* The game code should be well-documented for easy maintenance and updating.
* The game should be compatible with all major desktop platforms (Windows and Linux).
* The game must allow for future expansion of levels and features without the need to rewrite the core architecture.
* The game must be played with gamepad.