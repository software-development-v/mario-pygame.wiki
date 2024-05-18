**\- Link Commit:** [https://github.com/JeferssonCL/PuroPiton---POCs-SuperMarioBros\_Pygame-Python/commit/ec2154384ed5a0a0f242f67e9f29ba2c929c6671](https://github.com/JeferssonCL/PuroPiton---POCs-SuperMarioBros_Pygame-Python/commit/ec2154384ed5a0a0f242f67e9f29ba2c929c6671) 

**\- Description:** This proof-of-concept (POC) project showcases the implementation of collision detection and handling in a Pygame environment. It demonstrates how objects within a game world can interact with each other, specifically focusing on detecting collisions between a player and an obstacle.

* * *

### **Main Features**

1. **Collision Detection:**

* Collision detection is performed using the `**colliderect()**` method of the `**pygame.Rect**` class.
* In each iteration of the main loop, it checks for collision between the player's rectangle (`**player_rect**`) and the obstacle's rectangle (`**obstacle_rect**`) using `**player_rect.colliderect(obstacle_rect)**`.
* This method returns `**True**` if there is a collision between the two rectangles and `**False**` otherwise.

**2\. Collision Handling:**

* In this POC, a message is displayed on the screen when a collision between the player and the obstacle is detected.
* If the `**collision**` variable is `**True**`, a "Collision!" message is drawn in the center of the screen.
* The `**blit()**` function is used to display the message on the screen.

**3\. Screen Update:**

* After checking for collisions and drawing the player and obstacle rectangles, the screen is updated using `**pygame.display.flip()**`.

**4\. Frame Rate Limitation:**

* The frame rate is limited to 60 FPS using `**pygame.time.Clock().tick(60)**` to ensure smooth and consistent animation.

### **POC Achievements:**

* **Collision Detection:** Implements a basic collision detection system between the player and the obstacle.
* **Collision Visualization:** Displays a message on the screen when a collision between the player and the obstacle is detected, providing visual feedback to the player.
* **Collision Handling:** Not included in this POC, but can be added to control actions taken when a collision occurs, such as stopping the player's movement or performing specific actions in the game.