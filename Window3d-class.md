# The Window3d class holds the window data and rendering data. It calculates stuff like the draw order of each polygon.

### Window3d takes three parameters, a title, x size, y size. Title is a string, x is an integer, and y is an integer.
  - Window3d(title, x, y)

## Window3d has parameters that will be used in the rendering loop
### The update() function is used to update the positions and calculate the polygons for each object.
update() has no parameters and has no return values. It should be called at the end of the game loop.

### The drawObj() function is used to draw an 3d object to the screen.
drawObj() has one parameter, the parameter is a renderObject class or any subclass of renderObject.
  - drawObj(object)

### The undrawObj() function is used to undraw a 3d object from the screen.
undrawObj() has one parameter, the parameter is a renderObject class or any subclass thats already been drawn to the screen.
  - undrawObj(object)

### The addLight() function is used to add a light to the scene.
addLight() has one parameter, the parameter is a Light class.
  - addLight(light)

### The delLight() function is used to remove an already added light from the scene.
delLight() has one parameter, the parameter is a Light class.
  - delLight(light)

### The addCamera() function will be used in the future to add a movable camera into the scene.
This has not been implemented yet but it will take a Camera class as a parameter