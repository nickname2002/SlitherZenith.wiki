## Page contents
1. [Init, Update and Draw](#init-update-and-draw)
2. [Setting up the screen](#setting-up-the-screen)
3. [Loading assets](#loading-assets)
4. [Using assets](#using-assets)
5. [Initializing & using UI components](#initializing--using-ui-components)

## Init, Update and Draw
The three core functions for your game are `setup`, `update`, and `draw`. Here's a basic template:

```python
from slitherzenith import *


def setup() -> None:
    pass


def update() -> None:
    pass


def draw() -> None:
    pass
```

## Setting up the screen
Modify screen properties using helper methods in the `setup` function:

```python
def setup() -> None:
    screen(800, 600)
    title("My wonderful game")
    backdrop((50, 50, 255))
```
## Loading assets
Load assets from using provided functions:

```python
heart_image = load_image("sprites/symbols/heart.png")
point_sound = load_sound("audio/point.wav")
```

## Using assets
Incorporate assets into your game's logic and rendering:
    
```python
def update() -> None:
    point_sound.play()


def draw() -> None:
    image(heart_image,
          get_screen_width() / 2,
          get_screen_height() / 2,
          10)
```

## Initializing & using UI components
Initialize UI components in the `Init` method. Update and draw them in the `Update` and `Draw` methods, respectively:

```python
from slitherzenith import *
from components.user_interface.button import Button

button = Button((get_screen_width() / 2, get_screen_height() / 2),
                100,
                50,
                "Hello",
                20,
                (255, 255, 255),
                (1, 1, 1),
                (100, 100, 100),
                True,
                5,
                (255, 255, 255))


def setup() -> None:
    screen(800, 600)
    title("My wonderful game")
    backdrop((50, 50, 255))


def update() -> None:
    button.update()
    if button.clicked():
        print("Clicked!")


def draw() -> None:
    button.draw()
```