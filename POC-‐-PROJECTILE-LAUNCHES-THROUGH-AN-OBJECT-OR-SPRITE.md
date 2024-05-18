**Link Commit:** [https://github.com/JeferssonCL/PuroPiton---POCs-SuperMarioBros\_Pygame-Python/commit/ad5f62c8890e6162128c5f6ad5de450d80ff243b](https://github.com/JeferssonCL/PuroPiton---POCs-SuperMarioBros_Pygame-Python/commit/ad5f62c8890e6162128c5f6ad5de450d80ff243b) 

**Description:** This proof-of-concept (POC) project showcases the implementation of projectile-based combat mechanics in a game environment using Pygame. Players control a character that can launch projectiles to interact with the game world.

* * *

### **Main Features**

1. **Player Class:**

* The Player class represents the player in the game.
* When a player instance is created, a rectangle (represented by `**self.rect**`) defining its position and size on the screen is also created.
* The `**shoot()**` method in the Player class is responsible for generating a new projectile when the player fires.

**2\. shoot() Method in the Player Class:**

* When the `**shoot()**` method is called, an instance of the Bullet class is created with the initial position at the horizontal center of the player (`**self.rect.centerx**`) and at the top of the player (`**self.rect.top**`).
* The new projectile is added to the all\_sprites group and the bullets group so that it gets updated and drawn along with other sprites in the game.

**3\. Bullet Class:**

* The Bullet class defines the projectiles that the player can shoot.
* When a projectile instance is created, a rectangle representing its position and size on the screen is also created.
* In this POC, the projectiles are simple blue rectangles that move upwards at a constant speed (`**self.speed = -10**`).

**4\. Main Game Loop:**

* Inside the main game loop, keyboard events are detected to handle player movement and projectile firing.
* When the jump key is pressed (in this case, the "UP" key), the `**jump()**` method of the player is called to make it jump.
* When the shoot key is pressed (in this case, the "A" key), the `**shoot()**` method of the player is called to generate a projectile.

**5\. Updating Projectiles:**

* On each frame, all projectiles in the bullets group are updated, which involves moving them upwards on the screen.
* If a projectile goes off-screen (when its top reaches the top edge), it's removed from the bullets group and the all\_sprites group.

### **Achievements of the POC:**

* **Player Interactivity:** Players can control the movement and attacks of the character through keyboard events.
* **Projectile Launching:** The ability to shoot projectiles upwards from the player's position is implemented.
* **Collision and Destruction:** Not present in this POC, but can be added to handle collisions between projectiles and enemies, resulting in the destruction of enemies.