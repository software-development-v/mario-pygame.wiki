**\- Link Commit:** [https://github.com/JeferssonCL/PuroPiton---POCs-SuperMarioBros\_Pygame-Python/commit/1c2beef8cb7a8993e8bc0895051fc61a499c12b7](https://github.com/JeferssonCL/PuroPiton---POCs-SuperMarioBros_Pygame-Python/commit/1c2beef8cb7a8993e8bc0895051fc61a499c12b7) 

**\- Description:** This Proof of Concept (POC) developed in Pygame presents a basic jumping and movement management system for a character in a game environment. The game screen has a resolution of 800x600 pixels and the player is represented by a rectangular red sprite.

* * *

### **Main Features**

1. **Jump Power:**

* In the `Player` class, an attribute `jump_power` is defined to determine the force applied when jumping. This value is adjusted according to the desired jump strength. In this POC, it's set to `-15` to provide a relatively high jump.

**2\. Checking Ground Collision:**

* In the `**update()**` method of the `Player` class, it continually checks if the player is on the ground or not.
* If the player is on the ground (i.e., if `self.on_ground` is `**True**`), they are allowed to jump again.
* When the player jumps (`jump()`), `self.on_ground` is set to `False` to indicate that the player is in the air.

**3\. Application of Gravity and Vertical Velocity:**

* The player's vertical velocity (`vel_y`) is updated on each frame to simulate gravity. This makes the player fall if they're not on the ground.
* When the player jumps, the jump power (`jump_power`) is applied to `vel_y` to propel them upward.

**4\. Jump Limitation:**

* The player's jump is limited by ground collision detection. Once the player touches the ground, their vertical velocity is reset to zero, and they are allowed to jump again.

**5\. Keyboard Control:**

* The player's jump is activated by pressing the up arrow key (`K_UP`).
* The player's horizontal direction is controlled with the left arrow (`K_LEFT`) and right arrow (`K_RIGHT`) keys.

### **Achievements of the POC in Jump Handling:**

* **Adjustable Jump Power:** The player's jump strength can be easily adjusted by modifying the value of `jump_power`.
* **Gravity Simulation:** Gravity is simulated by applying a downward acceleration (`0.5` in this case) to the player's vertical velocity.
* **Precise Collision Detection:** Ensures the player doesn't pass through the ground by checking and adjusting their position and vertical velocity.
* **Intuitive Keyboard Interaction:** The player can intuitively control jumping and horizontal movement using the corresponding arrow keys.