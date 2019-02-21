## The RenderObject class is used to create an object that will be rendered to a Window3d.

The RenderObject class takes 5 parameters while having the last one optional.
The last parameter will specify custom vertices.
  - RenderObject(position, rotation, scale, color, vertices)

## The RenderObject class has multiple functions however most wont need to be called.
The first function is genPolygons() which adds polygon() objects into the internal array. It takes a camera as a parameter for later in the future adding the perspective and view matrix.

The render function will render the object to the scene.
render() takes one Window3d as a parameter for which window to render it to.
  - render(window)

The update function will clear the arrays and regenerate them with genPolygons(). This is automatically called when needed and the user wont need to call this.

The setScale function sets the scale of the object.
setScale() takes one Vec3 as a parameter.
  - setScale(Vec3(10, 5, 5))

The move function moves the object in 3d space.
move() takes one Vec3 as a parameter.
  - move(Vec3(5, 0, 0))

The setPos function sets the position of the object in 3d space.
setPos() takes one Vec3 as a parameter.
  - setPos(Vec3(5, 0, 0))

The rotate function rotates the object in 3d space.
rotate() takes one Vec3 as a parameter.
  - rotate(Vec3(6, 4, 2))

The setRotation function sets the rotation of the object in 3d space.
setRotation() takes one Vec3 as a parameter.
  - setRotation(Vec3(6, 4, 2))

The _populateVertices function will be called automatically if no vertices were provided in the constructor.
It is overriden by a subclass like Cube()