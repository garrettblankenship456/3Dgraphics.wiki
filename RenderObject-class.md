## The RenderObject class is used to create an object that will be rendered to a Window3d.

### The RenderObject class takes 5 parameters while having the last one optional.
The last parameter will specify custom vertices.
  - RenderObject(position, rotation, scale, color, vertices)

## The RenderObject class has multiple functions however most wont need to be called.
### The first function is genPolygons() which adds polygon() objects into the internal array. It takes a camera as a parameter for later in the future adding the perspective and view matrix.

### The render function will render the object to the scene.
render() takes one Window3d as a parameter for which window to render it to.
  - render(window)

### The update function will clear the arrays and regenerate them with genPolygons(). This is automatically called when needed and the user wont need to call this.