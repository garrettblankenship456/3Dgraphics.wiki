## Examples for how to use the 3d library

Simple spinning cube
```python
# Import things needed
from graphics3d import *

# Create window
window = Window3d("Spinning cube", 350, 350) # Title, xsize, ysize

# Add light and camera
light = Light(Vec3(320, 100, 100), 1, 2) # position, intensity, radius
camera = Camera(Vec3(0, 4, 0), 45, 640/480) # position, field of view, aspect ratio (width divided by height)
window.addLight(light) # Adding it to the scene
window.addCamera(camera)

# Create meshes
# Creates a mesh from obj file, path, position, rotation, scale, color
cube = Model("models/cube.obj", Vec3(100, 100, 0), Vec3(0, 45, 45), Vec3(100, 100, 100), Color(255, 0, 0))
cube.render(window) # Draws it to the window provided in the arguments

# Main loop
while True:
    # Rotates the cube on the x axis
    cube.rotate(Vec3(2, 0, 0))

    # Exit window if escape was pressed
    if "Escape" in window.window.checkKeys():
        print("Exitting")
        break

    # Update the window
    window.update()

# Graceful exit
window.window.close()
```