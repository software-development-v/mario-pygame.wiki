**\- Link Commit:** [https://github.com/JeferssonCL/PuroPiton---POCs-SuperMarioBros\_Pygame-Python/commit/e1d400529dd22a5345d0d778749d09afedfd4bb0](https://github.com/JeferssonCL/PuroPiton---POCs-SuperMarioBros_Pygame-Python/commit/e1d400529dd22a5345d0d778749d09afedfd4bb0)

**\- Description:** This small proof-of-concept (POC) project in Pygame is about displaying a map image and scrolling through it using the arrow keys on the keyboard as a simulation. The game window has a defined size of 800x240 pixels, and the map image is loaded from the Assets/Map1.png file.

* * *

### **Main Features**

1. **Map Loading**:

* The map image is loaded from the file `Assets/Map1.png`.
* The dimensions of the map are obtained using `get_size()`.

**2\. Map Navigation**:

* The user can navigate through the map using the arrow keys:
* Left arrow (`K_LEFT`): moves the view to the left.
* Right arrow (`K_RIGHT`): moves the view to the right.
* Up arrow (`K_UP`): moves the view upwards.
* Down arrow (`K_DOWN`): moves the view downwards.
* The scroll speed is defined by the variable `scroll_speed`, set to 5 pixels per movement.

**3\. Movement Constraints**:

* Navigation is constrained to ensure the user cannot move beyond the map's edges.
* The `x_offset` and `y_offset` coordinates are adjusted to stay within the permissible limits, ensuring that there is always visible content in the game window.

**4\. Rendering the Map**:

* The screen is cleared with a black color before drawing the map to avoid image artifacts.
* The visible part of the map is drawn based on the offset coordinates (`x_offset` and `y_offset`).

**5\. Frame Rate Control**:

* The game limits the frame rate to 60 FPS using `pygame.time.Clock().tick(60)` to ensure smooth and consistent performance.

### **Achievements of the POC**

* **Camera Movement**: A basic mechanism has been implemented to navigate through a map larger than the game window. This is achieved by adjusting the offset coordinates based on user input.
* **Map Control**: The script ensures that the user can explore the entire map without going out of bounds, guaranteeing that there is always visible content in the game window.
* **Basic Interactivity**: A foundation has been established to handle user interactivity with the map via the arrow keys, which is essential for any game or application requiring navigation through a large space.