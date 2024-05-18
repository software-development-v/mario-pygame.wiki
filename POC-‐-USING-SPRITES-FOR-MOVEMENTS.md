```python
class Player(pygame.sprite.Sprite):
def __init__(self):
super().__init__()
self.count = 1
self.images = [pygame.transform.scale(
pygame.image.load(os.path.join(os.getcwd(), f'graphics/pepino/VxNJ6vM-{i}.png')).convert_alpha(),
(IMAGE_WIDTH, IMAGE_HEIGHT)) for i in range(1, 11)]

self.image = self.images[0]
self.rect = self.image.get_rect()
self.rect.center = (WIDTH // 2, HEIGHT // 2)

def update(self):
self.image = self.images[self.count - 1]
self.rect.x += 2
self.count += 1

if self.count > len(self.images):
self.count = 1

if self.rect.left > WIDTH:
self.rect.right = 0
```

* **Player Class**: Inherits from `**pygame.sprite.Sprite**` to create a sprite.
* **init Method**:
* **self.images**: Loads and scales 10 images to create an animation sequence.
* **self.image**: Sets the initial image for the sprite.
* **self.rect**: Defines the sprite's position.
* **update Method**:
* Updates the image to the next in the sequence.
* Moves the sprite to the right.
* Loops the animation and resets position when it moves off-screen.

```python
running = True
while running:
clock.tick(30)
for event in pygame.event.get():
if event.type == pygame.QUIT:
running = False
all_sprites.update()
screen.fill(BACKGROUND_COLOR)
all_sprites.draw(screen)
pygame.display.flip()

pygame.quit()
```

* **while running**: The main game loop.
* **clock.tick(30)**: Limits the frame rate to 30 FPS.
* **pygame.event.get()**: Processes events like quitting the game.
* **all\_sprites.update()**: Updates all sprites in the group.
* **screen.fill(BACKGROUND\_COLOR)**: Fills the screen with the background color.
* **all\_sprites.draw(screen)**: Draws all sprites onto the screen.
* **pygame.display.flip()**: Updates the entire screen display.
* **pygame.quit()**: Uninitializes all Pygame modules when the loop ends.

Code
----

[https://github.com/daniel-espinoza-79/poc/blob/main/src/app02.py](https://github.com/daniel-espinoza-79/poc/blob/main/src/app02.py)